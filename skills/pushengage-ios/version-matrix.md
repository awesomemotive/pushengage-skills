# iOS SDK Version Matrix

Single source of truth for iOS-SDK-version-pinned data. Other files in this spoke reference this one.

## Current stable version

**iOS SDK:** `1.3.0` — installed with **Swift Package Manager only** (Up to Next Major from `1.3.0`). Referenced in `install.md`, `nse-setup.md`, `nce-setup.md`, and the audit advisory.

**Last CocoaPods version:** `1.1.0`. CocoaPods trunk became permanently read-only on 2026-12-02, so `1.2.0` and later are not on CocoaPods. Apps already on CocoaPods keep working on `1.1.0` (pinned exactly); they move to SPM only to get `1.2.0`+ (see `install.md` → Migrating from CocoaPods).

> **Release note (2026-12-22):** `1.3.0` is a security and stability release; no public API was added or removed. Behavior to know about: in-app message HTML can no longer run its own JavaScript, submit forms, or load `http` media or non-YouTube frames (dashboard-built messages are unaffected — KI-X002); a tap on the notification body now reaches the open handler as `actionType` `.opened` (was `.taken` — KI-018); changing the App ID now moves the device to the new site (KI-X003); a user who called `unsubscribe()` stays unsubscribed when notifications are turned back on in Settings (KI-019); `sendGoal` always calls its completion handler (KI-020); NaN/infinite numbers in attributes, identify fields, alerts or dynamic segments fail the call instead of crashing (KI-021). Minimum iOS stays **15.0**.
>
> **Release note (2026-12-06):** `1.2.0` is **Swift Package Manager only** — CocoaPods trunk went read-only on 2026-12-02, so `1.1.0` is the last pod. Existing APIs are unchanged. Adds `setIAMInsetsProvider(_:)` (extra space for top/bottom IAM banners, e.g. to clear a tab bar) with the public `PEIAMInsetsProvider` / `PEIAMMessageInfo` / `PEIAMPosition` types, and `url` + `urlOpenedBySdk` on `PENotificationAction` (`actionID` unchanged). Fixes: launch crash with IAM in apps that link PassKit/GameKit/FinanceKitUI/ProximityReader (`"IAMMessage" is not a subclass of NSManagedObject`); `logout(fieldNames: ["profile_id"])` sometimes not clearing the profile ID; notifications whose additional data held a number/boolean losing image, buttons, handler data and analytics (values now arrive as strings); empty deep link not falling back to the launch URL. Minimum iOS stays **15.0**.
>
> **Release note (2026-09-30):** `1.1.0` adds **In-App Messaging** (`triggerIAMEvent`, `setIAMCustomActionHandler`, `PEIAMCustomActionHandler`) inside the existing `PushEngage` app module — no new pod/product, no init change. **Breaking:** the minimum deployment target rises from iOS 12.0 to **iOS 15.0** (both pods; "the lowest version Xcode 27 builds for"). Apps that must keep iOS 12–14 stay on `1.0.0` and do not get IAM. Optional opt-in: background campaign refresh via `BGTaskSchedulerPermittedIdentifiers` = `com.pushengage.iam.refresh` + Background fetch mode. See `in-app-messaging.md`.
>
> **Structural note (2026-06):** `1.0.0` split the SDK into TWO modules/pods: `PushEngage` (app target) and `PushEngageExtension` (NSE/NCE targets). App-target code is unchanged from the app-side `0.1.0` surface; extension targets must use the `PushEngageExtension` pod/product, `import PushEngageExtension`, and the `PushEngageExtension.` call prefix. This split is unchanged through `1.3.0`.

## Public API surface (per version)

### App-target API (module `PushEngage`)

| Method | `1.3.0` | Notes |
|---|---|---|
| `setAppID(id:)` | ✅ | Init order: after `swizzleInjection`, before optional handlers. Obj-C: `setAppIDWithId:`. `setAppId(key:)` is an internal method, not the public API — use `setAppID(id:)`. |
| `setInitialInfo(for:with:)` | ✅ | Public doc snippet contains typo `setIntialInfo` — flag in audit. |
| `setEnvironment(environment:)` | ✅ | `PEEnvironment`: `.staging`, `.production`. Optional; production is the default. If used, call **before** `setAppID` so the SDK picks the right base URLs. |
| `swizzleInjection(isEnabled:)` | ✅ | Called in `init()` only. |
| `enableLogging` (property) | ✅ | The property is `enableLogging`, **not `enableLogs`**. From `1.0.0` the flag is mirrored to the shared app-group container for the current session, so NSE/NCE processes pick it up automatically (no separate extension call) — it is not a durable cross-launch preference. |
| `setNotificationOpenHandler(block:)` | ✅ | Fires on notification tap/open; no timeout. From `1.2.0`, `result.notificationAction` also has `url: String?` (the link of what was tapped) and `urlOpenedBySdk: Bool` (`true` when the SDK already opened it — only `http`/`https` links with `PushEngageAutoHandleDeeplinkURL` = YES). Prefer them over `actionID` in new code; `actionID` is unchanged. From `1.3.0` `actionType` is `.opened` for a body tap and `.taken` only for a button tap; earlier versions report `.taken` for both (KI-018). |
| `setNotificationWillShowInForegroundHandler(block:)` | ✅ | Spelled `Foreground` (watch the spelling). 25s auto-resolve timeout (IOS-BP-05). |
| `requestNotificationPermission(completion:)` | ✅ | Async grant/deny callback. |
| `registerDeviceToServer(with:)` | ✅ | Required in manual swizzling-off mode. |
| `receivedRemoteNotification(application:userInfo:completionHandler:)` | ✅ | Required in manual swizzling-off mode. It is `@discardableResult` and returns `Bool`; the `completionHandler` param is optional (same signature as `0.1.0`). Existing void call sites compile. |
| `willPresentNotification(center:notification:completionHandler:)` | ✅ | Required in manual swizzling-off mode. |
| `didReceiveRemoteNotification(with:)` | ✅ | Required in manual swizzling-off mode. |
| `getSdkVersion()` | ✅ | Returns `"1.3.0"`. Added at iOS SDK `0.1.0`; present in this pinned baseline. |
| `setBadgeCount(count:)` | ✅ | |
| `setPlatform(_:)` | ✅ | Wrapper User-Agent flavor; called by the RN/Flutter wrappers. Native iOS apps normally don't call it. |
| `setWrapperVersion(_:)` | ✅ | Wrapper User-Agent version; wrapper-only (see `setPlatform`). |
| `trackEvent(name:properties:profileId:provider:eventType:completionHandler:)` | ✅ | |
| `identify(fields:completionHandler:)` | ✅ | |
| `logout(fieldNames:completionHandler:)` | ✅ | |
| `getNotificationPermissionStatus()` | ✅ | Returns `"granted"` / `"denied"` / `"notYetRequested"`. |
| `getSubscriptionStatus(completionHandler:)` | ✅ | |
| `getSubscriptionNotificationStatus(completionHandler:)` | ✅ | |
| `add(attributes:completionHandler:)` | ✅ | Deprecated in `1.0.0` — renamed `addSubscriberAttributes`. Still compiles (with warning). |
| `set(attributes:completionHandler:)` | ✅ | Deprecated in `1.0.0` — renamed `setSubscriberAttributes`. Still compiles (with warning). |
| `addSubscriberAttributes(_:completionHandler:)` | ✅ | Alias of `add(attributes:)`. |
| `setSubscriberAttributes(_:completionHandler:)` | ✅ | Alias of `set(attributes:)`. |
| `getSubscriberAttributes(completionHandler:)` | ✅ | |
| `addProfile(for:completionHandler:)` | ✅ | |
| `deleteSubscriberAttributes(for:completionHandler:)` | ✅ | |
| `addSegments(_:completionHandler:)` | ✅ | |
| `removeSegments(_:completionHandler:)` | ✅ | |
| `addDynamicSegments(_:completionHandler:)` | ✅ | |
| `automatedNotification(status:completionHandler:)` | ✅ | `TriggerStatusType`: `.enabled`, `.disabled`. |
| `subscribe(completionHandler:)` | ✅ | |
| `unsubscribe(completionHandler:)` | ✅ | From `1.3.0` it holds even if the user later turns notifications back on in Settings; call `subscribe` to register again (KI-019). |
| `sendGoal(goal:completionHandler:)` | ✅ | `Goal(name:count:value:)`. |
| `sendTriggerEvent(triggerCampaign:completionHandler:)` | ✅ | |
| `addAlert(triggerAlert:completionHandler:)` | ✅ | |
| `getSubscriberId(completion:)` | ✅ | |
| `getSubscriberDetails(for:completionHandler:)` | ✅ | |
| `triggerIAMEvent(eventName:parameters:completionHandler:)` | ✅ NEW (1.1.0) | In-App Messaging custom trigger. `parameters: [String: Any]? = nil`; `completionHandler: ((Bool, Error?) -> Void)?` has NO default — pass `nil` explicitly if unused. Obj-C: `triggerIAMEventWithEventName:parameters:completionHandler:`. Empty `eventName` → `(false, "Event name is required")`. `true` = event accepted, NOT "a message was shown". Works without a push subscription. See `in-app-messaging.md`. |
| `setIAMCustomActionHandler(_:)` | ✅ NEW (1.1.0) | Registers the `PEIAMCustomActionHandler` closure `(actionId: String, parameters: [String: String]) -> Void` for `custom` IAM buttons. **Route on `parameters["action"]`** (the dashboard Action name); `actionId` is a dashboard-generated internal key (e.g. `"t04B05"`). **Single slot** — a second call replaces the first; no getter, no removal (IOS-BP-16). Obj-C: `setIAMCustomActionHandler:`. |
| `PEIAMCustomActionHandler` (typealias) | ✅ NEW (1.1.0) | `(_ actionId: String, _ parameters: [String: String]) -> Void`. Public IAM types are this one plus the three `1.2.0` insets types below; every other IAM type (`IAMController`, `IAMConfiguration`, …) is `internal` — never reference them. |
| `setIAMInsetsProvider(_:)` | ✅ NEW (1.2.0) | Takes `PEIAMInsetsProvider?` = `@MainActor (PEIAMMessageInfo) -> UIEdgeInsets`. Extra space (points) a top/bottom banner keeps from the screen edge, on top of the safe area — only `top` is read for top banners, only `bottom` for bottom banners. Called on the main thread before each banner appears and on size/orientation change. Center/full-screen messages unaffected; `nil` removes it; negatives count as 0; capped at half the usable height. Set once at launch; capture view controllers `[weak self]`. Obj-C: `setIAMInsetsProvider:`. |
| `PEIAMMessageInfo` / `PEIAMPosition` | ✅ NEW (1.2.0) | Passed to the insets provider: `messageId: String`, `position: PEIAMPosition` (`.top` / `.bottom`). |

### Notification Extension API (module `PushEngageExtension`)

These three methods **moved off the `PushEngage` class** in `1.0.0`. In extension (NSE/NCE) targets, `import PushEngageExtension` and call them on **`PushEngageExtension`**, NOT `PushEngage`. Calling them on `PushEngage` no longer compiles (`Type 'PushEngage' has no member …`).

| Method | `1.3.0` | Notes |
|---|---|---|
| `PushEngageExtension.didReceiveNotificationExtensionRequest(_:bestContentHandler:)` | ✅ | NSE use only. Same signature/name as before; moved from `PushEngage`. |
| `PushEngageExtension.serviceExtensionTimeWillExpire(_:content:)` | ✅ | NSE use only. Returns `UNMutableNotificationContent?`. Moved from `PushEngage`. |
| `PushEngageExtension.getCustomUIPayLoad(for:)` | ✅ | NCE use only. Returns `CustomUIModel` (`title`, `body`, `image: UIImage?`, `buttons: [CustomUIButtons]?`). Moved from `PushEngage`. |

## Min deployment target

iOS `15.0+` (raised from `12.0` in `1.1.0` — breaking; unchanged through `1.3.0`, whose `Package.swift` declares `.iOS(.v15)`). Requires Xcode 15+ / Swift 5.9 (`swift-tools-version: 5.9`). If the customer's deployment target is below 15.0, SPM package resolution (or, on the `1.1.0` pod, `pod install`) fails with a platform-compatibility error (KI-009); either raise the target to 15.0 or stay on `1.0.0` (no IAM).

## Package channels

- **SPM (current, `1.2.0`+):** `https://github.com/awesomemotive/pushengage-ios-sdk` (`Package.swift`: `.package(url: "https://github.com/awesomemotive/pushengage-ios-sdk.git", from: "1.3.0")`) — dependency rule **Up to Next Major Version** from `1.3.0`. Two products: link `PushEngage` to the app target, `PushEngageExtension` to NSE/NCE targets (an Objective-C app also links `PushEngageExtension` to the app target to read notification result types). IAM lives in `PushEngage` only.
- **CocoaPods (frozen at `1.1.0`):** app target → `pod 'PushEngage', '1.1.0'`; NSE/NCE target(s) → `pod 'PushEngageExtension', '1.1.0'`. `PushEngage` transitively depends on `PushEngageExtension` at the same version. No `1.2.0` pod exists (trunk is read-only), so `pod 'PushEngage', '1.2.0'` fails to resolve. Use this channel only for apps that already use CocoaPods. From `1.1.0` the `PushEngage` podspec ships a `PushEngageResources` resource bundle (the IAM Core Data model); CocoaPods and SPM copy it automatically — only manual/static-framework integrations must copy `PushEngageResources.bundle` themselves, otherwise IAM logs `CoreData model not found in resource bundle` and disables itself.

## Known-issue version bounds

Maintained in `pushengage-debug/known-issues.md`. Each entry has `affected: ≥A.B[, <C.D]` and `fixed_in:` columns referencing this matrix.

---

When the SDK version bumps:
1. Bump the version in this file.
2. Bump the SPM "from" version in `install.md` (CocoaPods stays at `1.1.0`; there will be no newer pod).
3. Re-verify the API surface table against the new public interface.
4. Add or close known-issue rows in `pushengage-debug/known-issues.md`.
5. Re-verify the two-module split is reflected in `install.md`, `nse-setup.md`, and `nce-setup.md` (app target → `PushEngage`; NSE/NCE → `PushEngageExtension`).
6. `IOS-AUDIT-12` (the `getSdkVersion()` not-in-pinned-SDK check) was retired when the baseline moved to ≥ `0.1.0`; it no longer applies. Re-add a similar check only if a future API is added that the pinned baseline lacks.
7. Re-verify the IAM surface (`triggerIAMEvent`, `setIAMCustomActionHandler`, `setIAMInsetsProvider`) and the min-deployment-target row against `in-app-messaging.md` and the audit checks IOS-AUDIT-16..18.
