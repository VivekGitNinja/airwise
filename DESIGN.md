# AirWise — Design System

Built on Apple's Human Interface Guidelines, following the
[dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill)
(8.4k stars, HIG-based reviewer/builder skill) found via GitHub topics
`claude-design` and `ui-design`. Every number below is either Apple text
or computed and verified on 2026-12-16.

## Thesis

AirWise answers one question — "is the air safe, and what should I do?" —
so the signature element is the **reactive sky**: the page's background
tint and accent colour follow the live AQI band. Brand colour lives in
the content layer and scrolls beneath the glass, exactly as HIG
`branding` prescribes. Everything else is quiet system components.

## Two layers (HIG `materials › Liquid Glass`)

- **Functional layer** — Liquid Glass (regular variant): the floating
  nav pill and the chat input bar. Blur 24px, saturation 1.5, hairline
  border, specular top edge. Nothing else gets glass.
- **Content layer** — standard materials only: opaque grouped surfaces
  (`systemGroupedBackground` / `secondarySystemGroupedBackground`),
  inset grouped lists with hairline separators. No glass on cards,
  rows, or backgrounds — that is a defect per the skill's checklist.

## Colour (semantic, both appearances)

| Token | Light | Dark | Role |
|---|---|---|---|
| `--bg-grouped` | `#f2f2f7` | `#000000` | page background |
| `--bg-cell` | `#ffffff` | `#1c1c1e` | cards, list cells |
| `--label` | `#000000` | `#ffffff` | primary text |
| `--label-2` | `rgba(60,60,67,.73)` | `rgba(235,235,245,.6)` | secondary text (4.85:1 / 5.94:1 on cell) |
| `--separator` | `rgba(60,60,67,.16)` | `rgba(84,84,88,.45)` | hairlines |
| `--fill` | `rgba(120,120,128,.12)` | `rgba(120,120,128,.24)` | fields, tinted buttons, bubbles |

AQI band accents (fill / text / on-accent). Text variants are computed
to reach **≥ 4.5:1** on the cell surface in both appearances
(HIG `accessibility › Vision`); fills carry black text except
Hazardous, which carries white (4.83:1):

| Band | Fill | Text (light) | Text (dark) | On fill |
|---|---|---|---|---|
| Good | `#22c55e` | `#15803d` (5.02:1) | `#4ade80` (9.76:1) | black |
| Moderate | `#eab308` | `#a16207` (4.92:1) | `#facc15` (11.11:1) | black |
| Sensitive | `#f97316` | `#c2410c` (5.18:1) | `#fb923c` (7.52:1) | black |
| Unhealthy | `#ef4444` | `#b91c1c` (6.47:1) | `#f87171` (6.15:1) | black |
| Very Unhealthy | `#a855f7` | `#7e22ce` (6.98:1) | `#c084fc` (6.44:1) | black |
| Hazardous | `#dc2626` | `#991b1b` (8.31:1) | `#fca5a5` (8.96:1) | white |

Colour budget (HIG `buttons`, `branding`): one prominent (accent-filled)
action per view — "Check Air", and the chat send button. Everything
else is monochrome or tinted. Status colour is never the only signal:
every coloured element also carries a text label.

## Type (HIG `typography`, Dynamic Type default)

System font stack only — Apple: "do not embed system fonts". Scale:
Large Title 34/41 Bold · Title 1 28/34 · Title 2 22/28 · Title 3 20/25
Semibold · Headline 17/22 Semibold · Body 17/22 · Callout 16/21 ·
Subhead 15/20 · Footnote 13/18 · Caption 12/16 · Caption 2 11/13.
Minimum text size 11px; no light weights at small sizes.

## Layout & components

- Spacing scale 4/8/12/16/20/24/32. Radii 22 (card) / 14 (inset) /
  10 (control), concentric: inner radius = outer − inset.
- Hit regions ≥ 44×44px (HIG `accessibility › Mobility`): buttons,
  chips, send button, suggestion rows (52px).
- iOS patterns: Large Title header, grouped sections with Footnote
  uppercase headers, inset grouped lists, segmented control
  (AQI | PM2.5), search field with magnifier, iMessage-style bubbles,
  circular send button with arrow-up symbol.
- Gauge follows HIG `gauges`: arc, tick marks every 50 AQI, 0–500
  range labels, value + band name as text (never colour alone).
- Motion: 0.35s `cubic-bezier(.32,.72,0,1)`; count-up and transitions
  are decoration, never meaning.

## Accessibility states

- `prefers-color-scheme` — full light/dark token sets, no app toggle.
- `prefers-reduced-transparency` — glass falls back to opaque cells.
- `prefers-contrast: more` — stronger separators and secondary text.
- `prefers-reduced-motion` — transitions and count-up disabled.
- Visible `:focus-visible` ring on every interactive element.

## Sources

- dickwu/apple-design-skill — `SKILL.md`, `references/tokens.md`,
  `references/hig/liquid-glass.md` (checked 2026-12-04 against HIG
  pages generated 2026-10-28).
- GitHub topics: `claude-design` (142 repos), `ui-design` (11,039
  repos) — design-system-first practice (DESIGN.md tokens).
