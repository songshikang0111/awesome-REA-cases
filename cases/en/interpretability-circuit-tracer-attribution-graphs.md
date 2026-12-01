# circuit-tracer: attribution graphs from transcoder features, followed by interventions

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-01
Stage: Related project

At 19:57:37 Beijing time on December 1, 2026, Gyomei lists circuit-tracer for investigating model circuits backward from outputs, linking it to Anthropic Fellows and Ameisen/Lindsey research and claiming tests up to 14B with roughly 15GB VRAM for Gemma-2 2B. Supplementary README reading at decoderesearch commit 61bb62fe, dated 2026-11-25T16:29:20Z before the window, confirms cross-layer MLP transcoder features. It computes direct effects among active features, error nodes, input tokens and output logits, visualizes attribution graphs and enables feature interventions.

The README also offers a Neuronpedia browser route. A graph is not an infallible or complete natural-language chain of thought. The 14B and 15GB figures remain guide claims without hardware-condition checks or reruns; effects of transcoders, error terms and pruning were not validated. Only the README was read, with no model download, graph generation or causal experiment here. AI-assistant involvement and REA use are unknown.

Shared sealed candidate: 0 likes, 61 views, 0 reposts, 0 replies. Model scale and memory requirements were not retested; graphs do not certify complete reasoning.

## Sources

- [circuit-tracer and scale claims in Gyomei's guide, December 1, 2026 at 19:57:37 Beijing time](https://x.com/i/status/2127733856765624781)
- [Supplementary pinned circuit-tracer README, committed 2026-11-25T16:29:20Z, before the window](https://github.com/decoderesearch/circuit-tracer/blob/61bb62fea3e1af47cb1a723a12057199ab1e7063/README.md)

[中文](../interpretability-circuit-tracer-attribution-graphs.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
