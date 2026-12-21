# Architecture delta

**Best for:** explaining a system migration, guardrail introduction, service extraction, or topology redesign through synchronized Before / After snapshots using git-diff semantic colors (`removed` red vs. `added` green) and redundant `+` / `−` encodings.

**Not this type:**

- One system snapshot → **Architecture** (`type-architecture.md`).
- Attribute-only differences without a topology story → a **comparison table**.
- Requests over time → **Sequence** (`type-sequence.md`); deployment phases → **Timeline** (`type-timeline.md`).
- Multi-scenario engineering studies with several independent bugs → build a **multi-page HTML walkthrough** (`assets/template-walkthrough.html`, `index.html` + one dedicated `.html` page per distinct problem-and-guardrail pair) rather than cramming multiple unrelated failures into one delta diagram.

## Layout conventions

- **Two parallel topologies or vertical progressive sub-steps — zero cross-diagram meta-arrows.** For strict structural audits, use **Before · Changes · After** (`<svg data-diagram="architecture-delta">`); for interactive problem-vs-guardrail walkthroughs (`assets/template-walkthrough.html`), start with `<h1>` + `Purpose` (`[data-purpose]`) and unfold vertically across `S_1 .. S_N` progressive `[data-substep]` sections (`S_1` baseline → `S_2 .. S_m` one git-diff RED failure delta per step → `S_{m+1} .. S_{N-1}` one git-diff GREEN guardrail delta per step → `S_N` concrete constituent single-label nodes + `[data-disclosure-panel]`). **Never draw a connector (`BASE FIX`, `FIXED BY`, `BECOMES`) from a Before diagram into an After diagram.**
- **One problem per page.** Never mash multiple distinct bugs (`"Duplicate Send, Stale Cache, Dropped Event"`) into a single summary box. Give each distinct scenario its own dedicated `.html` page in a multi-page suite (`index.html` + `pages/*.html`).
- **No captions in nodes + concrete progressive disclosure (`Why` → `What`).** Every node box holds **strictly ONE `<text>` element** (`Inter` 600). **No captions in nodes. If a node seems to need a caption, break the diagram down into another progressive sub-step.** Never add secondary caption lines, `'Inspect +'` lines, or rectangular category badges (`CLIENT STATE`, `ADAPTER BRANCH`). Unpack abstract targets into every real adapter, handler, or service class (`NotificationDispatcher`, `EmailAdapter`, `PushAdapter`, `WebhookAdapter`, `SmsAdapter`) in the concrete sub-step and wire `[data-disclose]` to `[data-disclosure-panel]`.
- **Keep the mental map stable.** Copy Before coordinates into After; move a retained component only when relocation is part of the story (`MOVED`).
- **Panel positions are not component positions.** In `<svg data-diagram="architecture-delta">`, put each snapshot in one `<g transform="translate(x y)">` and write component bounds and relationship paths in local coordinates on a 4px pitch.
- **Budget:** at most **8 unique components**, **10 unique relationships**, and **8 ledger entries** across the comparison. Split larger migrations into separate pages (`pages/01-<slug>.html`, `pages/02-<slug>.html`).
- **Connectors:** rounded orthogonal routing (`r=8` or `r=6` min), drawn before components.

## Git-diff semantic colors and redundant encoding

Problem / removed states use **git-diff RED** (`--color-removed`, `--color-removed-border`, `--color-removed-surface`) and proposed / added guardrails use **git-diff GREEN** (`--color-added`, `--color-added-border`, `--color-added-surface`) in both Light and Dark skins (`style-guide.md`), always paired with non-color prefixes (`−`, `+`, `Δ`) and line patterns so meaning never relies on hue alone.

| State | Meaning | Git-diff color role | Non-color treatment |
|---|---|---|---|
| `unchanged` | Same identity, semantics, position, and endpoints | `card` fill, `ink` / `muted` stroke | Plain solid outline; no ledger entry |
| `added` / **ADDED** | New guardrail or component present in After | `added-surface` fill, `added-border` stroke, `added` text | `+` prefix; solid `1.2px` outline |
| `removed` / **REMOVED** | Legacy gap or broken path present only in Before | `removed-surface` fill, `removed-border` stroke, `removed` text | `−` prefix and dashed outline/path |
| `changed` / **CHANGED** | Retained object whose semantic signature differs | `removed*` in Before → `added*` in After (or `accent*` neutral) | `Δ` prefix, plus old → new ledger entry |
| `moved` / **MOVED** | Retained component whose local x or y differs | `card` fill, `ink` stroke | Position marker + relocation ledger entry |
| `rewired` / **REWIRED** | Retained relationship whose ordered endpoints differ | `removed-border` old / `added-border` new | Distinct dash/marker + old → new endpoints in ledger |

## Public HTML metadata contract (`data-diagram="architecture-delta"`)

When producing a single-SVG three-panel `architecture-delta` audited by `scripts/verify-architecture-delta.py`, all attributes below are required where applicable; IDs match `[A-Za-z][A-Za-z0-9_.:-]*` with no whitespace.

### Diagram and snapshots

Exactly one `<svg data-diagram="architecture-delta">` with accessible `<title>` and `<desc>`. Two direct child `<g>` elements declare `data-snapshot="before"` and `data-snapshot="after"`, each with identical `data-grid="<width> <height> <pitch>"` and `transform="translate(<x> <y>)"`.

### Components

Each component `<g>` declares `data-kind="component"`, `data-object-id`, `data-status` (`unchanged|added|removed|changed|moved|changed moved`), and nonempty `data-signature`, containing one direct `<rect data-role="bounds" x="..." y="..." width="..." height="...">` aligned to the grid pitch.

### Relationships

Each relationship `<path>` inside a snapshot declares `data-kind="relationship"`, `data-object-id`, `data-status` (`unchanged|added|removed|changed|rewired|changed rewired`), `data-signature`, `data-from`, and `data-to` resolving within the same snapshot. `d` starts with one absolute `M` followed by absolute `L`, `H`, `V`, `Q`, or `C` segments meeting source and target perimeters within 2px.

### Status, signature, and ledger rules

- An ID only in Before is `removed`; an ID only in After is `added`.
- Signatures differ **if and only if** `changed`; local `(x,y)` differs **if and only if** `moved`; `(data-from,data-to)` differs **if and only if** `rewired`.
- Each ledger entry is a visible `<text data-change="ADDED|REMOVED|CHANGED|MOVED|REWIRED" data-target="<id>">` outside both snapshots whose text begins with that uppercase change word.

## Verification

Run `python3 scripts/verify-architecture-delta.py --all` (for `data-diagram="architecture-delta"` files), `python3 scripts/self_check.py <file>`, and `python3 scripts/verify_geometry.py <file>`.

## Anti-patterns

- **Cross-comparison meta-arrows (`BASE FIX`, `SERIALIZE`, `FIXED BY`)** drawn between a Before/Problem diagram and an After/Proposed diagram. They are parallel state spaces, never runtime peers!
- **Omnibus multi-bug boxes** (`"Duplicate Send, Stale Cache, Dropped Event"`) — split into one dedicated page/diagram per problem.
- **Vague hand-wavy summary boxes** (`"Every Adapter Protected"`) without progressive disclosure enumerating every concrete adapter, module, or service class.
- **Category badges or inner node captions** (`CLIENT STATE`, `ADAPTER BRANCH`, `'Inspect +'`, or multi-line shorthand inside boxes).
- Non-diff palette hues for problem vs. solution instead of accessible git-diff RED (`removed*`) vs. GREEN (`added*`).
- Two independently arranged snapshots that manufacture apparent movement, or color-only status with no `+`/`−` text marker.

## Examples

- `assets/template-walkthrough.html` — multi-page progressive-disclosure comparison walkthrough (`− Current problem` in git-diff red vs. `+ Proposed guardrail` in git-diff green, with click-a-node concrete class disclosure).
- `assets/example-architecture-delta.html`, `example-architecture-delta-dark.html`, `example-architecture-delta-full.html` — three-panel `data-diagram="architecture-delta"` snapshots.
