# Annotation Callout (Inter italic aside)

Use for concise marginalia — an italic sans pointer that marks one non-obvious constraint without competing with the primary diagram grammar. Linear's brand typography uses zero serif faces, so callouts use `Inter` italic (`{callout}` from [`style-guide.md`](style-guide.md)).

## Grammar

```svg
<!-- 1. Inter italic text: the `callout` role from style-guide.md -->
<text x="904" y="36" fill="var(--color-muted)" font-size="14" font-style="italic"
      font-family="{callout}" letter-spacing="-0.011em" text-anchor="end">locks cart version before capture</text>
<!-- 2. Dashed Bézier leader -->
<path d="M 820 44 Q 700 84 520 216" fill="none"
      stroke="var(--color-rule-solid)" stroke-width="1" stroke-dasharray="4,3"/>
<!-- 3. Landing dot -->
<circle cx="520" cy="216" r="2" fill="var(--color-muted)"/>
```

## Rules
- Keep callouts in `Inter` (`--font-sans`) italic — never introduce any serif display font.
- Dashed path (`stroke-dasharray="4,3"`) distinguishes the callout leader from flow arrows.
- Place callouts in outer margins (top-right, bottom-left). Never inside the active node grid.
- Max 2 callouts per diagram. Prefer progressive-disclosure drawers (`[data-disclosure-panel]`) when explaining concrete classes or edge cases.

## Colors

| Intent | Text | Leader |
|---|---|---|
| Neutral aside | `muted` | `rule-solid` |
| Problem note | `removed` | `removed-border` |
| Guardrail note | `added` | `added-border` |
| Focal / accent | `accent` | `accent` |

## Anti-patterns
- Any serif font family (banned across the design system).
- Solid arrow leader (reads as a runtime flow arrow).
- Callouts crossing primary arrows or lifelines.
- Using a callout to dump code identifiers that belong in a progressive-disclosure panel.
