# Realtime session visualization — 18 live-HUD proposals

UX research experiment, 2026-08-21 — **round 2: realtime visualization during a running session.** The same six delegates and theme angles, re-aimed at live comprehension: every mockup embeds a synthetic event-stream simulation with play/pause/speed/seek transport, a LIVE indicator, and distinct in-flight rendering (running tools, active delegates, pending jobs).

Screenshots below are captured mid-simulation; open the raw HTML to watch each one run.

## [Overview-first navigation](RealtimeViz-k3-a)
*kimi/k3 · k3-a* — The whole session-so-far's shape at a glance, filling in live — the minimap as an always-on HUD.

[![Live Strata HUD](UX-Research/transcript-viz/realtime-thumbs/k3-a-1.png)](RealtimeViz-k3-a)
**[Live Strata HUD](RealtimeViz-k3-a)** — The owner's minimap as a live HUD: five semantic lanes fill in stratum-by-stratum under a head marker, flanked by a NOW card, pressure gauges, live delegate/job/watch boards, and a transcript tail with streaming in-flight chips.

[![Live Mission Timeline](UX-Research/transcript-viz/realtime-thumbs/k3-a-2.png)](RealtimeViz-k3-a)
**[Live Mission Timeline](RealtimeViz-k3-a)** — A wall-clock swimlane trace that grows as the session ages: context-pressure band cliffs live at each compaction, in-flight delegate/job bars extend until they land, NOW cursor at the edge.

[![Vitals & Verdict](UX-Research/transcript-viz/realtime-thumbs/k3-a-3.png)](RealtimeViz-k3-a)
**[Vitals & Verdict](RealtimeViz-k3-a)** — An ops console for the running agent: loop/runaway/stall/jobs verdicts, throughput sparklines, and projected time-to-fold and time-to-budget-wall, over a clickable whole-session strip.

## [Causality & structure](RealtimeViz-k3-b)
*kimi/k3 · k3-b* — What is causing what, right now — causal structure that forms live as the session runs.

[![Upstream Live — the growing causal graph](UX-Research/transcript-viz/realtime-thumbs/k3-b-1.png)](RealtimeViz-k3-b)
**[Upstream Live — the growing causal graph](RealtimeViz-k3-b)** — The provenance DAG materializes live — nodes appear with pulsing halos when work starts, causal edges draw themselves at the moment one thing causes another, and a WHY-NOW rail answers "what triggered this?" continuously.

[![Riverbed Live — swimlanes with playhead](UX-Research/transcript-viz/realtime-thumbs/k3-b-2.png)](RealtimeViz-k3-b)
**[Riverbed Live — swimlanes with playhead](RealtimeViz-k3-b)** — Actor swimlanes with a sweeping playhead and a growing time axis — lanes fade in as delegates/jobs spawn, jobs render as hatched bars growing until their exit event, watch fires and folds land live.

[![Case File Live — the ledger writes itself](UX-Research/transcript-viz/realtime-thumbs/k3-b-3.png)](RealtimeViz-k3-b)
**[Case File Live — the ledger writes itself](RealtimeViz-k3-b)** — The forensic ledger writes itself — episodes open as amber-pulsing cards with live action lines, seal with ✓/✗ outcomes, then collapse into one-line custody rows as newer episodes arrive.

## [Time & rhythm](RealtimeViz-gpt56-a)
*codex-personal/gpt-5.6-sol · gpt56-a* — Tempo as it happens — bursts, stalls, latency trends, and pathology detection in real time.

[![Pulse Deck](UX-Research/transcript-viz/realtime-thumbs/gpt56-a-1.png)](RealtimeViz-gpt56-a)
**[Pulse Deck](RealtimeViz-gpt56-a)** — A rolling live strip-chart whose right edge is now and whose unfinished spans keep growing.

[![Conductor Orbit](UX-Research/transcript-viz/realtime-thumbs/gpt56-a-2.png)](RealtimeViz-gpt56-a)
**[Conductor Orbit](RealtimeViz-gpt56-a)** — A radial system clock where active actor arcs grow until completion and hangs become conspicuous.

[![Cadence Loom](UX-Research/transcript-viz/realtime-thumbs/gpt56-a-3.png)](RealtimeViz-gpt56-a)
**[Cadence Loom](RealtimeViz-gpt56-a)** — A streaming semantic loom that brackets repeated motifs and distinguishes loops from stalled jobs.

## [Semantic zoom & narrative](RealtimeViz-gpt56-b)
*codex-personal/gpt-5.6-sol · gpt56-b* — The session as a story that writes itself live — synopsis down to the latest turn.

[![Live Chronicle — The Self-Writing Session](UX-Research/transcript-viz/realtime-thumbs/gpt56-b-1.png)](RealtimeViz-gpt56-b)
**[Live Chronicle — The Self-Writing Session](RealtimeViz-gpt56-b)** — A technical document that rewrites its synopsis and current chapter live while settled chapters stay stable.

[![Nowline Loom — The Live Causal Braid](UX-Research/transcript-viz/realtime-thumbs/gpt56-b-2.png)](RealtimeViz-gpt56-b)
**[Nowline Loom — The Live Causal Braid](RealtimeViz-gpt56-b)** — A realtime causal braid where in-flight bars terminate at a moving now-line and detach into history when completed.

[![Growing Atlas — The Live Narrative Cartogram](UX-Research/transcript-viz/realtime-thumbs/gpt56-b-3.png)](RealtimeViz-gpt56-b)
**[Growing Atlas — The Live Narrative Cartogram](RealtimeViz-gpt56-b)** — A sequence-preserving story map that grows, rebalances, opens new chapters, and marks compaction seams as events arrive.

## [Dense pattern surfaces](RealtimeViz-glm52-a)
*lunaroute/glm-5.2-vision · glm52-a* — Patterns visible the instant they form — bursts, stalls, repeats, failure clusters.

[![Realtime Event Tape](UX-Research/transcript-viz/realtime-thumbs/glm52-a-1.png)](RealtimeViz-glm52-a)
**[Realtime Event Tape](RealtimeViz-glm52-a)** — Every turn becomes one column in a fit-to-width ribbon, streaming in from the right — bursts, stalls, failure clusters, and compaction boundaries read as patterns before any clicking.

[![Realtime Tool-Mix Timeline](UX-Research/transcript-viz/realtime-thumbs/glm52-a-2.png)](RealtimeViz-glm52-a)
**[Realtime Tool-Mix Timeline](RealtimeViz-glm52-a)** — The tool-type × time-bucket activity heatmap, growing column-by-column — phase transitions and tool-mix shifts as spatial patterns the moment they form.

[![Realtime Delegate Cost Matrix](UX-Research/transcript-viz/realtime-thumbs/glm52-a-3.png)](RealtimeViz-glm52-a)
**[Realtime Delegate Cost Matrix](RealtimeViz-glm52-a)** — The delegation icicle grows live — the root bar extends rightward, child delegate nodes spawn into the tree, and cost ribbons accumulate inside each node.

## [Interaction-centric exploration](RealtimeViz-glm52-b)
*lunaroute/glm-5.2-vision · glm52-b* — Filtering, brushing, and linking — against a stream that keeps changing under your hands.

[![Query-Rift Live](UX-Research/transcript-viz/realtime-thumbs/glm52-b-1.png)](RealtimeViz-glm52-b)
**[Query-Rift Live](RealtimeViz-glm52-b)** — A live filtered strip + brush-linked detail pane that updates incrementally as turns stream in.

[![Delegate Cascade Live](UX-Research/transcript-viz/realtime-thumbs/glm52-b-2.png)](RealtimeViz-glm52-b)
**[Delegate Cascade Live](RealtimeViz-glm52-b)** — A live 3-level delegation tree laid out by spawn time — nodes appear as delegates start, with token-spend sparklines, tool counts, wall time, and outcomes.

[![Cost & Compaction Atlas Live](UX-Research/transcript-viz/realtime-thumbs/glm52-b-3.png)](RealtimeViz-glm52-b)
**[Cost & Compaction Atlas Live](RealtimeViz-glm52-b)** — A live stacked bar chart of token/context cost over turns — bars grow as turns land, compaction phase walls drop in live, and the phase scrubber tracks the stream.

---
[Other round: retrospective set](Transcript-Viz-Proposals) · [← Wiki home](Home)