# iOS Notification Content Extension (NCE) — React Native

**OPTIONAL.** Default: SKIP. Only run this step when the customer explicitly asks for **custom in-notification UI** (e.g., a SwiftUI view rendered inside the expanded notification view).

> The NCE does NOT enable rich-media notifications — that's the NSE (`nse-setup.md`). The NCE only customizes the expanded view UI when the user long-presses or pulls down a notification banner.

## Quick path

Same pattern as `nse-setup.md`:

1. **File → New → Target → Notification Content Extension** in Xcode.
2. **Product name:** `NotificationContentExtension`.
3. **Bundle Identifier:** `<your-main-bundle>.NotificationContentExtension`.
4. **Deployment target:** iOS 15.1 (override Xcode default of 10).
5. **Don't activate scheme** when prompted.
6. Link the `PushEngageExtension` Swift package product to the NCE target:
   - Package already in the project (added for the NSE): NCE target → General → Frameworks and Libraries → **+** → **PushEngageExtension**.
   - Otherwise add it as in `nse-setup.md` step 11 (`https://github.com/awesomemotive/pushengage-ios-sdk.git`, **Exact Version** `1.3.0`), choosing the NCE target.

   Never the `PushEngage` product, and no pod line in `ios/Podfile`. (RN-AUDIT-03.)

## Critical gotcha — `UNNotificationExtensionCategory`

The auto-generated NCE `Info.plist` ships with:

```xml
<key>UNNotificationExtensionCategory</key>
<string>myNotificationCategory</string>
```

That's Xcode's placeholder. iOS only routes notifications to the NCE when the notification's `aps.category` matches this value. If left at `myNotificationCategory` and your campaigns send any other category (or none), iOS silently falls back to the default expanded view — the NCE never fires.

**Fix:** replace with the actual category string your campaigns send:

```xml
<key>UNNotificationExtensionCategory</key>
<string>my_app_rich_content</string>
```

Or for multiple:

```xml
<key>UNNotificationExtensionCategory</key>
<array>
    <string>my_app_rich_content</string>
    <string>my_app_carousel</string>
</array>
```

Three things must use the EXACT same string:

1. `UNNotificationExtensionCategory` in NCE `Info.plist`.
2. `notification.request.content.categoryIdentifier` check inside the NCE's `NotificationViewController.didReceive(_:)`.
3. `aps.category` in the campaign payload sent from PushEngage dashboard.

If any one diverges, iOS silently falls back to the default. Mirror of `IOS-AUDIT-05` from iOS-native.

## NCE source template

For the full longer-form template (with `categoryIdentifier` guard, `getCustomUIPayLoad(for:)`, SwiftUI `UIHostingController` wiring), **defer to `../pushengage-ios/nce-setup.md`**. The template is identical to the native iOS case — RN project context doesn't change the NCE internals. The NCE links the extension-safe product, so the import is `import PushEngageExtension` and the payload call is `PushEngageExtension.getCustomUIPayLoad(for:)`.

## Edit posture

- Xcode UI work (target, Swift package product) — customer-driven.
- NCE `Info.plist` `UNNotificationExtensionCategory` — diff + confirm (critical correctness).

## Next

Verification — real device, dashboard test send, customer confirms.
