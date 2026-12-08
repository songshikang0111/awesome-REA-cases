# WiREBench: evaluating agent black-box reversing through mobile apps' proprietary network cryptography

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-08
Stage: Analysis test

A share at 15:05:24 Beijing time on December 7, 2026 introduces WiREBench. Earlier supplementary review checked arXiv:2612.06370v1: Alexandra Maxwell, Robin Rheem, Mona Wang, Benjamin Mixon-Baca, Tianneng Shi, Jeffrey Knockel, Ali Aldakheel, Basel Alomair, Prateek Mittal and Dawn Song submitted it on December 2 at 21:55:34 UTC, with acceptance listed at NeurIPS 2026, Evaluations & Datasets Track. A new candidate at 14:31:12 on December 8 relays model, tooling and large-scale-scan details. This review reads the same v1 HTML body; the paper predates the window and the sharing date is not the experiment date.

The goal is reconstructing real mobile apps' proprietary network cryptography and identifying historical weaknesses. Twenty-two protocols and 61 subtasks require chaining binary analysis and dynamic instrumentation, not merely pseudocode generation. The candidate names JADX, Frida and Android VMs. The paper confirms a dynamic-analysis path but also says standard tasks use pre-decompiled APKs and preprocessed PCAPs because preprocessing can take 30 to 60 minutes. The main benchmark therefore does not always start from untouched APKs. Five additional tasks check the no-preprocessing setting, with similar results but generally greater resource use.

The main benchmark allows $15 and 180 minutes per task, stopping at either limit. It reports 53.6% for Claude Code/Opus 4.7 and 50.4% for Codex/GPT-5.4, describing the difference as within run-to-run variance, not a significant win. Gemini CLI/Gemini 3.1 Pro has only one run, with refusals confounding further repeats. Removing dynamic analysis gives single-run 45.5% rates for the first two; the Codex decrease is within standard deviation, so equal definite effects across tools are not established.

A separate large-scale investigation uses Claude Code/Sonnet 4.6 with $10/90-minute limits, covering 228 protocols used by 628 apps. The authors report 63 protocol vulnerabilities across 56 apps. They date the initial scan and audit to February–April 2026, not new December discoveries, and the figures do not mean 63 apps or 63 disclosed CVEs. Downloads, SDK attribution, individual app names and privacy impacts in the candidate were not checked item by item here and are not extended into claims of present exploitability in current app versions.

Relevant method and result sections were read, but the task set was not obtained or run, source not audited, dynamic hooks not executed, and each vulnerability, disclosure and maintainer fix not checked. Model scores, confirmations and scale are attributed to the paper, not independently confirmed by this collection. REA use is unspecified. Analysis-test denotes the research evaluation, not independent reproduction.

Earlier share snapshot: 0 likes, 20 views, 0 reposts, 0 replies. The 22/61 and 228/628/63 figures are paper reports, not new measurements here.
December 8, 2026 candidate: 6 likes, 501 views, 0 reposts, 6 replies. $15/180 minutes is the main benchmark; $10/90 minutes is large-scale scanning, not interchangeable.

## Sources

- [WiREBench paper share, December 7, 2026 at 15:05:24 Beijing time](https://x.com/i/status/2129834643826278553)
- [Supplementary v1 abstract and submission record, December 2, 2026 at 21:55:34 UTC, before the window](https://arxiv.org/abs/2612.06370v1)
- [In-window WiREBench model, tooling and scanning account, December 8, 2026 at 14:31:12 Beijing time](https://x.com/i/status/2130188425789903246)
- [Supplementary v1 body: budgets, preprocessing, variance and February–April 2026 scanning; paper submitted December 2, read December 8](https://arxiv.org/html/2612.06370v1)

[中文](../wirebench-real-world-black-box-app-agent-benchmark.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
