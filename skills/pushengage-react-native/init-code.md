# Init Code (React Native)

Three pieces of init code: JS `index.js` / `index.tsx`, the iOS AppDelegate (`AppDelegate.swift` on RN ≥ 0.77 templates; `AppDelegate.mm` ObjC++ on apps upgraded from older RN), and (note) NO Android `MainApplication.kt` PushEngage init needed. Order matters — JS init triggers native init through the Turbo Module; the native delegate side handles delegate-level wiring.

## 1. JS — `index.js` / `index.tsx`

Canonical greenfield template (cross-platform):

```js
import { AppRegistry, Platform } from 'react-native';
import App from './App';
import { name as appName } from './app.json';
import PushEngage from '@pushengage/pushengage-react-native';

// Platform-conditional App ID — one PushEngage site per platform (KI-RN006).
const APP_ID = Platform.OS === 'ios'
  ? '<IOS_APP_ID_UUID>'
  : '<ANDROID_APP_ID_UUID>';

PushEngage.setAppId(APP_ID);

// Debug logging — wrap in __DEV__ (RN-BP-05).
if (__DEV__) {
  PushEngage.enableLogging(true);
}

AppRegistry.registerComponent(appName, () => App);
```

**Critical rules:**

1. **Import from `'@pushengage/pushengage-react-native'`**, NOT `'pushengage-react-native'` (without the scope) — an unscoped import won't resolve (RN-AUDIT-01 / KI-RN001).
2. Prefer calling `setAppId` at `index.js` module top-level, BEFORE `AppRegistry.registerComponent(...)`, so subscriber registration starts as early as possible (RN-BP-01 / RN-AUDIT-02). Calling it later — e.g. from `App.tsx` or a component effect, as the SDK's own example app does — is not an error and does not break subscription; early placement is simply the cleaner default.
3. Replace `<IOS_APP_ID_UUID>` and `<ANDROID_APP_ID_UUID>` with the actual UUIDs captured in `dashboard-setup.md`. Per XP-BP-01, recommend the customer later move them to a config file (`react-native-config`, `--env`, etc.), not hardcoded literals.
4. If shipping to one platform only, simplify:
   - iOS-only: `PushEngage.setAppId('<IOS_APP_ID_UUID>');`.
   - Android-only: `PushEngage.setAppId('<ANDROID_APP_ID_UUID>');`.
5. Wrap `enableLogging(true)` in `if (__DEV__) { ... }` (RN-BP-05) — always gate it. The Android SDK also prints on its own: everything at `debug` in debuggable builds, warnings and errors in release builds. `PushEngage.setLogLevel(...)` changes that (`'none'` for silence); `enableLogging(false)` does not silence it.

### Deep-link listener — register in root component's `useEffect`

In your root component (the one passed to `AppRegistry.registerComponent`, typically `App.tsx`):

```tsx
import React from 'react';
import PushEngage from '@pushengage/pushengage-react-native';
import type { EventSubscription } from 'react-native';

export default function App() {
  React.useEffect(() => {
    // Runtime taps (app already running):
    const subscription: EventSubscription = PushEngage.onValueChanged((data) => {
      const { deepLink, data: payload } = data;
      // Customer-specific deep-link routing.
      // E.g., navigationRef.navigate(...) via a container ref (the root sits above
      // the navigator, so no `navigation` object is in scope), or pattern-match on deepLink.
      console.log('Deep link:', deepLink, 'payload:', payload);
    });

    // Cold-boot tap (force-quit → tap → launch). iOS-only payload; Android resolves null.
    PushEngage.getInitialNotification().then((initial) => {
      if (initial) {
        console.log('Cold-boot deep link:', initial.deepLink, 'payload:', initial.data);
        // routeDeepLink(initial.deepLink, initial.data);
      }
    });

    return () => subscription.remove();   // RN-BP-08
  }, []);

  return /* ... your UI ... */;
}
```

**Cold-boot tap recovery (iOS).** `onValueChanged` alone does NOT deliver a tap that *launched* the app from a force-quit state on iOS: that delivery happens before JS can subscribe. Call `getInitialNotification()` once on startup to recover it. On Android it resolves `null`, so the call is safe cross-platform. On iOS the cold-boot tap is routed **exclusively** to `getInitialNotification()` and is never replayed through `onValueChanged`, so the two channels never deliver the same payload — no dedup needed. On Android neither API delivers the tap that launches the app; use `onNotificationOpened` (below) when the app needs it.

**Critical rules:**

1. Register inside the ROOT component's `useEffect`, with **empty dependency array `[]`**, BEFORE any auth gate, splash screen, or async startup work (RN-BP-02). Events sent before a listener subscribes are dropped (KI-RN003 — mirror of Flutter KI-F003).
2. ALWAYS return `() => subscription.remove()` from the effect (RN-BP-08). Hot-reloads and unmount cycles otherwise leak listeners → duplicate callbacks.
3. The handler receives `{ deepLink: string, data: { [k: string]: string } }`. `deepLink` is the URL from the campaign, `""` when there is none; `data` is the custom payload, `{}` when there is none (never `null` from `1.2.0`). On Android it also fires for deep links other apps or web pages send, so validate `deepLink` and `data` before acting on them.
4. Call `getInitialNotification()` once in the same startup effect alongside `onValueChanged` (RN-BP-13 / RN-AUDIT-17). On iOS this is the only way to recover a tap that launched the app from force-quit; on Android it resolves `null`.
5. **Android: the app's own links need the manifest intent-filter.** The plugin emits `onValueChanged` only from the activity's `onNewIntent`, so the RN activity needs `launchMode="singleTask"`, plus a VIEW / DEFAULT / BROWSABLE intent-filter matching the deep link's scheme/host (`install.md` Step 2d). Without the filter an `https` link opens in the browser instead. Taps whose link nothing can open, or that have no link, open the app's launch screen and still reach `onValueChanged` while the app is running.

### Every tap, including buttons and cold starts — `onNotificationOpened` (optional)

Use this instead of the pair above when the app needs button taps, taps with no link, or the launching tap on Android. Route from one channel only (RN-BP-16):

```tsx
React.useEffect(() => {
  const subscription = PushEngage.onNotificationOpened((opened) => {
    // opened.actionType: 'opened' (body) or 'taken' (button; opened.actionId says which).
    // On Android the SDK opens links itself by default; on iOS it doesn't.
    if (!opened.urlOpenedBySdk && opened.url) {
      // routeDeepLink(opened.url, opened.additionalData);
    }
  });
  return () => subscription.remove();
}, []);
```

Taps that happen before the first listener (latest 32, including the one that launched the app) are delivered when it subscribes, so the callback can run before the navigator is ready: hold the route until it is. To let JS open every link on Android too, add `<meta-data android:name="com.pushengage.auto_handle_deeplink_url" android:value="false"/>` inside `<application>`. Sponsored notifications are not delivered.

## 2. iOS — AppDelegate (`AppDelegate.swift` or `AppDelegate.mm`)

**Check which delegate file exists before editing.** Since RN 0.77 the community template generates `AppDelegate.swift` by default — so greenfield apps on this spoke's RN ≥ 0.78 baseline have a Swift delegate and NO `.mm` file. Apps upgraded from older RN typically still carry `AppDelegate.mm` (ObjC++). Older guides show the ObjC++ (`.mm`) pattern; it's correct for `.mm` apps — just ignore their pod pins (`install.md` Step 3b).

### Swift variant (`AppDelegate.swift` — RN ≥ 0.77 templates)

Don't replace the RN-generated file — its scaffold differs across RN versions (0.77–0.78 subclass `RCTAppDelegate`; 0.79+ use the `RCTReactNativeFactory` pattern). Merge these PushEngage deltas into whatever scaffold the customer's RN version generated:

```swift
import PushEngage   // add to the imports

// 1. Enable swizzling in the delegate's initializer (add `override init()` if absent):
override init() {
    super.init()
    PushEngage.swizzleInjection(isEnabled: true)
}

// 2. Inside application(_:didFinishLaunchingWithOptions:), BEFORE the super /
//    factory call that boots React Native:
PushEngage.setInitialInfo(for: application, with: launchOptions)
PushEngage.setBadgeCount(count: 0)
```

Ordering rules are identical to the ObjC++ variant below: swizzling belongs in `init()`, and `setInitialInfo` must run before the call that starts React Native.

### Objective-C++ variant (`AppDelegate.mm` — upgraded apps)

Canonical template:

```objc
#import "AppDelegate.h"

#import <React/RCTBundleURLProvider.h>
#import <ReactAppDependencyProvider/RCTAppDependencyProvider.h>
@import PushEngage;

@implementation AppDelegate

- (instancetype)init {
  self = [super init];
  if (self) {
    [PushEngage swizzleInjectionWithIsEnabled:YES];
  }
  return self;
}

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  self.moduleName = @"<YourAppName>";
  self.dependencyProvider = [RCTAppDependencyProvider new];
  self.initialProps = @{};

  [PushEngage setInitialInfoFor:application with:launchOptions];
  [PushEngage setBadgeCountWithCount:0];

  return [super application:application
      didFinishLaunchingWithOptions:launchOptions];
}

- (void)application:(UIApplication *)application
    didReceiveRemoteNotification:(NSDictionary *)userInfo
          fetchCompletionHandler:
              (void (^)(UIBackgroundFetchResult))completionHandler {
  completionHandler(UIBackgroundFetchResultNewData);
}

// ... standard bundleURL / sourceURLForBridge boilerplate ...
@end
```

**Critical rules:**

1. `[PushEngage swizzleInjectionWithIsEnabled:YES]` MUST be inside `- (instancetype)init`, NOT inside `didFinishLaunchingWithOptions`. The SDK's swizzling registers BEFORE UIApplication queries the delegate. Wrong placement = double-init or silent no-op.
2. `[PushEngage setInitialInfoFor:application with:launchOptions]` MUST be called in `didFinishLaunchingWithOptions` BEFORE `super` is called. This captures the cold-boot launch options needed for replay.
3. Do NOT call `setAppId` from native code (ObjC or Swift). The App ID is set from JS (`index.js`). Calling from both = registration race.
4. `@import PushEngage;` (or `import PushEngage` in Swift) works because the RN plugin brings the SDK; don't add the package to the app target (RN-BP-06). If an Objective-C `AppDelegate` fails with "include of non-modular header inside framework module" or an undefined `swiftCompatibility56` symbol, see `install.md` Step 3b (KI-RN008 / KI-RN018).
5. The `didReceiveRemoteNotification:` forward calls `completionHandler(UIBackgroundFetchResultNewData)` — this signals to iOS that the background-fetch slot was used productively. The SDK doesn't need a manual forward here in swizzling mode.
6. The native `setBadgeCount(count: 0)` / `[PushEngage setBadgeCountWithCount:0]` call shown above is the underlying iOS SDK API for clearing the badge at launch. It is unrelated to the new JS-facing `PushEngage.setBadgeCount(count)` bridge method for runtime badge updates from JS — keep this native launch call as-is.

## 3. Android — no `MainApplication.kt` PushEngage init needed

Unlike native Android (where the Android-spoke walks customers through creating an `Application` subclass to host PushEngage init), **the RN plugin handles native Android initialization through Turbo Module registration**. When JS calls `PushEngage.setAppId(...)`, the bridge forwards the App ID to the native Android plugin, which initializes the SDK on first call.

The customer does NOT need to:

- Modify `MainApplication.kt`'s `onCreate`.
- Call the PushEngage Android `Builder()` pattern manually.
- Add anything to `MainApplication.kt` beyond the standard RN setup.

**If the customer already has custom `MainApplication.kt` logic** (Hilt setup, crash reporting init, etc.), leave it alone. Don't add PushEngage init to it.

## Edit posture

- `index.js` / `index.tsx` — **diff + confirm.** Entry-point code; bad edits break the app.
- `ios/<YourApp>/AppDelegate.swift` / `AppDelegate.mm` — **diff + confirm.** Same reason.
- `App.tsx` (when adding the `onValueChanged` listener) — **diff + confirm.** Touching customer's root component.
- `ios/Podfile` — auto-edit + announce (covered in `install.md`).
- `android/app/build.gradle`, `android/AndroidManifest.xml` — auto-edit + announce (covered in `install.md`).

## In-App Messaging (optional, plugin ≥ 1.1.0)

No init change and no activation call. If campaigns use `custom` buttons, add `PushEngage.onIAMCustomAction(cb)` next to `onValueChanged` in the root `useEffect` and `.remove()` it on cleanup (RN-BP-14). Don't call `setIAMCustomActionHandler` from the AppDelegate — the module owns it. Template and `triggerIAMEvent`: `in-app-messaging.md`.

## Next

`permission-flow.md` for the runtime permission flow, then `nse-setup.md` for rich notifications. For in-app messages → `in-app-messaging.md`.
