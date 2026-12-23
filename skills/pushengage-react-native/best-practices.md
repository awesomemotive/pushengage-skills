# React Native PushEngage Best Practices (RN-BP)

React Native-specific rules. Cite by rule ID in audit findings and debugging output. Cross-platform rules live in `../pushengage/best-practices.md` (`XP-BP-NN`).

---

## RN-BP-01 — Initialize `setAppId` in `index.js` before `AppRegistry.registerComponent`

**Rule:** Prefer calling `PushEngage.setAppId(...)` from `index.js` (or `index.tsx`) BEFORE the `AppRegistry.registerComponent(...)` call. Calling it later — from `App.tsx` or a component effect — is acceptable when the App ID is only known at runtime.

**Why:** Subscriber registration begins as soon as `setAppId` resolves on the native side, so early placement minimizes registration latency. It does NOT govern cold-boot deep-link delivery — a tap that launches the app is recovered via `getInitialNotification()` and the timing of `onValueChanged` (RN-BP-02), independent of `setAppId`. The SDK's own example app calls `setAppId` from a component rather than at module top-level, and it works — that placement is valid, not a bug. For a greenfield app with a known App ID, `index.js` top-level is simply the cleaner default.

**How to apply:** Audit check RN-AUDIT-02. Grep all `*.ts` / `*.tsx` / `*.js` files for `PushEngage.setAppId(`. If the call appears anywhere other than `index.js` / `index.tsx` at module-top level, flag with this rule ID.

## RN-BP-02 — Register `onValueChanged` in the root component's `useEffect`

**Rule:** The `PushEngage.onValueChanged(...)` subscription must be created inside the root component's `useEffect` (the component passed to `AppRegistry.registerComponent`), with an empty dependency array `[]`, BEFORE any async startup work (auth check, splash, deferred routing, navigation gating). Return a cleanup function that calls `subscription.remove()`.

**Why:** `onValueChanged` is a Turbo Module event emitter, and emitters keep nothing: an event sent while no listener is subscribed is dropped. If the customer registers the listener in a downstream screen's `useEffect` (post-auth, post-splash, behind a navigation gate), taps before that point are silently lost. (The tap that *launched* the app never arrives here — see RN-BP-13.) Same shape as Flutter KI-F003.

**How to apply:** Audit check RN-AUDIT-12. Grep all source files for `PushEngage.onValueChanged(`. If the call appears in any component other than the one passed to `AppRegistry.registerComponent` (typically `App.tsx` or the navigator root), flag with this rule ID and KI-RN003.

## RN-BP-03 — Use `Platform.OS === 'ios' ? IOS_APP_ID : ANDROID_APP_ID` for cross-platform builds

**Rule:** If the project ships to both stores (both `ios/` and `android/` folders exist and are actively used), `setAppId` must be platform-conditional. Don't hardcode a single UUID.

**Why:** Each PushEngage site (Android, iOS) issues its own App ID UUID. Reusing one UUID across platforms results in one platform's subscribers being silently misrouted or never registered. (KI-RN006.)

**How to apply:** Audit check RN-AUDIT-07. If `setAppId` is called with a string literal AND both `ios/` and `android/` exist in the project root, flag with this rule ID. Propose `Platform.OS === 'ios' ? ...` pattern. If the customer ships to one platform only, this rule does not apply.

## RN-BP-04 — Defer `requestNotificationPermission()` to a meaningful moment

**Rule:** Do NOT call `PushEngage.requestNotificationPermission()` from `index.js`, root `useEffect`, or first launch. Trigger it on a user action that makes the prompt make sense.

**Why:** Both Android (API 33+) and iOS only surface the system permission dialog ONCE in most cases. Denial during cold boot is effectively permanent. Cross-platform analog of XP-BP-03 and FLUTTER-BP-04.

**How to apply:** Recommend during `permission-flow.md`. Flag any `requestNotificationPermission` call in `index.js` or root-component `useEffect` as a "worth fixing" finding.

## RN-BP-05 — Gate `enableLogging(true)` behind `if (__DEV__)`

**Rule:** Wrap `PushEngage.enableLogging(true)` in `if (__DEV__) { ... }`, and gate `setLogLevel('debug')` / `setLogLevel('verbose')` the same way. Never ship release builds with debug logging on.

**Why:** SDK logs may include subscriber data, deep-link payloads and (iOS, or Android at `'verbose'`) request/response bodies; iOS bodies can include the APNs token. Release builds leaking these are a privacy and security smell. On Android the SDK masks tokens and IDs and, without any call, already logs `debug` in debuggable builds and warnings/errors in release builds: leave those on, since they explain integration problems, or use `setLogLevel('none')` for silence — `enableLogging(false)` no longer silences it. Don't forward `'verbose'` lines from `setLogHandler` to a remote service.

**How to apply:** Audit check RN-AUDIT-11. Grep all source files for `PushEngage.enableLogging(true)`. If not wrapped in a `__DEV__` (or equivalent) guard, flag. Cosmetic category.

## RN-BP-06 — Do NOT add the PushEngage iOS SDK to the main app target

**Rule:** The RN plugin brings the iOS SDK (`PushEngage 1.3.0`) to the app as a Swift package. Don't add a PushEngage pod line to `ios/Podfile`, and don't add the `pushengage-ios-sdk` package to the app target in Xcode. Only NSE/NCE targets (which don't go through RN's plugin resolution) link the package directly: the `PushEngageExtension` product, **Exact Version** equal to the plugin's pin — `1.3.0` for plugin `1.2.0`.

**Why:** A second copy of the SDK in the app target causes duplicate-symbol and module errors, and no pod exists for the version the plugin uses. Exact Version keeps the extension on the same SDK release as the app when a newer iOS SDK is published.

**How to apply:** Audit checks RN-AUDIT-03 and RN-AUDIT-10. When the plugin is upgraded, check its iOS pin in `version-matrix.md` and update the extension package version with it.

## RN-BP-07 — Treat subscriber IDs and profile IDs as PII

**Rule:** When using `getSubscriberId()`, `addProfileId(...)`, or `getSubscriberDetails(...)`, treat the values as personal identifiers. Don't log in production; don't ship to third-party analytics without disclosure; don't put in URLs.

**Why:** `subscriber_hash` is per-device personal identifier. `profile_id` is typically a username/email hash linking the device to a real-world identity. Cross-platform analog of XP-BP-05 and FLUTTER-BP-07.

**How to apply:** Recommend during integration wrap-up if these methods appear in the customer's code. No automatic audit.

## RN-BP-08 — Return `() => subscription.remove()` from `useEffect`

**Rule:** When subscribing to `PushEngage.onValueChanged(...)`, `onNotificationOpened(...)`, `onFcmConfigError(...)` or `onIAMCustomAction(...)`, store the returned `EventSubscription` and return a cleanup function from the `useEffect` that calls `subscription.remove()`.

**Why:** Without cleanup, hot-reloads (development) and unmount cycles (production) leave dead listeners attached. The native side fans out deep-link events to every attached listener, so duplicate callbacks fire. In production this is mostly cosmetic; in dev it's painful.

**How to apply:** Recommend during `init-code.md` walkthrough. Audit hint: if `onValueChanged` appears inside a `useEffect` without a returned cleanup function, flag as a "worth fixing" finding.

## RN-BP-09 — Run `cd ios && pod install` after every `npm install` / `yarn add` touching the plugin

**Rule:** Every time `package.json`'s `@pushengage/pushengage-react-native` entry changes (added, version bumped) and the customer runs `npm install` or `yarn add`, they MUST follow it with `cd ios && pod install` before the iOS build will resolve correctly.

**Why:** npm/yarn don't auto-trigger CocoaPods resolution. After `npm install`, the plugin's symlinked podspec exists locally, but the customer's `Podfile.lock` doesn't know about it until `pod install` runs. Skipping = "Pod not found" / missing-module errors. (KI-RN005.)

**How to apply:** Surface as a checklist item during `install.md`. Audit equivalent: if `ios/Podfile.lock` doesn't mention `pushengage-react-native` but `package.json` does, flag as a missing `pod install` step.

## RN-BP-10 — Pin `@pushengage/pushengage-react-native` with a caret minor

**Rule:** Use a caret-pinned version in `package.json`: `"@pushengage/pushengage-react-native": "^1.2.0"`. Don't use `*`, `latest`, or `>=`.

**Why:** Caret-pinning lets compatible `1.x` upgrades through but excludes a future `2.0.0` that could change the API. `^1.2.0` is the floor because older versions use the iOS SDK from CocoaPods, which gets no more releases, and lack `onNotificationOpened`. When a version bump changes the plugin's iOS pin, the extension targets' package version must follow (RN-BP-06). Mirror of XP-BP-06 / FLUTTER-BP-10.

**How to apply:** Audit check RN-AUDIT-13-adjacent. If `package.json` shows `"*"`, `"latest"`, `">=0.0.0"`, or any too-loose constraint, flag with this rule ID.

## RN-BP-11 — Apply `com.google.gms.google-services` plugin in `android/app/build.gradle`

**Rule:** `android/app/build.gradle` must contain `apply plugin: "com.google.gms.google-services"` (or the equivalent `id("com.google.gms.google-services")` if using plugins block). Without this, `google-services.json` is downloaded but never read at build time, and FCM token issuance silently fails.

**Why:** The Google Services Gradle plugin processes `google-services.json` and generates the resource entries the Firebase SDKs read. The buildscript classpath alone is not enough — the plugin must be **applied** in the app module. Make sure the customer's `android/app/build.gradle` applies it. (KI-RN010.)

**How to apply:** Audit check RN-AUDIT-15. Read `android/app/build.gradle` (or `.kts`). If `apply plugin: "com.google.gms.google-services"` (or `id("com.google.gms.google-services")`) is absent AND `android/app/google-services.json` exists, flag with this rule ID. Likely-cause category.

## RN-BP-13 — Recover cold-boot taps via `getInitialNotification` on iOS

**Rule:** In the root component's startup effect, call `getInitialNotification()` once (in addition to subscribing `onValueChanged`) and route the result if non-null.

**Why:** On iOS the force-quit launch tap is delivered before JS can attach to `onValueChanged`; call `getInitialNotification()` once on startup to recover it, otherwise that launch tap isn't seen by `onValueChanged`. Android resolves `null`, so the call is cross-platform-safe. The cold-boot tap is routed exclusively to the pull API and never replayed through `onValueChanged`. To get the launching tap on Android too, use `onNotificationOpened` instead (RN-BP-16).

**How to apply:** Audit check RN-AUDIT-17. If `onValueChanged` is registered but `getInitialNotification` is never called, flag as "worth fixing" with KI-RN003.

## RN-BP-14 — Subscribe to `onIAMCustomAction` in the root `useEffect` and remove it on cleanup

**Rule:** Call `PushEngage.onIAMCustomAction(cb)` from the root component's startup `useEffect` (empty deps, next to `onValueChanged`), keep the returned `EventSubscription`, and call `.remove()` in the cleanup. Route on `parameters.action` (the dashboard Action name — `actionId` is a dashboard-generated internal key); `parameters` values are strings. Don't wire IAM routing into `onValueChanged` — IAM taps never arrive there.

**Why:** Without cleanup, fast refresh and remounts stack duplicate listeners and fire the same custom action several times. There is no cold-boot buffering to worry about (a tap can't precede JS), so this is lifecycle hygiene — but a subscription inside a screen that unmounts stops receiving actions while campaigns can show on any screen.

**How to apply:** Audit check RN-AUDIT-19.

## RN-BP-15 — Never call `setIAMCustomActionHandlerEnabled` (or `getIAMDatabaseState`) from JS

**Rule:** Subscribe to `onIAMCustomAction` directly. Don't call `PushEngage.setIAMCustomActionHandlerEnabled(...)` — native forwarding is enabled automatically on module load — and don't reference `getIAMDatabaseState()`, which was removed before release.

**Why:** `setIAMCustomActionHandlerEnabled` exists only on the native codegen spec and is called once by the module itself; it is not on the exported `PushEngage` object, so calling it throws `undefined is not a function` (same pattern as the removed `setFcmConfigErrorListenerEnabled`). Pre-release design docs mention both names; the public API is `triggerIAMEvent` + `onIAMCustomAction` + the `IAMCustomAction` type.

**How to apply:** Audit check RN-AUDIT-20 (Likely cause — runtime TypeError). KI-RN015.

## RN-BP-16 — Route each notification tap from one listener only

**Rule:** Choose one routing channel. Either `onValueChanged` + `getInitialNotification` (deep links), or `onNotificationOpened` (every tap, including button taps, taps with no link, and the tap that launched the app on both platforms). If the app uses both, only one may navigate. In `onNotificationOpened`, open `url` only when `urlOpenedBySdk` is `false`. Don't call the native `setNotificationOpenHandler` from the AppDelegate or `MainApplication`.

**Why:** The same tap can be delivered to both channels, so routing from both opens the screen twice. By default the SDK opens links itself on Android but not on iOS, which is why `urlOpenedBySdk` must be checked rather than assumed. The native SDKs keep a single open handler, owned by the module: replacing it silences the JS listeners.

**How to apply:** Audit check RN-AUDIT-21. Template in `init-code.md` Section 1.

## RN-BP-17 — Check `code` before acting on `onFcmConfigError`

**Rule:** Branch on `code`, and never match on `message` text. Only `5001`–`5004` mean a Firebase misconfiguration.

**Why:** From plugin `1.2.0` the stream also carries App ID and setup errors (`1xxx`), site or subscriber rejections (`2xxx`) and device conflicts (`3xxx`). `message` is three lines (what happened, `Fix:`, `Docs:`) and is meant for a developer, not for the app's users.

**How to apply:** Audit check RN-AUDIT-22.

---

Spokes citing RN rules: just write the rule ID (e.g., "violates RN-BP-02, onValueChanged listener in downstream screen"). Customer can click into this file for the why.
