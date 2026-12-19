<!-- diagram-design-profile
name: Graphite
slug: graphite
source-url: none
created: 2026-11-21
updated: 2026-12-19
notes: Bone paper in light, warm charcoal paper in dark, copper accent, git-diff red/green, Linear Inter + Monaspace Neon.
-->
# Style Guide

**The single source of truth for colors, typography, and tokens.** Every diagram draws from this — not from hex values inlined in other reference files. If you want to change the visual skin of Diagram Design, change this file.

This is the `graphite` shipped preset: bone paper in light, warm charcoal paper in dark, near-white ink, one copper neutral accent, and accessible git-diff red/green tokens for comparisons.

To generate your own from a website URL, see `references/onboarding.md`.

---

## Tokens

### Semantic roles

Every token is referred to by **semantic role**, not by its hex value. Inline SVGs bind fills and strokes to `var(--color-...)` custom properties.

| Role | Purpose | Default (light) | Default (dark) |
|---|---|---|---|
| `paper` | Page background, default canvas fill | `#f3f1ec` (bone) | `#1c1b19` (warm charcoal) |
| `paper-2` | Secondary surface, toolbar strip | `#e8e4db` | `#2a2824` |
| `card` | Default node box fill, framing card, disclosure drawer | `#ffffff` | `#24221f` |
| `ink` | Primary text, primary node stroke | `#1c1b19` | `#f3f1ec` |
| `ink-strong` | High-contrast text on warm accent fills | `#111111` | `#111111` |
| `muted` | Secondary text, default connector stroke | `#4f4b44` | `#c8c3b8` |
| `soft` | Boundary captions, axis ticks, subtle metadata | `#6b665c` | `#a39e92` |
| `rule` | Hairline borders | `rgba(28,27,25,0.12)` | `rgba(243,241,236,0.12)` |
| `rule-solid` | Card borders, frame outlines | `#c4bfb4` | `rgba(196,191,180,0.25)` |
| `accent` | Neutral focal / 1–2 max per diagram | `#a2572c` (copper) | `#e89a5c` |
| `accent-tint` | Fill for accent-bordered boxes | `rgba(162,87,44,0.08)` | `rgba(232,154,92,0.10)` |
| `link` | Hyperlinks, page navigation links, external API calls | `#8a4a24` | `#e8a070` |
| `removed` | Git-diff RED semantic text, problem headings | `#b42318` | `#ff7b72` |
| `removed-border` | Git-diff RED node border, broken-path arrow stroke | `#d92d20` | `#f85149` |
| `removed-tint` | Git-diff RED soft surface tint | `rgba(217,45,32,0.08)` | `rgba(248,81,73,0.12)` |
| `removed-surface` | Git-diff RED opaque node fill | `#fef3f2` | `#2d1b1b` |
| `added` | Git-diff GREEN semantic text, guardrail headings | `#116329` | `#56d364` |
| `added-border` | Git-diff GREEN node border, protected-path arrow stroke | `#1a7f37` | `#2ea043` |
| `added-tint` | Git-diff GREEN soft surface tint | `rgba(26,127,55,0.08)` | `rgba(46,160,67,0.14)` |
| `added-surface` | Git-diff GREEN opaque node fill | `#eefbf2` | `#1a2b20` |

### Contrast contract

Every token clears the WCAG 2.x threshold for its role in both skins (`scripts/verify-contrast.py --all-presets`):

| Use | Minimum vs. its actual background |
|---|---|
| Regular text (`ink`, `muted`, `soft`, `link`, `accent`, `removed`, `added`) | 4.5:1 |
| Large text (24px+, or 18.7px+ at weight 600+) | 3:1 |
| Essential non-text marks (`removed-border`, `added-border`, lines, arrows) | 3:1 |
| Decorative rules and surfaces (`rule`, `rule-solid`, `paper-2`, `card`, `*-tint`, `*-surface`) | No minimum vs. paper |

### Inversion rule (light → dark)

Any `rgba(28,27,25, X)` in light becomes `rgba(243,241,236, X)` in dark. Bind SVG attributes to `var(--color-...)` tokens.

### Series palette (multi-series chart types only)

| Token | Light | Dark | Notes |
|---|---|---|---|
| `series-1` | `#6f6a5e` (warm stone) | `#a59f92` | Non-focal series |
| `series-2` | `#5f7268` (lichen) | `#8ca398` | Non-focal series |
| `series-3` | `#8b7352` (ochre) | `#c4ab86` | Non-focal series |
| `series-4` | `#7b6268` (plum-grey) | `#b2979d` | Non-focal series |
| `series-5` | `#5c6875` (slate) | `#92a0b0` | Non-focal series |

### Terminal skin (opt-in alternate)

| Token | Hex | Purpose |
|---|---|---|
| `terminal-page` | `#0a0a0a` | Page background behind the window |
| `terminal-paper` | `#141414` | Window body, node fill |
| `terminal-bar` | `#1b1b1b` | Titlebar strip |
| `terminal-border` | `#2b2b2b` | Window border, hairlines |
| `terminal-ink` | `#f5f5f5` | Primary text, primary stroke |
| `terminal-muted` | `#9a9a9a` | Secondary text, axis labels, ring stroke |
| `terminal-soft` | `#5c5c5c` | Tertiary — inactive dots, spokes |
| `terminal-accent` | `#ff5a36` | Focal station, prompt sign, active dot |
| `terminal-accent-tint` | `rgba(255,90,54,0.12)` | Fill for accent-bordered boxes |

---

## Typography

| Role | Family | Size | Weight | Usage |
|---|---|---|---|---|
| `title` | Inter Variable, Inter | 2.0rem (`32px`) | 590 (`600` SVG), tracked `-0.022em` | Page H1 |
| `node-name` | Inter Variable, Inter | 12–13px | 600, tracked `-0.01em` | Single human-readable node label (strictly ONE `<text>` per node box) |
| `code-slot` | Monaspace Neon | 9–10px | 400, tracked `0` | Schema columns, axis ticks, external metadata (never inside a node box) |
| `eyebrow` | Inter Variable, Inter | 11px (`8px` SVG zone) | 600, tracked `0.06em`, uppercase | `WHAT` / `WHY` framing labels, zone captions |
| `arrow-label` | Monaspace Neon | 8–10px | 500, tracked `0` | Arrow annotations |
| `callout` | Inter Variable, Inter *italic* | 14px | 400, tracked `-0.011em` | Editorial asides only |

### Font stack

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Noto+Sans+KR:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/500.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/600.css">
```

### Font source

Font source: `web`

| Value | What ships | Network |
|---|---|---|
| `web` (default) | Google Fonts `Inter` (`+ Noto Sans KR/TC`) and jsDelivr `@fontsource/monaspace-neon@5.3.1` | Stylesheet + WOFF2 requests |
| `system` | No remote `<link>` tags; falls back to local `Inter` / `Monaspace Neon` or platform sans/mono | None |

### Korean labels

Extend `--font-sans` with `'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif`. Hold a 12px floor.

### Traditional Chinese labels

Extend `--font-sans` with `'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', sans-serif`. Full-width characters cost 1em; hold a 12px floor.

### Cyrillic labels

`Inter` covers Cyrillic directly; leave comfortable box padding for wide Cyrillic letters and preserve exact printed identifiers.

---

## Stroke, radius, spacing

| Token | Value | Use |
|---|---|---|
| `stroke-thin` | `0.8` | Subtle dividers |
| `stroke-default` | `1` | Default strokes |
| `stroke-strong` | `1.2` | Emphasis and diff strokes |
| `radius-sm` | `4` | Mask plates |
| `radius-md` | `6` | Node boxes |
| `radius-lg` | `8` | Containers, drawers |
| `grid` | `4` | Every coord, size, and gap is divisible by 4 |

---

## Node type → treatment

| Type | Fill | Stroke |
|---|---|---|
| `problem` / `removed` | `removed-surface` | `removed-border` |
| `solution` / `added` | `added-surface` | `added-border` |
| `focal` (1–2 max) | `accent-tint` | `accent` |
| `backend` | `card` | `ink` |
| `store` | `paper-2` | `muted` |
| `external` | `paper` | `rule-solid` |
| `input` | `paper-2` | `soft` |
| `optional` | `paper` | `muted` dashed `4,3` |
| `security` | `accent-tint` | `accent` dashed `4,4` |

---

## Customizing the skin

### Constraints (don't break these)

- **Contrast**: every text token clears 4.5:1 on `paper` in both skins (`scripts/verify-contrast.py --all-presets`).
- **Sans + mono only, single-text nodes**: Linear `Inter` + GitHub `Monaspace Neon`; zero serif display faces and zero category badges inside boxes. Never put captions, sublabels, or `'Inspect +'` lines inside a node box — if a node seems to need a caption, break the diagram into progressive sub-steps instead.
