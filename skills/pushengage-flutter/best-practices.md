# Flutter PushEngage Best Practices (FLUTTER-BP)

Flutter-specific rules. Cite by rule ID in audit findings and debugging output. Cross-platform rules live in `../pushengage/best-practices.md` (`XP-BP-NN`).

---

## FLUTTER-BP-01 — Initialize `setAppId` in `main()` before `runApp`

**Rule:** Prefer calling `PushEngage.setAppId(...)` from `main()` AFTER `WidgetsFlutterBinding.ensureInitialized()` and BEFORE `runApp(...)`. Calling it later (e.g. from a widget's `initState()`) is acceptable when the App ID is only known at runtime.

**Why:** Subscriber registration begins as soon as `setAppId` resolves on the native side, so setting it early minimizes registration latency. This does NOT govern cold-boot deep-link delivery — a tap that launches the app is recovered via `getInitialNotification()` and the timing of `deepLinkStream.listen` (FLUTTER-BP-02), independent of `setAppId`. The SDK's own example app calls `setAppId` from `initState` deliberately, because its App ID is entered by the user at runtime — that is a valid pattern, not a bug. For a greenfield app with a known App ID, `main()` is the cleaner home.

**How to apply:** Audit check FLUTTER-AUDIT-02. Grep `lib/main.dart` for the position of the `setAppId` call relative to `runApp`. If `setAppId` appears inside a `State<...>` class or after `runApp`, flag with this rule ID. Quote the fix from `init-code.md`.

## FLUTTER-BP-02 — Register `deepLinkStream.listen` in the root widget's `initState`

**Rule:** The `PushEngage.deepLinkStream.listen(...)` call must run inside the root widget's `initState()`, BEFORE any async startup work (auth check, splash, remote config, A/B fetch, deferred deep-link route resolution). Cancel the subscription in `dispose()`.

**Why:** `deepLinkStream` is a broadcast stream, lazy-initialized on first access — that first access also signals native that Dart is ready, which drains the native event buffer into the stream. Events delivered to a broadcast stream with no listener are dropped, so the `.listen(...)` must happen at that first access (getter + listen together, as in `init-code.md`). First use of any other PushEngage stream (`onFcmConfigError`, `onIAMCustomAction`, `onNotificationOpened`) or of `setLogHandler` sends the same signal, so don't use those before `deepLinkStream.listen(...)`: attach them together in the root `initState`. Only `onNotificationOpened` keeps events for a later listener. Registering late also risks the capped native buffer dropping the oldest events (32, both platforms). On iOS, a cold-boot (force-quit) tap never reaches this stream — it's recovered via `getInitialNotification()`. Mirror of RN-BP-02.

**How to apply:** Audit check FLUTTER-AUDIT-12. Grep all Dart files for `deepLinkStream.listen(`. If the call appears in any widget that isn't the app root (the widget passed to `runApp`), flag with this rule ID and KI-F003. Also flag if the call is wrapped behind a `FutureBuilder`, `if (loaded) ...`, or post-auth route.

## FLUTTER-BP-03 — Use `Platform.isIOS ? IOS_APP_ID : ANDROID_APP_ID` for cross-platform builds

**Rule:** If the customer ships to BOTH platforms (Flutter project has both `ios/` and `android/` folders), the App ID passed to `setAppId` must be platform-conditional. Don't hardcode a single UUID.

**Why:** Each PushEngage site (Android, iOS) generates its own App ID UUID. Re-using one UUID across platforms results in one platform's subscribers being silently misrouted or never registered. It's the most common multi-platform Flutter integration mistake. (KI-F006.)

**How to apply:** Audit check FLUTTER-AUDIT-07. If `lib/main.dart` calls `setAppId` with a string literal AND both `ios/` and `android/` exist in the project root, flag with this rule ID. Propose the `Platform.isIOS ? IOS_APP_ID : ANDROID_APP_ID` pattern. If the customer only ships to one platform, this rule does not apply.

## FLUTTER-BP-04 — Defer `requestNotificationPermission()` to a meaningful moment

**Rule:** Do NOT call `PushEngage.requestNotificationPermission()` from `main()`, app-root `initState`, or first launch. Trigger it on a user action that makes the prompt make sense — after onboarding, when the user taps "Enable notifications," or after they complete a key first-use step.

**Why:** Both Android (API 33+) and iOS only surface the system permission dialog ONCE in most cases. If the user denies the prompt during cold boot (before they've seen the app's value), the only path back is the system settings app. This is the Flutter analog of XP-BP-03 and ANDROID-BP-03.

**How to apply:** Recommend during `permission-flow.md`. No automatic audit (the absence of a call in `main()` is the default state). If you see `requestNotificationPermission()` in `main()` or in the root widget's `initState`, raise it as a "worth fixing" finding.

## FLUTTER-BP-05 — Gate `enableLogging(true)` behind `kDebugMode`

**Rule:** Wrap `PushEngage.enableLogging(true)` in `if (kDebugMode) { ... }` (import `package:flutter/foundation.dart`). Never ship release builds with logging on. The same goes for `setLogLevel(PushEngageLogLevel.verbose)` and `.debug`.

**Why:** SDK logs may include subscriber IDs, the APNs token (iOS), deep-link payloads, and request/response bodies. Release builds emitting these are a privacy and security smell. The Android SDK masks tokens and standard personal fields, but at `verbose` it prints bodies in which custom attribute values are not masked. On Android the SDK also logs without being asked: debug lines in debuggable builds, warnings and errors in release builds. That is by design and not a finding; `enableLogging(false)` does not silence it, `setLogLevel(PushEngageLogLevel.none)` does. If you forward lines with `setLogHandler`, don't send `verbose` lines or `record.error` to a remote service unreviewed. Flutter analog of XP-BP-07 and ANDROID-BP-06.

**How to apply:** Audit check FLUTTER-AUDIT-11. Grep all Dart files for `PushEngage.enableLogging(true)`. If found outside a `kDebugMode` (or equivalent debug-mode gate), flag with this rule ID. Cosmetic category — not a build/integration breaker, but worth fixing before release.

## FLUTTER-BP-06 — Let the plugin supply the iOS SDK to `Runner`; link only `PushEngageExtension` to extensions

**Rule:** Don't add PushEngage to the `Runner` target, as a pod or as a Swift package: the plugin's `Package.swift` brings the `PushEngage` product in. NSE and NCE targets are outside Flutter's plugin resolution, so link the `PushEngageExtension` product of the `pushengage-ios-sdk` package to them in Xcode, with **Exact Version** `1.3.0`. No PushEngage pod line belongs anywhere in `ios/Podfile`.

**Why:** A leftover pod next to the Swift package links two copies of the same modules and breaks the build with duplicate-symbol or module errors (KI-012). The plugin pins the iOS SDK exactly, so the extensions' version must be the same one or package resolution fails. Bump it together with the plugin.

**How to apply:** Audit checks FLUTTER-AUDIT-03, FLUTTER-AUDIT-04 and FLUTTER-AUDIT-10. Exception: an app pinned to exactly plugin `1.1.0` or `1.0.0` (FLUTTER-BP-10) still uses the pods.

## FLUTTER-BP-07 — Treat subscriber IDs and profile IDs as PII

**Rule:** When using `getSubscriberId()`, `addProfileId(...)`, or `getSubscriberDetails(...)`, treat the values as personal identifiers. Don't log them outside debug builds; don't ship them to third-party analytics platforms without disclosure; don't put them in URLs or query strings; don't write them to shared preferences without considering backup exclusion.

**Why:** `subscriber_hash` is a per-device personal identifier. `profile_id` is typically a username or email hash that links the device to a real-world identity. Mirror of XP-BP-05.

**How to apply:** Recommend during integration wrap-up if these methods are present in the customer's code. No automatic audit (legitimate uses are common; the concern is downstream handling).

## FLUTTER-BP-08 — Cancel `deepLinkStream` subscriptions in `dispose()`

**Rule:** When `.listen(...)` on `deepLinkStream` returns a `StreamSubscription`, store it in a class field and call `.cancel()` in the widget's `dispose()`.

**Why:** `deepLinkStream` is a broadcast stream — multiple listeners accumulate. In production this is mostly cosmetic (subscriptions stay alive as long as their widgets do), but during development hot-reload re-creates widgets while old subscriptions linger, fanning out duplicate deep-link callbacks. Best practice across both production and DX.

**How to apply:** Cosmetic. Recommend during `init-code.md` walkthrough. No automatic audit unless `deepLinkStream.listen` is called without a stored `StreamSubscription` variable.

## FLUTTER-BP-09 — Build with Flutter once after changing the plugin version, before opening Xcode

**Rule:** Every time `pubspec.yaml`'s `pushengage_flutter_sdk` entry changes (added, version bumped), run `flutter pub get` and then `flutter build ios --config-only` (or a full Flutter build) once before building from Xcode. When upgrading an app that has an NSE/NCE from `1.1.0` or older, use `--config-only`: a full build fails until `PushEngageExtension` is linked to those targets.

**Why:** `flutter pub get` only downloads the plugin. The Flutter build is what adds the plugin's Swift packages to the Xcode project; an Xcode build before that fails with `No such module 'PushEngage'`. (KI-F005.) Apps pinned to exactly `1.1.0` or `1.0.0` run `cd ios && pod install` instead.

**How to apply:** Surface as a checklist item during `install.md` Step 3. Audit equivalent: if `ios/Runner.xcodeproj/project.pbxproj` doesn't mention `FlutterGeneratedPluginSwiftPackage`, the Flutter build hasn't run with Swift Package Manager on (FLUTTER-AUDIT-18).

## FLUTTER-BP-10 — Pin `pushengage_flutter_sdk` with `^1.2.0`, not a wide range

**Rule:** Use a caret-pinned version in `pubspec.yaml`: `pushengage_flutter_sdk: ^1.2.0`. Don't use `>=1.0.0` or `any`. Two exceptions, both **exact** pins, never carets: `1.1.0` for an iOS app that can't move to Flutter `3.41`+ yet (last version on CocoaPods), and `1.0.0` for an app that has to support iOS 12–14. A Flutter SDK below `3.22.2` is not a reason to pin an older version — no plugin version resolves there (FLUTTER-BP-13).

**Why:** The caret admits later `1.x` releases and excludes a future `2.0.0` that could change the API. `1.x` releases keep the Dart API compatible, but a minor release can still raise platform floors: `1.1.0` raised the iOS deployment target to 15.0, and `1.2.0` moved iOS to Swift Package Manager. That is why a fallback must be an exact pin — `^1.1.0` and `^1.0.0` both resolve to `1.2.0`, and the iOS build then stops at `pod install` on an older Flutter. `any` or an open `>=` additionally risks `pub upgrade` pulling a major bump. Mirror of XP-BP-06.

**How to apply:** Audit check FLUTTER-AUDIT-01 (combined with KI-F001 stale-version detection). If `pubspec.yaml` shows `^0.0.1`, any pre-`1.0.0` pin, `^1.0.0`, `^1.1.0`, `>= 1.0.0`, `any`, or a major-version-only constraint, flag with this rule ID and quote the fix. Don't flag a deliberate exact `1.1.0` or `1.0.0` pin (the exceptions above).

## FLUTTER-BP-11 — Subscribe to `onIAMCustomAction` in a long-lived widget and cancel in `dispose()`

**Rule:** Listen to `PushEngage.onIAMCustomAction` from a widget that lives for the whole session (the root widget, next to the `deepLinkStream` listener), keep the `StreamSubscription`, and cancel it in `dispose()`. Route on `action.parameters['action']` (the dashboard Action name — `action.actionId` is a dashboard-generated internal key); treat `action.parameters` as `Map<String, String>`. Don't wire IAM routing into the `deepLinkStream` handler — IAM taps never arrive there.

**Why:** `onIAMCustomAction` is a broadcast stream; hot reload without cancellation stacks duplicate listeners and fires the same custom action several times. Unlike push taps there is no cold-boot buffering to worry about (a tap can't precede Dart), so this is lifecycle hygiene rather than a delivery-timing rule — but a subscription buried in a transient route stops receiving actions when that route is popped, while campaigns can show on any screen.

**How to apply:** Audit check FLUTTER-AUDIT-14 — `onIAMCustomAction.listen(` without a stored subscription / matching `cancel()` is Cosmetic; a subscription inside a non-root, transient route is Worth fixing.

## FLUTTER-BP-12 — iOS deployment target 15.0 from plugin `1.1.0`

**Rule:** Set the `Runner` and NSE/NCE deployment targets to iOS 15.0 or higher, and `platform :ios, '15.0'` in `ios/Podfile` if the project has one. If the customer must keep iOS 12–14, they pin exactly `pushengage_flutter_sdk: 1.0.0` (not `^1.0.0`, which resolves to `1.2.0`) and go without IAM.

**Why:** The plugin's `Package.swift` and the iOS SDK package both declare iOS 15.0. `flutter pub get` still succeeds, so nothing warns until the iOS build fails on the minimum platform version (KI-F013).

**How to apply:** Audit check FLUTTER-AUDIT-15.

## FLUTTER-BP-13 — Check the Flutter SDK is `>=3.22.2` before adding or bumping the plugin

**Rule:** Before adding or bumping to `pushengage_flutter_sdk ^1.2.0`, read the project's Flutter version (`flutter --version`, plus any `.fvmrc` / `environment.flutter` pin). If it is below `3.22.2`, stop and tell the customer the plugin needs a Flutter upgrade; ask whether they want to upgrade. Don't upgrade Flutter yourself, and don't offer an older plugin pin as a workaround. For iOS builds the floor is higher: `3.41` (FLUTTER-BP-14).

**Why:** Every published plugin version (`0.0.1` to `1.2.0`) requires Dart `sdk: >=3.4.3 <4.0.0`, and Dart `3.4.3` ships with Flutter `3.22.2` (`1.1.0` and later also declare `flutter: >=3.22.2`; earlier versions declared `>=3.3.0`, but the Dart constraint already set the effective floor). On an older Flutter, `flutter pub get` fails version solving on the Dart SDK constraint ("requires SDK version >=3.4.3") whichever plugin version is pinned (KI-F015), and a Flutter SDK upgrade is outside the integration scope — it is the customer's call.

**How to apply:** Audit check FLUTTER-AUDIT-16. Part of discovery in `SKILL.md` Part 1 and of `install.md` Step 1.

## FLUTTER-BP-14 — Build iOS with Swift Package Manager on (Flutter `3.41`+)

**Rule:** From plugin `1.2.0`, iOS builds need Flutter `3.41` or later with Swift Package Manager on. It is the default from `3.44`; on `3.41`–`3.43` run `flutter config --enable-swift-package-manager` on every machine that builds iOS, CI included. If the project's Flutter is older, ask the customer whether to upgrade; if they can't, pin exactly `1.1.0` (FLUTTER-BP-10).

**Why:** The iOS SDK is no longer published to CocoaPods, so the plugin has no CocoaPods build. `flutter pub get` doesn't check this, and Android builds keep working, so the first sign is `pod install` stopping with "supports iOS through Swift Package Manager only" (KI-F017).

**How to apply:** Audit check FLUTTER-AUDIT-18. Part of discovery in `SKILL.md` Part 1 and of `install.md` Steps 1 and 3a. Skip for Android-only apps.

---

Spokes citing Flutter rules: just write the rule ID (e.g., "violates FLUTTER-BP-02, deepLinkStream listener registered post-auth"). Customer can click into this file for the why.
