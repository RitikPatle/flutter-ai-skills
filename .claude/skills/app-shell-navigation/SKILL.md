---
name: app-shell-navigation
description: The main app shell — tabs in an IndexedStack behind a bottom or floating nav bar, pausing hidden tabs, a floating action menu with labelled actions over a blurred backdrop, an offline gate, a back-to-exit confirmation, a language-change toast, and app-wide elements (sticky ads, launch popups, floating players). Use when changing the nav bar, the action menu, tab behaviour, exit flow, or anything every main screen shares.
---

# App shell and navigation

## Look first

Find the shell page/scaffold, its ViewModel, the nav bar and FAB widgets, and what the app root
already mounts above every route.

## Tabs

- `IndexedStack` keeps tab state; wrap each tab in `TickerMode(enabled: isActive)` so hidden tabs
  stop animating and playing.
- Nav items use existing icons (active/inactive) and localized labels.

## Floating nav bar

- Expose its height (`extentOf(context, isShrunk:)`) and animation duration/curve as statics;
  content and the FAB position themselves from those, plus a small gap (8 px), on every device and
  system-navigation mode.
- Shrinking on scroll: animate padding/size together and keep labels from overflowing
  (`FittedBox(scaleDown)`, clipped size animation).
- A wider pill behind the selected item reads better than a tight one.

## Floating action menu

- Opens an overlay with a blurred backdrop and labelled actions; the close (X) button sits exactly
  where the open button was (measure the button's rect).
- Each whole row is tappable (`MergeSemantics` + button semantics + opaque hit area).
- Report open/closed (`onExpandedChanged`) so app-wide floating elements can hide underneath.
- Actions for disabled features (by remote config) are hidden, not greyed out.

## Shared behaviour

- **Offline:** an app-wide connectivity Cubit drives an offline gate or dialog.
- **Back on the first tab:** an exit-confirmation dialog.
- **Language change:** a short toast confirms it.
- App-wide elements (sticky banner, launch popup, floating player) live here or at the app root —
  and pause during the first-run tour.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
