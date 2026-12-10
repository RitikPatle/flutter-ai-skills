# Flutter skills

Reusable guides for building Flutter apps with MVVM, flutter_bloc and clean layers. An AI coding
assistant (or a person) picks the skill that matches the task. Each `SKILL.md` stands on its own:
a short description at the top (used to decide when it applies), a **Look first** step to find the
project's own conventions in the code, then the rules. No other documents are needed.

## Foundations

| Skill | Covers |
|---|---|
| `architecture-mvvm` | Layers, feature folders, what may import what, Either/Failure, nullable DTOs |
| `state-management-bloc` | Cubits/ViewModels, equatable states, providing Cubits, bloc_test |
| `dependency-injection` | get_it, injectable, build_runner |
| `networking-api` | dio, app vs external client, alice, connectivity_plus, xml, http_mock_adapter |
| `local-storage` | shared_preferences, sqflite, path, caching |
| `api-contract-alignment` | Matching DTOs to real API data, mock = real shape, backend change requests |
| `routing-deep-links` | Named routes, pushed pages, one link handler for every kind of link |

## Firebase

| Skill | Covers |
|---|---|
| `firebase-core-analytics-crashlytics` | firebase_core per flavor, analytics, crashlytics |
| `remote-config` | firebase_remote_config keys, defaults, realtime updates |
| `push-notifications` | firebase_messaging, flutter_local_notifications, tap routing |

## UI and experience

| Skill | Covers |
|---|---|
| `localization-theming` | ARB/intl text, runtime language switch, colours, light/dark, fonts |
| `ui-layout-widgets` | Layouts, overflow fixes, icons, flutter_svg, shimmer, lottie, HTML content |
| `accessibility-inclusion` | Semantics, tap targets, contrast, reduced motion, low-end devices |
| `animations-performance` | Motion, TickerMode, jank, memory, isolates |
| `images-video-webview` | cached_network_image, flutter_avif, video_player, chewie, webview_flutter |
| `app-tour` | First-run tour with showcaseview |
| `links-sharing-device-info` | url_launcher, share_plus, package_info_plus, device_info_plus, uuid, platform channels |

## Common screens

| Skill | Covers |
|---|---|
| `splash-launch-gate` | One launch screen, splash page, maintenance / forced / optional update |
| `onboarding` | Language picker, intro slides, hand-over to the app |
| `app-shell-navigation` | Tabs, floating nav bar, action menu, offline gate, exit dialog |
| `search` | Debounced search, filter chips, stale results |
| `settings-screen` | Theme/language toggles, static pages, app-icon picker |

## Platforms, release and process

| Skill | Covers |
|---|---|
| `flavors-environments` | development / staging / production, entry points, dart-defines |
| `android-native` | MainActivity, splash theme, platform channels, Gradle, signing |
| `ios-native` | AppDelegate, alternate icons, quick actions, schemes, Firebase per flavor, push |
| `shorebird-release` | Patchable changes, Shorebird releases and patches, release builds |
| `git-branches-workflow` | Branches, promotion, what never leaves development, commit rules |
| `security` | App security plus git hooks, payload guards, secret and code scanning |
| `testing` | flutter_test, mocktail, bloc_test, http_mock_adapter, release checks |
| `code-quality-review` | Naming, widgets, async, Dart 3, comments, lints, review process |

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../LICENSE).
