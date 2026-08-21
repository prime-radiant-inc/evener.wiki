# Transcript-comprehension visualization — 18 proposals (retrospective)

UX research experiment, 2026-08-21 — **round 1: retrospective comprehension of a finished session.** Six design delegates (2 × **kimi/k3**, 2 × **codex-personal/gpt-5.6-sol**, 2 × **lunaroute/glm-5.2-vision**) each proposed 3 visualizations for understanding everything that happened in a very long session on screen.

Every mockup is a self-contained HTML page rendering a synthetic session (≈250–290 turns, 1,500–2,500 tool calls, 3-level delegation, 2–3 compactions, jobs, an error/retry episode). Wiki pages can't render interactive HTML, so each idea embeds a screenshot and links the raw HTML for download.

## [Overview-first navigation](TranscriptViz-k3-a)
*kimi/k3 · k3-a* — The whole session's shape at a glance, with fast jump-to-detail — the owner's minimap intuition, pushed hard.

[![Stratigraphic Minimap](UX-Research/transcript-viz/thumbs/k3-a-1.png)](TranscriptViz-k3-a)
**[Stratigraphic Minimap](TranscriptViz-k3-a)** — The best-possible minimap: five semantic lanes over turn strata with density heat, delegate brackets, job spans, anomaly markers, and compaction fault lines, two-way synced to the transcript.

[![Mission Timeline](UX-Research/transcript-viz/thumbs/k3-a-2.png)](TranscriptViz-k3-a)
**[Mission Timeline](TranscriptViz-k3-a)** — A Jaeger-style wall-clock swimlane trace where stalls, parallelism, runaways, and context-pressure cliffs are visible as literal width.

[![Anatomy Atlas](UX-Research/transcript-viz/thumbs/k3-a-3.png)](TranscriptViz-k3-a)
**[Anatomy Atlas](TranscriptViz-k3-a)** — A zoomable cost-decomposition icicle that attributes every token/minute/tool-call to actor → phase cluster → single turn.

## [Causality & structure](TranscriptViz-k3-b)
*kimi/k3 · k3-b* — Who/what caused what — delegation trees, tool→file→edit chains, error cascades, trigger graphs. “Why did the session end up here?”

[![Upstream — Causal Provenance Graph](UX-Research/transcript-viz/thumbs/k3-b-1.png)](TranscriptViz-k3-b)
**[Upstream — Causal Provenance Graph](TranscriptViz-k3-b)** — The session as a provenance DAG — click any node to flood-trace why it happened (amber ancestors) and what it caused (teal descendants), with semantic zoom into the retry cascade's internal chain.

[![Riverbed — Actor-Lane Causal Timeline](UX-Research/transcript-viz/thumbs/k3-b-2.png)](TranscriptViz-k3-b)
**[Riverbed — Actor-Lane Causal Timeline](TranscriptViz-k3-b)** — Actor swimlanes over wall-clock time — every actor (user, root, each delegate, each job, watches, context pressure) gets a lane; tool calls are density currents and cross-lane arcs carry the causality.

[![Case File — Chain-of-Custody Episode Ledger](UX-Research/transcript-viz/thumbs/k3-b-3.png)](TranscriptViz-k3-b)
**[Case File — Chain-of-Custody Episode Ledger](TranscriptViz-k3-b)** — A forensic ledger of 14 auto-clustered episodes (cause→mechanism→outcome strips with evidence chips and causal link pills) under a blast-radius file×time heatmap — the chain of custody for the whole session.

## [Time & rhythm](TranscriptViz-gpt56-a)
*codex-personal/gpt-5.6-sol · gpt56-a* — Wall-clock and turn-index time, phases of work, latency and idle gaps — where the hours and tokens actually went.

[![Tempo Atlas](UX-Research/transcript-viz/thumbs/gpt56-a-1.png)](TranscriptViz-gpt56-a)
**[Tempo Atlas](TranscriptViz-gpt56-a)** — A wall-clock seismograph of session tempo across main, delegates, jobs, and watches.

[![Context Current](UX-Research/transcript-viz/thumbs/gpt56-a-2.png)](TranscriptViz-gpt56-a)
**[Context Current](TranscriptViz-gpt56-a)** — A context river where delegation branches, evidence rejoins, and compaction becomes a visible waterfall.

[![Session Score](UX-Research/transcript-viz/thumbs/gpt56-a-3.png)](TranscriptViz-gpt56-a)
**[Session Score](TranscriptViz-gpt56-a)** — A musical score in which every durable turn is a beat and every anomaly breaks the rhythm.

## [Semantic zoom & narrative](TranscriptViz-gpt56-b)
*codex-personal/gpt-5.6-sol · gpt56-b* — From a one-paragraph story of the whole session down through chapter/turn/detail levels without losing orientation.

[![Chronicle — The Zoomable Session Document](UX-Research/transcript-viz/thumbs/gpt56-b-1.png)](TranscriptViz-gpt56-b)
**[Chronicle — The Zoomable Session Document](TranscriptViz-gpt56-b)** — A generated technical document that zooms from one-paragraph synopsis to exact tool evidence without losing chapter context.

[![Story Loom — The Causal Session Braid](UX-Research/transcript-viz/thumbs/gpt56-b-2.png)](TranscriptViz-gpt56-b)
**[Story Loom — The Causal Session Braid](TranscriptViz-gpt56-b)** — A wall-clock braid combining narrative beats, three-level delegation, jobs, watches, compactions, and causal delivery edges.

[![Narrative Cartogram — The Cost-and-Story Map](UX-Research/transcript-viz/thumbs/gpt56-b-3.png)](TranscriptViz-gpt56-b)
**[Narrative Cartogram — The Cost-and-Story Map](TranscriptViz-gpt56-b)** — A sequence-preserving nested work map whose region area can encode calls, time, or tokens.

## [Dense pattern surfaces](TranscriptViz-glm52-a)
*lunaroute/glm-5.2-vision · glm52-a* — Matrix/heatmap/glyph encodings that make thousands of events scannable as patterns before any clicking or reading.

[![Event Tape](UX-Research/transcript-viz/thumbs/glm52-a-1.png)](TranscriptViz-glm52-a)
**[Event Tape](TranscriptViz-glm52-a)** — Every turn becomes one column in a fit-to-width ribbon so bursts, stalls, failure clusters, and compaction boundaries read as visual patterns before any clicking.

[![Tool-Mix Timeline](UX-Research/transcript-viz/thumbs/glm52-a-2.png)](TranscriptViz-glm52-a)
**[Tool-Mix Timeline](TranscriptViz-glm52-a)** — A dense activity heatmap where rows are tool types, columns are time-buckets, and cell intensity encodes call count — phase transitions and tool-mix shifts as spatial patterns.

[![Delegate Cost Matrix](UX-Research/transcript-viz/thumbs/glm52-a-3.png)](TranscriptViz-glm52-a)
**[Delegate Cost Matrix](TranscriptViz-glm52-a)** — The 3-level delegation tree as an icicle with stacked micro-ribbons showing tool-call density, token cost, and wall-clock duration inside each node.

## [Interaction-centric exploration](TranscriptViz-glm52-b)
*lunaroute/glm-5.2-vision · glm52-b* — Filtering, comparison, query-driven views, brushing/linking — the visualization as an instrument panel the user actively plays.

[![Query-Rift — Query-Driven Transcript Atlas](UX-Research/transcript-viz/thumbs/glm52-b-1.png)](TranscriptViz-glm52-b)
**[Query-Rift — Query-Driven Transcript Atlas](TranscriptViz-glm52-b)** — A query-driven filtered strip + brush-linked detail pane.

[![Delegate Cascade — Interactive Delegation Tree Explorer](UX-Research/transcript-viz/thumbs/glm52-b-2.png)](TranscriptViz-glm52-b)
**[Delegate Cascade — Interactive Delegation Tree Explorer](TranscriptViz-glm52-b)** — An interactive 3-level delegation tree laid out by spawn time.

[![Cost & Compaction Atlas — Cost-over-Time Explorer](UX-Research/transcript-viz/thumbs/glm52-b-3.png)](TranscriptViz-glm52-b)
**[Cost & Compaction Atlas — Cost-over-Time Explorer](TranscriptViz-glm52-b)** — A two-axis stacked bar chart showing token/context cost over turns with compaction boundaries as phase walls.

---
[Other round: realtime live-HUD set](Realtime-Viz-Proposals) · [← Wiki home](Home)