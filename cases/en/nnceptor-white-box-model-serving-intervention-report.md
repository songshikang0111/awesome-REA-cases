# NNceptor: a report of segmented CUDA Graphs for fast model-activation interventions

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-16
Stage: Analysis test

At 20:23:30 Beijing time on December 16, 2026, a Chinese post introduces David Bau's team's NNceptor and White-Box Model Serving at Scale. It targets mechanistic-interpretability research: read one layer's activations, score them with a probe, then conditionally intervene later. The digest describes splitting CUDA Graphs at preset access points, batching probe calculations across requests and selectively reconstructing attention submatrices not fully retained by FlashAttention, rather than disabling graph optimization for the whole model to allow Python intervention.

For four H100s, Llama-3.1-70B, batch size 256 and 64 generated tokens per request, it gives 4.59 seconds for native vLLM, 43.16 for a single-layer vLLM-Lens intervention and 4.64 for NNceptor. Conditional cross-layer intervention reportedly retains 94% throughput. Its counterexample is token-wise intervention at all 80 layers taking 5.23 times native time. It distinguishes NNsight 0.8's segmented graphs and OrigaMI's compiled interventions. All numbers are relayed by the digest; the full paper and versions were not checked and experiments were not rerun here. Throughput does not validate the probes or safety interventions. REA is not mentioned.

Candidate: 2 likes, 504 views, 0 reposts, 0 replies. No model or GPU experiment was run.

## Sources

- [Chinese NNceptor digest with experiment settings and all-layer counterexample, December 16, 2026 at 20:23:30 Beijing time](https://x.com/i/status/2133176187283238930)

[中文](../nnceptor-white-box-model-serving-intervention-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
