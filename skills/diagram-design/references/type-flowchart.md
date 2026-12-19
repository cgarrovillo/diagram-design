# Flowchart

**Best for:** decision logic, algorithms, user-facing branching flows ("Should I…?"), onboarding routing, support-triage trees.

**Not this type:** people and paperwork moving through an administrative procedure, with handoffs, delays, inspections and filing → **Procedure chart** (`type-procedure-chart.md`). There a diamond means *inspection*; here it means *decision*. Never mix the two meanings in one legend.

## Layout conventions
- Shape carries type, not color:
  - **Oval** (`rx=20`) — start / end
  - **Rectangle** (`rx=6`) — step / action
  - **Diamond** — decision (≤3 exits)
  - **Small filled ink dot** (`r=4`) — merge point where branches rejoin
- Every step rectangle (`rx=6`) and decision diamond holds **strictly ONE `<text>` element**. No captions in nodes — if a step needs extra explanation, break the diagram down into another progressive sub-step.
- Flow runs top→down. From a diamond, conventional exits: Yes to the right, No below — but label every outgoing arrow regardless.
- Use git-diff green (`added*`) on a verified/guardrail branch and git-diff red (`removed*`) on a rejected/failure branch (or neutral `accent` on the single most consequential decision in non-diff flows) — never highlight every decision.
- If two arrows must cross, use a small arc jump on one so the crossing is readable.

## Anti-patterns
- Using fill color to signal node type (shape does that).
- Decision diamond with 4+ exits — refactor into nested diamonds.
- Unlabeled decision branches.

## Examples
- `assets/example-flowchart.html` — minimal light
- `assets/example-flowchart-dark.html` — minimal dark
- `assets/example-flowchart-full.html` — full editorial
