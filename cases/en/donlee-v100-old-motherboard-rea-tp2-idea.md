# Two V100s on an old motherboard: don lee proposes REA research into failed TP2

Category: Hardware and interoperability · REA
Record date: 2026-12-17
Stage: Needs verification

At 13:30:01 Beijing time on December 17, 2026, don lee (@donlee21480) recounts local-model hardware experiments: four Sparks for GLM 5.2, two more for GLM 5.3 flash, then two 32 GB V100s in an unused 2017 machine. The author attributes failed TP2 to the old CPU/motherboard and proposes using REA to study that platform and enable two-card tensor parallelism when time allows, or buying used hardware instead.

This is a reversing idea motivated by a concrete failure. The old platform is the author's suspected cause; no PCIe topology, interconnect, software stack, error logs, bandwidth measurements or motherboard model is supplied. A hardware root cause is not established and firmware modification is not promised as a fix. Days of testing and Qwen4 35b impressions concern the preceding build, not time spent using REA or successful TP2. Retrieval confirms attribution; the attached image, hardware and models were not examined or run. Not merged with separate V100 driver-reconstruction projects.

Sealed candidate: 1 like, 54 views, 0 reposts, 1 reply. The two-card 64 GB figure describes hardware, not a working pooled-memory setup.

## Sources

- [don lee: failed TP2 on two 32 GB V100s in an old PC and an REA research idea, December 17, 2026 at 13:30:01 Beijing time](https://x.com/i/status/2133434520456020241)

[中文](../donlee-v100-old-motherboard-rea-tp2-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
