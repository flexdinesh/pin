---
version: 1
slug: "apps-web-src-app-tsx"
primary_target: "src/App.tsx"
related_targets: []
---

# pin dashboard

Scope: the single dashboard screen. Mode: Operate. Build path: code-led. Decided on a text-and-preview fallback because the decision page reported no browser.

Audience and job: one self-hoster, desktop and phone equally, jumping to a service within seconds. Content: about 38 links in 5 groups, sizes 1 to 19.

Unresolved: none.

## Direction contract

THESIS: Equal-width columns line up across groups. Each bookmark occupies one cell. Gatus status stays inside its link. No sidebars, free-standing stat cards, hero headers or soft shadows.

OWN-WORLD: Pure white or deep slate ground, cool neutral ink, amber only for focus, top match and selected settings, red only on a non-zero down count. IBM Plex Sans throughout, Lucide icons with square caps, zero radius everywhere, low-alpha hairlines as the only elevation. Each group has a neutral title bar with a small tracked uppercase label and a count, and no container around its tiles. A tile never exceeds two lines: names and descriptions each stay on one line with an ellipsis, and tags fit inside the tile, taking the description's line on narrow tiles. Theme inspired by px0.ai.

STORY: The visitor sees every link at once, recognizes it by logo and name, and leaves. Typing narrows the grid, and Enter opens the top match.

FIRST VIEWPORT: Sticky top bar with a home icon, "/" and the config title at left, filter input in the middle at up to 420px, cog at far right. Full-width groups stack in config order. Each uses CSS Grid `auto-fill` with 8px gaps. Each bookmark occupies one cell in config order. The tallest tile sets the row height. Partial rows start at the left and keep the same column widths. On phones the filter takes its own row and the grid shows two columns when they fit, otherwise one.

FORM: category standard, seed:8fba89e25c6128a2

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
