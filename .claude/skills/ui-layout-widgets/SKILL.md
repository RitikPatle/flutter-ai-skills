---
name: ui-layout-widgets
description: Building and fixing screens — Row/Column-first layouts, fixing overflow and unbounded-size errors, matching a screenshot or design, safe areas and floating bars, choosing icons (Material, Cupertino, flutter_svg) without new assets, loading skeletons with shimmer, lottie animations, and rendering HTML content with flutter_widget_from_html_core and html. Use for any UI build, layout bug, overflow, icon choice, skeleton, or HTML rendering.
---

# UI layout and widgets

## Look first

Find shared widgets (cards, error/empty widgets, skeleton helpers, image widget) and the asset
constants class before building anything new.

## Layout

- Start with `Row`/`Column` + `Expanded`/`Flexible`/`Spacer`; fixed sizes and `Stack` positioning
  only when the design truly needs them.
- **"RenderFlex overflowed":** make the child flexible, use `FittedBox(fit: BoxFit.scaleDown)` for
  short labels, or `ClipRect` while a size animates. Never paper over it with a bigger fixed size.
- **"Unbounded height/width":** a scrollable or `Expanded` inside an unbounded axis — give it a
  bounded parent (or `shrinkWrap` for short lists).
- System bars: `SafeArea` or `MediaQuery.paddingOf(context)`. Floating bars: give them a static
  helper that returns their height, and position content from it — never a guessed number.

## Matching a design or screenshot

Measure, then map to theme values (palette colours, text styles, a 4/8 px spacing grid). Check
light, dark, every language, and a small phone before calling it done.

## Icons and images

1. Material `Icons.*` (rounded variants look modern), 2. `CupertinoIcons.*`, 3. existing SVGs via
`flutter_svg` with asset-path constants. Draw small illustrations with `CustomPainter`. A new
asset file needs a store release if the app uses over-the-air patches.

## Loading, empty and error

- Skeletons in each feature's `shimmers/`; one shared shimmer animation per skeleton (not one per
  box); still shapes when the OS asks for reduced motion.
- Error widget with a retry callback and localized text; a real empty state, not a blank screen.
- `lottie` for designed animations (e.g. a splash); keep files small.

## One failing part never breaks the page

A page is made of sections (a header, a list, related items, an ad, a ticker). Each one loads,
fails and recovers **on its own**. One missing value or failed call must never turn the whole page
into an error screen, a red screen or a null crash.

- **Give each independently loaded section its own state**: its own Cubit or its own state field,
  with its own loading / loaded / unavailable cases. The page combines them; it never waits for all
  of them or fails when one fails.
- **Choose what a failed section shows, per section:**
  - It has a useful fallback from what the page already knows → show that (e.g. a profile header
    falls back to the name and first-letter avatar the page was opened with).
  - It is the page's main content → show an inline error with Retry *inside that section*; the rest
    of the page stays usable.
  - It is optional extra (stats, related items, an ad, a badge) → hide it. No empty box, no
    "0" for an unknown count.
- **Every field is optional in the UI.** Draw a line, chip, count or image only when its value
  exists and is valid (`if (x case final value?)`); fall back to an initial, an icon or nothing.
  Never `!` a value that came from the network.
- **Images always have a fallback** (`errorFallback` / initials / icon), never a broken-image box
  on a profile or tile.
- **Pull-to-refresh reloads every section**, and a section that already has data keeps showing it
  if the refresh fails.
- **Test it:** for each section, a widget test where only that section's call fails, asserting the
  other sections still render and `tester.takeException()` is null.

## HTML content (flutter_widget_from_html_core, html)

- Clean first with `package:html`: detect real HTML, remove `<script>`, upgrade `http://` media,
  split into paragraphs if you insert things between them.
- Render with `HtmlWidget`; use `customWidgetBuilder` to swap embeds (videos) for native players
  and to insert inline content (e.g. ads) between paragraphs.
- Links inside HTML go through the app's link handler.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
