# Optional animation

Animation explains a complete static diagram; it never supplies missing meaning and **never ghosts unselected diagram cards into disabled-looking gray overlays**. Load this reference only when motion is explicitly requested or materially clarifies ordered progression. For interactive Before/After walkthroughs and click-to-disclose architectural detail (`Why` → `What`), use [`assets/template-walkthrough.html`](../assets/template-walkthrough.html) (`<script data-progressive-disclosure>`) instead.

## Modes

Choose one mode per figure with `data-motion-mode="none|reveal|step|loop"`.

| Mode | Behavior | Controls / implementation | Use |
|---|---|---|---|
| `none` | Complete stable figure | No JavaScript | Default, print, screenshot, export, reduced-motion fallback |
| `reveal` | One deterministic autoplay run ending complete | CSS-only for ≤5s; otherwise use the scoped controller | Short ordered explanation; never auto-replay |
| `step` | Starts at the **complete** final state (`step = count`); user steps with Play, Pause, Replay, Previous, Next | Minimal inline JS (`assets/template-motion.html`) | Teaching, ordered stage inspection, policy traces |
| `loop` | One decorative token repeats without changing meaning | CSS-only default | Quiet flow hint; ≥3s cycle |

Only `loop` repeats. `reveal` is the sole sanctioned autoplay mode and finishes complete. `step` mode **initializes at the complete diagram (`step = count`, `data-frame="end"`)** so initial page load never leaves stages faded out!

## Static-first enhancement and legibility contract

1. **Source is complete.** Every semantic node, label, connector, status, and outcome is visible in the HTML/SVG before enhancement.
2. **Never ghost cards below `0.55` opacity.** Unselected or later `[data-motion-item]` steps must remain readable (`opacity: 0.78`, `transform: none` — never low disabled-looking opacity and never `translateY(...)` that detaches boxes from connector endpoints). Highlight the active step (`is-current`) via crisp stroke/outline emphasis while keeping full diagram context legible. Only decorative overlays (`[data-motion-decorative]`) hide at `opacity: 0` when inactive.
3. **Stable capture.** Initial load in `step` mode (`data-frame="end"`), `?motion=static`, print, no-JS, and standalone SVG export expose every node at `opacity: 1` and hide playback chrome in static/print modes.
4. **One clock.** Use `--motion-fast: 160ms`, `--motion-step: 480ms`, `--motion-hold: 720ms`, and `--motion-total` ≤ `8000ms`.
5. **Explicit order.** Mark items `data-motion-item data-step="N"` for integer steps 1–8. At most two semantic items share a step.
6. **Scoped state.** Controls operate on their nearest `[data-motion-root]`; never place a single `data-motion-root` around an entire multi-diagram document!

```css
:root {
  --motion-fast: 160ms;
  --motion-step: 480ms;
  --motion-hold: 720ms;
  --motion-total: 3600ms;
  --motion-ease: cubic-bezier(.2,.8,.2,1);
}
.motion-ready [data-motion-item] {
  opacity: .78;
  transform: none;
  transition: opacity var(--motion-step) var(--motion-ease),
              filter var(--motion-step) var(--motion-ease);
}
.motion-ready [data-motion-item].is-visible,
.motion-ready[data-frame="end"] [data-motion-item],
.motion-ready[data-frame="static"] [data-motion-item] {
  opacity: 1;
  transform: none;
}
.motion-ready [data-motion-item].is-current rect {
  stroke-width: 2;
}
[data-motion-controls][hidden] { display: none !important; }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
  [data-motion-item] { opacity: 1 !important; transform: none !important; }
  [data-motion-decorative] { display: none !important; }
  [data-motion-controls] { display: none !important; }
}
@media print {
  [data-motion-controls], [data-motion-decorative] { display: none !important; }
  [data-motion-item] { opacity: 1 !important; transform: none !important; }
}
```

## Interactive controls and keyboard

Every interactive `step` figure provides native buttons for **Play, Pause, Replay, Previous, and Next**, outside the SVG (`data-motion-action="play|pause|replay|prev|next"`, ≥44×44px targets). Copy `<script data-diagram-controls>` verbatim from [`assets/template-motion.html`](../assets/template-motion.html).

## Progressive disclosure vs. motion

- Use **motion** (`assets/template-motion.html`) only for time-ordered steps within a **single** diagram, with strictly one `<text>` element per node box.
- Use **progressive disclosure** (`assets/template-walkthrough.html` with `<script data-progressive-disclosure>`) for architectural walkthroughs: open with `<h1>` + `Purpose` (`[data-purpose]`), unfold understanding vertically across scrollable `S_1 .. S_N` `[data-substep]` sections (`S_1` baseline → `S_2 .. S_{N-1}` one conceptual delta per step in archetype palette → `S_N` unpacked concrete single-label `[data-disclose]` nodes), and reveal concrete classes, gateways, and `<details>` source anchors in `[data-disclosure-panel]`. In print and no-JS, disclosure panels remain visible so exported PDFs stay complete.

## Anti-patterns

- Dimming `[data-motion-item]` or branch groups below `0.55` opacity so unselected diagram cards look broken or disabled.
- Wrapping multiple separate diagrams in one page-wide `data-motion-root` so stepping one diagram dims cards in another diagram.
- Shifting `[data-motion-item]` boxes with `translateY(8px)` so arrows detach from box borders.
- Unrequested autoplay outside `reveal`, or endless semantic loops.
