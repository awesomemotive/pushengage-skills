# Install — Flutter SDK + Native Prerequisites

Install the Flutter plugin and configure native Android + iOS prerequisites. **Authoritative against `version-matrix.md`.** When this file's pins disagree with the public PushEngage Flutter setup doc, this file (and `version-matrix.md`) win.

## Step 1 — `pubspec.yaml`

**Check these floors before adding `^1.2.0`:**

| Floor | How to check | If not met |
|---|---|---|
| Flutter SDK `>=3.22.2` (Dart `>=3.4.3`) | `flutter --version`; also any `.fvmrc` / `environment.flutter` pin in `pubspec.yaml` | `flutter pub get` fails version solving on the Dart SDK constraint ("requires SDK version >=3.4.3") (KI-F015 / FLUTTER-AUDIT-16). Every published plugin version (`0.0.1`–`1.2.0`) requires Dart `>=3.4.3`, which ships with Flutter `3.22.2`, so pinning an older plugin doesn't help — upgrading Flutter is the only path. That is the customer's decision — ask; don't upgrade it yourself. |
| **iOS builds:** Flutter `3.41`+ with Swift Package Manager on | `flutter --version`; `flutter config --list` → `enable-swift-package-manager` (unset means the default: on from `3.44`, off before) | `pod install` stops with "supports iOS through Swift Package Manager only" (KI-F017 / FLUTTER-AUDIT-18). On `3.41`–`3.43` turn it on (Step 3a). Below `3.41`, ask the customer whether to upgrade Flutter. |
| iOS deployment target `15.0` | `Runner` **Minimum Deployments**; `platform :ios` in `ios/Podfile` if there is one | The iOS build fails (KI-F013 / FLUTTER-AUDIT-15). See Step 3b. |

Fallbacks, both as **exact** pins (a caret resolves to `1.2.0`; FLUTTER-BP-10):

- **Ships iOS but can't move to Flutter `3.41`+ yet:** `pushengage_flutter_sdk: 1.1.0`. It uses CocoaPods, so the NSE/NCE Podfile blocks need the `PushEngageExtension` pod at `1.1.0`, and `cd ios && pod install` runs after every `flutter pub get`. It gets no further native iOS fixes.
- **Must support iOS 12–14:** `pushengage_flutter_sdk: 1.0.0`, with the `PushEngageExtension` pod at `1.0.0`. In-App Messaging is unavailable there.

An Android-only app needs neither; `^1.2.0` works from Flutter `3.22.2`.

Add (or update) the dependency:

```yaml
dependencies:
  pushengage_flutter_sdk: ^1.2.0
```

Then:

```bash
flutter pub get
```

> ⚠️ **Use `^1.2.0`** — the current published version (see `version-matrix.md`). Older pins like `^0.0.1` (seen in some earlier setup guides) are missing most of the modern API (`requestNotificationPermission`, `subscribe`, `unsubscribe`, `addSubscriberAttributes`, segments, triggers, etc.), so an app on `^0.0.1` hits "no such method" runtime errors. (FLUTTER-AUDIT-01 / KI-F001.)

If the customer already has `pushengage_flutter_sdk: ^0.0.1` (or any pre-`1.0.0`) pinned, bump it:

```yaml
dependencies:
  pushengage_flutter_sdk: ^1.2.0   # bumped from ^0.0.1 — see KI-F001
```

Then `flutter pub upgrade pushengage_flutter_sdk`.

## Step 2 — Android native configuration

**Skip this step if the customer is shipping iOS-only.**

### Step 2a — `android/settings.gradle` (modern declarative plugins block)

Ensure the Google Services plugin is declared:

```groovy
plugins {
    id "dev.flutter.flutter-plugin-loader" version "1.0.0"
    id "com.android.application" version "8.1.4" apply false
    id "org.jetbrains.kotlin.android" version "1.9.10" apply false
    id "com.google.gms.google-services" version "4.4.2" apply false
}
```

If the customer's `settings.gradle` uses the legacy `buildscript`-style classpath instead of the plugins block, fall back to the legacy form (see `../pushengage-android/install.md` Groovy DSL section). Don't force-migrate to the new style.

### Step 2b — JitPack repository (required)

PushEngage's native Android SDK is on JitPack, not Maven Central, so the app **must** list JitPack as a repository. Without it the Android build fails with `Could not find com.github.awesomemotive:pushengage-android-sdk:1.2.0`. (The plugin's own `android/build.gradle` declares JitPack in an `allprojects` block, but that block lives in the plugin's subproject and does not reach the app's dependency resolution — don't rely on it. The plugin README makes this step required.)

Add it to the `allprojects` block in `android/build.gradle.kts` (Kotlin DSL — what current Flutter templates generate):

```kotlin
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

or, in an older Groovy project, `android/build.gradle`:

```groovy
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }   // REQUIRED for native PushEngage Android SDK
    }
}
```

If the project declares repositories centrally in `android/settings.gradle(.kts)` under `dependencyResolutionManagement` (especially with `FAIL_ON_PROJECT_REPOS`), project-level repos are ignored — add the same `maven` line to the `dependencyResolutionManagement { repositories { ... } }` block there instead.

### Step 2c — `android/app/build.gradle` (app-level)

Apply the Google Services plugin in the plugins block:

```groovy
plugins {
    id "com.android.application"
    id "kotlin-android"
    id "com.google.gms.google-services"   // REQUIRED
    id "dev.flutter.flutter-gradle-plugin"
}
```

Add Firebase BOM + Messaging in the dependencies block. Firebase is NOT transitively pulled by the Flutter plugin — the customer adds it:

```groovy
dependencies {
    implementation platform('com.google.firebase:firebase-bom:33.5.1')
    implementation 'com.google.firebase:firebase-messaging'
}
```

> These pins (`google-services:4.4.2`, `firebase-bom:33.5.1`) match the native Android spoke for consistency. The Flutter SDK example app pins `4.4.0` and `33.1.2` — both work, but use these values for new integrations.

### Step 2d — `android/app/src/main/AndroidManifest.xml`

Declare two permissions above the `<application>` element:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>

    <application
        android:name="${applicationName}"
        ...>
        ...
    </application>
</manifest>
```

- `INTERNET` — required for the SDK's HTTP calls (typically already present in greenfield projects).
- `POST_NOTIFICATIONS` — declare explicitly for Android 13+ (API 33+). The transitive native SDK already declares it in its library manifest and manifest merger propagates it, so this entry is belt-and-braces (documents intent; protects against `tools:node="remove"` / merger edge cases), not load-bearing. (FLUTTER-AUDIT-05 / KI-F004; mirror of KI-A001.)

The transitive native PushEngage Android SDK's library manifest contributes the PushEngage notification-handler activity (`com.pushengage.pushengage.notificationhandling.PENotificationHandlerActivity`) through manifest merging — the customer does NOT need to add that activity manually. (The Flutter plugin's own manifest is empty.)

### Step 2e — `android/app/google-services.json`

Place the `google-services.json` file (downloaded in `firebase-setup.md`) at `android/app/google-services.json`. NOT at the project root. NOT at `android/google-services.json`. (FLUTTER-AUDIT-06; mirror of KI-A006.)

## Step 3 — iOS native configuration

**Skip this step if the customer is shipping Android-only.**

From `1.2.0` the plugin supports iOS through **Swift Package Manager only**. There is no PushEngage pod to add and no `pod install` step for PushEngage.

### Step 3a — Turn on Swift Package Manager (CRITICAL)

It is on by default from Flutter `3.44`. On Flutter `3.41`–`3.43`, or if it was turned off:

```bash
flutter config --enable-swift-package-manager
```

This is a machine-wide Flutter setting, so tell the customer you are changing it, and that CI machines and teammates need it too. Flutter keeps using CocoaPods for any other plugin that still needs it. (FLUTTER-BP-14 / KI-F017.)

### Step 3b — Deployment target 15.0

Set the `Runner` target to iOS 15.0: open `ios/Runner.xcworkspace` → **Runner** target → **General** → **Minimum Deployments** → **15.0** (this is `IPHONEOS_DEPLOYMENT_TARGET` in `project.pbxproj`; Flutter templates default lower). Anything lower fails the iOS build (KI-F013 / FLUTTER-AUDIT-15).

If the project has an `ios/Podfile` (other plugins use CocoaPods), set its platform line too:

```ruby
platform :ios, '15.0'
```

Don't create a Podfile for PushEngage. A Podfile without PushEngage lines is fine; leave the rest of it alone.

### Step 3c — Remove PushEngage pods, then let Flutter update the project

If `ios/Podfile` has any `pod 'PushEngage'` or `pod 'PushEngageExtension'` line, in **any** target block, delete it. If that leaves an NSE/NCE target block empty, delete the block. Keeping a pod next to the Swift package links two copies of the same modules (KI-012 / FLUTTER-AUDIT-04 / FLUTTER-AUDIT-10).

Then run this once from the project root, so Flutter adds the plugin's Swift packages to the Xcode project:

```bash
flutter build ios --config-only --debug --no-codesign
```

`--config-only` updates the project without compiling. Don't run a full build yet if the app already has an NSE or NCE: with its pod gone, it fails with `No such module 'PushEngageExtension'` until the package is linked (`nse-setup.md` step 9).

Do this before opening Xcode: until Flutter has done it, Xcode reports `No such module 'PushEngage'` (FLUTTER-BP-09 / KI-F005). Expect changes to `ios/Runner.xcodeproj` from Flutter itself; they belong in the commit.

`Runner` gets the `PushEngage` product through the plugin. Don't add the `pushengage-ios-sdk` package to `Runner` yourself (FLUTTER-BP-06). NSE and NCE targets are not managed by Flutter, so they need the `PushEngageExtension` product added in Xcode — see `nse-setup.md` and `nce-setup.md`.

### Step 3d — `ios/Runner/Info.plist`

Add these keys (most are added automatically by Xcode when enabling Push Notifications + Background Modes capabilities; verify they're present):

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

- `UIBackgroundModes` — required for silent / data pushes and background image downloads.
- `PushEngage_App_Group_Key` — must match the App Group ID enabled on both the main target and the NSE target (see `nse-setup.md`). Mismatch breaks rich-push analytics (FLUTTER-AUDIT-09 / KI-F007).
- `PushEngageAutoHandleDeeplinkURL` — `<false/>` (default). Set to `<true/>` only if you want the SDK to open http(s) URLs from notifications itself; the `deepLinkStream` event for that tap then has a null `deepLink`. Both keys are read as Booleans — a `<string>YES</string>` is ignored.
- `PushEngageInAppEnabled` — `<false/>` (default). Only matters when the SDK opens a URL itself (`PushEngageAutoHandleDeeplinkURL` = `<true/>`, or a sponsored notification): `<true/>` opens it in an in-app WKWebView, `<false/>` in Safari. Unrelated to In-App Messaging.

## Step 4 — Pin recap

Authoritative pins (cross-check with `version-matrix.md`):

- **Flutter plugin:** `pushengage_flutter_sdk: ^1.2.0` (iOS builds: Flutter `3.41`+ with Swift Package Manager on)
- **iOS SDK in `Runner` (transitive, do not add):** `PushEngage` `1.3.0` (requires Runner Minimum Deployments 15.0)
- **iOS SDK in NSE / NCE targets (added in Xcode):** `PushEngageExtension`, Exact Version `1.3.0`
- **PushEngage pods:** none
- **Android library (transitive):** `com.github.awesomemotive:pushengage-android-sdk:1.2.0` (from JitPack — the app must list `https://jitpack.io`, Step 2b)
- **`google-services` plugin:** `4.4.2`
- **Firebase BOM:** `33.5.1`

## Next

Write the init code (`init-code.md`).
