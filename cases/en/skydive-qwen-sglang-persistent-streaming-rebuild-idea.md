# From Skydive's protocol to Qwen/SGLang: Andrey's persistent-streaming inference rebuild idea

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-16
Stage: Needs verification

At 23:45:56 Beijing time on December 16, 2026, Andrey Marchenko (@amarchenko_dev) says research into Skydive's speed suggests persistent WebRTC carrying H.264, Opus and bidirectional JSON. Short CLICK/SCROLL/PRESS/WAIT actions stream back to the client, with incremental commands, reasoning configuration and per-frame token telemetry. His concrete idea combines Qwen-VL or Qwen-Omni, SGLang persistent-streaming sessions, local inference and compact actions to rebuild a similar loop, possibly adding Jev-like parallel action prediction.

He attributes up to 26-fold faster reactions with the same GPT-6.1 Terra to infrastructure, then hypothesizes time/event microbatches, warm GPU weights and session KV caches rather than eliminating autoregressive decoding. These are his architectural interpretation and proposal, not observations of private server internals. The candidate supplies no captures, code, latency denominator, controlled comparison or runtime result. xreach checked identity and complete text. The image was not inspected, protocol not read and models not run. Speculation does not refresh other Skydive cases or reproduce a 26-fold gain; REA use is unspecified.

Candidate: 0 likes, 13 views, 0 reposts, 0 replies. Identity retrieval does not replace this with a later 16 views.

## Sources

- [Andrey's Skydive protocol interpretation and Qwen/SGLang rebuild idea, December 16, 2026 at 23:45:56 Beijing time](https://x.com/i/status/2133227133862642129)

[中文](../skydive-qwen-sglang-persistent-streaming-rebuild-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
