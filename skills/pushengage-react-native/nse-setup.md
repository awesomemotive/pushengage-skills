# iOS Notification Service Extension (NSE) — React Native

The NSE is **REQUIRED** for:
- Rich notifications (images, GIFs, action buttons on iOS).
- Accurate delivery analytics on iOS (the OS reports delivery to the NSE, not the main app).
- Mutable-content notifications (any push with `aps.mutable-content: 1`).

> Skip this file if the customer is shipping to Android only.

Same NSE concept as native iOS and Flutter — the Swift extension target lives inside the RN project's `ios/` folder.

## Step-by-step (Xcode UI)

The NSE target must be created, and its Swift package added, through Xcode's UI. Don't edit `.pbxproj` programmatically.

1. **Open the workspace** — `cd ios && open <YourProjectName>.xcworkspace`. NOT `.xcodeproj` — `pod install` generates the workspace, which is what Xcode needs.
2. **File → New → Target...**
3. Pick **Notification Service Extension**. Click Next.
4. **Product name:** `NotificationServiceExtension` (any name works; use it consistently in the steps below).
5. **Bundle Identifier:** `<your-main-bundle>.NotificationServiceExtension` (Xcode pre-fills correctly).
6. **Language:** Swift.
7. **Deployment target** (in the target's settings after creation): **iOS 15.1** (matches the RN 0.78 baseline). Xcode's default is iOS 10 — override it to 15.1.
8. When Xcode prompts to **"Activate scheme"** — click **Cancel**. (Activating switches the run scheme to the NSE.)
9. Replace the auto-generated `NotificationService.swift` with the PushEngage NSE template (below).
10. **Upgrading only:** remove any `pod 'PushEngage'` / `pod 'PushEngageExtension'` lines from `ios/Podfile` and run `cd ios && pod install`. The iOS SDK is no longer on CocoaPods, so the NSE needs no Podfile block. (RN-AUDIT-03 / KI-RN011.)
11. Add the Swift package to the NSE target:
    - **File → Add Package Dependencies…**, enter `https://github.com/awesomemotive/pushengage-ios-sdk.git`.
    - **Dependency Rule:** **Exact Version** `1.3.0` — the version the plugin pins (`version-matrix.md`). Not "Up to Next Major".
    - **Add to Project:** the app project (not `Pods`).
    - In the product list set **PushEngageExtension** → the NSE target, and **PushEngage** → **None**.
    - **Never add either product to the app target:** the plugin already brings `PushEngage` there. (RN-BP-06 / RN-AUDIT-10.)
12. Add **App Groups** capability:
    - In Xcode, NSE target → Signing & Capabilities → **+ Capability** → **App Groups**.
    - Check the SAME App Group ID set on the main app target.
13. Edit the NSE's `Info.plist`:
    - Add key `PushEngage_App_Group_Key` of type String.
    - Value MUST be identical character-for-character to the main app's `Info.plist` value. (RN-AUDIT-09 / KI-RN007.)

## NSE source template

The extension links the extension-safe `PushEngageExtension` product, so the import is `import PushEngageExtension` and the SDK calls are prefixed `PushEngageExtension.` (`didReceiveNotificationExtensionRequest` / `serviceExtensionTimeWillExpire`). Replace `NotificationService.swift` with this:

```swift
import UserNotifications
import PushEngageExtension

@available(iOSApplicationExtension 15.1, *)
class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?
    var request: UNNotificationRequest?

    override func didReceive(_ request: UNNotificationRequest,
                             withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.request = request
        self.contentHandler = contentHandler
        self.bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)

        if let bestContent = bestAttemptContent {
            PushEngageExtension.didReceiveNotificationExtensionRequest(request, bestContentHandler: bestContent)
            contentHandler(bestContent)
        }
    }

    override func serviceExtensionTimeWillExpire() {
        if let contentHandler = contentHandler,
           let request = request,
           let bestAttemptContent = bestAttemptContent {
            guard let content = PushEngageExtension.serviceExtensionTimeWillExpire(request, content: bestAttemptContent) else {
                contentHandler(bestAttemptContent)
                return
            }
            contentHandler(content)
        }
    }
}
```

Same template as iOS-native and Flutter. The RN project context doesn't change the NSE internals — it's pure iOS extension code.

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| Build error: "Application extensions cannot use PushEngage" | NSE target links the app-side `PushEngage` product instead of the extension-safe `PushEngageExtension` | NSE target → General → Frameworks and Libraries: remove `PushEngage`, add `PushEngageExtension`. RN-AUDIT-03. |
| Build error: "No such module 'PushEngageExtension'" / "Unable to find module dependency" | The package product isn't linked to the NSE target | Do step 11; if the package is already in the project, add the product under NSE target → General → Frameworks and Libraries. |
| `pod install` can't resolve a `PushEngage` / `PushEngageExtension` pod, or duplicate-symbol / module errors | Pod lines left over from plugin `1.1.0` or older | Remove them, `cd ios && pod install`, clean build. RN-AUDIT-03 / KI-RN011. |
| Build error: deployment-target mismatch (iOS 10 vs 15.1) | NSE created with Xcode default of iOS 10 | Set NSE deployment target to iOS 15.1 in Xcode (matches RN 0.78 baseline). |
| Rich-push image doesn't display | NSE not present, OR it doesn't link `PushEngageExtension` at Exact Version `1.3.0` (step 11), OR App Groups misconfigured (KI-RN007) | Walk through all the checks: target exists + builds + links the product + App Groups on both targets + Info.plist key identical. |

## Edit posture

- Xcode UI work (target creation, adding the Swift package, capability enabling) is customer-driven. You instruct; don't auto-edit `.pbxproj`.
- NSE source file content is **auto-edit + announce**. Replace the Xcode-generated `NotificationService.swift` with the template.
- Removing old PushEngage pod lines from the Podfile: auto-edit + announce.
- To check the package step without editing: `ios/<App>.xcodeproj/project.pbxproj` should contain `pushengage-ios-sdk` with `kind = exactVersion; version = 1.3.0;` and a `PushEngageExtension` product, and no `PushEngage` product.

## Next

If the customer wants custom in-notification UI → `nce-setup.md`. Otherwise → verification (real device + dashboard test send).
