# A Rust/CUDA DeepSeek TP2 engine: using REA workloads to exercise tool calls and stability

Category: Applications and clients · REA
Record date: 2026-12-22
Stage: In progress

At 04:05:37 Beijing time on December 22, 2026, an author says they developed a new Rust/CUDA inference engine for DeepSeek TP2 and use REA to reverse a piece of software as its workload. They see the numerous tool calls and multimodal analysis as a way to exercise the stability of both engine and model recipe. TP2 is retained as supplied, usually denoting two-way tensor parallelism; it does not authenticate an official model designation or hardware configuration.

The writer says reversing looks promising so far, plans to sleep and inspect results the next morning, and claims decoding above 75 TPS with only two compute pods. Software, target feature, pod specifications, context length, batch size, timing method and outputs are absent. The 75 TPS figure is self-reported decoding throughput, not reversing completion speed, accuracy or a reproduced measurement. Prefill, numerical equivalence, tool-call success rates and comparisons with other engines are not supplied.

Retained as an in-progress REA workload experiment, not successful reverse engineering. A separate baseline entry concerns a GLM 5.3 Flash engine plan, but the sealed author is absent and model and implementation differ; similar motivation alone does not establish project identity. No engine, model or target software was executed here.

Candidate snapshot: 14 likes, 4,453 views, 1 repost, 2 replies. Two compute pods and over 75 TPS are the author's figures.

## Sources

- [DeepSeek TP2/Rust-CUDA engine REA workload report, December 22, 2026 at 04:05:37 Beijing time](https://x.com/i/status/2135104424922296546)

[中文](../deepseek-tp2-rust-cuda-rea-inference-workload-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
