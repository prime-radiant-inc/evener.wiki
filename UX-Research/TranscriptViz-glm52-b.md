# Interaction-centric exploration

**lunaroute/glm-5.2-vision · glm52-b**

Filtering, comparison, query-driven views, brushing/linking — the visualization as an instrument panel the user actively plays.

### [Query-Rift — Query-Driven Transcript Atlas](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-1.html)
![Query-Rift — Query-Driven Transcript Atlas](UX-Research/transcript-viz/thumbs/glm52-b-1.png)

A query-driven filtered strip + brush-linked detail pane.

**Comprehension Value** — “What happened in this session, filtered to the structures I care about right now?” Type or click query clauses (“delegates that errored”, “jobs > 30s”, “compaction boundaries”); the strip dims non-matching turns and highlights matches; a cyan brush scopes the linked detail list.

**Long-Session Scaling** — Constant-width strip regardless of turn count; query collapses irrelevant turns (dimmed) and keeps relevant ones highlighted, so 245 turns / 1,600 tools / 3 compactions stay navigable.

[Interactive mockup (raw HTML — download & open locally)](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-1.html) · [Slot README](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/README.md)

### [Delegate Cascade — Interactive Delegation Tree Explorer](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-2.html)
![Delegate Cascade — Interactive Delegation Tree Explorer](UX-Research/transcript-viz/thumbs/glm52-b-2.png)

An interactive 3-level delegation tree laid out by spawn time.

**Comprehension Value** — “Who spawned whom, when, and at what cost — and how do sibling delegates compare side-by-side?” Each node shows a token-spend sparkline, tool count, wall time, outcome; root timeline lane overlays each delegate's active span; click two siblings to compare.

**Long-Session Scaling** — Delegation forms a bounded tree, not a linear list — a 7-node, 3-level tree stays legible across hundreds of turns and thousands of tool calls because hierarchy compresses the list.

[Interactive mockup (raw HTML — download & open locally)](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-2.html) · [Slot README](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/README.md)

### [Cost & Compaction Atlas — Cost-over-Time Explorer](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-3.html)
![Cost & Compaction Atlas — Cost-over-Time Explorer](UX-Research/transcript-viz/thumbs/glm52-b-3.png)

A two-axis stacked bar chart showing token/context cost over turns with compaction boundaries as phase walls.

**Comprehension Value** — “How does the session's token/context cost evolve, and how do compaction boundaries re-partition the session into phases I can compare?” Tool-type filter toggles, error markers, job spans, and a phase scrubber comparing pre/post-compaction side-by-side.

**Long-Session Scaling** — Constant-width x-axis maps any turn count into the same space; compaction partitions long sessions into legible phases; tool-type toggles keep the chart from drowning in call volume.

[Interactive mockup (raw HTML — download & open locally)](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/idea-3.html) · [Slot README](https://raw.githubusercontent.com/wiki/prime-radiant-inc/evener/UX-Research/transcript-viz/glm52-b/README.md)

---
[← Back to UX research index](UX-Research/Transcript-Viz-Proposals)