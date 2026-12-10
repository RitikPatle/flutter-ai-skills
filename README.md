# flutter-ai-skills

Ready-made **project rules and skills** for building Flutter apps with AI coding assistants
(Claude Code, Gemini CLI) — or for any developer who wants a clear playbook. Drop them into a
Flutter project and the assistant follows the same architecture, libraries, testing, release and
security practices every time.

Everything is generic: no app names, no project documents needed. Each skill starts with a
**Look first** step that makes the assistant read *your* project's code to learn its conventions
before it changes anything.

---

## What's inside

```
CLAUDE.md          project rules — read automatically by Claude Code
GEMINI.md          the same rules — read automatically by Gemini CLI
SKILLS.md          the rules as a one-page checklist
.claude/skills/    30 skills, one folder each (index: .claude/skills/README.md)
LICENSE            MIT
```

### The rules in short (`CLAUDE.md` / `GEMINI.md`)

1. Never commit or push unless asked in that turn.
2. Tests come after the feature works.
3. Don't "verify" by running the app — the developer checks on a device.
4. Finish every task with a plain-language summary.
5. Keep the README in step with the code.
6. Strict MVVM: View → ViewModel → UseCase → Repository → DataSource.
7. The same feature folder shape everywhere; one public class per file.
8. Sparse comments — only the "why".
9. Localization and light/dark theming always; no hardcoded text or colours.
10. No new libraries without asking.
11. Lenient data: nullable DTOs, defaults in one place, existing backend data wins.
12. Use the matching skill.
13. Keep changes Shorebird-patchable (Dart-only) where possible.
14. Keep the repository secure (hooks on, no secrets, no editor auto-run config).

### Architecture it follows

```
View (widget) → ViewModel (Cubit) → UseCase → Repository → DataSource
                                      Either<Failure, T>      DTO → Entity

lib/
  core/       network, storage, DI, theme, routing, error, utils
  features/
    <feature>/
      data/          datasources/ models/ repositories/
      domain/        entities/ repositories/ usecases/
      presentation/  pages/ widgets/ view_models/ shimmers/ sheets_n_dialogs/
    shared/          only what 2+ features use
  l10n/       ARB files
```

---

## Skills and the libraries they cover

| Area | Skill | Libraries / tools |
|---|---|---|
| Architecture | `architecture-mvvm` | fpdart, equatable |
| State | `state-management-bloc` | flutter_bloc, bloc_test, equatable |
| DI | `dependency-injection` | get_it, injectable, injectable_generator, build_runner |
| Networking | `networking-api` | dio, alice, alice_dio, connectivity_plus, xml, http_mock_adapter |
| Storage | `local-storage` | shared_preferences, sqflite, path |
| Backend | `api-contract-alignment` | — (DTO/API alignment practice) |
| Navigation | `routing-deep-links` | Navigator named routes, Android App Links |
| Firebase | `firebase-core-analytics-crashlytics` | firebase_core, firebase_analytics, firebase_crashlytics, FlutterFire CLI |
| Firebase | `remote-config` | firebase_remote_config |
| Firebase | `push-notifications` | firebase_messaging, flutter_local_notifications |
| UI | `localization-theming` | flutter_localizations, intl, gen-l10n |
| UI | `ui-layout-widgets` | flutter_svg, shimmer, lottie, flutter_widget_from_html_core, html |
| UI | `accessibility-inclusion` | Flutter semantics |
| UI | `animations-performance` | Flutter animations, TickerMode, isolates |
| Media | `images-video-webview` | cached_network_image, flutter_avif, video_player, chewie, webview_flutter |
| Onboarding | `app-tour` | showcaseview |
| Platform | `links-sharing-device-info` | url_launcher, share_plus, package_info_plus, device_info_plus, uuid |
| Screens | `splash-launch-gate`, `onboarding`, `app-shell-navigation`, `search`, `settings-screen` | lottie, remote config, preferences |
| Build | `flavors-environments` | Gradle product flavors, Xcode schemes, `--dart-define` |
| Native | `android-native` | Kotlin MainActivity, Android 12+ splash, Gradle |
| Native | `ios-native` | Swift AppDelegate, alternate icons, CocoaPods |
| Release | `shorebird-release` | Shorebird CLI, release builds |
| Process | `git-branches-workflow` | git, GitHub Actions |
| Security | `security` | gitleaks, Semgrep, git hooks |
| Quality | `testing` | flutter_test, mocktail, bloc_test, http_mock_adapter |
| Quality | `code-quality-review` | flutter_lints, Semgrep |

---

## Use it in your project

1. Copy into your Flutter project's root:

   ```bash
   git clone https://github.com/RitikPatle/flutter-ai-skills.git
   cp -R flutter-ai-skills/.claude flutter-ai-skills/CLAUDE.md \
         flutter-ai-skills/GEMINI.md flutter-ai-skills/SKILLS.md /path/to/your/project/
   ```

2. **Claude Code** picks up `CLAUDE.md` and the skills in `.claude/skills/` automatically and loads
   a skill when the task matches its description. **Gemini CLI** reads `GEMINI.md`, which points it
   to the same skills folder.
3. Adjust the rules to your team (branch names, whether you use Shorebird, which languages you
   support). Skills don't need editing — their "Look first" step adapts to your code.
4. Keep these files on your development branch only (see the branch-scope note in `CLAUDE.md`).

### Protect the repository too

Pair this with
[flutter-security-wfx-loot-local-prevention](https://github.com/RitikPatle/flutter-security-wfx-loot-local-prevention):
git hooks, Semgrep rules and a GitHub workflow that block the "wfx-loot" repository-poisoning attack,
installed with one command. Its `GUARD_DEV_ONLY_PATHS` setting can also keep these AI files off
your release branches automatically.

---

## Contributing your own skill

Create `.claude/skills/<name>/SKILL.md`:

```markdown
---
name: <name>            # same as the folder
description: What it covers, and "Use when …" — this is how the assistant decides to load it.
---

# Title

## Look first
Where to look in the project to learn its conventions.

## Rules
…
```

Keep it generic (no app names or project documents), short, and end it with the author line.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](LICENSE).
