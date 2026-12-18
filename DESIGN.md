---
name: pin
description: Equal-width columns across groups, sharp corners and mild borders in light and dark.
colors:
  bg: "light-dark(#ffffff, #21252b)"
  panel: "light-dark(#ffffff, #272b32)"
  strip: "light-dark(#f2f3f6, #2d3139)"
  hover: "light-dark(#0b0d140a, #c0caf510)"
  border: "light-dark(#0b0d141a, #c0caf521)"
  border-strong: "light-dark(#0b0d1438, #c0caf53d)"
  text: "light-dark(#0b0d14, #e4e8f7)"
  text-2: "light-dark(#454c5e, #adb5d2)"
  text-3: "light-dark(#5c6376, #9ea5c1)"
  down: "light-dark(#b91c1c, #f98383)"
  accent: "light-dark(#b45309, #fbbf24)"
  accent-wash: "light-dark(#b4530912, #fbbf241a)"
  accent-line: "light-dark(#b4530980, #fbbf2466)"
  icon-halo: "light-dark(#0b0d1499, #e4e8f799)"
# One scale on every device. px equivalents are in Typography.
typography:
  title:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.4
  name:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 500
    lineHeight: 1.4
  description:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.4
  control:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.1em"
  legend:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "0.1em"
  count:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.4
    fontFeature: "'tnum'"
  figure:
    fontFamily: "'IBM Plex Sans Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.2
    fontFeature: "'tnum'"
rounded:
  none: "0px"
spacing:
  "2": "0.125rem"
  "4": "0.25rem"
  "6": "0.375rem"
  "8": "0.5rem"
  "10": "0.625rem"
  "12": "0.75rem"
  "16": "1rem"
  "20": "1.25rem"
  "24": "1.5rem"
  gutter: "clamp(1rem, 2vw, 1.5rem)"
  group-gap: "1.25rem"
  tile-gutter: "0.5rem"
  cell-padding: "0.5rem 0.75rem"
  cell-padding-compact: "0.375rem 0.625rem"
  cell-gap: "0.75rem"
  cell-gap-compact: "0.5rem"
  cell-min: "14rem"
  cell-min-compact: "11.875rem"
  readout-width: "5.25rem"
  readout-width-compact: "4.75rem"
  readout-inline: "0.625rem"
  readout-inline-compact: "0.5rem"
# Pointer defaults; touch raises the control tokens to 44px, as Layout describes.
components:
  bar:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.text}"
    typography: "{typography.title}"
    padding: "calc(var(--bar-padding) + env(safe-area-inset-top)) var(--gutter-end) var(--bar-padding) var(--gutter-start)"
  filter:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: "var(--control-height)"
    padding: "0 0.125rem 0 0.625rem"
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.text-2}"
    rounded: "{rounded.none}"
    size: "var(--control-height)"
  icon-button-hover:
    backgroundColor: "{colors.hover}"
    textColor: "{colors.text}"
  button:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: "var(--control-height)"
    padding: "0 0.75rem"
  button-hover:
    backgroundColor: "{colors.hover}"
  segment:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text-2}"
    typography: "{typography.control}"
    rounded: "{rounded.none}"
    height: "auto"
  segment-hover:
    backgroundColor: "{colors.hover}"
  segment-selected:
    backgroundColor: "{colors.accent-wash}"
    textColor: "{colors.text}"
  group-header:
    backgroundColor: "{colors.strip}"
    textColor: "{colors.text-2}"
    typography: "{typography.label}"
    padding: "0.25rem 0.75rem 0.25rem 0.5rem"
  cell:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    typography: "{typography.name}"
    rounded: "{rounded.none}"
    height: "44px"
    padding: "{spacing.cell-padding}"
  cell-compact:
    padding: "{spacing.cell-padding-compact}"
  cell-hover:
    backgroundColor: "{colors.hover}"
  cell-top:
    backgroundColor: "{colors.accent-wash}"
  enter-hint:
    textColor: "{colors.accent}"
    rounded: "{rounded.none}"
    padding: "0.125rem 0.25rem"
  tag:
    textColor: "{colors.text-2}"
    typography: "{typography.count}"
    rounded: "{rounded.none}"
    padding: "0 0.25rem"
  readout:
    textColor: "{colors.text-2}"
    typography: "{typography.count}"
    rounded: "{rounded.none}"
    padding: "0 0.625rem"
    width: "{spacing.readout-width}"
  readout-figure:
    textColor: "{colors.text}"
    typography: "{typography.figure}"
  readout-down:
    textColor: "{colors.down}"
  monogram:
    textColor: "{colors.text-2}"
    rounded: "{rounded.none}"
    size: "1.5rem"
  settings-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.none}"
    width: "22rem"
  notice:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.none}"
    padding: "1.25rem"
---

# Design System: pin

## Overview

**Creative North Star: "The Sharpened Grid"**

Every group uses the same equal-width columns, so links line up across the dashboard. A thin top bar holds the title, filter field and settings control.

The world is monochrome and quiet by construction. A pure white or deep slate ground, cool neutral ink, one typeface, zero radius, and low-alpha hairlines do all the structural work. Density is high and even, with every link given the same weight, because the visitor arrives knowing what they want. Color arrives from four places only: the logos themselves, small squares on configured labels, a single amber signal that marks where input is and what Enter will do, and red on a count of things that are down.

This system rejects sidebars, free-standing stat cards, hero headers, and soft shadows. It is a dashboard and does not pretend otherwise; the craft is in the precision of the grid rather than in a concept layered over it.

**Key Characteristics:**

- Equal-width columns across groups, 0.5rem gaps and left-aligned partial rows
- Neutral title bars with a small tracked uppercase group name and a tabular count
- Zero radius on every surface and control
- One amber accent, reserved for focus, top match, and selected settings
- Light and dark themes defined as single paired tokens

## Colors

Cool neutrals tinted slightly toward blue, plus one amber that is darker and burnt in light mode and bright in dark mode. Every token is one `light-dark()` pair, so a theme is never a separate palette. The rest of the dark palette is tuned to the deep slate ground. The values below read light, then dark.

### Primary

- **Signal Amber** (#b45309, #fbbf24): The focus ring, filter caret, text selection, the top match's Enter hint, the selected setting's ring, and native accent color. The favicon sets the same bright amber on the dark ground.
- **Amber Wash** (#b4530912, #fbbf241a): The fill behind the top match and the selected setting.
- **Amber Line** (#b4530980, #fbbf2466): The softer ring around the top match and the border of its Enter hint.

### Status

- **Down Red** (#b91c1c, #f98383): A widget's non-zero down count, figure and label together. The word "down" always accompanies it, so the state never depends on color alone.

### Neutral

- **Ground** (#ffffff, #21252b): The page and sticky bar.
- **Panel** (#ffffff, #272b32): Tiles, the filter field, the settings panel, and notices. Equal to the ground in light mode, one step lifted in dark.
- **Strip** (#f2f3f6, #2d3139): Group title bars only.
- **Hover Tint** (#0b0d140a, #c0caf510): The hover and pressed fill on any interactive surface.
- **Hairline** (#0b0d141a, #c0caf521): Tile and title bar outlines, the bar's bottom edge, and dividers between settings.
- **Firm Hairline** (#0b0d1438, #c0caf53d): Control outlines (filter, buttons, segments, monogram), label tags, and the settings panel, which must separate from what it overlays.
- **Ink** (#0b0d14, #e4e8f7): Link names, titles, and typed text.
- **Soft Ink** (#454c5e, #adb5d2): Descriptions, group names, label tags, resting icons, and notice copy.
- **Faint Ink** (#5c6376, #9ea5c1): Counts, legends, placeholder, and the title separator. It holds at least 4.6:1 on every surface it appears on in both themes, hover and amber wash included.
- **Logo Halo** (#0b0d1499, #e4e8f799): An opt-in tight outline behind an image logo so a dark logo stays visible on dark panels and a light logo on light ones.

### Named Rules

**The One Signal Rule.** In the interface, amber marks only where input is and what Enter will do: focus, caret, selection, top match, and selected setting. It never decorates and never signals hover.

**The Content Color Rule.** Hue beyond amber and Down Red comes only from configured content: bookmark icons, including monochrome icons given their own color, and the square on a label given a color. Chrome stays neutral, and text never takes a configured color, so contrast holds for any value.

**The Down Rule.** Red marks only a count of things that are down, and only above zero. A healthy dashboard shows no red, and a zero stays in faint ink.

## Typography

**Body Font:** IBM Plex Sans Variable (with system-ui, -apple-system, Segoe UI, sans-serif)

**Character:** One humanist grotesque with an engineered edge throughout. It reads technical without resorting to a monospace, and its range of weights carries the whole hierarchy.

### Hierarchy

Three sizes carry nine roles, and they are the same on every device. Roles that share a size differ by weight, case and tone. The px values assume the browser's default 16px root.

| Token | rem (px) | Roles |
| --- | --- | --- |
| `--font-primary` | 0.9375rem (15px) | Title, Body, Name, Figure |
| `--font-secondary` | 0.8125rem (13px) | Description, Control |
| `--font-small` | 0.75rem (12px) | Label, Legend, Count, Tag |

Nothing is set below 12px at the default size. The filter's input is the one exception to the scale: on touch it is never under 16px, because iOS zooms the page when a smaller field takes focus.

**Text size.** A setting scales the root, so type, spacing, glyphs and columns grow together. It is a percentage, so it multiplies the browser's own text setting instead of replacing it.

| Setting | Root | Primary / secondary / small |
| --- | --- | --- |
| Small | 93.75% | 14 / 12.2 / 11.3px |
| Default | 100% | 15 / 13 / 12px |
| Large | 112.5% | 16.9 / 14.6 / 13.5px |
| XL | 125% | 18.8 / 16.3 / 15px |

- **Title** (600, 1.4): The config title in the bar and the first line of a notice. The system has no display or headline size.
- **Body** (400, 1.4): Filter text, notice copy, and button labels.
- **Name** (500, 1.4): Link names, on one line with an ellipsis when the text overflows. Hovering the name shows it in full.
- **Description** (400, 1.4) One line below the name, with an ellipsis when the text overflows.
- **Control** (400, 1.4): Segment labels, stepping to 600 when selected. Labels can wrap as text grows.
- **Label** (600, 0.1em, uppercase): Group names in title bars.
- **Legend** (400, 0.1em, uppercase): The name of a settings group.
- **Count** (400, tabular numerals): Group counts, the filter's match count, label tags, which keep the name as written, and readout labels.
- **Figure** (600, 1.2, tabular numerals): A widget's live counts, and nothing else. It shares the primary size, so two rows of figures fit the height of a name and description.

### Named Rules

**The Three Sizes Rule.** Text uses one of the three font tokens. A new role picks a size and earns its difference through weight, case or tone, never a fourth size or a per-device override.

**The One Family Rule.** IBM Plex Sans carries every role. Hierarchy comes from weight and small size steps, never a second face.

**The Real Structure Rule.** Tracked uppercase names real structure only: a group or a set of controls it directly labels. It never sits as a decorative line above other text.

**The Tabular Count Rule.** Any number that changes while filtering uses tabular numerals, so counts do not jitter.

## Layout

Lengths are in rem and repeated ones come from shared tokens, so the interface keeps its proportions at any text size. Spacing tokens are named by their px size at the default root: `--space-2` through `--space-24`. Only hairlines, focus rings, the 44px touch minimum and the 640px breakpoint are fixed in px. The px values below assume the default root.

| Token | Size | Used by |
| --- | --- | --- |
| `--glyph-large` | 1.125rem (18px) | Home and settings glyphs |
| `--glyph-medium` | 1rem (16px) | Search, clear, pull and unplugged glyphs |
| `--glyph-small` | 0.875rem (14px) | Chevrons, theme glyphs, Enter hint |
| `--logo-size` | 1.5rem (24px), 1.25rem (20px) in Compact | Bookmark logos and monograms |
| `--control-height` | 2.25rem (36px), 2.75rem (44px) on touch | Filter, settings button, text button |
| `--control-height-small` | 2rem (32px), 2.75rem (44px) on touch | Settings choices |
| `--group-header-height` | 2rem (32px), 2.25rem (36px) on touch | Group title bars |

"Touch" means 640px and below **or** a coarse pointer, including touch devices in landscape. It changes target sizes only.

A single full-width column of groups in config order, with a gutter of 1rem to 1.5rem and 1.25rem between groups. There is no sidebar and no maximum content width: the grid fills the window.

The sticky bar is a three-track grid: title at left, filter in the middle at up to 26.25rem, settings control at far right. At 640px and below, the filter drops to its own full-width row under the title and settings control. The settings control comes before the filter in the DOM and is placed by the grid, so Tab from the filter reaches the results directly. The document's top scroll padding follows the bar's height, so a focused link never sits under it.

The shared bar height is its rows plus 0.625rem of padding above and below, its 1px border and the top safe-area inset. In one row, the rows are the taller of the title row and the control height. In two rows, they are the title row, a 0.5rem gap and the control height. The settings popover uses that same height for its top offset and available height. The viewport uses `viewport-fit=cover`. Header and content side gutters take the larger of the normal gutter and each side's safe-area inset; the header adds the top inset, and content bottom padding takes the larger of its gutter and the bottom inset. The phone bottom sheet adds bottom and side safe-area padding and leaves at least 16px or the top inset above its maximum height.

All groups use the same CSS Grid `auto-fill` layout with equal-width columns and 0.5rem gaps. Bookmarks fill one cell each from left to right in config order. Tab and screen readers follow that order. Tiles stretch to match the tallest tile in their row. Partial rows stay left-aligned, with empty cells on the right.

With Columns set to Auto, the minimum column width is 14rem in Comfortable and 11.875rem in Compact. At 640px and below, the minimums drop to 10rem and 9.375rem. Phones show at most two columns and fall back to one when two no longer fit, so a 390px phone goes to one column at Large in Comfortable. An explicit Columns setting caps the count.

Density is one switch, not many: compact tightens the cell padding, gap, minimum track, and logo together. It never reduces font sizes; Text size does that.

On touch, every control reaches at least 44px, even where it is drawn smaller. The settings button overlaps the bar's padding, and a title bar's target extends half the tile gap above and below it. Cells hold a 44px minimum height at every density and on every pointer. A cell's hover fill applies only where the device can hover; touch gets the same fill while pressed.

### Named Rules

**The Equal Columns Rule.** Each bookmark occupies one cell in config order. The tallest tile sets the row height. Partial rows start at the left and keep the same column widths.

**The Two Line Rule.** A tile never grows past two lines of text: the name, then its description or, on narrow tiles, its label tag in the description's place. Text that does not fit truncates with an ellipsis instead of wrapping, and a widget readout fits the same height, so every row stays one tile tall.

**The Everything Is Visible Rule.** All links are on the page at rest, unless the viewer folded their group. Groups start open, the filter reaches inside folded ones, and the grid never paginates or scrolls within a group.

## Elevation & Depth

Flat. Depth comes from tonal steps (ground, panel, strip) and hairlines. The sticky bar and the settings panel float over content with no shadow at all, separated only by their opaque fill and a border.

`box-shadow` appears only as a way to draw zero-blur lines where a border would shift layout.

### Shadow Vocabulary

- **Selected ring** (`box-shadow: inset 0 0 0 1px var(--accent)`): A selected segment.
- **Top match ring** (`box-shadow: inset 0 0 0 1px var(--accent-line)`): The cell Enter will open.
- **Logo halo** (`filter: drop-shadow(0 0 0.5px var(--icon-halo))`): Image logos only, off by default. A legibility aid for third-party artwork, and the only blur in the system. Bookmarks set `halo: true` for a logo that would vanish against the panel, so colored logos never glow.

### Named Rules

**The Hairline Elevation Rule.** No surface casts a shadow. If two layers need separating, use a tonal step or a hairline.

## Shapes

Every corner is square (0px). Outlines are 1px, at two strengths: a mild hairline for structure and a firm one for controls. Icons follow the same geometry, with Lucide strokes at 1.75 set to square caps and miter joins. The missing-icon monogram is a bordered square.

### Named Rules

**The Zero Radius Rule.** Every surface and control the system draws has square corners. Bookmark logos are third-party artwork and keep their own silhouettes.

## Components

Motion across all of these is limited to a 100ms ease-out change of color or background on cells and icon buttons. Nothing moves, except the groups under the finger during Pull to Reload, and reduced-motion removes transitions entirely. Every control shows a 2px amber focus ring offset by 2px unless noted.

### Buttons

Plain, with no filled variant.

- **Shape:** Square (0px).
- **Text button:** Transparent with a firm hairline outline, ink label, at the control height with 0.75rem inline padding. Used only for notice recovery actions such as retry and clear filter.
- **Icon button:** Transparent with no outline, holding a navigation glyph in soft ink. It is a square at the control height. Its glyph lines up with the content edge, matching the home icon opposite, with its target kept inside the viewport.
- **Hover / Focus:** Hover adds the hover tint, and an icon button's icon steps up to ink.

### Chips

Settings choices are segmented radio rows rather than free chips.

- **Style:** Equal-width segments on panel fill inside one firm outline, split by 1px firm hairline gaps. They take the small control height, with an optional small glyph. Labels can wrap for larger text, increasing the row height.
- **Columns:** Only the seven column radio choices wrap into multiple rows. Below 314px of available fieldset content width (`max-width: 313px`), they form four choices then three, with equal widths filling each row and a 44px minimum choice width. Wrapping preserves their radio behavior.
- **State:** Selected takes the amber wash, a 1px amber inset ring, ink text, and weight 600. Hover takes the hover tint.

### Cards / Containers

- **Corner Style:** Square (0px).
- **Groups:** No container. A group is a title bar with its tiles on the page ground below it, and ungrouped links are tiles with no title bar.
- **Background:** Panel on tiles and notices, strip on title bars.
- **Shadow Strategy:** None; see Elevation & Depth.
- **Border:** 1px hairline.
- **Internal Padding:** Title bars use 0.75rem inline, less at the chevron's end. Notices use 1.25rem with a 0.5rem stack.

### Inputs / Fields

- **Style:** Panel fill with a firm hairline, at the control height, holding a search icon, the input in the Body role, and once there is a query, a count and a clear control. The clear target is 1.75rem square, or 44px on touch.
- **Focus:** The whole field's border turns amber and the caret is amber. This replaces the ring on the input.
- **Placeholder:** Faint ink at full opacity.
- **Clear control:** Out of the Tab order, because Escape does the same. Clicking it clears and returns focus to the field.
- **Announcements:** A visually hidden status stays mounted and reads the result count or "No matches". The visible count is hidden from assistive technology.

### Navigation

- **Top bar:** Opaque ground with a bottom hairline, sticky. Left side reads as a short path: a home icon in the large glyph size, a faint slash, then the config title in title weight, truncating with an ellipsis when space runs out.
- **Settings panel:** A popover anchored under the shared bar height at the safe-area-aware right gutter, 22rem wide, on panel fill with a firm hairline. At 640px and below it becomes a full-width bottom sheet with only a top border, bottom and side safe-area padding, and a viewport-constrained scrollable height.

### Bookmark Cell

The signature element. A whole-tile link at a 44px minimum height, with a hairline outline on panel fill: a 1.5rem logo (1.25rem in Compact), then a name with an optional description.

- **Hover / Pressed:** Hover tint.
- **Focus:** The amber ring sits inside the tile (offset -2px).
- **Top match:** While filtering, the cell Enter will open takes the amber wash, the softer amber ring, and a small outlined Enter hint at its far end. Coarse pointers hide the hint. Once a result has keyboard focus, Enter opens that result, so the wash and hint move to it and the top match returns to rest.
- **Icon:** Multicolor logos and single-color masks share a contained square box, so a tall or wide logo shrinks to fit and never spills out. When a source is missing or fails, a monogram stands in: the name's first letter or digit in weight 600 at half the icon size, in soft ink, in a bordered square.
- **Label tag** The outlined tag sits beside the name, or on narrow tiles takes the description's line, hiding the description. It uses the Count role in soft ink. Long labels truncate within the tile, leaving room for the bookmark name. A configured color adds a 0.375rem square before the label.

### Widget Readout

A column at the right edge of a bookmark cell whose bookmark has a widget, inside the same link, so a widget tile keeps the height of any other tile. A hairline separates it from the name, and two equal rows split the tile's height, divided by a hairline that runs to the tile's edges with no gutter. Each row holds a label at the start and its figure at the end. The labels share one column and the figures another, right-aligned, so both rows line up.

- **Healthy:** Up in ink. A zero down in faint ink.
- **Down:** A non-zero down count takes Down Red, and its label steps from Count weight to 600.
- **Loading:** Dashes in faint ink, hidden from assistive technology. Nothing moves.
- **Unreachable:** "Can't reach Gatus" in faint ink, spanning both rows and wrapping to two lines. The link still works, and old counts never stay on screen.
- **Top match and focus:** The whole tile takes them as any cell does; the readout adds nothing.
- **Narrow tiles** Below 15rem, which includes the default desktop columns and phones, up and down arrows replace the words, which stay for screen readers. The column shrinks to fit, the widget tile hides its description, and an unreachable readout becomes an unplugged icon with the same words as a tooltip and for screen readers.
- **Layout** The column is 5.25rem wide (4.75rem in Compact) and grows only to fit its figures. Refreshes preserve the tile's dimensions. Counts refresh without a live region to avoid interrupting screen readers.

### Group Header

A full-width strip-toned title bar with a hairline outline: a small chevron and the group name at left, a count at far right. It sits 0.5rem above its tiles and contains nothing else. While filtering, the count reads as shown over total.

- **Fold:** The whole bar is one button, with a 44px target on touch. Hover and pressed add the hover tint, and focus draws the amber ring inside the bar. Folding removes the tiles at once, the chevron swaps without animating, and consecutive folded bars sit 0.5rem apart. State is saved per browser.
- **While filtering:** Matching groups show open whatever their saved state, and the bar is disabled with a faint chevron, so Tab from the filter reaches results directly.
- **Ungrouped links:** No bar, so they never fold.

### Pull to Reload

The installed app's stand-in for the browser's pull-to-refresh, which installed apps lack. Browser tabs keep their own gesture and never show it.

- **Gesture:** One finger dragging down from the top of the page, starting outside the settings sheet. Upward or sideways drags, a second finger, or a scrolled page leave it to the browser. The installed app sets `overscroll-behavior-y: none`, so the page never bounces.
- **Follow:** The bar stays put. The groups follow the finger at half its travel, up to 96px, and a strip on the ground fills the gap under the bar: an arrow and a line of copy, centered, in the Control role and soft ink.
- **Armed:** At 64px the arrow swaps from down to up without rotating, the copy changes from "Pull to reload" to "Release to reload", and both step up to ink. There is no haptic.
- **Release:** Released while armed, the groups hold at 64px with a static rotate glyph and "Reloading" in ink, and the page reloads. Released earlier, the groups and strip settle back over 150ms ease-out, or at once under reduced motion.
- **Accessibility:** The strip is hidden from assistive technology, because the touch gesture is its own feedback.

### Notice

An inline panel in the content column for the empty, no-match, and load-failure states: a title line, short plain copy, and a text button when there is a recovery action.

### App Icon

The Quad mark on the dark ground, in both themes: four square tiles, three strict in neutral `#454b63`, and the top-left one loose in bright amber, hanging off axis from its pin. The neutral belongs to the mark and is not a UI token. The loose tile is the only rotated shape in the system.

There are two drawings. `src/favicon.svg` is the small-size cut: 8-unit tiles, a 4-unit gap and a 6-unit margin that land on whole pixels at 16px, with the loose tile at full tile size, 18° and no pin hole, because the hole blurs at 16px. `src/icon.svg` and `src/icon-maskable.svg` carry the full mark, with an 11-unit tile at 14° and a 3-unit pin hole, at 64% and 51% scale. The ground keeps the mark about 22% from each edge at 64%, and 51% clears the maskable safe zone with room to spare. `apps/web/public/icons/` holds PNGs rendered with `rsvg-convert`: 192, 512 and 180 (Apple touch) from `src/icon.svg`, and a 512 maskable from `src/icon-maskable.svg`. Change the SVG and re-render; never edit the PNGs.

The top bar keeps its home icon; the mark does not appear in the interface. `docs/logo-dark.svg` and `docs/logo-light.svg` are the README lockup: the mark with no ground, plus "pin" in IBM Plex Sans 600 converted to outlines, with the loose tile in Signal Amber's dark and light values.

## Do's and Don'ts

### Do:

- **Do** define every new color as one `light-dark()` pair, and meet WCAG AA in both themes.
- **Do** use zero radius and a 1px hairline on every new surface and control.
- **Do** align columns across groups and keep each bookmark in one cell.
- **Do** reserve amber for focus, the top match, and selected settings.
- **Do** use Lucide icons at stroke 1.75 with square caps and miter joins.
- **Do** give a monogram fallback to anything that loads an external icon.
- **Do** keep every control at 44px or more at 640px and below or on coarse pointers.
- **Do** size everything from the shared tokens in rem, so it follows Text size and browser text settings; compact density changes spacing and logos, never fonts.
- **Do** match the existing 100ms ease-out for color and background transitions, and honor reduced motion.
- **Do** put a widget's status inside the tile it describes, so it stays part of the link.

### Don't:

- **Don't** add a sidebar, a stat card that is not a link, or a hero header.
- **Don't** round corners on anything the system draws.
- **Don't** add shadows to surfaces. `box-shadow` only draws 1px zero-blur rules and inset rings, and the logo halo is the only blur.
- **Don't** introduce a second typeface or a display or headline size.
- **Don't** use amber for hover, decoration, or emphasis in copy.
- **Don't** tint chrome with a second hue; logos, configured label squares and a non-zero down count are the only other color.
- **Don't** use tracked uppercase as a decorative line above other text.
- **Don't** animate position, scale, or layout. The one exception is the Pull to Reload settle.
