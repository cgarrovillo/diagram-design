# Style Guide

**The single source of truth for colors, typography, and tokens.** Every diagram draws from this — not from hex values inlined in other reference files. If you want to change the visual skin of Diagram Design, change this file.

Default skin is a Linear-inspired neutral palette paired with accessible git-diff semantic tokens: neutral light/dark paper and card surfaces, crisp hairline rules, Linear indigo neutral focal accent, git-diff RED for removed or broken problem states, and git-diff GREEN for added or proposed guardrails. Swap these values (or run [`onboarding.md`](onboarding.md)) and every new diagram inherits the new skin without touching type-specific logic.

To generate your own from a website URL, see [`onboarding.md`](onboarding.md).

---

## Tokens

### Semantic roles

Every token is referred to by **semantic role**, not by its hex value. Type references (`type-*.md`) and SKILL.md say `accent`, `removed`, or `added`, and inline SVGs bind fills and strokes to CSS custom properties (`var(--color-...)`) so Light and Dark skins switch cleanly without hardcoded light hex overrides.

| Role | Purpose | Default (light) | Default (dark) |
|---|---|---|---|
| `paper` | Page background, default canvas fill | `#f7f8f8` | `#0f1011` |
| `paper-2` | Secondary surface, toolbar strip, code pill bg | `#eef0f2` | `#18191b` |
| `card` | Default node box fill, framing card, disclosure drawer | `#ffffff` | `#1c1c1f` |
| `ink` | Primary text, primary node stroke | `#1f2328` | `#f7f8f8` |
| `ink-strong` | High-contrast text on dense accent fills | `#ffffff` | `#0b0c0e` |
| `muted` | Secondary prose, default connector stroke, neutral borders | `#525866` | `#b4bcd0` |
| `soft` | Boundary captions, axis ticks, subtle metadata | `#5e6573` | `#8a8f98` |
| `rule` | Subtle section dividers and table row hairlines | `rgba(31,35,40,0.10)` | `rgba(247,248,248,0.10)` |
| `rule-solid` | Card borders, frame outlines, container dividers | `#d8dce2` | `#2e3138` |
| `accent` | Neutral focal stroke/text (non-diff diagrams, ≤2 nodes) | `#4b4ec4` (indigo) | `#8b8dff` |
| `accent-tint` | Fill for neutral focal nodes and active selection ring | `rgba(75,78,196,0.08)` | `rgba(139,141,255,0.12)` |
| `link` | Hyperlinks, page navigation links, external API calls | `#2457c5` | `#6cb6ff` |
| `removed` | Git-diff RED semantic text, problem headings, failure labels | `#b42318` | `#ff7b72` |
| `removed-border` | Git-diff RED node border, broken-path arrow stroke, marker fill | `#d92d20` | `#f85149` |
| `removed-tint` | Git-diff RED soft surface tint for problem banners | `rgba(217,45,32,0.08)` | `rgba(248,81,73,0.12)` |
| `removed-surface` | Git-diff RED opaque node fill (masks connectors behind boxes) | `#fef3f2` | `#281315` |
| `added` | Git-diff GREEN semantic text, guardrail headings, fix labels | `#116329` | `#56d364` |
| `added-border` | Git-diff GREEN node border, protected-path arrow stroke, marker fill | `#1a7f37` | `#2ea043` |
| `added-tint` | Git-diff GREEN soft surface tint for solution banners | `rgba(26,127,55,0.08)` | `rgba(46,160,67,0.14)` |
| `added-surface` | Git-diff GREEN opaque node fill (masks connectors behind boxes) | `#eefbf2` | `#12261a` |

> **Palette rationale:** neutral surfaces follow Linear's neutral grey ramp (`#f7f8f8` / `#ffffff` in Light; `#0f1011` / `#1c1c1f` in Dark). In Before/After comparisons, architecture deltas, and problem-vs-guardrail walkthroughs, `removed*` (git-diff RED) encodes the broken/previous state and `added*` (git-diff GREEN) encodes the proposed/fixed guardrail, always paired with explicit non-color markers (`− Current problem` / `+ Proposed guardrail`). Reserve `accent` (`#4b4ec4` / `#8b8dff`) for ≤2 neutral focal elements when neither red nor green applies.

### Contrast contract

Every token must clear the threshold for each role it plays, against the background it actually sits on, in both skins. `scripts/verify-contrast.py` computes the WCAG 2.x ratio for every row above against the `paper` of its skin (`ink-strong` against the 0.85 `accent` fill it labels) and fails CI when one falls short.

| Use | Minimum vs. its actual background |
|---|---|
| Regular text, including any `soft`, `link`, `accent`, `removed`, or `added` used as text | 4.5:1 |
| Large text (24px+, or 18.7px+ at weight 600+) | 3:1 |
| Essential non-text marks: lines, arrows, borders (`removed-border`, `added-border`), focus outlines, data points | 3:1 against the adjacent color |
| Decorative rules and surfaces (`rule`, `rule-solid`, `paper-2`, `card`, `accent-tint`, `removed-tint`, `removed-surface`, `added-tint`, `added-surface`) | No minimum vs. paper, never the sole carrier of meaning; `ink` text placed on them clears 14:1+ |

- **A token used in several roles must pass each one.** `accent`, `removed`, and `added` are used as text and strokes, so each clears 4.5:1.
- **Translucent colors are composited first.** An `rgba()` fill or stroke is blended over `paper` before its ratio is measured.
- **Verified defaults:** light `accent` 6.19:1, `soft` 5.51:1, `link` 6.08:1, `muted` 6.70:1, `removed` 6.18:1, `removed-border` 4.54:1, `added` 6.95:1, `added-border` 4.77:1 on `#f7f8f8`; dark `accent` 6.67:1, `soft` 5.86:1, `link` 8.86:1, `muted` 10.02:1, `removed` 7.55:1, `removed-border` 5.68:1, `added` 9.88:1, `added-border` 5.65:1 on `#0f1011`.

### Inversion rule (light → dark)

Any `rgba(31,35,40, X)` in light becomes `rgba(247,248,248, X)` in dark. Bind SVG attributes to `var(--color-...)` tokens on `:root` and `[data-theme="dark"]` rather than hardcoding light hex values in SVG markup.

### Series palette (multi-series chart types only)

A small set of desaturated colors for chart types that genuinely need to distinguish multiple overlapping entities (currently: **radar**). `accent` is reserved for the focal series; the palette below covers the rest.

| Token | Light | Dark | Notes |
|---|---|---|---|
| `series-1` | `#5f7854` (sage) | `#9caf8f` | Non-focal series |
| `series-2` | `#4c6b8c` (dusty-blue) | `#82a0c0` | Non-focal series |
| `series-3` | `#94713c` (ochre) | `#d3ad7a` | Non-focal series |
| `series-4` | `#8f5c42` (terracotta) | `#b88670` | Non-focal series |
| `series-5` | `#665c72` (slate) | `#8d8298` | Non-focal series |

Fills sit at `0.18` opacity light, `0.22` dark; strokes use the full color. **Don't backfill these tokens to non-chart types.**

### Terminal skin (opt-in alternate)

A self-contained palette for the terminal-window primitive (see [primitive-terminal.md](primitive-terminal.md)) — a CLI-chrome register for dev-tool posts and technical social cards.

| Token | Hex | Purpose |
|---|---|---|
| `terminal-page` | `#0a0a0a` | Page background behind the window |
| `terminal-paper` | `#141414` | Window body, node fill |
| `terminal-bar` | `#1b1b1b` | Titlebar strip |
| `terminal-border` | `#2b2b2b` | Window border, hairlines |
| `terminal-ink` | `#f5f5f5` | Primary text, primary stroke |
| `terminal-muted` | `#9a9a9a` | Secondary text, axis labels, ring stroke |
| `terminal-soft` | `#5c5c5c` | Tertiary — inactive dots, spokes |
| `terminal-accent` | `#ff5a36` | The one accent — focal station, prompt sign, active dot |
| `terminal-accent-tint` | `rgba(255,90,54,0.12)` | Fill for accent-bordered boxes |

---

## Typography

Linear's brand typography (`Inter Variable` / `Inter` v4.1, zero serif display fonts, OpenType `"cv01" 1, "ss03" 1`) governs all headings, body prose, UI controls, callouts, and human-readable diagram labels. GitHub's open-source `Monaspace Neon` governs all code identifiers, endpoints, ports, SQL types, and technical annotations.

| Role | Family | Size | Weight | Usage |
|---|---|---|---|---|
| `title` | Inter Variable, Inter | 2.0rem (`32px`) | 590 (`600` SVG), tracked `-0.022em` | Page H1 and diagram title |
| `node-name` | Inter Variable, Inter | 12–13px | 600, tracked `-0.01em` | Single human-readable node label (strictly ONE `<text>` per node box) |
| `code-slot` | Monaspace Neon | 9–10px | 400, tracked `0` | Schema columns, axis ticks, external metadata (never a caption/sublabel inside a node box) |
| `eyebrow` | Inter Variable, Inter | 11px (`8px` SVG zone) | 600, tracked `0.06em`, uppercase | `WHAT` / `WHY` framing labels, zone captions (`Purpose` label uses `Monaspace Neon`) |
| `arrow-label` | Monaspace Neon | 8–10px | 500, tracked `0` (`0.02em` Inter) | Concise connector verbs or protocol names |
| `callout` | Inter Variable, Inter *italic* | 14px | 400, tracked `-0.011em` | Marginalia / editorial asides only |

> **Single-text node rule:** Never put captions, sublabels, or `'Inspect +'` lines inside a node box. A node box (`rx="6"`, `height="48"` or `52`) holds **ONLY ONE `<text>` element** (`node-name`). If a node seems to need a caption, break the diagram into progressive sub-steps instead.

### Linear type scale and letter-spacing ramp

| Role / Token | Family | Size | Weight | Line-height | `letter-spacing` | Usage |
|---|---|---|---|---|---|---|
| `display-lg` | `--font-sans` | `3.0rem` (`48px`) | `590` | `1.00` | `-0.022em` | Slide cover title (`slide-16x9` hero only) |
| `page-h1` | `--font-sans` | `2.0rem` (`32px`) | `590` (`600` SVG) | `1.125` | `-0.022em` | Report page `<h1>` and standalone diagram `<h1>` |
| `section-h2` | `--font-sans` | `1.5rem` (`24px`) | `590` | `1.33` | `-0.012em` | Primary section heading `<h2>` |
| `subsection-h3` | `--font-sans` | `1.25rem` (`20px`) | `590` | `1.33` | `-0.012em` | Comparison frame or drawer heading `<h3>` |
| `card-title` | `--font-sans` | `1.0625rem` (`17px`) | `590` | `1.40` | `-0.012em` | Disclosure panel heading `<h4>` |
| `body-large` | `--font-sans` | `1.0625rem` (`17px`) | `400` | `1.60` | `0em` | Top-level overview summary (2 sentences max, zero `<code>`) |
| `body-regular` | `--font-sans` | `0.9375rem` (`15px`) | `400` | `1.60` | `-0.011em` | Standard prose inside progressive-disclosure drawers |
| `body-small` | `--font-sans` | `0.875rem` (`14px`) | `400` | `1.50` | `-0.013em` | **What** / **Why** 1-sentence columns and detail rows |
| `ui-control` | `--font-sans` | `0.8125rem` (`13px`) | `510` (`500`) | `1.50` | `-0.01em` | Page nav links, view toggles, buttons, drawer triggers |
| `framing-label` | `--font-sans` | `0.6875rem` (`11px`) | `590` (`600`) | `1.35` | `0.06em` | Uppercase column labels (`WHAT`, `WHY`) |
| `code-inline` | `--font-mono` | `0.85em` (`12–13px`) | `500` | `1.45` | `0em` | Concrete class, gateway, method, and file references inside disclosure panels |

### Permanent font ban

The following four legacy or generic font families are **strictly banned** everywhere (`SKILL.md`, presets, templates, HTML `<link>` tags, CSS `<style>`, inline styles, and SVG `font-family` attributes); `scripts/self_check.py` fails immediately if any appear:

- Banned: `Instrument Serif`, `Geist`, `Geist Mono`, `JetBrains Mono`.
- Never define `--font-serif`. Use `--font-sans` (`Inter Variable` / `Inter`) and `--font-mono` (`Monaspace Neon`) exclusively.

### Font stack

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Noto+Sans+KR:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/500.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/monaspace-neon@5.3.1/600.css">
```

```css
:root {
  --font-sans: 'Inter Variable', 'InterVariable', 'Inter', -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  --font-mono: 'Monaspace Neon', ui-monospace, SFMono-Regular, Menlo, monospace;
  --font-feature-sans: "cv01" 1, "ss03" 1;
  --font-feature-mono: "calt" 1, "liga" 1;
}
```

On SVG `<text>` elements using monospace, always write the complete fallback stack `'Monaspace Neon', ui-monospace, SFMono-Regular, Menlo, monospace` (so `self_check.py` matches `monospace` for width budgeting) and write literal numeric `letter-spacing` values (`letter-spacing="-0.01em"` or `letter-spacing="0"`).

### Font source

The font source decides whether a diagram makes any network request. It is a skin setting, so a saved profile carries it too.

Font source: `web`

| Value | What ships | Network |
|---|---|---|
| `web` (default) | The Google Fonts `Inter` (`+ Noto Sans KR/TC`) `<link>` and jsDelivr `@fontsource/monaspace-neon@5.3.1` `<link>` tags above | Stylesheet requests to `fonts.googleapis.com` and `cdn.jsdelivr.net`, plus WOFF2 font slices |
| `system` | No remote `<link>` tags; `--font-sans` and `--font-mono` fall through to locally installed `Inter` / `Monaspace Neon` or platform system UI and monospace faces | None |

Use `system` when the user asks for offline output, system fonts, or zero network requests, or when this line says `system`. In `system` mode:

- Omit all remote font and preconnect `<link>` tags (and the export `@import`). Keep every `font-family` stack intact.
- Keep the 8px label padding intact rather than trimming boxes to tight metrics.
- Export with `python3 scripts/export_svg.py <file> --system-fonts`, and verify with `python3 scripts/self_check.py --offline <file>`, which fails if any remote font `<link>` remains.

### Korean labels

`Inter` carries no Hangul. A Korean `<text>` element extends `--font-sans` — never swap the skin:

```svg
<text font-family="'Inter Variable', 'Inter', 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif">결제 서비스</text>
```

`Noto Sans KR` ships in the default Google Fonts link, so web rendering is consistent across platforms. Page titles use the same sans stack because `title` is `Inter`.

**Width budget.** Measure per character, not per script: **every Unicode wide or full-width character costs 1em, every other character costs its face's Latin advance** (0.60em sans, 0.62em mono), and nonspacing/enclosing marks cost nothing. Sum over the string and multiply by the font size for the text width, then add padding and round the box up to the next multiple of 4.

Three rules follow from Hangul metrics:

- **Technical identifiers stay Latin.** Ports, protocols, SQL field types, and URLs outside node boxes stay Latin in `Monaspace Neon`.
- **Floor of 12px.** Hangul goes muddy below 12px. Cut the label rather than shrinking below 12px.
- **Arrow labels, eyebrows, and legend text switch register.** Korean labels in those slots use 12px sans at weight 500 with `letter-spacing="0"` and no uppercase transform, with a 16px-tall mask rect.

### Traditional Chinese labels

`Inter` carries no Han. A Traditional Chinese `<text>` element extends `--font-sans`:

```svg
<text font-family="'Inter Variable', 'Inter', 'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', sans-serif">請求項比對</text>
```

`Noto Sans TC` ships in the default Google Fonts link. Full-width punctuation (`（）「」，。：`) costs 1em per character. The same three Hangul rules apply: keep Latin technical identifiers in `Monaspace Neon`, hold a 12px floor, and switch Chinese arrow/eyebrow/legend labels to 12px sans weight 500 with no tracking. Simplified Chinese uses `'Inter Variable', 'Inter', 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', sans-serif`.

### Cyrillic labels

`Inter` ships full Cyrillic (`cyrillic` and `cyrillic-ext`), so page titles, node names, callouts, eyebrows, and plain arrow labels in Bulgarian, Russian, Ukrainian, or Serbian keep the standard `Inter` stack, sizes, and tracking with no register switch. For Cyrillic technical monospace labels, include system monospace fallbacks (`'Monaspace Neon', ui-monospace, SFMono-Regular, Menlo, monospace`) and leave comfortable box padding for wide Cyrillic capitals (`Ж Ш Щ Ю Ы`). Preserve exact printed identifiers (`Шкаф ODF-2`) without transliteration or forced re-casing.

---

## Stroke, radius, spacing

| Token | Value | Use |
|---|---|---|
| `stroke-thin` | `0.8` | Subtle dividers, leaf accents |
| `stroke-default` | `1` | Default node and container strokes |
| `stroke-strong` | `1.2` | Emphasis, diff-removed, and diff-added strokes |
| `radius-sm` | `4` | Mask plates, small controls |
| `radius-md` | `6` | Node boxes, framing cards |
| `radius-lg` | `8` | Outer region containers, drawers |
| `grid` | `4` | Every coord, size, and gap is divisible by 4 (hard rule) |

---

## Node type → treatment

Semantic role combinations — reference these by name in type specs and bind to `var(--color-...)` in SVG. Never add rectangular `rx=2` type-tag badges (`CLIENT STATE`, `API`, `GATEWAY BRANCH`) inside boxes.

| Type | Fill | Stroke |
|---|---|---|
| `problem` / `removed` | `removed-surface` (`var(--color-removed-surface)`) | `removed-border` (`var(--color-removed-border)`, `1.2px`) |
| `solution` / `added` | `added-surface` (`var(--color-added-surface)`) | `added-border` (`var(--color-added-border)`, `1.2px`) |
| `focal` (neutral, 1–2 max) | `accent-tint` (`var(--color-accent-tint)`) | `accent` (`var(--color-accent)`, `1.2px`) |
| `backend` / `default` | `card` (`var(--color-card)`) | `ink` (`var(--color-ink)`) |
| `store` | `paper-2` (`var(--color-paper-2)`) | `muted` (`var(--color-muted)`) |
| `external` | `paper` (`var(--color-paper)`) | `rule-solid` (`var(--color-rule-solid)`) |
| `input` | `paper-2` (`var(--color-paper-2)`) | `soft` (`var(--color-soft)`) |
| `optional` | `paper` (`var(--color-paper)`) | `muted` (`var(--color-muted)`) dashed `4,3` |
| `security` | `accent-tint` (`var(--color-accent-tint)`) | `accent` (`var(--color-accent)`) dashed `4,4` |

---

## Customizing the skin

Four options:

1. **Run onboarding** — see [`onboarding.md`](onboarding.md). Drop a URL; the skill extracts the palette + fonts and rewrites this file.
2. **Edit by hand** — change the hex values in the tables above, then run `python3 scripts/verify-contrast.py` to verify contrast in both Light and Dark skins.
3. **Brand handoff** — paste existing design-token JSON and map its tokens to the semantic roles above.
4. **Client profiles** — save and switch named skins using [`profiles.md`](profiles.md). Shipped presets `blueprint`, `mono-print`, and `graphite` load the same way.

### Constraints (don't break these)

- **Contrast**: every text token (`ink`, `muted`, `soft`, `link`, `accent`, `removed`, and `added`) must clear 4.5:1 on `paper` in both skins, and `removed-border` / `added-border` must clear 3:1. `scripts/verify-contrast.py` checks all of them.
- **Git-diff semantics for comparisons**: problem/removed states always use git-diff RED (`removed*`) and proposed/added fixes always use git-diff GREEN (`added*`), paired with `−` / `+` or explicit text labels. Reserve neutral `accent` for ≤2 focal nodes in non-diff diagrams.
- **Sans + mono only (zero serif)**: Linear `Inter` (`--font-sans`) + GitHub `Monaspace Neon` (`--font-mono`). Never introduce serif display fonts or any family from the permanent font ban list.
- **No shadows, no category badges, no node captions/sublabels**: borders carry hierarchy; never add `box-shadow`, `rx=2` type-tag chips, or secondary `<text>` captions/sublabels/`'Inspect +'` lines inside node boxes. If a node seems to need a caption, break the diagram into progressive sub-steps instead.
- **CSS variables inside SVG**: bind SVG fills and strokes to `var(--color-...)` so Dark theme switches natively without hardcoded light hex overrides.
