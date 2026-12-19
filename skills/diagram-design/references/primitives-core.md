# Core SVG primitives

Routed from SKILL.md §6. SKILL.md keeps the six connector rules as one line each, the arrow roles, and a one-line node box summary. This file holds the markup and the long form of every rule.

Type-specialized primitives (lifeline, activation bar, region) live in the relevant type reference linked in SKILL.md §3.

Bind SVG fills and strokes to CSS custom properties (`var(--color-paper)`, `var(--color-card)`, `var(--color-ink)`, `var(--color-muted)`, `var(--color-removed-surface)`, `var(--color-removed-border)`, `var(--color-added-surface)`, `var(--color-added-border)`) so Light and Dark themes switch natively without hardcoded light-mode hex overrides. Resolve `{node-name}`, `{sublabel}`, `{eyebrow}`, `{arrow-label}`, `{title}`, and `{callout}` against [`style-guide.md`](style-guide.md) (`Inter Variable` / `Inter` for prose and node names; `Monaspace Neon` with `monospace` fallback for technical tokens).

## Background

**Default: clean paper, no dot pattern.** Single `<rect>` filled with `var(--color-paper)`.

```svg
<rect width="100%" height="100%" fill="var(--color-paper)"/>
```

**Optional: dotted paper variant.** For standalone editorial hero diagrams, opt in with a quiet `dots` pattern:

```svg
<defs>
  <pattern id="dots" width="22" height="22" patternUnits="userSpaceOnUse">
    <circle cx="1" cy="1" r="0.9" fill="var(--color-rule-solid)"/>
  </pattern>
</defs>
<rect width="100%" height="100%" fill="var(--color-paper)"/>
<rect width="100%" height="100%" fill="url(#dots)" opacity="0.5"/>
```

## Arrow markers (neutral + git-diff semantic markers)

Prefix marker IDs per SVG (`<slug>-arrow`, `<slug>-arrow-removed`, `<slug>-arrow-added`) when multiple SVGs share a page so IDs never collide:

```svg
<marker id="arrow" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="var(--color-muted)"/>
</marker>
<marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="var(--color-accent)"/>
</marker>
<marker id="arrow-link" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="var(--color-link)"/>
</marker>
<marker id="arrow-removed" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="var(--color-removed-border)"/>
</marker>
<marker id="arrow-added" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="var(--color-added-border)"/>
</marker>
```

| Arrow | Stroke | When |
|---|---|---|
| Default | `var(--color-muted)` | Internal, neutral flow |
| Problem / Removed | `var(--color-removed-border)` | Broken path, race condition, or removed route (git-diff RED) |
| Guardrail / Added | `var(--color-added-border)` | Protected path, new safety check, or added route (git-diff GREEN) |
| Accent | `var(--color-accent)` | Neutral focal path (non-diff diagrams only) |
| Link-blue | `var(--color-link)` | HTTP/API calls, external systems |
| Dashed | `stroke-dasharray="5,4"` + semantic color | Optional, passive, return, async, or removed edge |

**Draw arrows before boxes** so z-order puts lines behind nodes. **Never draw an arrow across comparison frames** (`BASE FIX`, `BECOMES`) connecting a Before/Problem diagram to an After/Proposed diagram.

## Mandatory connector rules

These six rules are **non-negotiable**. Run `python3 scripts/verify_geometry.py <file>` to verify before producing any diagram.

1. **Rounded right-angle (orthogonal) connectors are mandatory.** Never use diagonal `<line>` or straight slanted paths between nodes that don't share an x or y axis. Every bend must be a quarter-arc with `r=8` (`r=6` minimum for tight layouts). Reserve plain straight `<line>` only for connections whose endpoints share the same x or y coordinate. Connectors leave and enter perpendicular to the edge, at least 8px from a corner.
2. **Label-to-connector margin: 6–10px gap, always.** Place the label centered above (or beside, for vertical segments) the line with a **minimum 6px gap** between the mask rect edge and the connector stroke. Never let the mask rect touch or overlap the stroke.
3. **No overlapping connectors.** Two connectors must never share the same stroke path or run stacked. Offset parallel routes by ≥12px, and apply the bridge/hop primitive at single crossings.
4. **Shared edge → fan the attach points.** When two or more connectors enter or exit the same edge of a box, spread attach points evenly (`L * k / (N + 1)`) with ≥12px spacing (8px minimum on very small boxes).
5. **A connector must not pass behind a box that isn't its source or destination** — reroute around intervening boxes. Only when geometrically unavoidable: use `stroke-dasharray="4,3"`, place the label at the visible end, and land no marker on the intervening box.
6. **A label mask must not overlap a node drawn after it.** Place the label on a segment running through open canvas clear of endpoint boxes. Verify with `python3 scripts/verify_geometry.py <file>`.

## Node box — clean scannable pattern (zero category badges)

Never add rectangular `rx=2` type-tag badges (`CLIENT STATE`, `GATEWAY BRANCH`, `STAGE 1 HAZARD`, `API`) inside node boxes, and never stuff cryptic shorthand (`modifyBasket drop · no tab sync`, `400 loop`) into sublabels. Sublabels are **optional** and allowed only when plain, self-explanatory, and load-bearing.

```svg
<!-- Clean neutral node (opaque var(--color-card) fill masks connectors behind it) -->
<rect x="X" y="Y" width="W" height="H" rx="6" fill="var(--color-card)" stroke="var(--color-ink)" stroke-width="1"/>
<text x="CX" y="CY" fill="var(--color-ink)" font-size="13" font-weight="600"
      font-family="{node-name}" letter-spacing="-0.01em" text-anchor="middle">Plain Human Label</text>
<!-- Optional sublabel: include ONLY when concrete and self-explanatory -->
<text x="CX" y="CY+17" fill="var(--color-muted)" font-size="10"
      font-family="{sublabel}" letter-spacing="0" text-anchor="middle">POST /checkout</text>
```

### Interactive progressive-disclosure node (`Why` on canvas → `What` on click)

When a high-level node abstracts over concrete implementations (such as `All Payment Gateways Protected` covering four concrete gateway classes), keep the canvas label plain and wire `data-disclose` to a `[data-disclosure-panel]` drawer (`assets/template-walkthrough.html`):

```svg
<g class="node-interactive" data-disclose="panel-protected-gateways"
   role="button" tabindex="0" aria-expanded="false" aria-controls="panel-protected-gateways">
  <rect x="X" y="Y" width="W" height="H" rx="6"
        fill="var(--color-added-surface)" stroke="var(--color-added-border)" stroke-width="1.2"/>
  <text x="CX" y="CY-4" fill="var(--color-ink)" font-size="13" font-weight="600"
        font-family="{node-name}" letter-spacing="-0.01em" text-anchor="middle">All Payment Gateways Protected</text>
  <text x="CX" y="CY+14" fill="var(--color-added)" font-size="11" font-weight="500"
        font-family="'Inter Variable', 'Inter', sans-serif" letter-spacing="0" text-anchor="middle">Inspect all 4 gateways +</text>
</g>
```

## Arrow labels — always mask, always with margin

```svg
<!-- Mask sits 6–8px clear of the connector stroke at ARROW_Y -->
<rect x="MID_X-28" y="ARROW_Y-20" width="56" height="12" rx="2" fill="var(--color-paper)"/>
<text x="MID_X" y="ARROW_Y-11" fill="var(--color-soft)" font-size="9"
      font-family="{arrow-label}" text-anchor="middle" letter-spacing="0">verifies</text>
```

Rules:

- Concise plain-English verb (`verifies`, `locks cart`) or real protocol (`HTTPS`, `SQL`), centered on segment midpoint. Never cryptic slop (`CARD K1 · 400`, `FALSE FLAGS`).
- **Mandatory 6–10px gap** between the mask rect and the arrow stroke.
- Never `writing-mode` vertical.

**Font width budget.** Use the `style-guide.md` budget (`0.60em` sans / `0.62em` mono per Latin char, `1.0em` per full-width CJK char). Always include `monospace` at the end of monospace SVG `font-family` attributes (`'Monaspace Neon', ui-monospace, SFMono-Regular, Menlo, monospace`) and write literal numeric `letter-spacing` values so `scripts/self_check.py` measures box fit accurately.

## Legend — horizontal strip at the bottom

**Never put the legend inside the diagram area.** Place as a horizontal strip after all nodes, with ~60px of extra `viewBox` height:

```svg
<line x1="32" y1="LEGEND_Y-8" x2="VIEWBOX_W-32" y2="LEGEND_Y-8"
      stroke="var(--color-rule-solid)" stroke-width="0.8"/>
<text x="32" y="LEGEND_Y+8" fill="var(--color-muted)" font-size="8" font-weight="600"
      font-family="{eyebrow}" letter-spacing="0.06em">LEGEND</text>
```

## Accessible SVG contract

SKILL.md §12 lists these six points one line each; this is the long form.

1. Its `<svg>` carries `role="img"` and `aria-labelledby` naming the diagram's `<title>` and `<desc>`.
2. `<title>` is the first child of `<svg>`, before `<defs>`.
3. The IDs are prefixed per diagram: `<slug>-title` / `<slug>-desc`. Bare `title` / `desc` IDs and duplicate IDs across multiple SVGs on the same page are rejected by `scripts/self_check.py`.
4. `<title>` is the short name of the subject — roughly 60 characters or fewer.
5. `<desc>` is one plain-English sentence stating what the diagram shows (meaning, not shape geometry).
6. Decorative-only SVG, such as icon glyphs, carries `aria-hidden="true"` instead.
