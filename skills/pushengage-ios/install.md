# iOS SDK Install

Two package managers: **Swift Package Manager (SPM)** — the only channel for SDK `1.2.0`+ — and **CocoaPods**, which stops at `1.1.0` (CocoaPods trunk became permanently read-only on 2026-12-02, so no newer pod will be published). Both authoritative against `version-matrix.md`. Both require deployment target **iOS 15.0+**.

## Decision rule

| Customer's repo state | Use |
|---|---|
| PushEngage already installed with CocoaPods (`pod 'PushEngage'` in the `Podfile`) | **CocoaPods, `1.1.0`.** Keep them there — don't migrate unasked. Tell them `1.1.0` is the last pod: to get `1.2.0`+ they must move to SPM (see "Migrating from CocoaPods to SPM" below), and offer it. |
| PushEngage already installed with SPM | SPM (Up to Next Major from `1.3.0`). |
| Uses CocoaPods for other pods, no PushEngage yet | CocoaPods `1.1.0` (they're already invested), **but say plainly** that this pins them to the last pod and that `1.2.0`+ is SPM-only; if they'd rather be on the current SDK, use SPM for PushEngage (SPM packages and other pods coexist fine — PushEngage just must not be in both). |
| SPM packages only, no Podfile | SPM |
| Neither (greenfield) | **SPM**, `1.3.0` |

**Never mix the two for PushEngage.** Don't link PushEngage through CocoaPods for one target and SPM for another (e.g. app on SPM, NSE on CocoaPods), and don't keep the pods after adding the package. Two copies of the `PushEngage` / `PushEngageExtension` modules cause duplicate-symbol and module errors (KI-012). Flutter and React Native apps get `PushEngage` through their plugin, so never add it to the app target there; follow the `install.md` and `nse-setup.md` of the `pushengage-flutter` or `pushengage-react-native` skill, not this file.

## SPM path (SDK `1.2.0`+)

1. In Xcode → **File → Add Package Dependencies…**
2. Paste: `https://github.com/awesomemotive/pushengage-ios-sdk`
3. Dependency Rule: **Up to Next Major Version**, from **`1.3.0`**. Click **Add Package**.
4. Under **Add to Target**, link the **`PushEngage`** product to the main app target. If you have NSE/NCE targets, link the **`PushEngageExtension`** product to those (not `PushEngage`). In an Objective-C app, also link **`PushEngageExtension`** to the app target so the code can read notification result types. (If NSE/NCE targets don't exist yet, most flows add them *after* this step — come back then.)
5. Click **Add Package**.

For a `Package.swift`-based target:

```swift
.package(url: "https://github.com/awesomemotive/pushengage-ios-sdk.git", from: "1.3.0")
```

and depend on `.product(name: "PushEngage", package: "pushengage-ios-sdk")` (app) or `.product(name: "PushEngageExtension", package: "pushengage-ios-sdk")` (extensions).

Auto-edit posture: instruct user via Xcode UI. SPM dependencies live in `xcshareddata/swiftpm/Package.resolved` — Xcode manages this; do not hand-edit, and commit it so every build resolves the same version.

## Migrating from CocoaPods to SPM (to get `1.2.0`+)

Only when the customer asks for it. App code doesn't change; only how the SDK is added.

1. Close Xcode. Remove the `pod 'PushEngage'` and `pod 'PushEngageExtension'` lines from the `Podfile` (every target, including NSE/NCE blocks).
   - If they were the only pods: `pod deintegrate`, then delete `Podfile`, `Podfile.lock` and the CocoaPods-generated `.xcworkspace`.
   - Otherwise: `pod install` to remove them.
2. Open the project (`.xcodeproj`, or the `.xcworkspace` if other pods remain) and follow the SPM path above, linking each product to the same targets the pods were in.
3. If a target can't find `PushEngage` / `PushEngageExtension`, check the product is listed under the target's **Build Phases → Link Binary With Libraries**.

Remove the pods completely before (or while) adding the package — see "Never mix the two" above.

## CocoaPods path (frozen at `1.1.0`)

Use only per the decision rule above. `1.1.0` is the newest version on CocoaPods; `pod 'PushEngage', '1.2.0'` does not resolve.

Don't create a new `Podfile` for PushEngage: a project without one uses SPM (decision rule).

### Edit Podfile

Auto-edit the Podfile to add the PushEngage dependency for the app target:

```ruby
platform :ios, '15.0'

target 'YourMainTarget' do
  use_frameworks!
  pod 'PushEngage', '1.1.0'
end
```

Replace `YourMainTarget` with the customer's actual main target name (read it from the existing Podfile or `.xcodeproj`).

> **Post-install hook (IOS-BP-12) — no longer required for `1.0.0`.** Earlier baselines mandated an `APPLICATION_EXTENSION_API_ONLY = 'No'` post-install hook because the single shared pod imported non-extension API into extension targets. With the `1.0.0` two-module split, your extension targets link only the extension-safe `PushEngageExtension` pod, so this hook is usually unnecessary. Keep it only as a fallback if your `PushEngage` app pod is (incorrectly) linked into an extension target, or if you still see `APPLICATION_EXTENSION_API_ONLY` errors:
>
> ```ruby
> post_install do |installer|
>   installer.pods_project.targets.each do |target|
>     target.build_configurations.each do |config|
>       config.build_settings['APPLICATION_EXTENSION_API_ONLY'] = 'No'
>     end
>   end
> end
> ```

### Install

```bash
cd <project-root>
pod repo update
pod install
```

Then open the generated `.xcworkspace` (not `.xcodeproj`) in Xcode.

## Version pin

- **SPM:** Up to Next Major Version from `1.2.0` (the rule the SDK README prescribes; `version-matrix.md` is the source of truth). Don't use a `branch` or `revision` rule, and don't set a lower bound below `1.2.0` (XP-BP-06).
- **CocoaPods:** pin **exactly** `1.1.0` — the last pod. Do not use `~>` or other range operators (XP-BP-06). This applies to both pods: `pod 'PushEngage', '1.1.0'` on the app target and `pod 'PushEngageExtension', '1.1.0'` on any NSE/NCE target.

Both channels require deployment target iOS 15.0+ (KI-009).

## Sanity check

After install (either path), instruct the customer to run a clean build:

```bash
# CocoaPods (or any project with a workspace):
xcodebuild -workspace YourApp.xcworkspace -scheme YourApp -configuration Debug build | tail -40
# SPM only, no workspace:
xcodebuild -project YourApp.xcodeproj -scheme YourApp -configuration Debug build | tail -40
```

Expected: succeeds.

If it fails with duplicate-symbol or module errors, PushEngage is linked twice (pods + package) — KI-012.

If it fails with `User Script Sandboxing` errors (Xcode 15+, CocoaPods), apply IOS-BP-13:

- **Build Settings → User Script Sandboxing → No** (per-target, for the main app and any extensions).

---

Next: write the init code (`init-code.md`).
