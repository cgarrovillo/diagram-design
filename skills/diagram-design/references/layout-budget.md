# Layout grid, per-type budgets, page framing, and progressive disclosure

Routed from SKILL.md §7 and §8. SKILL.md keeps the grid rule in one line, the universal complexity limits, and the split rule. This file holds the full grid table, every per-type budget row, the multi-page split rule, and the mandatory **What / Why** framing contract.

## Layout & Spacing

### 4px grid

**Structural geometry, divisible by 4:** node origins, widths, heights, gaps, padding. Off-grid by design: type sizes (role ramp in `references/output-spec.md`), radii, data-derived positions, text baselines, arrow markers, `.5` offsets that keep 1px strokes crisp, stroke widths, opacity, and the 22×22 dot-pattern.

| Category | Allowed values |
|---|---|
| Node width / height | 80, 96, 112, 120, 128, 140, 144, 160, 180, 200, 240, 320 |
| Gap between nodes | 20, 24, 32, 40, 48 |
| Padding inside boxes | 8, 12, 16 |
| Border radius | 4, 6, 8 |

### Complexity budget (per diagram)

These are the per-type limits. The universal rows in SKILL.md §7 (9 nodes, 12 arrows or transitions, 2 focal elements, 2 annotation callouts, and the motion limits) apply to every type on top of these, and a semantic pattern's own budget in [semantic-patterns.md](semantic-patterns.md) can only tighten them. Two types are the exceptions. SBGN replaces the 9 nodes and 12 arrows rows with its own ceiling below, because a process square is a reaction marker rather than a node and every reaction needs its consumption and production arcs. Procedure chart replaces them with its own step, activity and handoff ceiling below, because each activity is a symbol on a fixed step grid rather than a free node. Their other universal rows still apply, and no other type may exceed 9 nodes or 12 arrows by analogy.

| Limit | Rule |
|---|---|
| Max unique components / relationships / ledger entries (architecture delta) | 8 / 10 / 8 |
| Max admin bands / traffic scopes / nodes (architecture containment) | 2 / 4 / 8 |
| Max lifelines (sequence) | 5 |
| Max combined fragments (sequence) | 1 (default); 2 only if each is single-region `opt`/`loop` |
| Max `alt` regions (sequence) | 2 |
| Max fragment nesting (sequence) | 1 |
| Max lanes (swimlane) | 5 |
| Max lanes / commits / focal (git graph) | 5 / 16 / 2 |
| Max items (quadrant) | 12 |
| Max entities (ER) | 8 |
| Max nesting levels (nested) | 6 |
| Max tree depth | 4 |
| Max org chart depth | 4 |
| Max org chart nodes | 12 |
| Max layers (layer stack) | 6 |
| Max parts / levels / focal parts (exploded axonometric) | 5 / 5 / 1, three detail levels |
| Max tagged rooms or buildings / boxes / focal (axonometric plan) | 8 / 40 / 1 |
| Max circles (venn) | 3 |
| Max layers (pyramid) | 6 |
| Max radar axes | 5 |
| Max radar series | 5 |
| Max focal radar series | 1 |
| Max polar categories | 8 |
| Max polar series | 1 |
| Max focal polar categories | 1 |
| Max bars (bar chart) | 8 |
| Max bars (waterfall) | 8 incl. totals, 1 subtotal |
| Max cells (treemap) | 8 |
| Max series (line chart) | 5 |
| Max tasks (Gantt) | 12 |
| Max stages (steps) | 7, exactly 1 focal stage |
| Max points (scatter plot) | 30 |
| Max series / outliers (box plot) | 8 / 8, 1 focal series |
| Max stages / nodes / flows (sankey) | 3 / 8 / 12 |
| Max categories (fishbone) | 6 bones, 3 sub-causes each |
| Max components / links (wardley) | 9 / 12, 2 movement arrows |
| Max columns / cards (kanban) | 5 / 12 total, 4 per column |
| Max stages / rows (user journey) | 6 / 3, 2 pain markers |
| Max stages / layers (service blueprint) | 6 stages; required customer / frontstage / backstage; optional evidence / support; 1 focal cell |
| Unit Grid | 100 equal cells; 10 × 10; 4px gutters; 1 count; at most 1 focal completed cell |
| Max tasks / precedence links / ranks (schedule network) | 8 / 12 / 5; all critical paths and total float |
| Max steps / element columns / artifacts / activities / handoffs (procedure chart) | 12 / 4 plus 1 personnel column / 3 / 24 / 6, 2 accent elements |
| Max zones / nodes / paths (deployment) | 3 / 6 / 8, 9 artifacts |
| Max nodes / edges (dependency) | 9 / 14, 4 ranks, 1 cycle |
| Max nodes / arcs (arc diagram) | 9 / 14, 1 focal arc |
| Max requirement rows / primary design links / primary verification links (requirement traceability) | 6 / 1 per row / 1 per row, 1 focal row |
| Max stages / commands / events / read models (event modeling) | 6 / 1 per stage / 1 per stage / 1 per stage, 2 accent uses |
| Max rows / field cells (packet structure) | 6 / 9; one bit scale; no cross-row field wrapping |
| Max classes / relationships (UML class) | 7 / 8, 5 members per compartment |
| Max activities / slices / cards (story map) | 5 / 3 / 12 |
| Max tables / columns / FKs (db schema) | 5 / 8 shown / 6 |
| Max macromolecules / processes / compartments / source-sink / arcs (SBGN) | 7 / 6 / 1 / 2 / 16; replaces the 9 nodes and 12 arrows rows |

If you exceed a budget or cover more than one distinct scenario, capability, or subsystem, **split into a multi-page HTML suite** (`index.html` overview hub + dedicated `pages/*.html` files — one concept per page). Never mash multiple problems (`"Duplicate Send, Stale Cache, Dropped Event"`) into one diagram box.

### Page layout: `<h1>` → `Purpose` → Vertical Progressive Sub-Steps

1. **Multi-page HTML suite navigation (whenever >1 concept, scenario, or subsystem)** — `<nav aria-label="Walkthrough pages">` with relative `.html` links (`index.html` + `pages/01-<slug>.html`, `pages/02-<slug>.html`, …) and `aria-current="page"`. Give each distinct concept or scenario its own dedicated `.html` page, and unfold that page vertically through progressive sub-steps.
2. **Minimal header + mandatory `Purpose` block (`[data-purpose]`)** — `h1` (`Inter` `2.0rem`, weight `590`, `-0.022em` tracking) followed immediately below `<h1>` by `<section class="purpose-block" data-purpose>` containing an uppercase `Monaspace Neon` label `Purpose` and a `<p>` of **1–2 plain-English sentences max** with **zero `<code>` identifiers**. Never write corporate executive-overview headers or decorative top meta-eyebrows.
3. **Scrollable `S_1 .. S_N` Prerequisite Concept DAG progression (`[data-substep]`) paired with §3 visual types across 4 Universal Archetypes** — `assets/template-walkthrough.html` provides the progressive-disclosure HTML/CSS/JS shell while §3 (`semantic-patterns.md` + `type-*.md`) selects each step family's visual layout grammar (`Layer stack`, `Sequence`, `Nested`, `Swimlane`, `State machine`, `Database schema`, `Tree`, `Architecture`, or `Flowchart` strictly for decision branching). Derive `N` (`<section class="walkthrough-step" data-substep="1..N">`, `Step k of N`) from the page's prerequisite DAG so every step preserves the active visual type's spatial anchor (band `x`/width in Layer stack, lifeline `x`-columns in Sequence, outer scopes in Nested, state coordinates in State machine) and introduces **strictly one conceptual delta** (`≤3` new bands, messages, scopes, states, or edges; `N = 3..7`, splitting into two pages if `N > 7`) connected by a Linear-style vertical step indicator, with `[data-what]` (1 sentence) + `[data-why]` (1 sentence) before each SVG and **strictly ONE primary `<text>` label per shape**. Select the archetype that matches the engineering task so you never invent a fake red "bug" step when explaining a new feature or existing code:
   - **Bug Fix / Guardrail:** `S_1` Baseline Anchor in the chosen `type-*.md` grammar (plain-English neutral nouns, `0` diff colors) → `S_2 .. S_m` One Concurrent Trigger, Broken Layer Seam, or Failure Branch per step (`−` git-diff RED; split multi-branch races into separate steps) → `S_{m+1} .. S_{N-1}` One Shared Guardrail, Lease Protocol, or Recovery Stage per step (`+` git-diff GREEN) → `S_N` Unpacked Concrete Classes (`[data-disclose]` + `[data-disclosure-panel]` + `<details>` source anchors).
   - **New Feature / Capability:** `S_1` Current Baseline in the chosen `type-*.md` grammar (neutral) → `S_2 .. S_m` Optional Trigger or Capability Gap (neutral or muted, zero fake red bug) → `S_{m+1} .. S_{N-1}` One Added Layer, Exchange, Scope, or State Stage per step (`+` git-diff GREEN) → `S_N` Unpacked Concrete Modules, UI, and APIs.
   - **Subsystem Onboarding / "How X Works":** `S_1` High-Level Structural or Trigger Anchor → `S_2 .. S_{N-1}` One Layer, Actor Exchange, Containment Scope, or Queue Stage per step (neutral palette throughout; zero forced red or green diff colors when nothing changed) → `S_N` Unpacked Concrete Classes and Source Anchors.
   - **Migration / Refactor / Deprecation:** `S_1` Current Callers, Scopes, or Schema (neutral) → `S_2 .. S_m` One Retired Legacy Layer, Path, or Dependency per step (`−` git-diff RED) → `S_{m+1} .. S_{N-1}` One Target Architecture, Protocol, or Schema Stage per step (`+` git-diff GREEN) → `S_N` Unpacked Callers, Adapters, and Cutover.
4. **No prose captions in shapes** — every primary shape (layer band, actor header, nested ring header, state box, tree node, decision diamond, or component box) holds **strictly ONE primary `<text>` element** while keeping type-specific structural indices (`L1..L5` margin labels, masked lifeline messages, `ALT`/`OPT`/`LOOP` guards, masked scope eyebrows) in their documented `type-*.md` positions outside boxes. If a shape seems to need a caption or `What` needs a second sentence, split `S_k` into `S_k` and `S_{k+1}` along its prerequisite DAG.
5. **Diagram container** — clean `overflow-x: auto` wrapper sized so `1280×800` and `1440×900` viewports render with zero horizontal clipping (`viewBox` width `≤ 1080` single figure, pinned `min-width` matching `viewBox` width).
6. **Progressive disclosure drawer (`[data-disclosure-panel]`) & `<details>` source anchors** — concrete class names, every affected adapter, module, or service, methods, and source anchors open on node click/Enter (`<script data-progressive-disclosure>`) and stay visible in `@media print` and no-JS.
7. **Footer** — concise prev/next page navigation or source revision line, hairline top border.

## Purpose and progressive sub-steps

Every walkthrough page opens with a **`Purpose` block (`[data-purpose]`)** immediately below `<h1>`, frames each progressive `[data-substep]` diagram with a **2-column What / Why grid** (`[data-what]` + `[data-why]`), and places concrete engineering identifiers in **click-to-disclose detail panels** (`[data-disclosure-panel]`) and `<details>` source anchors:

```html
<section class="purpose-block" data-purpose aria-labelledby="purpose-heading">
  <h2 id="purpose-heading" class="purpose-label">Purpose</h2>
  <p>Prevent worker retries from sending duplicate alerts to customers when downstream delivery channels time out. Enforcing idempotency keys in one shared dispatch layer protects every delivery adapter uniformly.</p>
</section>

<section class="framing-grid" data-framing aria-label="Diagram context">
  <div class="framing-col" data-what>
    <h3 class="framing-label">What</h3>
    <p>A queue timeout triggers a worker retry while the first delivery attempt already succeeded downstream.</p>
  </div>
  <div class="framing-col" data-why>
    <h3 class="framing-label">Why</h3>
    <p>Without recording delivery keys before external calls, every retry dispatches a duplicate alert to the recipient.</p>
  </div>
</section>
```

Rules:

- **Always start walkthroughs with `Purpose` (`[data-purpose]`)** right under `<h1>`: visible uppercase `Monaspace Neon` label `Purpose`, **1–2 plain-English sentences max**, and **zero `<code>` tags** or code identifiers.
- **1-sentence hard cap** in `[data-what]` and `[data-why]` (and ≤2 sentences on any standalone overview prose) with **zero `<code>` symbol soup** and zero camelCase, PascalCase, or snake_case identifiers — keep concrete class names, method signatures, status codes, and adapter lists inside `S_N` nodes, Layer 2 `[data-disclosure-panel]` drawers, and `<details>` source anchors.
- **No captions in nodes** — strictly one `<text>` element per SVG node box. If a node seems to need a caption, split the step into `S_k` and `S_{k+1}`.
- `background: var(--color-card)`, `border: 1px solid var(--color-rule-solid)`, `border-radius: 6px`, **no `box-shadow`**.
