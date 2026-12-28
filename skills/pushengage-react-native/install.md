# Install — React Native SDK + Native Prerequisites

Install the npm package and configure native Android + iOS prerequisites. **Authoritative against `version-matrix.md`.** When this file's pins disagree with the public PushEngage RN setup doc, this file wins.

## Step 1 — npm install

```bash
npm install @pushengage/pushengage-react-native
# or
yarn add @pushengage/pushengage-react-native
```

> ⚠️ **Use the scoped package name: `@pushengage/pushengage-react-native`.** An unscoped `pushengage-react-native` import (seen in some earlier guides) fails with "Module 'pushengage-react-native' could not be resolved." (RN-AUDIT-01 / KI-RN001.)

### RN version compatibility split

| RN version | What to install |
|---|---|
| `>= 0.78` | Latest: `npm install @pushengage/pushengage-react-native` (resolves to `^1.2.0`). |
| `< 0.78` | **Upgrade RN to 0.78+ first (required).** Every published release from `0.0.2` onward declares a `react-native >= 0.78.0` peer-dependency floor (npm registry). The only exception, `0.0.1` (2025-02, peer dep `react-native: *`), predates the modern API surface and is not a supported path. |

If `package.json` has `@pushengage/pushengage-react-native: ^1.2.0` AND `react-native: <0.78.0`, the iOS build will fail with TurboModuleRegistry errors. (RN-AUDIT-14 / KI-RN009.)

**For old projects:** the only supported path is to upgrade RN to 0.78+. Do not pin `0.0.1` to dodge the peer-dep floor — it predates the modern API (no `identify`/`logout`/`trackEvent`, old `setSmallIconResource` semantics) and is unsupported. (KI-RN009.)

## Step 2 — Android native configuration

**Skip this step if the customer is shipping iOS-only.**

### Step 2a — `android/gradle.properties`

Ensure the New Architecture flag is set:

```properties
newArchEnabled=true
```

(RN 0.78+ defaults this on for new projects; verify it's not been turned off.)

### Step 2b — `android/build.gradle` (project-level)

Add the Google Services plugin classpath + the JitPack repository:

```groovy
buildscript {
    dependencies {
        // ... existing classpaths (com.android.tools.build, kotlin-gradle-plugin) ...
        classpath 'com.google.gms:google-services:4.4.2'
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }   // REQUIRED — native PushEngage Android SDK is on JitPack
    }
}
```

(The SDK's example app uses `4.4.2` since SDK 1.0.1 — classpath in `example/android/build.gradle`, `apply plugin: 'com.google.gms.google-services'` in `example/android/app/build.gradle`. Both halves are required: the classpath only makes the plugin available; Step 2c applies it.)

### Step 2c — `android/app/build.gradle` (app-level)

**CRITICAL: apply the Google Services plugin.** Without it, `google-services.json` is downloaded but never read at build time and FCM stays unconfigured.

```groovy
apply plugin: "com.android.application"
apply plugin: "org.jetbrains.kotlin.android"
apply plugin: "com.facebook.react"
apply plugin: "com.google.gms.google-services"   // REQUIRED — RN-BP-11 / KI-RN010
```

(If the project uses the plugins block syntax, declare `id("com.google.gms.google-services") version "4.4.2" apply false` in the root/settings `plugins {}` block instead of the classpath, and `id("com.google.gms.google-services")` in the app module's `plugins {}`.)

Put the line at the bottom of the existing `apply plugin:` list (after `com.android.application`), as the SDK example does. Check: `grep -n google-services android/build.gradle android/app/build.gradle` must show both the classpath and the `apply plugin` line (RN-AUDIT-15).

Add Firebase BOM + Messaging dependencies — the RN plugin does NOT bring Firebase transitively:

```groovy
dependencies {
    implementation("com.facebook.react:react-android")
    // ... existing RN deps ...
    implementation platform('com.google.firebase:firebase-bom:33.5.1')
    implementation 'com.google.firebase:firebase-messaging'
}
```

### Step 2d — `android/app/src/main/AndroidManifest.xml`

Declare two permissions above the `<application>` element and, for deep links, give the RN host activity `launchMode="singleTask"` plus a VIEW intent-filter for the app's deep-link scheme/host:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>

    <application
        android:name=".MainApplication"
        ...>
        <activity
            android:name=".MainActivity"
            android:launchMode="singleTask"
            android:exported="true"
            ...>
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.VIEW"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="android.intent.category.BROWSABLE"/>
                <data
                    android:scheme="<your-scheme>"
                    android:host="<your-host>"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```

- `INTERNET` — required for the SDK's HTTP calls (typically already present in greenfield RN templates).
- `POST_NOTIFICATIONS` — declare explicitly for Android 13+. The transitive native SDK already declares it in its library manifest and manifest merger propagates it, so this entry is belt-and-braces (documents intent; protects against `tools:node="remove"` / merger edge cases), not load-bearing. **The SDK's example app omits it — add it anyway.** (RN-AUDIT-05 / KI-RN004.)
- VIEW intent-filter + `singleTask` — required for `onValueChanged` to receive the app's own links on Android. The native SDK opens a notification's link with an `ACTION_VIEW` intent; it reaches the RN activity only if that activity's intent-filter matches the link, and the plugin emits `onValueChanged` only from `onNewIntent` (which `singleTask` routes to the running activity). Replace `<your-scheme>` / `<your-host>` with the scheme/host of the deep links the campaigns send (add `android:pathPrefix` if needed; the example app uses `app://www.pushengage.com/trigger`). Skip if the app uses no deep links. The fresh RN template already has `singleTask` and the MAIN/LAUNCHER filter — add only the VIEW filter.

### Step 2e — `android/app/google-services.json`

Place the file at `android/app/google-services.json`. NOT at the project root. NOT at `android/google-services.json`. (RN-AUDIT-06; mirror of KI-A006.)

## Step 3 — iOS native configuration

**Skip this step if the customer is shipping Android-only.**

### Step 3a — `cd ios && pod install` (CRITICAL)

Every `npm install` / `yarn add` that touches `@pushengage/pushengage-react-native` must be followed by:

```bash
cd ios && pod install
```

npm/yarn don't auto-trigger CocoaPods. Skipping → "Pod not found" / missing-module build errors. (RN-BP-09 / KI-RN005.)

The native PushEngage iOS SDK itself is **not a pod**: the plugin's podspec adds its Swift package to the Pods project with React Native's `spm_dependency`, and Xcode downloads it from GitHub on the first build (so that build needs network access). Any Podfile linkage works — RN's default without `use_frameworks!`, static frameworks (which React Native Firebase requires) or dynamic frameworks — so don't change the customer's linkage. Without dynamic frameworks `pod install` prints an `[SPM] WARNING` that static linking "might cause linker errors"; that is React Native's general warning and can be ignored.

If `pod install` fails: `pod repo update && pod install`. If still failing: `pod deintegrate && pod install`.

### Step 3b — `ios/Podfile`

PushEngage needs **no PushEngage-specific line** in the Podfile. The standard RN structure is enough:

```ruby
ENV['RCT_NEW_ARCH_ENABLED'] = '1'   # required for RN 0.78+

# Standard RN Podfile boilerplate (resolve react_native_pods.rb, platform, prepare_react_native_project!, etc.)

target '<YourAppName>' do
  config = use_native_modules!   # autolinks the plugin, which brings the iOS SDK

  use_react_native!(
    :path => config[:reactNativePath],
    :app_path => "#{Pod::Config.instance.installation_root}/.."
  )

  post_install do |installer|
    react_native_post_install(
      installer,
      config[:reactNativePath],
      :mac_catalyst_enabled => false,
    )
  end
end

# Notification Service / Content Extension targets are NOT listed here:
# they link the PushEngageExtension Swift package product in Xcode.
```

**Upgrading from plugin `1.1.0` or older:** delete every `pod 'PushEngage'` and `pod 'PushEngageExtension'` line (and an extension `target` block left empty by that), run `cd ios && pod install`, then add the Swift package to each extension target (`nse-setup.md` step 11). (RN-AUDIT-03.) `post_install` settings that name the `PushEngage` / `PushEngageExtension` pods no longer match any target; remove them.

**Build errors that need a Podfile or build-setting change** — apply only when the customer hits them:

- **`call to consteval function ... is not a constant expression`** (RN 0.78–0.83.4 with Xcode 26.4 or later). The failure is inside React Native's bundled `fmt` 11, with or without PushEngage; RN 0.83.5+ is not affected. Put this at the start of `post_install`, then `pod install` again (a `-DFMT_USE_CONSTEVAL=0` build setting does not work). (KI-RN017.)

  ```ruby
  fmt_base = File.join(installer.sandbox.root, 'fmt', 'include', 'fmt', 'base.h')
  if File.exist?(fmt_base) && File.read(fmt_base).include?('#  define FMT_USE_CONSTEVAL 1')
    File.chmod(0644, fmt_base)
    File.write(fmt_base, File.read(fmt_base).gsub('#  define FMT_USE_CONSTEVAL 1', '#  define FMT_USE_CONSTEVAL 0'))
  end
  ```

- **`Undefined symbols` for `__swift_FORCE_LOAD_$_swiftCompatibility56`** in the app target, with an Objective-C `AppDelegate` and no dynamic frameworks (Xcode 27 with the Metal Toolchain installed): add `$(DEVELOPER_DIR)/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/$(PLATFORM_NAME)` to the app target's **Library Search Paths**. Apps with a Swift `AppDelegate` are not affected. (KI-RN018.)
- **"include of non-modular header inside framework module"** from an Objective-C `AppDelegate`: set **Allow Non-modular Includes In Framework Modules** to `YES` on the **app target**. (KI-RN008.)

### Step 3c — Do NOT add the PushEngage SDK to the app target yourself

The plugin already brings the `PushEngage` product. No PushEngage pod line in the Podfile, and don't add the `pushengage-ios-sdk` Swift package to the app target in Xcode: either one links a second copy or fails to resolve. `import PushEngage` / `@import PushEngage;` in the AppDelegate works without it. (RN-BP-06 / RN-AUDIT-10.)

NSE and NCE targets DO need the package, with only the `PushEngageExtension` product and **Exact Version** `1.3.0` — those targets don't go through RN's plugin resolution. It is a manual Xcode step: `nse-setup.md` / `nce-setup.md`.

### Step 3d — `ios/<YourAppName>/Info.plist`

Required keys (most are added automatically by Xcode when enabling capabilities):

```xml
<key>UIBackgroundModes</key>
<array>
    <string>fetch</string>
    <string>remote-notification</string>
</array>

<key>PushEngage_App_Group_Key</key>
<string>group.<your-app-bundle>.pushengage</string>

<key>PushEngageAutoHandleDeeplinkURL</key>
<false/>

<key>PushEngageInAppEnabled</key>
<false/>
```

- `UIBackgroundModes` — required for silent/data pushes and rich-media downloads.
- `PushEngage_App_Group_Key` — must match the App Group ID enabled on both the main target AND the NSE target. Same value in BOTH `Info.plist` files. Mismatch breaks rich-push analytics (RN-AUDIT-09 / KI-RN007).
- `PushEngageAutoHandleDeeplinkURL` — `<false/>` (default when absent). Must be a Boolean (`<true/>` / `<false/>`); the SDK reads it `as? Bool`, so a `<string>` value is ignored and treated as `false`.
- `PushEngageInAppEnabled` — `<false/>` (default when absent); Boolean only, same as above. Not an In-App Messaging switch: it only chooses whether an http(s) notification URL the SDK opens itself (auto-handle on, or a sponsored notification) loads in an in-app WKWebView (`<true/>`) or Safari (`<false/>`).

## Step 4 — Pin recap

Authoritative pins (cross-check with `version-matrix.md`):

- **npm package:** `@pushengage/pushengage-react-native: ^1.2.0` (requires RN 0.78+; no supported build for older RN).
- **iOS SDK, app target (via the plugin, do not add yourself):** `PushEngage 1.3.0`.
- **iOS SDK, NSE / NCE targets (added in Xcode):** `PushEngageExtension` product of `https://github.com/awesomemotive/pushengage-ios-sdk.git`, Exact Version `1.3.0`.
- **Android library (transitive):** `com.github.awesomemotive:pushengage-android-sdk:1.2.0`.
- **`google-services` plugin:** `4.4.2`.
- **Firebase BOM:** `33.5.1`.

> The JitPack repo (the Android native SDK is JitPack-hosted) and `newArchEnabled=true` / `RCT_NEW_ARCH_ENABLED=1` are still required. Firebase BOM / google-services versions are not driven by this SDK.

## Next

Write the init code (`init-code.md`).
