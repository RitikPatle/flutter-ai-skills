---
name: onboarding
description: A first-time user flow — choosing a language, swipeable intro slides with a page indicator and a Get Started button, remembering completion, never returning to it with Back, and handing over to the main app and a first-run tour. Use when building or changing the first-launch experience, intro slides, or language selection.
---

# Onboarding

## Look first

Find the onboarding pages, the locale Cubit, the preferences flag that marks onboarding done, and
where the splash decides between onboarding and the main app.

## Flow

`Splash → language picker → intro slides → main shell → first-run tour`

1. **Language picker** — one card per language, each name written in its own script. Selecting
   switches the app language immediately and saves it; **Continue** moves on.
2. **Intro slides** — `PageView` + page indicator; Skip / Next; the last slide shows
   **Get Started**.
3. Saving the language (or an explicit "onboarding done" flag) makes the splash send returning
   users straight to the main app.
4. The main shell runs the first-run tour once.

## Rules

- Every move uses `pushReplacementNamed` — Back must never return to onboarding.
- Text from localizations; slides work in every language and in landscape on tablets.
- Reuse existing images or draw in code; new image files are new assets.
- No ViewModel needed if the pages only use the app-wide locale Cubit and a preference flag;
  add one if onboarding gains real logic.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
