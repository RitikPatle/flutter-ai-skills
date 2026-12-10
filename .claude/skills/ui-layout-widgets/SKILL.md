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

## HTML content (flutter_widget_from_html_core, html)

- Clean first with `package:html`: detect real HTML, remove `<script>`, upgrade `http://` media,
  split into paragraphs if you insert things between them.
- Render with `HtmlWidget`; use `customWidgetBuilder` to swap embeds (videos) for native players
  and to insert inline content (e.g. ads) between paragraphs.
- Links inside HTML go through the app's link handler.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
