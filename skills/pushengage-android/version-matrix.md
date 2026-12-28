# Android SDK Version Matrix

Single source of truth for Android-SDK-version-pinned data. Other files in this spoke reference this one.

## Current stable version

**Android SDK:** `1.2.0` — pinned exactly in `install.md` and the audit advisory.

> **Release note (2026-12-21):** Android SDK `1.2.0` (JitPack tag `1.2.0`, `versionCode 10`; `getSdkVersion()` returns `"1.2.0"`) — **no dependency, minSdk (16), targetSdk (34), or install-step change**, but some defaults changed:
> - **Logging is on by default:** DEBUG in debuggable builds, WARN in release. New `setLogLevel(PELogLevel)` / `setLogHandler(PushEngageLogHandler)`; `enableLogging` is deprecated, and `enableLogging(false)` no longer silences the SDK (ANDROID-BP-06).
> - **Integration errors have codes** (`[PE-nnnn]` with a `Fix:` line) in logcat, and `setFcmConfigErrorListener` now receives App ID, server-rejection and setup errors too, not only Firebase ones (ANDROID-BP-15, "Integration error codes" below).
> - **Notification links** follow web-page rules: `content:`, `file:`, `intent:`, `javascript:`, `data:` and `android-app:` links are never opened, and notification data goes only to the host app ("Notification link opening" below).
> - **Changing the App ID** between launches now unsubscribes the device from the old site and registers it on the new one (KI-X003).
> - Fixes include push on minified / resource-shrunk apps built with Android Gradle plugin 9 (KI-A014, KI-A015) and dropped pushes with a 3-character accent colour (KI-A016).
>
> Apps on `1.1.0` or older should move to `1.2.0`.
>
> **Release note (2026-12-06):** Android SDK `1.1.0` (JitPack tag `1.1.0`, `versionCode 9`; `getSdkVersion()` returns `"1.1.0"`) is additive — **no dependency, minSdk (16), targetSdk (34), or install-step change.** Adds `PushEngage.setNotificationOpenHandler(PushEngageNotificationOpenHandler)` (every body/button tap, with the notification's content and `url` / `urlOpenedBySdk`; taps made before the handler is set are buffered in memory and delivered once it is set) plus the manifest meta-data `com.pushengage.auto_handle_deeplink_url` (absent/`true` = SDK opens the link, the default; `false` = the app opens it from the handler), and `PushEngage.setIAMInsetsProvider(PEIAMInsetsProvider)` to keep top/bottom IAM banners clear of the app's bars. Fix: after the app was cold-opened from a notification that led into the app, every later notification tap only brought the app to the front (no link opened, no click counted) until the app was swiped away (KI-A013). Apps on `1.0.x` should move to `1.1.0`.
>
> **Release note (2026-10-07):** Android SDK `1.0.1` (JitPack tag `1.0.1`, `versionCode 8`; `getSdkVersion()` returns `"1.0.1"`) is a fix release over `1.0.0` — **no public API, dependency, minSdk, or install-step change.** Fixes: a crash when an in-app message is shown on a device without a working WebView (KI-A010); offline notification-click handling — a background-process crash on body taps, a possible launch crash during click replay, and clicks counted twice (KI-A011); action buttons acting on the newest notification instead of the tapped one (KI-A012). Security: `NotificationService` is no longer exported. Apps on `1.0.0` should move to `1.0.1`.
>
> **Release note (2026-09-29):** Android SDK `1.0.0` (JitPack tag `1.0.0`; `getSdkVersion()` returns `"1.0.0"`) adds **In-App Messaging**: `triggerIAMEvent(...)` (3 overloads), `setIAMCustomActionHandler(IAMCustomActionHandler)`, and the `com.pushengage.pushengage.iam.action.IAMCustomActionHandler` interface. No new Gradle dependency, host manifest entry, permission, minSdk change, or init change — IAM activates inside `Builder.build()`; the library manifest merges in an internal `<provider>` automatically. The AAR now ships consumer R8/ProGuard rules, so minified builds need no host configuration. Room schema migrates 1→2 automatically. `requestNotificationPermission` still requires `ComponentActivity`. See `in-app-messaging.md`.
>
> **Release note (2026-06):** Android SDK `0.1.0` (released 2026-06-05, JitPack tag `0.1.0`, `versionCode 7`; `getSdkVersion()` returns `"0.1.0"`). Adds the User Identification API (`identify`, `logout`, `trackEvent`), `setBadgeCount`, and `setFcmConfigErrorListener`. Additive and non-breaking from `0.0.6`. No dependency-pin, minSdk, or install-step change.

## Public API surface (per version)

| Method | `1.2.0` | Notes |
|---|---|---|
| `PushEngage.Builder().addContext(Context).setAppId(String).build()` | ✅ | Builder pattern. Called in `Application.onCreate()`. |
| `requestNotificationPermission(ComponentActivity, PushEngagePermissionCallback)` | ✅ | **`ComponentActivity` required.** Plain `Activity` does NOT compile. `AppCompatActivity` / `FragmentActivity` / `androidx.activity.ComponentActivity` all qualify. (See ANDROID-BP-01 / KI-A002.) |
| `getNotificationPermissionStatus()` → `String` | ✅ | Returns only `"granted"` / `"denied"`. No "not_determined" third state. |
| `subscribe()` | ✅ | Auto-called on permission grant; rarely needs manual invocation. |
| `setSmallIconResource(String)` | ✅ | Pass a drawable **name** that exists in `res/drawable*/`; if it doesn't resolve, the SDK sets small icon 0 and Android rejects the notification (never shown). The bundled bell (`ic_stat_notification_default`) is used only when this is never called. (See ANDROID-BP-04.) |
| `setLogLevel(PELogLevel level)` | ✅ NEW (1.2.0) | `com.pushengage.pushengage.logging.PELogLevel`: `VERBOSE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `NONE`. Default without a call: `DEBUG` when the app is debuggable, else `WARN`. `VERBOSE` adds HTTP headers and bodies, received push payloads and per-campaign IAM detail. `NONE` silences logcat and the log handler. May be called before `build()`. Overrides the `adb shell setprop log.tag.PushEngage VERBOSE` switch. (ANDROID-BP-06.) |
| `setLogHandler(PushEngageLogHandler handler)` | ✅ NEW (1.2.0) | `com.pushengage.pushengage.Callbacks.PushEngageLogHandler`, `fun interface` with `log(level: PELogLevel, tag: String, message: String, throwable: Throwable?)` — Kotlin and Java lambdas work. Replaces logcat while set; `null` restores it. `message` is redacted, `throwable` is not. Runs synchronously on the logging thread, often the main thread. May be called before `build()`. |
| `enableLogging(Boolean)` | ⚠️ Deprecated (1.2.0) | Use `setLogLevel`. `true` = `DEBUG`; `false` = the build default, **not silent**. On `<= 1.1.0` it is the only logging switch and logging is off until it is called. |
| `getSdkVersion()` → `String` | ✅ | **Available on Android.** Returns the SDK version string (now `"1.2.0"`). Always present on Android; iOS lacked it through `0.0.6` and added it in `0.1.0` (the iOS spoke's current version has it). |
| `getSubscriberId(PushEngageResponseCallback)` | ✅ | Callback-based. `PushEngageResponseCallback` has TWO abstract methods — `onSuccess(Object)` and `onFailure(Integer, String)` — so Kotlin lambda/SAM conversion does NOT compile; use an `object :` expression. Treat the result as PII (XP-BP-05). |
| `getDeviceTokenHash()` | ⚠️ | Returns the stored device-token hash synchronously. Not deprecated (no `@Deprecated` in source), but prefer `getSubscriberId` in new integrations — it is async and the cross-platform-consistent API. Note it is not identical to `getSubscriberId`: this returns the stored hash unconditionally, whereas `getSubscriberId` returns null unless subscribed. |
| `sendTriggerEvent(trigger)` | ✅ | Parameter is named `trigger` — NOT `triggerCampaign`. |
| `addAlert(...)` | ✅ | Uses nested enums `PushEngage.TriggerAlertType.X` and `PushEngage.TriggerAlertAvailabilityType.X` (qualified through outer class). |
| `identify(JSONObject)` / `identify(JSONObject, PushEngageResponseCallback)` | ✅ NEW | User Identification. Valid keys = 12 predefined fields (`first_name,last_name,email,phone,gender,dob,language,profile_id,country,city,state,zip`). Values String/Number/Boolean only. Numeric `profile_id` coerced to String. Cache short-circuit (24h TTL). |
| `logout(List<String>)` / `logout(List<String>, PushEngageResponseCallback)` | ✅ NEW | Removes fields. `null`/empty → PII default `[first_name,last_name,email,phone,gender,dob,profile_id]`. |
| `trackEvent(TrackEvent)` / `trackEvent(TrackEvent, PushEngageResponseCallback)` | ✅ NEW | `TrackEvent` HAS `@JvmOverloads` (only model class that does). `provider` defaults `"PushEngage"`, `eventType` defaults `"PushEngage.CustomEvent"`. |
| `setBadgeCount(int)` | ✅ NEW | `0` → cancels all notifications (clears launcher dot); `>0` → `setNumber()` on future SDK notifications; negatives → 0. No system numeric launcher badge on Android. |
| `setFcmConfigErrorListener(FcmConfigErrorListener)` | ✅ (since 0.1.0; wider since 1.2.0) | From `1.2.0` it receives **every configuration error**, not only Firebase ones: `PEErrorCodes` 1001–1004, 2001–2003, 2005, 3003 (debuggable builds only), 3004 and 5001–5004 (table below). Each is delivered once per launch, even at log level `NONE`; a listener set late first gets the latest 32. On `<= 1.1.0` only 5001–5004, on every sync. `FcmConfigErrorListener` is a Kotlin `fun interface` (SAM/lambda OK). `null` clears. (ANDROID-BP-15.) |
| `setWrapperVersion(String)` | ✅ NEW (wrapper-only) | For Flutter/RN wrapper plugins; NOT a host-app API. Empty/null clears. |
| `getSubscriptionStatus(PushEngageResponseCallback)` | ✅ (since 0.0.6) | `onSuccess(Object)` carries a `Boolean`. |
| `getSubscriptionNotificationStatus(PushEngageResponseCallback)` | ✅ (since 0.0.6) | `Boolean`: subscribed AND permission granted. |
| `unsubscribe(PushEngageResponseCallback)` | ✅ (since 0.0.6) | Server status → unsubscribed; reverts local flag on API failure. |
| `subscribe(ComponentActivity, PushEngageResponseCallback)` | ✅ (since 0.0.6) | Manual subscribe; requests permission if not granted. Requires `ComponentActivity`. |
| `addProfileId(String)` / `addProfileId(String, PushEngageResponseCallback)` | ✅ (since 0.0.6) | Also merges `profile_id` into the local subscriber-fields cache. |
| `addSegment(List<String>[, callback])` / `removeSegment(List<String>[, callback])` | ✅ (since 0.0.6) | |
| `addDynamicSegment(List<AddDynamicSegmentRequest.Segment>[, callback])` | ✅ (since 0.0.6) | |
| `addSubscriberAttributes(JSONObject[, callback])` / `setSubscriberAttributes(JSONObject[, callback])` | ✅ (since 0.0.6) | `org.json.JSONObject`. `set…` replaces all attributes. Use these (not `identify`) for arbitrary custom keys. |
| `deleteSubscriberAttributes(List<String>[, callback])` / `getSubscriberAttributes(PushEngageResponseCallback)` / `getSubscriberDetails(List<String>, PushEngageResponseCallback)` | ✅ (since 0.0.6) | |
| `sendGoal(Goal[, callback])` | ✅ (since 0.0.6) | |
| `automatedNotification(TriggerStatusType[, callback])` | ✅ (since 0.0.6) | |
| `triggerIAMEvent(String eventName)` / `triggerIAMEvent(String, Map<String, Object> parameters)` / `triggerIAMEvent(String, Map<String, Object>, PushEngageResponseCallback)` | ✅ NEW (1.0.0) | In-App Messaging custom trigger. Blank name → `onFailure(400, "Event name is required")`. Deliberately NOT gated on subscription/permission/site status. `onSuccess(null)` = event accepted, NOT "a message was shown". Parameter values are stringified before matching (`120`, `120.0` → `"120"`). See `in-app-messaging.md`. |
| `setIAMCustomActionHandler(IAMCustomActionHandler handler)` | ✅ NEW (1.0.0) | Receives `custom` IAM button taps. `null` clears. Safe to call BEFORE `Builder.build()` (stashed and applied when IAM is ready). Register app-wide in `Application.onCreate()` (ANDROID-BP-16). Callback runs on the UI thread. |
| `IAMCustomActionHandler` (interface, `com.pushengage.pushengage.iam.action`) | ✅ NEW (1.0.0) | `fun onCustomAction(actionId: String, parameters: Map<String, Any>)`. **Route on `parameters["action"]`** (dashboard Action name); `actionId` is a dashboard-generated internal key (e.g. `"t04B05"`). Kotlin `interface` (NOT `fun interface`) → Kotlin needs `object : IAMCustomActionHandler { … }`; Java lambdas work. Scalar parameter values arrive as `String`s. The only public IAM types are this and the 1.1.0 insets types (`PEIAMInsetsProvider`, `PEIAMMessageInfo`, `PEIAMPosition`, `PEIAMInsets`, package `com.pushengage.pushengage.iam`) — `IAMController`, `IAMConfigurationManager`, `IAMPosition`, etc. are `internal` / `@RestrictTo` and must never appear in customer code (ANDROID-BP-17). |
| `setNotificationOpenHandler(PushEngageNotificationOpenHandler handler)` | ✅ NEW (1.1.0) | `fun interface PushEngageNotificationOpenHandler { fun onNotificationOpened(result: PENotificationOpenResult) }` — Kotlin lambdas and Java lambdas both work. Set it in `Application.onCreate()` (before or after `build()`); `null` removes it. Called on the main thread for every body/button tap. `result.notification` (`PENotification`: `tag`, `title`, `body`, `launchUrl`, `additionalData: Map<String, String>`, `actionButtons: List<PEActionButton>`) and `result.notificationAction` (`PENotificationAction`: `actionType` `OPENED`/`TAKEN`, `actionId` (`"action1"`, … or null for a body tap), `url`, `urlOpenedBySdk`). Taps before the handler is set are kept in memory (latest 32, lost if the process dies) and delivered in order. Sponsored notifications are never delivered. Click analytics unchanged. |
| `com.pushengage.auto_handle_deeplink_url` (manifest `<meta-data>`, inside `<application>`) | ✅ NEW (1.1.0) | Absent or `true` (default): the SDK opens the notification link itself and the handler gets `urlOpenedBySdk = true` (from `1.2.0`, `false` for links it does not open, see "Notification link opening" below). `false`: the SDK only launches the app and the handler navigates. The iOS default is the opposite (`PushEngageAutoHandleDeeplinkURL` defaults to NO, and then only `http`/`https` links are auto-opened) — set the switch on each platform in cross-platform apps. |
| `setIAMInsetsProvider(PEIAMInsetsProvider provider)` | ✅ NEW (1.1.0) | `fun interface PEIAMInsetsProvider { fun insetsFor(message: PEIAMMessageInfo): PEIAMInsets }`. `PEIAMMessageInfo` has `messageId`, `position` (`PEIAMPosition.TOP` / `BOTTOM`) and `activity`; return `PEIAMInsets(top, bottom)` in **dp** (extra space on top of the system bars and the SDK's 16dp margin) or `PEIAMInsets.ZERO`. Only `top` is used for top banners, only `bottom` for bottom banners. Called on the main thread before each banner appears and after configuration changes. Negative → 0, capped at half the screen height, a throwing provider counts as 0. `null` removes it; center/full-screen messages never call it. |

### Data class shapes (Kotlin)

| Type | Shape | Notes |
|---|---|---|
| `Goal(name, count, value)` | `count: Int?`, `value: Double?` (both NULLABLE) | No `@JvmOverloads`. |
| `TriggerCampaign(campaignName, eventName, referenceId?, profileId?, data?)` | 2 required + 3 Kotlin-default optional | Kotlin callers can pass 2 args; Java callers pass all 5 positional args (use `null` for optionals). See ANDROID-BP-09. |
| `TriggerAlert(type, productId, link, price, variantId?, expiryTimestamp?, alertPrice?, availability?, profileId?, mrp?, data?)` | 4 required + 7 Kotlin-default optional | `expiryTimestamp` is `Date`, NOT `String`. Java needs all 11 (no `@JvmOverloads`). |
| `TrackEvent(eventName, data?, profileId?, provider?, eventType?)` | 1 required + 4 optional | **HAS `@JvmOverloads`** → Java may pass 1-5 args. |

### Integration error codes (1.2.0+)

Constants in `com.pushengage.pushengage.PEErrorCodes`. Logcat prints each as `[PE-nnnn] what happened`, then `Fix:` and `Docs:` lines, once per app launch. The listener (`setFcmConfigErrorListener`) gets the same three-line text; compare on the code, never on the text.

| Code | Meaning | Reaches the listener? |
|---|---|---|
| 1001 / 1002 / 1004 | App ID missing / placeholder such as `YOUR_APP_ID` (not stored, nothing sent) / unexpected characters (warning; still used) | Yes |
| 1003 | A PushEngage API was called before `build()`; the call was ignored | Yes |
| 2001 / 2005 | App ID not found / sync rejected by PushEngage (4xx; not retried until the next launch) | Yes |
| 2002 | Site is not active | Yes |
| 2003 | Subscriber registration rejected | Yes |
| 2004 | PushEngage unreachable after all retries | No, log only |
| 3001 / 3002 | Notification permission not granted (Android 13+) / notifications switched off for the app | No, log only (DEBUG in release builds) |
| 3003 | Google Play services unavailable | Debuggable builds only |
| 3004 | Another `FirebaseMessagingService` in the merged manifest receives the pushes instead of PushEngage's | Yes |
| 5001 / 5002 / 5003 / 5004 | Sender ID mismatch / project mismatch / Firebase rejected the local config / both mismatched | Yes |

### Notification link opening (1.2.0+, while the SDK opens links)

| Link | What happens |
|---|---|
| Web links (`http`, `https`) | Opens as a browser link, or in the host app if its App Link filter handles it. |
| A scheme the host app handles (`myapp://…`) | Opens in the host app, even if another app claims the scheme. |
| Other schemes (`tel:`, `mailto:`, `sms:`, `market:`, another app's scheme) | Opens in an app that accepts browser links. |
| Unsafe or unusable: `content:`, `file:`, `intent:`, `javascript:`, `data:`, `android-app:`, no scheme, or nothing can open it | Not opened: the launch screen starts with the link in the `url` intent extra, and the open handler gets `urlOpenedBySdk = false`. |

The `data` extra goes only to the host app. Schemes match in any letter case.

## Dependency coordinates

- Maven coordinate (JitPack-hosted, NOT Maven Central):
  `com.github.awesomemotive:pushengage-android-sdk:1.2.0`
- Required repository: `maven { url 'https://jitpack.io' }` (Groovy) / `maven { url = uri("https://jitpack.io") }` (Kotlin DSL).
- Add JitPack inside `dependencyResolutionManagement { repositories { ... } }` in `settings.gradle*` for modern projects, or inside `allprojects { repositories { ... } }` in the project-level `build.gradle*` for legacy.

## Companion library pins

Recommended host-app pins for new integrations. Note: the SDK itself builds and tests against `firebase-bom:26.1.1` / `google-services:4.3.15` — those older versions work, but modern apps targeting SDK 34 should use the newer pins below; Firebase BOMs are backwards compatible.

| Library | Version | Coordinate |
|---|---|---|
| `google-services` Gradle plugin | `4.4.2` | `com.google.gms:google-services:4.4.2` (project-level classpath) |
| Firebase BOM | `33.5.1` | `platform('com.google.firebase:firebase-bom:33.5.1')` |
| Firebase Messaging | (from BOM) | `com.google.firebase:firebase-messaging` (no version — BOM provides it) |

## SDK level guidance

| Level | Value | Rationale |
|---|---|---|
| `minSdk` (supported) | `16` | SDK's actual minimum. |
| `minSdk` (recommended) | `21` | Covers >99% of active devices; default for new integrations. Public doc states `21` as the minimum — that's actually the recommended floor; SDK supports down to `16` if a customer is constrained. |
| `targetSdk` | `34` | Required for Play Store submissions; aligns with current Android baseline. |
| `compileSdk` | `34` | Match `targetSdk`. |

If a customer is constrained to `minSdk 16..20`, the SDK works — note that the runtime notification permission flow (`POST_NOTIFICATIONS`) only triggers on API 33+.

## Package channels

- JitPack (only): `com.github.awesomemotive:pushengage-android-sdk:1.2.0` (IAM ships from `1.0.0`; `0.1.0` and earlier have no IAM API).
- Source of truth for tags: `https://github.com/awesomemotive/pushengage-android-sdk` (see `references.md`).
- NOT published to Maven Central or Google's Maven repo. Do NOT suggest `mavenCentral()` as a sole repository — JitPack must be present.

## Known-issue version bounds

Maintained in `pushengage-debug/known-issues.md`. Android entries use IDs in the `KI-A0xx` range. Each row references this matrix's `1.2.0` baseline. For `Goal`/`TriggerCampaign`/`TriggerAlert`, Java callers pass all positional args (Kotlin can use defaults); `TrackEvent` (0.1.0) accepts 1–5 args.

---

## When the SDK version bumps

1. Bump the version in this file (current-stable header and the API surface table).
2. Bump the version pin in `install.md`.
3. Re-verify the API surface table against the new public interface — pay special attention to:
   - Whether `requestNotificationPermission` signature relaxes the `ComponentActivity` requirement.
   - Whether `setSmallIconResource` gains a log warning on missing drawable.
   - Whether Kotlin data classes (`TriggerCampaign`, `TriggerAlert`, `Goal`) gain `@JvmOverloads`.

   As of `1.2.0` (verified against the tag's source): `requestNotificationPermission` still requires `ComponentActivity`; `setSmallIconResource` still has no missing-drawable check or log (an unresolved name leaves the notification with no valid small icon, so it isn't shown); and only the new `TrackEvent` class gained `@JvmOverloads` — `Goal`, `TriggerCampaign`, and `TriggerAlert` still lack it.
4. Re-check companion library pins. Bump `google-services` and `firebase-bom` only after testing — Firebase BOM bumps occasionally break transitive deps.
5. Add or close known-issue rows in `pushengage-debug/known-issues.md` (KI-A00x entries).
6. Update `references.md` if the GitHub release tag URL changes.
7. Re-verify the IAM surface (`triggerIAMEvent` overloads, `setIAMCustomActionHandler`, `IAMCustomActionHandler`, `setIAMInsetsProvider`) and the notification open handler (`setNotificationOpenHandler`, `com.pushengage.auto_handle_deeplink_url`, link-opening rules) and the error codes (`PEErrorCodes`) against `in-app-messaging.md` and audit checks ANDROID-AUDIT-13/14.
