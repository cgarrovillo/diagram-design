# Layer Stack

**Best for:** OSI model, CSS cascade, context hierarchy, tech stack, abstraction layers, memory hierarchy.

## Layout conventions
- Horizontal bands stacked vertically. Each layer is a full-width rectangle (same x, same width). 4–6 layers total.
- Layer height 48–60px, width typically 800–880px inside a 960–1000px viewBox.
- Each layer rectangle holds **one primary `<text>` layer name** (`node-name` role, 13–14px 600); place any layer index (`L3`, `07`) in the left margin outside the box and move technical notes into progressive sub-steps or `[data-disclosure-panel]` drawers (no captions in nodes).
- Border between layers: 1px hairline `var(--color-rule-solid)`. Outer silhouette 1px `ink` or `muted`.
- Fills: either alternating subtle shades (`card` / `paper-2`) OR all `card` with hairline dividers. Pick one and hold it.
- Direction indicator on the LEFT margin (outside the stack): small up/down arrow + `eyebrow`-role label (`abstraction ↑`, `packets ↓`).
- Git-diff `added*` / `removed*` (for new or broken layers) or neutral `accent` on **one** focal layer — the bottleneck, guardrail, or layer under discussion.

## Anti-patterns
- Layers that aren't actually hierarchical (use swimlane or architecture).
- Skipped numbering (missing L4 between L3 and L5 without explanation).
- Every layer a different color — hierarchy invisible.
- Inconsistent layer heights without reason.

## Examples
- `assets/example-layers.html` — minimal light
- `assets/example-layers-dark.html` — minimal dark
- `assets/example-layers-full.html` — full editorial
