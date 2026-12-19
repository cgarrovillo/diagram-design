# Nested Containment

**Best for:** hierarchy through containment — scope boundaries, trust zones, folder nesting, blast radius. Outer = broader, inner = more specific.

## Layout conventions
- 3–5 rounded rectangles (`rx=8`), nested with consistent inset padding (24–32px horizontal, 32–36px vertical recommended).
- Each level labeled at the top-left in the `eyebrow` role (7–8px, letter-spacing 0.14em). Labels sit on a paper-colored mask rect over the ring's top border.
- Stroke hierarchy: outer rings subtle (`var(--color-rule-solid)`), progressing to `muted`, to `ink`, to `accent` (or git-diff `added-border` / `removed-border`) at the innermost focal scope.
- Fills step up subtly from outer to inner: `paper` → `paper-2` → `accent-tint` (or `added-surface` / `removed-surface`) on the innermost scope.
- Optional file-icon glyph (folded-corner rect) inside each level hints at scope content.
- Italic `callout`-role asides (see `references/primitive-annotation.md`) — 1–2 max.

## Anti-patterns
- More than 6 levels (information disappears inward).
- Irregular padding between levels — unaligned nesting looks accidental.
- Content inside rings that isn't part of the hierarchy — use a sibling diagram.
- Neutral `accent` on multiple levels — hierarchy collapses.

## Examples
- `assets/example-nested.html` — minimal light
- `assets/example-nested-dark.html` — minimal dark
- `assets/example-nested-full.html` — full editorial
