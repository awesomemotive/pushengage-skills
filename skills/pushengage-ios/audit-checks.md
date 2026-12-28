# iOS Static Audit Checks

Audit runs first in the debugging flow (`pushengage-debug` Phase 1). Each check below:

- States what to read.
- States what pattern to look for.
- Cites the rule ID violated.
- Categorizes the finding as **Likely cause** / **Worth fixing** / **Cosmetic**.

Findings format (for output to the customer):

```
[Likely cause]  IOS-BP-08 — Manual swizzling without `registerDeviceToServer` forward
   File: AppDelegate.swift:42
   Effect: Device never registers with PushEngage; no notifications received.
   Fix: Add `application(_:didRegisterForRemoteNotificationsWithDeviceToken:)` and call
        PushEngage.registerDeviceToServer(with: deviceToken).
```

---

## Read targets

For each audit run, read (or glob the paths first):

- `**/AppDelegate.swift`, `**/AppDelegate.m`, `**/<App>App.swift` (SwiftUI)
- `**/Info.plist` (main app + any extension targets)
- `Podfile` (if present) — including any nested NSE/NCE extension-target blocks (check which pod each links: `PushEngage` vs `PushEngageExtension`)
- `Package.swift` and `*.xcodeproj/project.pbxproj` (for SPM packages + extension target presence)
- Any file matching `**/NotificationService.swift`, `**/NotificationViewController.swift`

Don't read further than this. The audit is bounded.

## Check IOS-AUDIT-01 — `setIntialInfo` typo (IOS-BP-06)

**Read:** all `.swift` and `.m` files (already loaded).
**Pattern:** `setIntialInfo` (note the missing 'i').
**Category:** Likely cause (compile error).
**Fix:** rename to `setInitialInfo`.

## Check IOS-AUDIT-02 — `enableLogs` instead of `enableLogging` (IOS-BP-07)

**Pattern:** `PushEngage.enableLogs` or `setEnableLogs:` or `setEnableLogs(`.
**Category:** Likely cause (compile error).
**Fix:** rename to `enableLogging` / `setEnableLogging:`.

## Check IOS-AUDIT-03 — Init order (IOS-BP-01)

**Read:** AppDelegate.
**Pattern:**
- `swizzleInjection` not inside `init()` → flag.
- `setNotificationOpenHandler` called before `setInitialInfo` in the same scope → flag.
- `setAppID` after `setInitialInfo` → flag.
**Category:** Worth fixing.
**Fix:** reorder.

## Check IOS-AUDIT-04 — Manual mode missing forwards (IOS-BP-08)

**Pattern:** if `swizzleInjection(isEnabled: false)` is present anywhere in AppDelegate, verify presence of all four delegate forwards:
- `didRegisterForRemoteNotificationsWithDeviceToken` + `PushEngage.registerDeviceToServer(with:`
- `didReceiveRemoteNotification:fetchCompletionHandler:` + `PushEngage.receivedRemoteNotification(`
- `willPresent` + `PushEngage.willPresentNotification(`
- `didReceive response` + `PushEngage.didReceiveRemoteNotification(with:`

**Category:** Likely cause (for each missing one) — silent breakage.
**Fix:** add the missing forward(s); see `init-code.md` manual template.

## Check IOS-AUDIT-05 — NCE without category fix (IOS-BP-09)

**Read:** if a Notification Content Extension target exists (detect via Info.plist with `NSExtensionPointIdentifier = com.apple.usernotifications.content-extension`), read the extension's Info.plist.
**Pattern:** `UNNotificationExtensionCategory` value is missing OR equals `myNotificationCategory`.
**Category:** Likely cause (extension never fires).
**Fix:** set to the actual category identifier sent by the dashboard.

## Check IOS-AUDIT-06 — App Group mismatch (IOS-BP-10)

**Read:** if NSE target exists, read main app Info.plist and NSE Info.plist.
**Pattern:**
- `PushEngage_App_Group_Key` missing from either → flag.
- Values don't match → flag.
- App Groups entitlement missing from either target → flag.
**Category:** Likely cause (NSE silently can't read main-app data).
**Fix:** match the group identifier on both targets; set `PushEngage_App_Group_Key` to that group in both Info.plists.

## Check IOS-AUDIT-07 — Missing post-install hook (IOS-BP-12) — conditional

**Read:** `Podfile` (if present).
**Pattern:** `pod 'PushEngage'` present BUT no `APPLICATION_EXTENSION_API_ONLY = 'NO'` post-install hook.
**Category:** Cosmetic — **no longer required for `1.0.0`.** The hook is only relevant if the `PushEngage` app pod is (incorrectly) linked into an extension target. With `1.0.0`'s two-module split, extension targets link only the extension-safe `PushEngageExtension` pod, so the hook is usually unnecessary. Do not flag a missing hook as a likely cause on `1.0.0`.
**Fix:** Only suggest adding the fallback hook from `install.md` if the build actually reports `APPLICATION_EXTENSION_API_ONLY` errors, or if you find the `PushEngage` pod linked into an extension target (in which case the real fix is IOS-AUDIT-15 — switch that target to `PushEngageExtension`).

## Check IOS-AUDIT-08 — Version pin loose (XP-BP-06)

**Read:** Podfile / Package.swift / `project.pbxproj` (`XCRemoteSwiftPackageReference` → `requirement`) / `Package.resolved`.
**Pattern:** CocoaPods: `PushEngage` OR `PushEngageExtension` dep using `~>`, `^`, or no version (both pods must be pinned exactly). SPM: a `branch` / `revision` requirement, or a lower bound below `1.2.0`, or a `Package.resolved` version below `1.3.0`. **Not a finding:** SPM `upToNextMajorVersion` / `from: "1.2.0"` or later (the SDK's documented rule) that resolves to `1.3.0`+, or an exact `1.3.0`.
**Category:** Worth fixing.
**Fix:** CocoaPods → pin both pods exactly to `1.1.0` (the last pod). SPM → Up to Next Major Version from `1.3.0`, then File → Packages → Update to Latest Package Versions. See `version-matrix.md`.

## Check IOS-AUDIT-09 — `enableLogging = true` unconditional (XP-BP-07)

**Pattern:** `PushEngage.enableLogging = true` or `setEnableLogging:YES` NOT inside `#if DEBUG` / `#ifdef DEBUG`.
**Category:** Worth fixing.
**Fix:** wrap in `#if DEBUG ... #endif`.

## Check IOS-AUDIT-10 — `requestNotificationPermission` at launch (XP-BP-03)

**Pattern:** `requestNotificationPermission` call inside `application(_:didFinishLaunchingWithOptions:)`.
**Category:** Cosmetic (works but bad UX).
**Fix:** defer behind a user action.

## Check IOS-AUDIT-11 — App ID UUID hardcoded (XP-BP-01)

**Pattern:** `PushEngage.setAppID(id: "<uuid-shaped-literal>")` where the literal matches `[0-9a-f]{8}-[0-9a-f]{4}-...`.
**Category:** Cosmetic (works but bad hygiene).
**Fix:** move to config / env-flag-aware build setting.

## Check IOS-AUDIT-13 — Foreground handler with long await (IOS-BP-05)

**Pattern:** inside the `setNotificationWillShowInForegroundHandler` closure, look for `await` over network or `asyncAfter` with `> 25` seconds.
**Category:** Cosmetic (may or may not be a real bug).
**Fix:** complete within 25 seconds or accept the auto-resolve.

## Check IOS-AUDIT-14 — `PushEngageAutoHandleDeeplinkURL` unset and no handler (IOS-BP-11)

**Pattern:** code references `PENotification.launchURL` or `notification.launchURL` somewhere, but Info.plist has no `PushEngageAutoHandleDeeplinkURL` key AND no `setNotificationOpenHandler` registered.
**Category:** Worth fixing (deep links will be silently dropped).
**Fix:** set the Info.plist key to YES, or register a handler.

## Check IOS-AUDIT-15 — Extension target imports wrong module/class (`1.0.0` two-module split)

**Read:** NSE/NCE source files (`**/NotificationService.swift`, `**/NotificationViewController.swift`) and the Podfile's nested extension-target blocks.
**Pattern:** in an extension (NSE/NCE) target, any of:
- `import PushEngage` (should be `import PushEngageExtension`), OR
- `PushEngage.didReceiveNotificationExtensionRequest` / `PushEngage.serviceExtensionTimeWillExpire` / `PushEngage.getCustomUIPayLoad` call sites (should use the `PushEngageExtension.` class prefix), OR
- the extension Podfile target using `pod 'PushEngage'` instead of `pod 'PushEngageExtension'` (SPM: linking the `PushEngage` product instead of `PushEngageExtension`).

**Category:** Likely cause (compile error — e.g. `Type 'PushEngage' has no member 'didReceiveNotificationExtensionRequest'`).
**Reference:** KI-006.
**Fix:** apply the three migration steps — dependency `pod 'PushEngage'` → `pod 'PushEngageExtension'` (or SPM product), `import PushEngage` → `import PushEngageExtension`, and class prefix `PushEngage.` → `PushEngageExtension.` for the three NSE/NCE methods. See `nse-setup.md` / `nce-setup.md`.

## Check IOS-AUDIT-16 — IAM background refresh half-configured (IOS-BP-15)

**Read:** main app Info.plist.
**Pattern:** `BGTaskSchedulerPermittedIdentifiers` contains `com.pushengage.iam.refresh` but `UIBackgroundModes` lacks `fetch` — OR the customer explicitly wants background campaign refresh and the identifier is missing.
**Category:** Worth fixing (the SDK logs one line at launch and refreshes on app open only; nothing breaks).
**Fix:** add the missing half — see `in-app-messaging.md` → "Optional: background campaign refresh". If the customer doesn't want background refresh, remove the identifier instead.
**Also check when the identifier is declared:** `setInitialInfo` must run synchronously inside `application(_:didFinishLaunchingWithOptions:)` (IOS-BP-14). A deferred call (async dispatch, SceneDelegate, first screen) combined with the opt-in registers the background-task handler after launch, which Apple does not support. Flag it as Worth fixing — Likely cause if the customer reports a launch crash — and fix the call site or remove the identifier.

## Check IOS-AUDIT-17 — Multiple / misplaced `setIAMCustomActionHandler` registrations (IOS-BP-16)

**Read:** all `.swift` / `.m` files referencing `setIAMCustomActionHandler`.
**Pattern:** more than one call site, OR a call site outside the AppDelegate (e.g. a view controller's `viewDidLoad`).
**Category:** Worth fixing (single slot — the last registration wins; other screens' custom buttons silently stop reaching the app).
**Fix:** keep one registration in `didFinishLaunchingWithOptions` after `setInitialInfo`; route on `parameters["action"]` from there (not `actionId`). Quote `in-app-messaging.md`.

## Check IOS-AUDIT-18 — Deployment target below iOS 15.0 with SDK `1.1.0`+ (IOS-BP-17)

**Read:** `Podfile` (`platform :ios, 'X.Y'`), `Package.swift` (`platforms`), `project.pbxproj` (`IPHONEOS_DEPLOYMENT_TARGET`) for the app and NSE/NCE targets.
**Pattern:** any PushEngage-linking target with a deployment target `< 15.0` while `PushEngage` / `PushEngageExtension` is pinned to `1.1.0`+ (CocoaPods `1.1.0`, or SPM `1.2.0`+).
**Category:** Likely cause (`pod install` fails with "`PushEngage (1.1.0)` … does not support `iOS <target>`"; SPM resolution error).
**Reference:** KI-009.
**Fix:** raise the target(s) to 15.0, or — only if iOS 12–14 support is non-negotiable — pin both pods to `1.0.0` and tell the customer IAM is unavailable there.

## Check IOS-AUDIT-19 — PushEngage linked through both CocoaPods and SPM, or a CocoaPods pin above `1.1.0`

**Read:** `Podfile`, `Podfile.lock`, `project.pbxproj` (`XCRemoteSwiftPackageReference` for `pushengage-ios-sdk`, `XCSwiftPackageProductDependency` per target), `Package.resolved`.
**Pattern:** (a) `pod 'PushEngage'` or `pod 'PushEngageExtension'` in any Podfile target AND the `pushengage-ios-sdk` package referenced by any target — including the split "app on SPM, extension on pods" case; or (b) `pod 'PushEngage'` / `pod 'PushEngageExtension'` pinned to `1.2.0` or higher.
**Category:** Likely cause — (a) duplicate-symbol / module / ambiguous-type build errors; (b) `pod install` fails: no spec satisfies the requirement, because CocoaPods stops at `1.1.0`.
**Reference:** KI-012, KI-013.
**Fix:** (a) pick one channel for every target and remove PushEngage from the other completely (`install.md` → Migrating from CocoaPods to SPM). (b) either pin the pods to `1.1.0`, or migrate to SPM for `1.2.0`+. In a Flutter or React Native app on plugin `1.2.0`+, keep the Swift package: delete every PushEngage pod line, and link only `PushEngageExtension` (Exact Version `1.3.0`) to the NSE/NCE targets, nothing to the app target. On plugin `1.1.0` or older, remove the Swift package instead — those versions use the pods.

---

## Output formatting (when invoked from debug flow)

Group findings by category:

```
**Likely cause** (X findings):
1. [IOS-BP-08] ...
2. [IOS-BP-09] ...

**Worth fixing** (X findings):
1. [IOS-BP-01] ...

**Cosmetic** (X findings):
1. [XP-BP-03] ...
```

If 0 findings: report "No iOS audit issues found." and hand off to debug Phase 2 (known-issues match).
