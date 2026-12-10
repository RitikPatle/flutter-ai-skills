# Project Rules — Checklist

Quick-reference version of [CLAUDE.md](CLAUDE.md) and [GEMINI.md](GEMINI.md) (same rules; keep all
three in sync).

> **Branch scope**: `CLAUDE.md`, `GEMINI.md`, `SKILLS.md`, `.claude/` and `.gemini/` stay on
> development branches — never on `staging`, `production` or `main`.

- [ ] **Git**: never commit or push unless asked in that turn; no AI co-author trailers.
- [ ] **Tests**: after the feature/fix works; regression tests fail without the fix.
- [ ] **No self-verify by running the app**: report what was done; the user checks on a device.
- [ ] **Plain-language summary** at the end, including whether it's patchable.
- [ ] **README stays current** when files move or the architecture changes.
- [ ] **Strict MVVM**: View → ViewModel → UseCase → Repository → DataSource; no IO in widgets.
- [ ] **Folder shape**: `data/ domain/ presentation/{pages,widgets,view_models,shimmers,
      sheets_n_dialogs}`; one public class per file; `shared/` only for 2+ features.
- [ ] **Comments**: only the non-obvious "why".
- [ ] **Localization + theming**: no hardcoded text or colours; works in light and dark.
- [ ] **No unnecessary libraries**: ask first, recommend one.
- [ ] **Lenient data**: nullable DTOs, defaults in `toEntity()`, existing backend data wins.
- [ ] **Skills**: open the matching skill and do its "Look first" step.
- [ ] **Patchable**: Dart-only where possible; flag anything that needs a store release.
- [ ] **Security**: hooks active, no `--no-verify`, no secrets or `.vscode/` in git.

---
Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the MIT License
(see `LICENSE`).
