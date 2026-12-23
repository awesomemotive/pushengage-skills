# React Native SDK Version Matrix

Single source of truth for RN-SDK-version-pinned data. Other files in this spoke reference this one.

## Current stable version

**npm package (`@pushengage/pushengage-react-native`):** `1.2.0` — pinned via `^1.2.0` in `package.json`.

> **Release note (`1.2.0`):** the iOS native SDK now comes through **Swift Package Manager**. The app still runs `cd ios && pod install`; the plugin's podspec adds the package with React Native's `spm_dependency`. **On upgrade:** delete every `pod 'PushEngage'` / `pod 'PushEngageExtension'` line from `ios/Podfile` and add the `PushEngageExtension` package product (Exact Version `1.3.0`) to each extension target in Xcode (`nse-setup.md`). New JS APIs: `onNotificationOpened`, `setInAppMessageInsets`, and (Android) `setLogLevel` / `setLogHandler`. Behavior changes: `onFcmConfigError` reports more than Firebase errors, `onValueChanged` / `getInitialNotification` never send `null` fields, and the Android SDK logs without opting in. No manifest / Info.plist / AppDelegate change. In-App Messaging has been available since `1.1.0`.

**Native dependencies pulled transitively** (do NOT add these to the customer's Podfile, the Xcode app target, or the Android dependencies block):

| Layer | Coordinate | Version |
|---|---|---|
| iOS Swift package product (app side, via the plugin's `spm_dependency`) | `PushEngage` | `1.3.0` (exact version of `https://github.com/awesomemotive/pushengage-ios-sdk.git`) |
| Android library (transitive via the plugin) | `com.github.awesomemotive:pushengage-android-sdk` | `1.2.0` — the plugin's own pin; don't override it in the app's Gradle files. |

> NOTE: extension targets (NSE/NCE) link the extension-safe `PushEngageExtension` product of the same package, added by hand in Xcode with **Exact Version** `1.3.0` (`nse-setup.md`). Both products ship from one package, so the version must equal the plugin's pin. Never add the package to the **app target** — the plugin already brings `PushEngage`, and a second copy causes duplicate-symbol / module errors (KI-012).
>
> There is no pod for iOS SDK `1.2.0` or later (`1.1.0` is the last CocoaPods version). Don't keep the SDK in CocoaPods for one target while another uses the Swift package.
>
> **Older plugin versions stay on CocoaPods:** plugin `1.1.0` resolves the iOS `1.1.0` pods and plugin `1.0.x` the `1.0.0` pods, with `PushEngageExtension` pinned to the same version in the extension blocks. The iOS issues KI-014..KI-017 affect those versions and are fixed by upgrading to plugin `1.2.0`.

## React Native compatibility split

| RN version | SDK version to use |
|---|---|
| `>= 0.78` | `^1.2.0` (latest). RN 0.89 and later need `1.2.0`: `1.1.0` fails to compile there (KI-RN016). Uses Turbo Modules / New Architecture. |
| `< 0.78` | **No supported SDK build — upgrade RN to 0.78+ (required).** Every published release from `0.0.2` onward declares a `react-native >= 0.78.0` peer-dependency floor (npm registry). The only exception, `0.0.1` (2025-02, peer dep `react-native: *`), predates the modern API surface and is unsupported. (KI-RN009 / RN-AUDIT-14.) |

The skill should not attempt a downgrade workaround for RN < 0.78 — the only pre-floor npm version (`0.0.1`) lacks the modern API and is unsupported. The only supported path is to upgrade RN to 0.78+.

## Public TypeScript API surface (per version)

All members are properties on the default-exported `PushEngage` object. Async methods return `Promise<T>` and **throw** on failure — no `Result<T>` wrapper (unlike Flutter). Catch with `try/catch`. Rejections are plain `Error`s carrying a string `.code` and `.message` (the native side does not throw a typed `PushEngagePermissionError` — that class is not re-exported from the package, so it is not available at runtime).

### Setup

| Method | Signature | Notes |
|---|---|---|
| `setAppId` | `(appId: string) => void` | Call from `index.js` BEFORE `AppRegistry.registerComponent` (RN-BP-01). |
| `setEnvironment` | `(environment: 'STAGING' \| 'PRODUCTION') => void` | Switches between staging and production backends. **Call BEFORE `setAppId`** — both platforms cache base URLs on builder init. Case insensitive natively; unknown values default to production. |
| `getSdkVersion` | `() => string` | Returns the RN plugin version (`"1.2.0"`), not the native SDK version. |
| `setSmallIconResource` | `(resourceName: string) => Promise<void>` | Android-only; on iOS a no-op. Both platforms resolve `null` at runtime (iOS was `""` pre-1.0 — KI-RN012). Treat the result as nullable/falsy — the TS type is `Promise<void>`, so don't inspect it. |
| `enableLogging` | `(shouldEnable: boolean) => void` | Gate behind `if (__DEV__)` (RN-BP-05). The only switch on iOS. On Android `true` means the `debug` level and `false` means the **build default, not silent** — use `setLogLevel('none')` to silence it. |

### Logging (Android)

| Method | Signature | Notes |
|---|---|---|
| `setLogLevel` | `(level: PushEngageLogLevel) => Promise<boolean>` | **NEW (1.2.0).** Android only. Without a call the level is `'debug'` in debuggable builds and `'warn'` in release builds. Can be called before `setAppId`. The last call to `setLogLevel` or `enableLogging` wins. Resolves `true` when applied, `false` on iOS; an unknown level rejects with `TypeError`. `'verbose'` prints request/response bodies — debugging only. |
| `setLogHandler` | `(handler: ((record: PushEngageLogRecord) => void) \| null) => Promise<boolean>` | **NEW (1.2.0).** Android only. Sends the SDK's lines to `handler` **instead of** logcat; `null` goes back to logcat. One handler at a time. Resolves `false` on iOS and the handler is not kept. |

### Badge

| Method | Signature | Notes |
|---|---|---|
| `setBadgeCount` | `(count: number) => void` | iOS uses `UNUserNotificationCenter.setBadgeCount` (16+) with `applicationIconBadgeNumber` fallback; Android badges subsequent notifications. Pass `0` to clear. NaN/±Infinity/out-of-Int-range → `0` (badge cleared). |

### Permissions

| Method | Signature | Notes |
|---|---|---|
| `requestNotificationPermission` | `() => Promise<boolean>` | Resolves with the actual grant outcome. **On grant, the SDK auto-calls `subscribe()`** — do not double-call. Rejects on failure with a plain `Error` carrying a string `.code` and `.message`; catch with `try/catch`. |
| `getNotificationPermissionStatus` | `() => string` (synchronous) | Returns `"granted"`, `"denied"`, OR (iOS-only) `"notYetRequested"`. **iOS has a third "not yet requested" state that Flutter/Android don't have** — handle it in switch logic. |

### Subscription

| Method | Signature | Notes |
|---|---|---|
| `subscribe` | `() => Promise<void>` | Throws on failure (no return value to inspect). |
| `unsubscribe` | `() => Promise<void>` | Throws on failure. |
| `getSubscriptionStatus` | `() => Promise<boolean>` | Local + remote check. |
| `getSubscriptionNotificationStatus` | `() => Promise<boolean>` | Combined subscribed-AND-permission-granted. |

### Subscriber identity

| Method | Signature | Notes |
|---|---|---|
| `getSubscriberId` | `() => Promise<string \| null>` | The subscriber hash. PII (RN-BP-07). |
| `getSubscriberDetails` | `(values: string[] \| null) => Promise<{ [k: string]: string \| number \| boolean } \| null>` | |
| `getDeviceTokenHash` | `() => Promise<string \| null>` | Android-only; resolves with `null` on iOS. |
| `addProfileId` | `(profileId: string) => Promise<string \| null>` | |
| `identify` | `(fields: IdentifyFields) => Promise<void>` | 12 predefined fields, Web SDK parity. Identical payload short-circuits locally. |
| `logout` | `(fieldNames: string[] \| null) => Promise<void>` | `null`/empty → default PII set. Rejects `TypeError` if the array contains a non-string (JS-boundary guard — KI-RN013 / breaking). |

### Attributes

| Method | Signature | Notes |
|---|---|---|
| `getSubscriberAttributes` | `() => Promise<{ [k: string]: string \| number \| boolean } \| null>` | |
| `addSubscriberAttributes` | `(attributes: { [k: string]: string }) => Promise<string \| null>` | Merge-style. |
| `setSubscriberAttributes` | `(attributes: { [k: string]: string }) => Promise<string \| null>` | Replaces ALL attributes. |
| `deleteSubscriberAttributes` | `(attributes: string[]) => Promise<string \| null>` | |

### Segments

| Method | Signature | Notes |
|---|---|---|
| `addSegment` | `(segments: string[]) => Promise<string \| null>` | |
| `removeSegment` | `(segments: string[]) => Promise<string \| null>` | |
| `addDynamicSegment` | `(segments: { name: string; duration: number }[]) => Promise<string \| null>` | Shape `{ name, duration }`; duration in days. |

### Events / campaigns

| Method | Signature | Notes |
|---|---|---|
| `sendTriggerEvent` | `(trigger: { [k: string]: string }) => Promise<string \| null>` | Pass a map; consider building from `TriggerCampaign` class's `toMap()`. |
| `sendGoal` | `(goal: { [k: string]: string \| number }) => Promise<string \| null>` | `{ name, count, value }`. |
| `addAlert` | `(alert: { [k: string]: string \| number \| undefined }) => Promise<string \| null>` | |
| `trackEvent` | `(event: TrackEventPayload) => Promise<void>` | Custom analytics. `eventName` required; `provider` defaults `"PushEngage"`, `eventType` defaults `"PushEngage.CustomEvent"`. |
| `automatedNotification` | `(status: boolean) => Promise<string \| null>` | **`boolean`, not enum** — unlike Flutter. The exported `TriggerStatusType` enum is unused by this method. |

### In-App Messaging

| Method | Signature | Notes |
|---|---|---|
| `triggerIAMEvent` | `(eventName: string, parameters?: { [k: string]: string \| number \| boolean }) => Promise<string \| null>` | Custom IAM trigger. Resolves with the native message (`"In-app message event triggered successfully"`) — means the event was accepted, NOT that a message was shown. Empty name → rejects with `.code` `"400"`, message `Event name is required`. Omitted `parameters` is coerced to `null` at the codegen boundary for you. Values are stringified natively before matching; Android drops `null` values. Works without a push subscription. See `in-app-messaging.md`. |
| `setInAppMessageInsets` | `(insets?: InAppMessageInsets) => Promise<boolean>` | **NEW (1.2.0).** Extra space for top/bottom banners so they clear the app's own navigation (iOS points, Android dp; `{ top?, bottom? }`, each defaulting to 0). Applies to every banner until called again; `{}` restores the standard layout. Center and full-screen messages are unaffected. Android rounds to whole dp and caps at half the screen height. Resolves `true`; rejects for negative or non-finite values. |
| `onIAMCustomAction` | `EventEmitter<IAMCustomAction>` — subscribe via `PushEngage.onIAMCustomAction(cb)`, returns `EventSubscription` | Fires for `custom` IAM button taps only. Native forwarding is auto-enabled on module load — no activation call. `subscription.remove()` in the `useEffect` cleanup (RN-BP-14). Not buffered for cold boot — by design. |

### Cold-boot / launch

| Method | Signature | Notes |
|---|---|---|
| `getInitialNotification` | `() => Promise<InitialNotification \| null>` | iOS: returns the cold-boot tap once, then `null` (routed exclusively here, never replayed through `onValueChanged`). Android: always `null` — use `onNotificationOpened`, which also receives the launching tap. `deepLink` is `""` when the notification has no URL and `data` is always an object. Pair with `onValueChanged` (RN-BP-13). |

### Firebase config (Android)

| Method | Signature | Notes |
|---|---|---|
| `runConfigValidation` | `(senderId: string, projectId: string) => Promise<boolean>` | Android-only; resolves `true` when local config matches the supplied sender/project id. iOS no-op resolves `true`. |

### Event listeners

| Member | Signature | Notes |
|---|---|---|
| `onNotificationOpened` | `(listener: (event: NotificationOpened) => void) => EventSubscription` | **NEW (1.2.0).** Every tap on a notification body or action button, on both platforms, including links the SDK opened in the browser and taps with no link. Taps before the first listener — **including the one that launched the app** — are kept (latest 32) and delivered when you first subscribe. Check `urlOpenedBySdk` before opening `url`. Sponsored notifications are not delivered. The same tap can also arrive on `onValueChanged` / `getInitialNotification`: route from one of them only (RN-BP-16). |
| `onValueChanged` | `EventEmitter<{ deepLink: string; data: { [k: string]: string } }>` | Turbo Module event emitter. Subscribe via `PushEngage.onValueChanged(callback)` — returns `EventSubscription`. **Call `.remove()` from `useEffect` cleanup** (RN-BP-08). From `1.2.0` neither field is `null`: `deepLink` is `""` when there is no URL and `data` is `{}` when there is none. **Android:** emitted from `onNewIntent` only, so the RN activity needs `singleTask`, and the VIEW intent-filter for the app's own links (`install.md` Step 2d). It also fires for deep links that did **not** come from PushEngage: treat `deepLink` and `data` as untrusted input; for those, `data` values can be numbers or booleans at runtime. |
| `onFcmConfigError` | `(listener: (event: FcmConfigError) => void) => EventSubscription` | Android-only **configuration** error stream; never fires on iOS. From `1.2.0` it carries more than Firebase errors, so check `code` first: `1xxx` App ID and setup, `2xxx` site or subscriber rejected by PushEngage, `3003` (debuggable builds) / `3004` device conflicts, `5001`–`5004` Firebase (sender id / project id / local config / both ids). `message` is three lines: what happened, `Fix:`, `Docs:`. Errors from before the first listener (latest 32) are delivered when you subscribe. Offline and permission-denied states are never reported. |

## Helper classes defined internally but NOT re-exported

These are defined internally but are **not re-exported from the package entry**, which exports only the default `PushEngage` object plus the types in the next section. They are therefore **not importable** by consumers from `@pushengage/pushengage-react-native` — treat them as internal-only.

| Type | Shape |
|---|---|
| `TriggerCampaign` | Constructor: `{ campaignName, eventName, referenceId?, profileId?, data? }`. Has `toMap()`. **Not importable** — for `sendTriggerEvent`, the consumer passes a plain object/map directly. |
| `TriggerStatusType` (enum) | `.Enabled = 'enabled'`, `.Disabled = 'disabled'`. **Not importable** — and unused anyway: `automatedNotification` takes `boolean`, not this enum. |
| `PushEngagePermissionError` (Error subclass) | Has `code?: string`. **Not importable, and not thrown at runtime** — the native side rejects permission methods with a plain `Error` carrying a string `.code`/`.message`. No `PushEngagePermissionError` instance exists at runtime. |

## Exported TypeScript types

Importable from `@pushengage/pushengage-react-native`.

| Type | Definition |
|---|---|
| `Environment` | `type Environment = 'STAGING' \| 'PRODUCTION'` (the `setEnvironment` argument type) |
| `InitialNotification` | `interface { deepLink: string; data: { [k: string]: string } }` — from `1.2.0` neither field is `null` at runtime. |
| `FcmConfigError` | `interface { code: number; message: string }` — compare on `code`, not on the text |
| `IdentifyFields` | `interface` with 12 optional keys `first_name, last_name, email, phone, gender, dob, language, profile_id, country, city, state, zip`, each `string \| number \| boolean` |
| `TrackEventPayload` | `interface { eventName: string; data?: {...}; profileId?: string; provider?: string; eventType?: string }` |
| `IAMCustomAction` | `interface { actionId: string; parameters: { [k: string]: string } }` — the `onIAMCustomAction` payload. **Route on `parameters.action`** (the dashboard Action name); `actionId` is a dashboard-generated internal key (e.g. `t04B05`). `parameters` values are always strings (stringified natively). |
| `NotificationOpened` | **NEW (1.2.0).** `interface { actionType: NotificationActionType; actionId: string \| null; url: string \| null; urlOpenedBySdk: boolean; notificationId: string \| null; title: string \| null; body: string \| null; additionalData: { [k: string]: string } }` — `actionId` is `null` for a body tap; `additionalData` is `{}` when there is none. |
| `NotificationActionType` | **NEW (1.2.0).** `'opened' \| 'taken'` — body tap or action-button tap |
| `InAppMessageInsets` | **NEW (1.2.0).** `interface { top?: number; bottom?: number }` |
| `PushEngageLogLevel` | **NEW (1.2.0).** `'verbose' \| 'debug' \| 'info' \| 'warn' \| 'error' \| 'none'` |
| `PushEngageLogRecord` | **NEW (1.2.0).** `interface { level: Exclude<PushEngageLogLevel, 'none'>; tag: string; message: string; error: string \| null }` — `error` is a stack trace, and the SDK does not remove personal data from it. |

## Removed from the public API

`setFcmConfigErrorListenerEnabled` was removed from the public `PushEngage` object in 1.0.0. The module turns forwarding on when you first subscribe to `onFcmConfigError`; the native/codegen method remains internal-only. Don't reference it in customer code — `PushEngage.setFcmConfigErrorListenerEnabled(...)` now throws `undefined is not a function`.

The same pattern applies to `setIAMCustomActionHandlerEnabled` (1.1.0): it exists on the native codegen spec, is called once by the module on load, and is **not** on the public `PushEngage` object — `PushEngage.setIAMCustomActionHandlerEnabled(...)` throws `undefined is not a function` (KI-RN015 / RN-AUDIT-20). Subscribe to `onIAMCustomAction` directly. `setNotificationOpenedListenerEnabled`, `setLogHandlerEnabled` and `onLog` (1.2.0) are internal in the same way: use `onNotificationOpened` and `setLogHandler`.

## Turbo Module name

- Registered as `PushengageReactNative` via `TurboModuleRegistry.getEnforcing<Spec>('PushengageReactNative')`.
- Useful for log filtering / native bridge debugging.

## Minimum platform versions

| Layer | Minimum |
|---|---|
| React Native | `0.78.0` (enforced via `react-native: >=0.78.0` in the plugin's `peerDependencies`). |
| Node.js | `18+` (per `.nvmrc`: v18; README states 18+). The SDK's example app workspace alone requires `>= 22.11.0` (its RN 0.86 baseline) — not a requirement for customer apps. |
| iOS deployment target | `15.1+` (the RN 0.78 baseline). `setBadgeCount` uses an iOS 16+ API with a pre-16 fallback. |
| Android `minSdk` | `21` (Android 5.0+). Example app uses `24`. `compileSdk`/`targetSdk` = `31`, Kotlin `2.1.20`. |
| Architecture | **New Architecture (Turbo Modules) required.** Set `ENV['RCT_NEW_ARCH_ENABLED'] = '1'` in `ios/Podfile` and `newArchEnabled=true` in `android/gradle.properties`. |

## Companion library pins (Android side)

The customer adds these — the RN plugin does NOT bring Firebase transitively.

| Library | Recommended version | Coordinate |
|---|---|---|
| `google-services` Gradle plugin | `4.4.2` | `com.google.gms:google-services:4.4.2` (project-level classpath). The example app also uses `4.4.2` as of 1.0.1 (it used `4.3.15` in 1.0.0). |
| Firebase BOM | `33.5.1` | `platform('com.google.firebase:firebase-bom:33.5.1')` |
| Firebase Messaging | (from BOM) | `com.google.firebase:firebase-messaging` |

## Stale public-doc items (use for audit findings)

Some earlier setup guides show these older values. Use this matrix as the source of truth.

| Public doc value | Actual current value | Audit ref |
|---|---|---|
| `import PushEngage from 'pushengage-react-native'` | `from '@pushengage/pushengage-react-native'` | RN-AUDIT-01 / KI-RN001 |
| `pod 'PushEngage', '~>0.0.5'` in NSE Podfile snippet | No pod: `PushEngageExtension` Swift package product, Exact Version `1.3.0` | RN-AUDIT-03 / KI-RN011 |
| `pod 'PushEngage', '0.0.5'` in NCE Podfile snippet | No pod: `PushEngageExtension` Swift package product, Exact Version `1.3.0` | RN-AUDIT-03 |
| NSE deployment target "iOS 10+" | iOS 15.1+ (the RN 0.78 baseline) | — |

## SDK example app gaps (do NOT copy verbatim)

The SDK's own example app at `https://github.com/awesomemotive/pushengage-react-native/tree/master/example` (the repo's default branch is `master`, not `main`) has two known gaps. When citing the example as a reference, flag these:

| Gap | Fix |
|---|---|
| `AndroidManifest.xml` missing `<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>` | Add it. (KI-RN004 / RN-AUDIT-05.) |
| The example app's `index.js` calls `PushEngage.enableLogging(true)` unconditionally | Wrap in `if (__DEV__) { ... }`. (RN-BP-05 / RN-AUDIT-11.) |

## Package channels

- **npm:** `https://www.npmjs.com/package/@pushengage/pushengage-react-native`. Source of truth for published version.
- **Source code:** `https://github.com/awesomemotive/pushengage-react-native`. The repo's published TypeScript source is the canonical API reference.
- **iOS Swift package:** `https://github.com/awesomemotive/pushengage-ios-sdk.git`, added to the Pods project by the plugin's `spm_dependency` (exact `1.3.0`). NSE/NCE targets link its `PushEngageExtension` product at the same version, added in Xcode.
- **Android library:** transitively via the plugin (`pushengage-android-sdk:1.2.0`). JitPack-hosted.

## Known-issue version bounds

Maintained in `pushengage-debug/known-issues.md`. RN entries use IDs `KI-RN001..KI-RN018`. Each row references this matrix's `1.2.0` baseline (with underlying native pins iOS `1.3.0` / Android `1.2.0`).

---

## When the RN plugin version bumps

1. Bump this file's "Current stable version" section.
2. Bump the `package.json` snippet in `install.md`.
3. Re-verify the API surface table — read the plugin's published TypeScript source.
4. Check if transitive native pins changed (`spm_dependency` version in the podspec; `implementation 'com.github.awesomemotive:pushengage-android-sdk'`).
5. Add or close known-issue rows in `pushengage-debug/known-issues.md` (KI-RN0NN entries).
6. Update `references.md` if the GitHub release tag URL changes.
7. Re-verify the RN version compatibility split — if the plugin drops support for RN < 0.78 entirely, update the compatibility table.
8. If the iOS pin changed, bump the Exact Version in `nse-setup.md` / `nce-setup.md` with it.
9. Re-verify the IAM surface (`triggerIAMEvent`, `onIAMCustomAction`, `setInAppMessageInsets`, `IAMCustomAction`) against `in-app-messaging.md` and audit checks RN-AUDIT-19/20.
