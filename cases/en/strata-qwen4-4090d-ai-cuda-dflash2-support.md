# Strata CUDA DFlash2: ferstar credits AI with a Qwen4 inference path on a 4090 D

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-06
Stage: Needs verification

At 16:21:39 Beijing time on December 6, 2026, ferstar (@ferstar) says that despite being unfamiliar with CUDA, AI helped modify the Strata inference engine to add CUDA DFlash2 support for Qwen4-35B-A3B on one 4090 D, submitting upstream PRs #7927 and #7929. This is included as broader AI-assisted investigation and extension of an existing inference path, not recovery of source from binaries. No model or REA use is identified.

The author reports comparing external MTP using the same binary, with matching greedy parity: a code workload rises from 313 to 435 tok/s (reported +39%), and a 33K-context workload from 275 to 388 tok/s (reported +41%). Test sets, repetitions, full configuration and output-difference records are absent. Greedy parity does not prove equivalence for all inputs, sampling modes or devices, nor does submitting two PRs establish their merger.

A supplementary reply by the same author at 16:22:54 reports saving 1.24 GiB of VRAM and 385 tok/s with three concurrent requests and zero expert offloading. It also relays a community 5090 ablation: a Prefill block-input tap affects long-prompt throughput, with IQ2_XXS code reaching 880 tok/s. That uses another device and configuration and must not be combined with the 4090 D figures. The original community report was not obtained. The reply explains the candidate rather than becoming another new candidate.

This collection read only the post and author thread. It did not expand the full-record short link, inspect PRs, install the engine, load models or repeat GPU tests. Performance, VRAM savings and AI contribution remain attributed to the author; status is unverified.

December 6 sealed candidate: 17 likes, 2,625 views, 0 reposts, 1 reply. Thread retrieval establishes attribution and context, not independent testing.

## Sources

- [ferstar's AI-assisted Strata changes and 4090 D comparison, December 6, 2026 at 16:21:39 Beijing time](https://x.com/i/status/2129491447867130267)
- [Supplementary author reply on VRAM, concurrency and a community 5090 ablation, December 6, 2026 at 16:22:54 Beijing time](https://x.com/i/status/2129491760183480682)

[中文](../strata-qwen4-4090d-ai-cuda-dflash2-support.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
