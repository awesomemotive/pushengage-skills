# Flutter SDK Version Matrix

Single source of truth for Flutter-SDK-version-pinned data. Other files in this spoke reference this one.

## Current stable version

**Flutter plugin (`pushengage_flutter_sdk`):** `1.2.0` — pinned via `^1.2.0` in `pubspec.yaml`.

> **Release note:** `1.2.0` moves iOS to **Swift Package Manager only** and bumps the transitive natives to iOS `1.3.0` / Android `1.2.0`. **Breaking (iOS):** building for iOS needs Flutter 3.41+ with Swift Package Manager on (the default from 3.44); with it off, `pod install` stops with a message (KI-F017). Remove every PushEngage pod line from `ios/Podfile` and link the `PushEngageExtension` package product to the NSE/NCE targets in Xcode. Android still builds from Flutter 3.22.2. New Dart API: `onNotificationOpened`, `setInAppMessageInsets`, `setLogLevel`, `setLogHandler`. `onFcmConfigError` now reports more than Firebase errors (see Streams).

**Native dependencies pulled transitively** (do NOT add these to the `Runner` target or the Android dependencies block):

| Layer | Coordinate | Version |
|---|---|---|
| iOS Swift package product (app target, transitive via the plugin's `Package.swift`) | `PushEngage` | `1.3.0` (pinned exactly) |
| iOS Swift package product (extension targets, added by hand in Xcode) | `PushEngageExtension` | `1.3.0` — Exact Version, the same as the plugin's pin: both products come from one package, so two versions can't resolve. |
| Android library (transitive via the plugin) | `com.github.awesomemotive:pushengage-android-sdk` | `1.2.0` — the plugin's own pin; don't override it in the app's Gradle files. The app must list the JitPack repository (`install.md` Step 2b, FLUTTER-AUDIT-17). |

The iOS SDK package (`https://github.com/awesomemotive/pushengage-ios-sdk.git`) has two products: `Runner` gets `PushEngage` through the plugin, while the NSE/NCE extension targets link `PushEngageExtension` (the extension-safe product). Never add the package to `Runner` yourself, and never mix it with the old pods — two copies of the modules cause duplicate-symbol / module errors (KI-012). See `install.md`, `nse-setup.md`, and `nce-setup.md`.

**Staying on CocoaPods:** an iOS app that can't move to Flutter 3.41+ yet pins **exactly** `pushengage_flutter_sdk: 1.1.0` (not `^1.1.0`, which resolves to `1.2.0`). That version uses the `PushEngage` / `PushEngageExtension` pods at `1.1.0`, the last on CocoaPods, and gets no further native iOS fixes.

## Public Dart API surface (per version)

All methods are `static` on the `PushEngage` class. Async methods return `Future<PushEngageResult<T>>` (typed result wrapper with `.data` and `.error`).

### Setup

| Method | `1.2.0` | Notes |
|---|---|---|
| `setAppId(String appId) → Future<void>` | ✅ | Call from `main()` AFTER `WidgetsFlutterBinding.ensureInitialized()` and BEFORE `runApp(...)`. (FLUTTER-BP-01.) Now also forwards the plugin version (`sdkVersion`) over the channel for attribution. |
| `setEnvironment(Environment environment) → Future<void>` | ✅ | **NEW.** Switches between `Environment.staging` and `Environment.production` backends. Must be called BEFORE `setAppId` — the native Android SDK caches its base URLs when the app id is set. Defaults to production; omit entirely for normal integrations. |
| `setBadgeCount(int count) → Future<void>` | ✅ | Pass `0` to clear. Values outside the 32-bit int range are coerced to `0`. iOS uses the system badge (iOS 16+ API with a fallback); Android applies it to subsequent notifications. |
| `getSdkVersion() → String` | ✅ | Returns `"1.2.0"` (the Flutter plugin version, NOT the underlying native SDK version). iOS native also ships `getSdkVersion` now (KI-005 fixed); cross-platform parity holds. |
| `setSmallIconResource(String resourceName) → Future<void>` | ✅ Android only | No-op on iOS (guarded by `Platform.isAndroid`). |
| `enableLogging(bool shouldEnable) → void` | ✅ sync | Toggles Dart-side `DebugLogger` and native logging. Gate behind `kDebugMode` (FLUTTER-BP-05). On Android, `true` means the DEBUG level and `false` means the build default (DEBUG in debuggable builds, WARN in release), **not** silent — use `setLogLevel(PushEngageLogLevel.none)` for no output. |
| `setLogLevel(PushEngageLogLevel level) → Future<PushEngageResult<bool>>` | ✅ NEW, Android only | Sets how much the native SDK logs. The latest of `setLogLevel` / `enableLogging` wins. Can be called before `setAppId`. Resolves `success(false)` on iOS, which has only `enableLogging`. |
| `setLogHandler(void Function(PushEngageLogRecord record)? handler) → Future<PushEngageResult<bool>>` | ✅ NEW, Android only | Sends native log lines to Dart **instead of** logcat; `null` goes back to logcat. Resolves `success(false)` on iOS, and the handler is not kept. |

### Permissions

| Method | `1.2.0` | Notes |
|---|---|---|
| `requestNotificationPermission() → Future<PushEngageResult<bool>>` | ✅ | BOTH platforms return the actual grant boolean — the future resolves after the user responds to the prompt (already-decided permission resolves immediately with the current state). Errors are swallowed to `success(false)`, never a `failure`. `getNotificationPermissionStatus()` remains the way to poll the current state later. |
| `getNotificationPermissionStatus() → Future<PushEngageResult<String>>` | ✅ | Android returns `"granted"` or `"denied"`. iOS additionally returns `"notYetRequested"` when permission has not been requested yet. The Dart layer passes the native string through (defaults to `"denied"` only on null). |

### Subscription

| Method | `1.2.0` | Notes |
|---|---|---|
| `subscribe() → Future<PushEngageResult<bool>>` | ✅ | Auto-called on permission grant; rarely needs manual invocation. |
| `unsubscribe() → Future<PushEngageResult<bool>>` | ✅ | |
| `getSubscriptionStatus() → Future<PushEngageResult<bool>>` | ✅ | Local + remote check. |
| `getSubscriptionNotificationStatus() → Future<PushEngageResult<bool>>` | ✅ | Combined subscribed-AND-permission-granted check. |

### Subscriber identity

| Method | `1.2.0` | Notes |
|---|---|---|
| `getSubscriberId() → Future<PushEngageResult<String?>>` | ✅ | The subscriber hash. Treat as PII (FLUTTER-BP-07). |
| `getSubscriberDetails(List<String>? values) → Future<PushEngageResult<Map<String, dynamic>?>>` | ✅ | Now accepts `null`/empty to fetch all fields, and returns a **failure** when the user is not subscribed — callers must handle the failure path. |
| `identify(IdentifyFields fields) → Future<PushEngageResult<String?>>` | ✅ | Sends only the fields that are set. Native short-circuits identical repeat calls (24h TTL on iOS). PII (FLUTTER-BP-07). |
| `logout(List<String>? fieldNames) → Future<PushEngageResult<String?>>` | ✅ | `null`/empty clears the default PII set (`first_name`, `last_name`, `email`, `phone`, `gender`, `dob`, `profile_id`). |
| `getDeviceTokenHash() → Future<PushEngageResult<String?>>` | ✅ Android only | iOS returns `failure('Platform is not Android')`. (KI-F008.) |
| `addProfileId(String profileId) → Future<PushEngageResult<String?>>` | ✅ | Associates a host-app user ID with the subscriber. PII (FLUTTER-BP-07). |

### Attributes

| Method | `1.2.0` | Notes |
|---|---|---|
| `getSubscriberAttributes() → Future<PushEngageResult<Map<String, dynamic>>>` | ✅ | |
| `addSubscriberAttributes(Map<String, dynamic> attributes) → Future<PushEngageResult<String?>>` | ✅ | Replaces existing keys (merge-style). |
| `setSubscriberAttributes(Map<String, dynamic> attributes) → Future<PushEngageResult<String?>>` | ✅ | Replaces ALL attributes (clobber). |
| `deleteSubscriberAttributes(List<String> attributes) → Future<PushEngageResult<String?>>` | ✅ | |

### Segments

| Method | `1.2.0` | Notes |
|---|---|---|
| `addSegment(List<String> segments) → Future<PushEngageResult<String?>>` | ✅ | |
| `removeSegment(List<String> segments) → Future<PushEngageResult<String?>>` | ✅ | |
| `addDynamicSegment(List<DynamicSegment> segments) → Future<PushEngageResult<String?>>` | ✅ | |

### Events / campaigns

| Method | `1.2.0` | Notes |
|---|---|---|
| `sendTriggerEvent(TriggerCampaign trigger) → Future<PushEngageResult<String?>>` | ✅ | Parameter is named `trigger`. |
| `trackEvent(TrackEventPayload event) → Future<PushEngageResult<String?>>` | ✅ | `event.eventName` must be non-empty — `TrackEventPayload.toMap()` throws `ArgumentError` synchronously otherwise. Native defaults `provider`/`eventType` when omitted. |
| `sendGoal(Goal goal) → Future<PushEngageResult<String?>>` | ✅ | |
| `addAlert(TriggerAlert alert) → Future<PushEngageResult<String?>>` | ✅ | `expiryTimestamp` now serializes as UTC ISO-8601 truncated to millisecond precision (`...HH:mm:ss.SSS` + `Z`). |
| `automatedNotification(TriggerStatusType status) → Future<PushEngageResult<String?>>` | ✅ | `status` is enum `TriggerStatusType.enabled` / `.disabled`. |

### In-App Messaging (since 1.1.0)

| Method | `1.2.0` | Notes |
|---|---|---|
| `triggerIAMEvent(String eventName, [Map<String, dynamic>? parameters]) → Future<PushEngageResult<String?>>` | ✅ | Custom IAM trigger. Positional optional `parameters`; values should be `String`/`num`/`bool` (other types diverge per platform: Android `toString()`s them, iOS drops the key). Success `data` = native message string (`"In-app message event triggered successfully"`) — means the event was accepted, NOT that a message was shown. Empty name → `failure` wrapping a `PlatformException` with code `400`, message `Event name is required`. Values are stringified natively before matching; Android drops `null` values. Works without a push subscription. See `in-app-messaging.md`. |
| `static Stream<IAMCustomAction> get onIAMCustomAction` | ✅ | Broadcast stream of `custom` IAM button taps. Lazily wires the channel handler on first access; no enable/disable call. Cancel the `StreamSubscription` in `dispose()` (FLUTTER-BP-11). Not buffered for cold boot — by design, a tap can't precede Dart being up. |
| `setInAppMessageInsets({double top = 0, double bottom = 0}) → Future<PushEngageResult<bool>>` | ✅ NEW | Extra space (logical pixels) that keeps top / bottom banners clear of the app's own navigation. Stays until called again; `0`/`0` restores the default. Center and full-screen messages are not affected. Android rounds to whole dp and caps at half the screen height. Negative or non-finite values → `failure`. |

### Diagnostics

| Method | `1.2.0` | Notes |
|---|---|---|
| `getInitialNotification() → Future<PushEngageResult<Map<String, dynamic>?>>` | ✅ | Recovers the notification that **cold-launched** the app (iOS, force-quit → tap) before Dart could subscribe to `deepLinkStream`. Idempotent drain: resolves `null` on Android and on every call after the first. Call once on startup (see `init-code.md`). |
| `runConfigValidation(String senderId, String projectId) → Future<PushEngageResult<bool>>` | ✅ Android only | Validates the device's FCM config (sender id / project id) against the dashboard. Always resolves `true` on iOS. Diagnostic only — not part of the permission flow. |

### Streams

| Member | `1.2.0` | Notes |
|---|---|---|
| `static Stream<Map<String, dynamic>?> get deepLinkStream` | ✅ | Broadcast stream. Lazy-initialized on first access — register listener in root widget's `initState` BEFORE any async startup work (FLUTTER-BP-02, KI-F003). Map shape: `{'deepLink': '<url-string>', ...}`; `data` is always a `Map` or `null`, on both platforms. On Android, a tap whose link the SDK does not open itself also arrives here; `deepLink` is `null` when the notification has no URL. **iOS cold-boot taps are NOT delivered here** — use `getInitialNotification()`. |
| `static Stream<NotificationOpened> get onNotificationOpened` | ✅ NEW | Every notification tap (body or button) on both platforms, including links the SDK opened itself and taps with no link. Taps that arrive while nothing listens, including the one that launched the app, are kept (up to 32) for the next listener. Sponsored notifications are not delivered. Check `urlOpenedBySdk` before opening `url`. |
| `static Stream<FcmConfigError> get onFcmConfigError` | ✅ Android only | Despite the name, emits every integration error the native SDK reports: App ID / setup, rejected site or subscriber, device conflicts and Firebase config. **Check `code` before treating an event as a Firebase problem.** Each error arrives once per app launch. Errors are queued (up to 32) only until the app first uses any PushEngage stream or `setLogHandler`; after that, one with no listener is lost, so subscribe in the root widget's `initState` together with `deepLinkStream` (FLUTTER-BP-02). Never emits on iOS. |

## Model types

All model types are re-exported from the package root (`lib/pushengage_flutter_sdk.dart` is a barrel that exports every model file) — a single `import 'package:pushengage_flutter_sdk/pushengage_flutter_sdk.dart';` gives access to all of them. Importing a model file directly (e.g. `import 'package:pushengage_flutter_sdk/model/<name>.dart';`) also works but is unnecessary.

| Type | Constructor signature | Notes |
|---|---|---|
| `Environment` (enum) | `.staging`, `.production` | **NEW.** `wireValue` sends `'STAGING'` / `'PRODUCTION'` to native. Used by `setEnvironment`. |
| `IdentifyFields` | 12 optional named params — `firstName`, `lastName`, `email`, `phone`, `gender`, `dob`, `language`, `profileId`, `country`, `city`, `state`, `zip`; values `String`/`num`/`bool` | **NEW.** Implements `Mappable` (`toMap()` keys are snake_case). Used by `identify`. |
| `TrackEventPayload` | `TrackEventPayload({required String eventName, Map<String, Object>? data, String? profileId, String? provider, String? eventType})` | **NEW.** Implements `Mappable`; `toMap()` throws `ArgumentError` if `eventName` is empty. Used by `trackEvent`. |
| `FcmConfigError` | `const FcmConfigError({required int code, required String message})` | Codes: `1xxx` App ID / setup, `2xxx` PushEngage rejected the site or subscriber, `3003` no Google Play services (debuggable builds only), `3004` another Firebase messaging service receives the pushes, `5001` sender id mismatch, `5002` project id mismatch, `5003` local config invalid, `5004` both ids mismatched. Never delivered: `2004` (offline), `3001` / `3002` (notifications not allowed). `message` is three lines (what happened, `Fix:`, `Docs:`) — compare on `code`, not on the text. Emitted by `onFcmConfigError`. |
| `Goal` | `Goal({required String name, int? count, double? value})` | Named parameters; only `name` is required. |
| `TriggerCampaign` | Named parameters — `campaignName` and `eventName` required; `referenceId`, `profileId`, `data` optional | `data` is `Map<String, String>?` — values are `String`, NOT `dynamic`. Not positional. |
| `TriggerAlert(...)` | Named parameters | `expiryTimestamp` serializes as UTC ISO-8601 (millisecond precision + `Z`). |
| `DynamicSegment(...)` | Named parameters | Used by `addDynamicSegment`. |
| `TriggerStatusType` (enum) | `.enabled`, `.disabled` | Used by `automatedNotification`. |
| `NotificationOpened` | `actionType`, `actionId`, `url`, `urlOpenedBySdk`, `notificationId`, `title`, `body`, `additionalData` | **NEW (1.2.0).** Emitted by `onNotificationOpened`. `actionId`, `url`, `notificationId`, `title` and `body` are `String?`; `urlOpenedBySdk` is `bool`; `additionalData` is `Map<String, String>` (empty when there is none). |
| `NotificationActionType` (enum) | `.opened` (body tap), `.taken` (action button) | **NEW (1.2.0).** Type of `NotificationOpened.actionType`. |
| `PushEngageLogLevel` (enum) | `.verbose`, `.debug`, `.info`, `.warn`, `.error`, `.none` | **NEW (1.2.0).** Used by `setLogLevel`. |
| `PushEngageLogRecord` | `level`, `tag`, `message`, `error` | **NEW (1.2.0).** Passed to the `setLogHandler` callback. Personal data is masked in `message` but not in `error` (`String?`, exception text with stack trace). |
| `IAMCustomAction` | `const IAMCustomAction({required String actionId, required Map<String, String> parameters})` | Emitted by `onIAMCustomAction`. **Route on `parameters['action']`** (the dashboard Action name); `actionId` is a dashboard-generated internal key (e.g. `t04B05`). `parameters` values are always `String` (stringified natively). Exported from the package barrel. |

TriggerCampaign, DynamicSegment, IdentifyFields, and TrackEventPayload implement the `Mappable` interface; Goal and TriggerAlert each expose a public toMap() but do NOT implement Mappable.

## Method-channel name

- `MethodChannel('PushEngage')` — single channel.
- Native method-name prefix: `PushEngage#<method>`. Useful for log filtering (e.g., `grep 'PushEngage#'` to see which Dart calls reached native).

## Minimum platform versions

| Layer | Minimum |
|---|---|
| Flutter SDK (iOS builds) | `3.41` with Swift Package Manager on — default from `3.44`; on `3.41`–`3.43` run `flutter config --enable-swift-package-manager`. `flutter pub get` doesn't check this (FLUTTER-BP-14 / FLUTTER-AUDIT-18 / KI-F017). |
| Flutter SDK (Android builds) | `>=3.22.2` (declared from `1.1.0`; earlier versions declared `>=3.3.0`, but every version's Dart `>=3.4.3` constraint already required Flutter `3.22.2`). On an older Flutter, `flutter pub get` fails version solving on the Dart SDK constraint for every plugin version, `1.0.0` included — check before bumping (FLUTTER-BP-13 / FLUTTER-AUDIT-16 / KI-F015). |
| Dart | `>=3.4.3 <4.0.0` |
| iOS deployment target | `15.0` — the plugin's `Package.swift` and the iOS SDK package both require iOS 15.0. `flutter pub get` doesn't check it, so the constraint surfaces at the iOS build — set the `Runner` and NSE/NCE targets' **Minimum Deployments** to 15.0 in Xcode, and `platform :ios, '15.0'` in `ios/Podfile` if the project has one (KI-F013 / FLUTTER-AUDIT-15). |
| Android `minSdk` | `21` (the plugin's minimum). Native PushEngage Android SDK supports down to API 16, but the Flutter plugin caps at 21. |
| Android `compileSdk` | `34` |

## Companion library pins (Android side)

Use these EXACT versions. The Flutter SDK example app uses `google-services 4.4.0` and `firebase-bom 33.1.2`; for consistency with the native Android spoke (and to track current upstream), the recommended pins are:

| Library | Version | Coordinate |
|---|---|---|
| `google-services` Gradle plugin | `4.4.2` | `com.google.gms:google-services:4.4.2` |
| Firebase BOM | `33.5.1` | `platform('com.google.firebase:firebase-bom:33.5.1')` |
| Firebase Messaging | (from BOM) | `com.google.firebase:firebase-messaging` (no version — BOM provides it) |

## Stale public-doc version pins (use for audit findings)

Some earlier setup guides show these older values. Use this matrix as the source of truth.

| Public doc value | Actual current value | Audit ref |
|---|---|---|
| `pushengage_flutter_sdk: ^0.0.1` in pubspec | `^1.2.0` | FLUTTER-AUDIT-01 / KI-F001 |
| `pod 'PushEngage', '~>0.0.4'` in NSE Podfile snippet | No pod — `PushEngageExtension` Swift package product, Exact Version `1.3.0` | FLUTTER-AUDIT-04 / KI-F011 |
| `pod 'PushEngage', '0.0.4'` in NCE Podfile snippet | No pod — same as above | FLUTTER-AUDIT-04 |
| NSE deployment target "iOS 10+" | iOS 15 (matches the SDK's `15.0` floor) | — |

## Package channels

- **Flutter plugin:** pub.dev — `https://pub.dev/packages/pushengage_flutter_sdk`. Source of truth for the published version.
- **Source code:** `https://github.com/awesomemotive/pushengage-flutter-sdk`.
- **iOS SDK:** Swift package `https://github.com/awesomemotive/pushengage-ios-sdk.git` (same one the iOS spoke documents) — `PushEngage` transitively via the plugin's `Package.swift`; `PushEngageExtension` linked to the NSE/NCE targets by hand. The plugin still ships a podspec, but only to stop `pod install` with instructions.
- **Android library:** transitively via the plugin → depends on `com.github.awesomemotive:pushengage-android-sdk` (JitPack, same one the Android spoke documents). JitPack is not a default Gradle repository, so the app adds `maven { url = uri("https://jitpack.io") }` (Kotlin DSL) or `maven { url 'https://jitpack.io' }` (Groovy) itself.

## Known-issue version bounds

Maintained in `pushengage-debug/known-issues.md`. Flutter entries use IDs `KI-F001..KI-F017`; cross-platform entries (`KI-X…`) also apply. Each row references this matrix's `1.2.0` plugin baseline (with underlying native pins iOS SDK `1.3.0` / `pushengage-android-sdk 1.2.0`).

---

## When the Flutter plugin version bumps

1. Bump the version in this file's "Current stable version" section.
2. Bump the `pubspec.yaml` snippet in `install.md`.
3. Re-verify the API surface table against the new public interface — read the published Dart API surface directly from the source repo.
4. Check if the transitive native pins changed (the exact iOS SDK version in the plugin's `ios/pushengage_flutter_sdk/Package.swift`, the plugin's Android `implementation` dependency). If they bumped, sync this matrix's "Native dependencies" table and the Exact Version in `nse-setup.md` / `nce-setup.md`.
5. Add or close known-issue rows in `pushengage-debug/known-issues.md` (KI-F00x entries).
6. Update `references.md` if the GitHub release tag URL changes.
7. Re-verify the IAM surface (`triggerIAMEvent`, `setInAppMessageInsets`, `onIAMCustomAction`, `IAMCustomAction`) against `in-app-messaging.md` and the iOS deployment-target floor.
