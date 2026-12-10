---
name: ios-native
description: The iOS side of a Flutter app — AppDelegate/SceneDelegate (plugin registration, platform channels, alternate app icons, Home Screen quick actions), Xcode schemes and build settings per flavor, per-flavor Firebase config copied by a build phase, push notification capabilities, the launch screen, CocoaPods, signing and building an IPA. Use when touching anything under ios/, an iPhone-only issue, adding a flavor or Firebase project, or an iOS build failure.
---

# iOS native

Anything here ships only with a **store release**. Look for a Dart-only fix first.

## Look first

`ios/Runner/AppDelegate.swift`, `SceneDelegate.swift`, `Info.plist`, `Runner.entitlements`,
`Assets.xcassets`, the schemes in Xcode, and `ios/Podfile`.

## AppDelegate / SceneDelegate

- Keep `GeneratedPluginRegistrant.register(...)` where Flutter's template puts it (with the
  implicit engine: `didInitializeImplicitFlutterEngine`).
- **Platform channels:** `FlutterMethodChannel` with the same name and methods as Android.
- **Alternate app icons:** add an extra `.appiconset`, list it as an alternate icon, switch with
  `UIApplication.shared.setAlternateIconName(name)` (`nil` = primary). Check
  `supportsAlternateIcons` first and return typed errors.
- **Quick actions** (long-press on the app icon): publish a `UIApplicationShortcutItem`; handle it
  in `SceneDelegate` for both running and cold-launch cases and forward to Dart.

## Flavors

- One scheme + build configuration per flavor, each with its own `PRODUCT_BUNDLE_IDENTIFIER` and a
  display-name build setting used by `CFBundleDisplayName`.
- Firebase: keep one `GoogleService-Info.plist` per flavor in a folder (git-ignored) and copy the
  right one into `Runner/` with a **Run Script build phase** that switches on `$CONFIGURATION`.
- Build with the same pair as Android: `--flavor <f> -t lib/main_<f>.dart`.

## Push notifications

Push Notifications capability (`aps-environment` in entitlements), `remote-notification` in
`UIBackgroundModes`, and the APNs key uploaded to **each** flavor's Firebase project.

## Launch screen

`LaunchScreen.storyboard` with a colour set (light/dark), no logo. It follows the **system**
appearance; the Flutter splash then applies the in-app theme.

## Builds

- After plugin changes: `cd ios && pod install`; respect the Podfile's minimum iOS version.
- Signing: distribution certificate + provisioning profile per bundle id.
- IPA → `build/ios/ipa/`; upload with Transporter or Xcode Organizer.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
