---
name: shorebird-release
description: Shipping the app — keeping every change Shorebird-patchable (reuse icons, assets and fonts; avoid native, asset and plugin changes), Shorebird store releases and over-the-air Dart patches (staging track → preview → promote, rollback), release APK/AAB/IPA builds, versioning, signing, tagging and the release checklist. Use for any release or patch, before adding an asset/font/icon/native file/plugin, or to decide whether a change needs a store release.
---

# Shorebird and releases

## Part 1 — Keep changes patchable

A Shorebird patch replaces **Dart code only**. Pick the first option that works:

1. Pure Dart under `lib/` (widgets, ViewModels, theme, ARB text, remote-config defaults).
2. Server-driven: remote config or the backend.
3. Reuse what's bundled: Material `Icons.*` → `CupertinoIcons.*` → existing SVGs/images → existing
   fonts and animations. Draw new visuals in code (`CustomPainter`).
4. Otherwise — new asset or font, native file, plugin with native code, version bump — **say up
   front that it needs a store release**, and again in the summary.

| Patchable | Needs a store release |
|---|---|
| Anything in `lib/`, ARB text, remote-config defaults | `android/`, `ios/`, Gradle, manifest, plist, permissions |
| Any Material/Cupertino icon (if releases use `--no-tree-shake-icons`) | New/changed files in `assets/`, fonts, launcher icons, native splash |
| Pure-Dart package changes | Plugins with native code, Firebase native config, version number |

## Part 2 — Shorebird commands

`shorebird init` creates `shorebird.yaml` with one app id per flavor (`flavors:`); commit it and
`pubspec.lock`.

```bash
# Store release (patchable). Same flags must be used for every patch to it.
shorebird release android --flavor <f> -t lib/main_<f>.dart \
  --flutter-version=<project flutter version> --dart-define=<KEY>=<value> --no-tree-shake-icons
shorebird release ios     --flavor <f> -t lib/main_<f>.dart  …same flags…

# Patch: staging track → preview on a phone → promote
shorebird patch android --flavor <f> -t lib/main_<f>.dart --release-version=<version> \
  --dart-define=<KEY>=<value> --no-tree-shake-icons --track staging
shorebird preview --flavor <f> --release-version <version> --track staging
shorebird patches promote  --flavor <f> --release-version <version> --patch-number <n>
shorebird patches rollback --flavor <f> --release-version <version> --patch-number <n>
shorebird releases list --flavor <f>
```

Rules:

- A patch uses exactly its release's flavor, `-t`, `--dart-define` values and
  `--no-tree-shake-icons` (keeps the full icon fonts so any icon can be used in a patch).
- Build patches from the release's tagged commit plus the fix.
- Never `--allow-native-diffs` / `--allow-asset-diffs`.
- Only `shorebird release` builds receive patches; plain `flutter build` output never does.
- Users get a patch on the launch **after** it downloads.
- Security: patch signing on; one login per person with the lowest role; CI uses an organization
  service-account token stored as a secret; roll back immediately if something breaks.

## Part 3 — Release builds

- Version `x.y.z+build` in `pubspec.yaml`; bump for every store release (build number always grows).
- Tester APK (not patchable): `flutter build apk --flavor <f> -t lib/main_<f>.dart --release`
  → `build/app/outputs/flutter-apk/app-<f>-release.apk`.
- Android signing from a git-ignored `key.properties`; iOS from Xcode profiles.
- iOS: after every release build, upload **all** dSYMs from the archive to the flavor's
  Crashlytics app (see `ios-native`), or crash reports show "Missing dSYM".
- Checklist: analyze + tests + static checks clean → version bumped → dart-defines correct →
  `shorebird release` per platform → upload → tag `release/<flavor>/<version>` → check on a real
  phone (both themes, all languages, cold start, notification tap).

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
