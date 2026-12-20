# Output spec — format × size × detail × audience

Four dials decide what a generated or imported diagram becomes. Set them **before** drawing — they govern deliverable structure, canvas geometry, type ramp, node count, and plain-language framing.

| Dial | Question it answers | Default |
|---|---|---|
| **Format** | Multi-page HTML suite, standalone HTML file, or static export? | `html` |
| **Size** | How big is the canvas, and what viewport renders it? | `doc-inline` |
| **Detail level** | Keep every component on canvas, or progressively disclose details? | `balanced` |
| **Audience** | Plain-English outcomes on canvas (`Why`) vs. concrete classes on click (`What`)? | `mixed` |

---

## 1. Format

| Format | Deliverable | Keeps | Drops |
|---|---|---|---|
| `html` | **Multi-page HTML suite** (`index.html` + `pages/*.html` with relative links) or self-contained `.html` file | `Purpose` block (`[data-purpose]`), vertical `[data-substep]` diagrams, 2-column What/Why framing, click-to-disclose `[data-disclosure-panel]` drawers, Light/Dark theme, live `Inter` + `Monaspace Neon` fonts | nothing |
| `svg` | `.svg` next to the source (`export_svg.py`) | the `<svg>` node, vector text | HTML framing & drawers |
| `png` | `.png` at `device_scale_factor` (`export_png.py`) | pixels exactly as rendered | vector editability, interactive drawers |
| `pdf` | `.pdf` vector document (`export_pdf.py`) | crisp vector paths, selectable text | live animation controls |
| `html+png` | both | — | — |

**Multi-page HTML suites are first-class:** whenever an explanation, study, or walkthrough covers **more than one distinct problem, failure mode, or subsystem**, produce a clean multi-page suite (`index.html` or `<topic>-walkthrough.html` hub + `pages/01-<slug>.html`, `pages/02-<slug>.html`, …) using [`assets/template-walkthrough.html`](../assets/template-walkthrough.html) rather than stacking 5+ scrolling diagrams onto one page or mashing multiple failures into one node. Keep every `.html` page self-contained for its inline `<style>`, inline `<svg>`, and `<script data-progressive-disclosure>`, connected via relative `.html` `<a href="...">` links.

---

## 2. Size

The preset sets the SVG `viewBox`. Every value is divisible by 4 (SKILL.md §7).

| Preset | viewBox | Aspect | PNG @2 | Type ramp | Use |
|---|---|---|---|---|---|
| `doc-inline` (default) | `0 0 960 600` | 8:5 | 1920×1200 | standard | Body-width diagram in a report, walkthrough, or README (zero clipping at 1280px+) |
| `doc-wide` | `0 0 1280 720` | 16:9 | 2560×1440 | standard | Full-bleed standalone page (`max-width >= 1360px` only — never inside narrow padded cards!) |
| `slide-16x9` | `0 0 1280 720` | 16:9 | 2560×1440 | presentation | Deck slide, projected |
| `slide-4x3` | `0 0 1024 768` | 4:3 | 2048×1536 | presentation | Legacy deck templates |
| `social-og` | `0 0 1200 632` | ~1.9:1 | 2400×1264 | presentation | Link preview card |
| `social-square` | `0 0 1080 1080` | 1:1 | 2160×2160 | presentation | Feed post, carousel |
| `print-a4-landscape` | `0 0 1120 792` | ~1.41:1 | @3 → 3360×2376 | print | A4 landscape, ~10mm margins at 96dpi |
| `print-a3-landscape` | `0 0 1584 1120` | ~1.41:1 | @3 → 4752×3360 | print | A3 landscape, ~10mm margins at 96dpi |
| `print-letter-landscape` | `0 0 1056 816` | ~1.29:1 | @3 → 3168×2448 | print | US Letter landscape |
| `fit` | derived from content | any | @2 | standard | Side-by-side comparison panes (`0 0 540 320`) or tight custom frames |

### Zero horizontal clipping on desktop (`1280×800` / `1440×900`) and readable scroll on mobile (`390px`)

1. **Match `min-width` to `viewBox` width inside `.diagram-container { width: 100%; overflow-x: auto; }`**, and **size the `viewBox` to fit inside desktop containers with zero clipping**:
   - Single-diagram HTML reports/walkthroughs: keep `viewBox` width at **`960`–`1080`** inside a `max-width: 82rem` (`1312px`) container so `1280px` and `1440px` viewports render **100% of the diagram with zero horizontal scrollbar and zero right-edge clipping**. Never put a `1280px` `min-width` SVG inside a `1200px` padded card or an `overflow: hidden` wrapper!
   - Side-by-side Before/After comparison grids (`grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px`): use **`viewBox="0 0 540 ..."`** (`min-width: 540px` per pane, or `0` above mobile when responsive) inside `.diagram-container { overflow-x: auto; }` so both panes (`2 × 540 + 20 + 64 = 1164px < 1280px`) fit side by side at `1280×800` and `1440×900` with zero clipping!
2. **Release in `@media print`** (placed *after* the `svg` rule):

```css
.diagram-container { width: 100%; overflow-x: auto; }
svg { width: 100%; min-width: 960px; display: block; }
@media print {
  .diagram-container { overflow-x: visible; }
  svg { min-width: 0; }
}
```

### Deriving `fit`

Round the content bounding box **up** to the next multiple of 4, then add 40px outer margin on every side (24–32px in compact 540px comparison panes), plus 60px at the bottom if a legend strip is present.

### Type ramp per size class

Linear `Inter` (`Inter 600` / `Inter regular`) and GitHub `Monaspace Neon` govern all diagram type. Every `font-size` in SVG diagrams is one of the role values below or one of the named exceptions:

| Role | standard | presentation | print |
|---|---|---|---|
| Title (Inter 600) | 28 | 40 | 32 |
| Node name (Inter 600) | 12 | 16 | 12 |
| Code slot (Monaspace Neon) | 9 | 12 | 9 |
| Arrow label (Monaspace Neon) | 8 | 12 | 8 |
| Eyebrow / tag (Monaspace Neon) | 8 | 8 | 8 |
| Node box min height | 48 | 64 | 48 |
| Min gap between nodes | 24 | 40 | 24 |

| Exception | Font | Sizes |
|---|---|---|
| Dense annotation: legend keys, axis ticks, chart data labels, source lines, external metadata | Monaspace Neon or Inter regular | 7 to 11, half steps allowed |
| Chart series, row, or prominent node name: bar category, line/bump series, gantt row, walkthrough node title | Inter 600 | 10 to 13 |
| Group heading, entity heading, or italic callout | Inter 600 or Inter regular | 14 |
| Decorative watermark numerals at or under 0.08 opacity | any | any |

### Registered legacy sizes

Pre-existing shipped example sizes below 7px or above 16px remain frozen in this table (`scripts/verify-docs-sync.py`):

| File | Sizes | What they are |
|---|---|---|
| `assets/example-data-flow.html` | Monaspace Neon 5, Monaspace Neon 6 | chip text and role label, both set in CSS |
| `assets/example-data-flow-dark.html` | Monaspace Neon 5, Monaspace Neon 6 | chip text and role label, both set in CSS |
| `assets/example-data-flow-full.html` | Monaspace Neon 5, Monaspace Neon 6 | chip text and role label, both set in CSS |
| `assets/example-process.html` | Monaspace Neon 6 | role chip |
| `assets/example-process-dark.html` | Monaspace Neon 6 | role chip |
| `assets/example-process-full.html` | Monaspace Neon 6 | role chip |
| `assets/example-queue-animated.html` | Inter 600 22, Inter 600 24 | two fill counters |
| `assets/example-treemap.html` | Inter 600 7, Inter 600 7 | two cell index glyphs |
| `assets/example-treemap-dark.html` | Inter 600 7, Inter 600 7 | two cell index glyphs |
| `assets/example-treemap-full.html` | Inter 600 7, Inter 600 7 | two cell index glyphs |

### Safe areas

- **All presets:** 40px outer margin (24–32px in `540px` split-comparison frames); legend strip is the bottom 60px.
- **`social-og`:** keep outer 64px clear on every side.

---

## 3. Detail level and progressive disclosure

| Level | Nodes on canvas | Edges | Progressive disclosure |
|---|---|---|---|
| `faithful` | ≤24, zoned | ≤32 | Concrete ports/types on canvas or in `[data-disclosure-panel]` |
| `balanced` (default) | ≤9 (`≤12` import) | ≤12 (`≤16` import) | Plain-English *Why* on canvas; concrete classes/adapters (*What*) in click-to-disclose drawer |
| `simplified` | ≤7 | ≤9 | Single-label capabilities and outcomes only; zero extra annotations |

Above 9 nodes or >1 scenario or subsystem, split into a multi-page HTML suite (`index.html` + `pages/*.html`).

---

## 4. Audience level and label hygiene

| Layer | Labels | Allowed | Strictly banned |
|---|---|---|---|
| **Layer 0 (`Purpose` & What/Why)** | Plain English | `[data-purpose]` (1–2 sentences right under `<h1>`); 1-sentence **What** + 1-sentence **Why** per sub-step | Corporate executive-overview headers, `<code>` tags, class/method/flag soup |
| **Layer 1 (Progressive sub-step canvases = `Why`)** | Single concise node names (`Event Producer`, `Dispatch Guardrail`, `EmailAdapter`) | Strictly ONE `<text>` per node box (`No captions in nodes — break into another progressive sub-step instead`), concise plain arrow verbs (`publishes`, `claims key`), neutral or git-diff RED/GREEN matched to the §1 walkthrough archetype across `[data-substep]` sections | Secondary captions or `'Inspect +'` lines inside boxes, rectangular category badges (`CLIENT STATE`), `BASE FIX` meta-arrows |
| **Layer 2 (Click-to-disclose panel = `What`)** | Exact engineering identifiers in `Monaspace Neon` | Every concrete class, module, or adapter (`NotificationDispatcher`, `EmailAdapter`, `PushAdapter`, `WebhookAdapter`, `SmsAdapter`), methods, endpoints, source lines | Hand-wavy omissions (`"various adapters"`) |

### Non-Latin labels

Extend `'Inter Variable', 'Inter'` with CJK sans fallbacks when labels contain Japanese, Korean, or Chinese:

```svg
<text font-family="'Inter Variable', 'Inter', 'Hiragino Sans', 'Noto Sans JP', 'Yu Gothic', sans-serif">認証サービス</text>
<text font-family="'Inter Variable', 'Inter', 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif">인증 서비스</text>
<text font-family="'Inter Variable', 'Inter', 'PingFang SC', 'Noto Sans SC', 'Microsoft YaHei', sans-serif">认证服务</text>
<text font-family="'Inter Variable', 'Inter', 'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', sans-serif">認證服務</text>
```

For mono technical identifiers with CJK fallbacks, lead with `'Monaspace Neon'` followed by `'Noto Sans Mono CJK KR'` / `'Noto Sans Mono CJK TC'` and `monospace`. Budget **1em per full-width CJK glyph** and hold a **12px floor**.

---

## 5. Fidelity ledger

When an import merges, collapses, or drops source nodes, report a concise fidelity ledger in chat after the file path.

---

## 6. Checklist

- [ ] Format (`html` multi-page suite or standalone page), size preset, detail level, and progressive-disclosure sub-steps set?
- [ ] Mandatory `Purpose` (`[data-purpose]`, 1–2 sentences, zero `<code>`) under `<h1>`, plus 2-column **What** (1 sentence) + **Why** (1 sentence) before each sub-step diagram?
- [ ] Strictly ONE `<text>` element per SVG node box (zero captions in nodes, zero category badges)?
- [ ] Linear `Inter` + GitHub `Monaspace Neon` only (zero banned fonts)?
- [ ] Git-diff RED (`removed*`) for problem/previous states and GREEN (`added*`) for proposed/added fixes in both Light and Dark skins?
- [ ] Zero horizontal clipping at `1280×800` and `1440×900`, and `@media print` releases `min-width` and expands `[data-disclosure-panel]`?
- [ ] Accessible `<svg role="img" aria-labelledby="...">` with prefixed `<title>` and `<desc>` IDs?
