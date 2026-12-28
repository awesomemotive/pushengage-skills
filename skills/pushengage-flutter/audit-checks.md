# Flutter Audit Checks (FLUTTER-AUDIT)

Static audit rules for Flutter integrations. Each check runs against specific files and surfaces findings categorized **Likely cause** / **Worth fixing** / **Cosmetic**. Cite the rule ID alongside related `FLUTTER-BP-NN` (best-practice) and `KI-FNNN` (known-issue) IDs.

Run order: read all relevant files once, apply each check, group findings by category before reporting.

---

## FLUTTER-AUDIT-01 — Stale `pushengage_flutter_sdk` pin (pre-`1.0.0`)

**Files to check:** `pubspec.yaml`.

**Pattern:** `pushengage_flutter_sdk: ^0.0.1` (or any value `< 1.0.0`, including `^0.0.2`, `>= 0.0.1`, `any`, or a major-only constraint). Also flag `^1.0.0` and `^1.1.0` — the caret resolves to `1.2.0`, so it is neither a stable fallback nor an explicit choice, and on iOS it switches the app to Swift Package Manager without anyone having decided to.

**Exempt:** a deliberate **exact** pin: `1.1.0` because an iOS app can't move to Flutter `3.41`+ yet (FLUTTER-AUDIT-18), or `1.0.0` because it must support iOS 12–14 (FLUTTER-AUDIT-15). Don't bump it; note what it misses (`1.0.0` has no In-App Messaging, and both stay on the CocoaPods iOS SDK, which gets no more updates).

**Categorize:** Likely cause (if customer reports runtime "no such method" errors on modern API calls).

**References:** FLUTTER-BP-10, KI-F001.

**Fix:** first confirm the floors `1.2.0` needs — Flutter SDK `>=3.22.2` (FLUTTER-AUDIT-16) and, for iOS, Flutter `3.41`+ with Swift Package Manager on (FLUTTER-AUDIT-18) and deployment target 15.0 (FLUTTER-AUDIT-15). If they are met, bump to `^1.2.0` in `pubspec.yaml`, then `flutter pub upgrade pushengage_flutter_sdk`, and for iOS follow `install.md` Step 3 (the PushEngage pods must go). If an iOS floor can't be met, use the exact pin under Exempt. If Flutter is below `3.22.2`, no plugin version resolves (all require Dart `>=3.4.3`) — the only path is a Flutter upgrade (FLUTTER-AUDIT-16). The current published version is `1.2.0` (`1.0.0` lacks In-App Messaging); older pins like `^0.0.1` are missing most of the modern API. Quote `install.md` Step 1.

---

## FLUTTER-AUDIT-02 — `setAppId` called from a widget's `initState` instead of `main()`

**Files to check:** `lib/main.dart`, plus any file containing `PushEngage.setAppId(` (grep across `lib/`).

**Pattern:** A call to `PushEngage.setAppId(...)` that appears (a) inside a `State<...>` class's `initState()`, OR (b) after `runApp(...)` in `main()`, OR (c) inside any widget's `build`, `didChangeDependencies`, etc.

**Categorize:** Worth fixing.

**References:** FLUTTER-BP-01.

**Fix:** move `setAppId` into `main()` AFTER `WidgetsFlutterBinding.ensureInitialized()` and BEFORE `runApp(...)`. Quote `init-code.md` Section 1.

---

## FLUTTER-AUDIT-03 — NSE / NCE target not linked to `PushEngageExtension` at the plugin's iOS version

**Files to check:** `ios/Runner.xcodeproj/project.pbxproj` (read only).

**Pattern:** An NSE or NCE target exists, and either (a) no `XCRemoteSwiftPackageReference` for `awesomemotive/pushengage-ios-sdk`, or the extension target's `packageProductDependencies` doesn't list `PushEngageExtension`; OR (b) the package requirement isn't `kind = exactVersion` with `version = 1.3.0`. The plugin pins the iOS SDK exactly, so any other exact version can't resolve, and a range only works until the next plugin release.

**Exempt:** plugin pinned to exactly `1.1.0` or `1.0.0` (FLUTTER-BP-10): there the extension blocks in `ios/Podfile` use the `PushEngageExtension` pod at that same version, and the project must have no `pushengage-ios-sdk` package.

**Categorize:** Likely cause (if customer reports `No such module 'PushEngageExtension'`, a package resolution error, or rich-push images not loading); otherwise Worth fixing.

**References:** FLUTTER-BP-06, KI-F011.

**Fix:** customer-driven, in Xcode: **File → Add Package Dependencies** → `https://github.com/awesomemotive/pushengage-ios-sdk.git` → **Exact Version** `1.3.0` → add `PushEngageExtension` to the extension target. Quote `nse-setup.md` step 9 / `nce-setup.md`. Don't edit `.pbxproj`.

---

## FLUTTER-AUDIT-04 — PushEngage pod left in `ios/Podfile`, or the app product linked to an extension

**Files to check:** `ios/Podfile` (if present), `ios/Runner.xcodeproj/project.pbxproj` (read only).

**Pattern:** With plugin `1.2.0`+, either (a) any `pod 'PushEngage'` or `pod 'PushEngageExtension'` line in an NSE / NCE target block, whatever its version; OR (b) an NSE / NCE target links the `PushEngage` package product instead of `PushEngageExtension`.

> Earlier plugin versions required the `PushEngageExtension` pod here. From `1.2.0` the plugin's iOS side is a Swift package, so that same line now links a second copy of the SDK.

**Categorize:** Likely cause (if customer reports duplicate-symbol / module errors, or "Application extensions cannot use PushEngage"); otherwise Worth fixing.

**References:** FLUTTER-BP-06, KI-012, FLUTTER-AUDIT-03.

**Fix:** delete the pod lines (and an extension target block left empty by that), run `cd ios && pod install` if the Podfile still serves other plugins, then link `PushEngageExtension` per `nse-setup.md` / `nce-setup.md`.

---

## FLUTTER-AUDIT-05 — `AndroidManifest.xml` missing explicit `POST_NOTIFICATIONS`

**Files to check:** `android/app/src/main/AndroidManifest.xml`.

**Pattern:** No `<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>` declaration above `<application>`.

**Categorize:** Worth fixing (clarity). The transitive native PushEngage Android SDK declares this permission in its own library manifest, and manifest merger propagates it — so the dialog normally appears even without an app-level entry. Escalate to Likely cause ONLY if the permission is also absent from the merged manifest (`android/app/build/intermediates/merged_manifests/...`) or a `tools:node="remove"` strips it.

**References:** KI-F004 (mirror of native KI-A001).

**Fix:** add `<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>` above the `<application>` element as an explicit declaration. Harmless on pre-13 Android.

---

## FLUTTER-AUDIT-06 — `google-services.json` at wrong path

**Files to check:** project tree.

**Pattern:** `google-services.json` exists at project root OR at `android/google-services.json`, but NOT at `android/app/google-services.json`.

**Categorize:** Likely cause (if Gradle build fails with `File google-services.json is missing. The Google Services Plugin cannot function without it.`).

**References:** KI-A006 (native Android spoke).

**Fix:** `mv google-services.json android/app/google-services.json` (or whichever wrong-path location). Re-sync Gradle from Android Studio or `./gradlew :app:assembleDebug`.

---

## FLUTTER-AUDIT-07 — Single hardcoded App ID UUID on cross-platform Flutter app

**Files to check:** `lib/main.dart`, plus any file containing `PushEngage.setAppId(`.

**Pattern:** `setAppId('<uuid-literal>')` (string literal, not a `Platform.isIOS ? ... : ...` ternary), AND both `ios/` and `android/` folders exist at the project root.

**Categorize:** Likely cause (if customer reports "works on one platform but not the other").

**References:** FLUTTER-BP-03, KI-F006.

**Fix:** wrap the hardcoded UUID with `Platform.isIOS ? '<IOS_UUID>' : '<ANDROID_UUID>'`. Each PushEngage site generates its own App ID UUID; reusing one across platforms is unsupported. If the customer is shipping to one platform only, this rule does not apply.

---

## FLUTTER-AUDIT-08 — `AppDelegate.swift` missing `PushEngage.swizzleInjection(isEnabled: true)`

**Files to check:** `ios/Runner/AppDelegate.swift`.

**Pattern:** The file does NOT contain `PushEngage.swizzleInjection(isEnabled: true)` inside `override init()` (or anywhere). And it does NOT contain the four manual-mode forwards (which would indicate intentional manual integration).

**Categorize:** Likely cause (if customer reports iOS pushes not arriving despite Dart `setAppId` succeeding).

**References:** (mirrors `IOS-BP-02` and `IOS-AUDIT-04` from the iOS-native spoke for the alternative manual case).

**Fix:** add the canonical AppDelegate from `init-code.md` Section 2. Default to swizzling mode unless the customer has explicitly opted into manual mode (rare; only needed if another iOS SDK also swizzles).

---

## FLUTTER-AUDIT-09 — `PushEngage_App_Group_Key` missing or mismatched

**Files to check:** `ios/Runner/Info.plist`, NSE target's `Info.plist` (typically `ios/NotificationServiceExtension/Info.plist`).

**Pattern:** Either:
- `Info.plist` of the main `Runner` target is missing the `PushEngage_App_Group_Key` key, OR
- the NSE's `Info.plist` is missing it, OR
- both have the key but the values differ.

**Categorize:** Likely cause (if customer reports rich-push image not loading OR delivery analytics broken).

**References:** KI-F007.

**Fix:** set `PushEngage_App_Group_Key` to the same string (e.g., `group.<your-bundle>.pushengage`) in BOTH plists. Verify the App Groups capability is enabled on both targets (Xcode → target → Signing & Capabilities → App Groups), and the same group ID is checked on both. Quote `install.md` Step 3d and `nse-setup.md` step 12.

---

## FLUTTER-AUDIT-10 — PushEngage added to the `Runner` target by hand

**Files to check:** `ios/Podfile` (if present), `ios/Runner.xcodeproj/project.pbxproj` (read only).

**Pattern:** With plugin `1.2.0`+, either (a) a `pod 'PushEngage'` line inside `target 'Runner' do ... end`, whatever its version; OR (b) the `Runner` target's `packageProductDependencies` lists `PushEngage` or `PushEngageExtension`. (`FlutterGeneratedPluginSwiftPackage` there is Flutter's own and correct.)

**Categorize:** Likely cause for (a) if the iOS build fails with duplicate-symbol / module errors; otherwise Worth fixing.

**References:** FLUTTER-BP-06, KI-012.

**Fix:** (a) delete the pod line. (b) in Xcode, remove the product from **Runner** → General → Frameworks, Libraries, and Embedded Content; keep the package itself, since the NSE / NCE targets use it.

---

## FLUTTER-AUDIT-11 — Unconditional `enableLogging(true)`

**Files to check:** all `lib/**/*.dart`.

**Pattern:** A call to `PushEngage.enableLogging(true)` that is NOT wrapped in `if (kDebugMode) { ... }` (or equivalent `if (!kReleaseMode)` / `assert(...)` guard).

**Categorize:** Cosmetic.

**References:** FLUTTER-BP-05.

**Fix:** wrap in `if (kDebugMode) { PushEngage.enableLogging(true); }`. Import `package:flutter/foundation.dart`. Not a build/integration breaker but a privacy concern in release builds (iOS logs may include subscriber IDs and the APNs token). `setLogLevel(PushEngageLogLevel.verbose)` outside a debug gate is the same finding: on Android that level prints request and response bodies.

---

## FLUTTER-AUDIT-12 — `deepLinkStream.listen` registered post-root

**Files to check:** all `lib/**/*.dart`.

**Pattern:** A call to `PushEngage.deepLinkStream.listen(...)` that appears in any widget OTHER than the immediate child of `runApp(...)`. Common bad locations: inside a `FutureBuilder`, inside a route's `initState` (e.g., `HomePage`'s `initState` when `HomePage` is pushed after auth), inside `LaunchedEffect`-equivalent post-build hooks.

**Categorize:** Worth fixing (buffered taps can be dropped — the native drain fires on first stream access, and a broadcast stream with no listener discards events; Android cold-boot taps arrive on this stream, so late registration risks losing them).

**References:** FLUTTER-BP-02, KI-F003.

**Fix:** move the `.listen(...)` call to the root widget's `initState()`. Quote `init-code.md` Section 1 (deep-link listener block).

---

## FLUTTER-AUDIT-13 — Hardcoded App ID UUID in source

**Files to check:** `lib/main.dart` (and anywhere `setAppId` appears).

**Pattern:** `setAppId(...)` argument is a UUID string literal (not loaded from `String.fromEnvironment`, a config file, or `BuildConfig`-equivalent).

**Categorize:** Cosmetic.

**References:** XP-BP-01 (cross-platform — secrets / identifiers belong outside source).

**Fix:** move the UUID(s) to `String.fromEnvironment('PUSHENGAGE_APP_ID_IOS')` / `--dart-define` arguments at build time, or to a separate untracked config file. The App ID UUID is technically not a secret (it's transmitted in every API call as a public identifier), but the same XP-BP-01 hygiene applies for environment management (dev / test / prod).

## FLUTTER-AUDIT-14 — `onIAMCustomAction` subscription without cancel / in a transient route

**Files to check:** all `lib/**/*.dart` containing `onIAMCustomAction`.

**Pattern:** (a) `PushEngage.onIAMCustomAction.listen(...)` whose returned `StreamSubscription` is not stored and cancelled in `dispose()`; OR (b) the subscription lives in a widget that is pushed/popped during the session (a detail screen, a dialog) rather than the root / a session-long widget.

**Categorize:** (a) Cosmetic (duplicate callbacks after hot reload); (b) Worth fixing (custom buttons on other screens never reach the app once that route is gone).

**References:** FLUTTER-BP-11.

**Fix:** move the listener to the root widget's `initState` next to `deepLinkStream.listen`, store the subscription, cancel in `dispose()`. Quote `in-app-messaging.md`.

---

## FLUTTER-AUDIT-15 — iOS deployment target below 15.0

**Files to check:** `ios/Runner.xcodeproj/project.pbxproj` (read only), `ios/Podfile` (if present), `pubspec.yaml`.

**Pattern:** `pushengage_flutter_sdk` resolves to `>= 1.1.0` AND either `IPHONEOS_DEPLOYMENT_TARGET` is below `15.0` for `Runner` or an extension target, or `ios/Podfile` has a `platform :ios` line below `'15.0'`.

**Categorize:** Likely cause (the iOS build fails because the package requires a minimum platform version of 15.0; on an exact `1.1.0` pin, `pod install` fails instead).

**References:** FLUTTER-BP-12, KI-F013.

**Fix:** set **Minimum Deployments** to 15.0 on `Runner` and the NSE/NCE targets in Xcode, and `platform :ios, '15.0'` in the Podfile if there is one. If iOS 12–14 is required, pin the plugin to exactly `1.0.0` instead (`pushengage_flutter_sdk: 1.0.0`, not `^1.0.0` — the caret resolves to `1.2.0`), use the `PushEngageExtension` pod at `1.0.0` in the NSE/NCE blocks, and note IAM is unavailable.

## FLUTTER-AUDIT-16 — Flutter SDK below 3.22.2

**Files to check:** `pubspec.yaml` (`environment:` block and the plugin pin), `.fvmrc` / `.fvm/fvm_config.json` / `.tool-versions` if present, and the output of `flutter --version`.

**Pattern:** `pushengage_flutter_sdk` pinned to any version (every published version requires Dart `>=3.4.3`, which ships with Flutter `3.22.2`) AND the Flutter SDK the project builds with is below `3.22.2`.

**Categorize:** Likely cause (`flutter pub get` fails version solving; the solver reports the Dart SDK constraint, e.g. "pushengage_flutter_sdk … requires SDK version >=3.4.3").

**References:** FLUTTER-BP-13, KI-F015.

**Fix:** upgrading Flutter is the customer's decision — ask, don't upgrade it yourself. If they upgrade to `>=3.22.2`, re-run `flutter pub get` (an iOS app should go straight to `3.41`+, FLUTTER-AUDIT-18). If they can't, tell them the plugin can't be installed on that Flutter — pinning `1.0.0` or an older version fails on the same Dart constraint.

## FLUTTER-AUDIT-17 — JitPack repository missing (Android)

**Files to check:** `android/build.gradle.kts` / `android/build.gradle` (`allprojects { repositories { … } }`), `android/settings.gradle.kts` / `android/settings.gradle` (`dependencyResolutionManagement { repositories { … } }`).

**Pattern:** no `jitpack.io` entry in any repositories block the app module resolves against.

**Categorize:** Likely cause when the Android build fails with `Could not find com.github.awesomemotive:pushengage-android-sdk:1.2.0`; otherwise Worth fixing.

**References:** KI-F016, `install.md` Step 2b.

**Fix:** add `maven { url = uri("https://jitpack.io") }` (Kotlin DSL) or `maven { url 'https://jitpack.io' }` (Groovy) to `allprojects { repositories { … } }` — or to `dependencyResolutionManagement { repositories { … } }` when the project declares repositories centrally. The `allprojects` block inside the plugin's own `android/build.gradle` does not cover the app.

## FLUTTER-AUDIT-18 — iOS build without Swift Package Manager

**Files to check:** output of `flutter --version` and `flutter config --list`, `pubspec.yaml` (a Swift Package Manager override under `flutter:`), `.fvmrc` / `.fvm/fvm_config.json` / `.tool-versions` if present.

**Pattern:** the app ships iOS, `pushengage_flutter_sdk` resolves to `>= 1.2.0` (including through `^1.0.0` or `^1.1.0`), AND either Flutter is below `3.41`, or Swift Package Manager is off (`enable-swift-package-manager: false`, or unset on `3.41`–`3.43`, or turned off in `pubspec.yaml`).

**Categorize:** Likely cause (`pod install` stops with "pushengage_flutter_sdk supports iOS through Swift Package Manager only (from 1.2.0)").

**References:** FLUTTER-BP-14, KI-F017.

**Fix:** on Flutter `3.41`+, run `flutter config --enable-swift-package-manager`, then `install.md` Step 3c. Below `3.41`, ask the customer whether to upgrade Flutter; if they can't, pin exactly `pushengage_flutter_sdk: 1.1.0` (FLUTTER-BP-10). Not a finding for an Android-only app.

---

## Categorization summary

| Category | When to use |
|---|---|
| **Likely cause** | The finding explains a symptom the customer is reporting RIGHT NOW. High signal: usually one finding total. |
| **Worth fixing** | Will cause a problem under predictable conditions (e.g., cold-boot tap lost, denied user can't recover). Not necessarily the current bug. |
| **Cosmetic** | No functional impact under current usage; worth addressing before release / scale-up. |

When reporting findings, present **Likely cause** first, then **Worth fixing**, then **Cosmetic** — and explicitly note which checks PASSED. The customer needs to know what was checked and ruled out, not just what failed.
