# Rosetta: differential-execution decompiler refinement, with arXiv authorship and version confirmed

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-14
Stage: Analysis test

A candidate at 11:54:33 Beijing time on December 9, 2026 supplies the abstract of Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution. The goal is preserving binary behavior when an LLM rewrites Ghidra 12.2 pseudocode as C, not merely prettier or compilable output. In particular it aims to avoid invented symbols and erased memory-safety vulnerabilities, termed Crash Absence. This is decompiler-model research, not the similarly named compatibility layer.

The abstract describes rank-32 LoRA on Inkling-2-Mini with 3.4B active parameters, including Rosetta, zero-thinking Rosetta-Fast and optional same-weight Rosetta-Repair. The author's audit reports no duplicate or near-duplicate rows in 5,908 training tasks. Four stages involve GSPO, privileged-teacher Decomp-SDPO and KL-anchored GSPO. Four rollout gates in bubblewrap combine differential fuzzing, ASan/UBSan, Crash Parity, behavior-gated readability and AST anti-invention checks. This experimental sandbox is not an isolation assurance checked here.

On stripped HumanEval-Decompile Track B binaries, equal prompts and inference effort reportedly yield 85.37% re-execution passes versus 76.83% for the backbone, with 62% fewer tokens; higher effort gives 86.59%. Eight benchmarks, N=1,481, give 81.09% differential-fuzz exact agreement. The 454 out-of-distribution builds spanning 169 functions yield 91.41%; the original gain remains printed '3 74-point', with a paired function-clustered 95% confidence interval of 0.66–6.77 points. It is not repaired into 3.74. A separate Qwen3.8-27B auditor model reports 78/108 ASan-verified PoCs, 3.39 times Raw Ghidra. Independent means a different model, not external reproduction. Up to two binary-feedback repair rounds without ground-truth signatures give 90.48% on eight benchmarks and 95.59% out of distribution, separate from single-model results.

A December 14 post at 05:11 supplies the R Chandelkar/Rexion Intelligence lead; this window's 09:09:02 candidate adds paper identifier 2612.12500. Supplementary reading of arXiv:2612.12500v2 confirms Rahul Chandelkar, initial submission December 8 and revision December 9. This is before-window material consulted for verification, not a new candidate or evaluation. The page notes 17 pages, 12 figures, eight tables and v2 additions of uncapped-thinking DeepSeek-V4.1-Flash, DeepSeek-V4-Pro and GLM-5.4 baselines on OOD-454, plus a zero-shot assembly-to-C transfer probe. The tables were not read and no scores inferred. Rexion affiliation remains a secondary attribution, not independently established by the abstract page.

Author name and version are no longer unknown, but the original short-link destination was not confirmed. Full text, code, data audit and verifier logs remain unread; no training, binary execution or benchmark rerun occurred. All metrics are researcher reports. Test-input agreement does not prove all-path equivalence or preservation of every vulnerability. Status remains analysis-test, not independent success certification.

December 9 sealed snapshot: 0 likes, 1 view, 0 reposts, 0 replies. Publisher Tanat Tonguthaisri (@gastronomy) is not necessarily the paper author. December 14 posts: 05:11, 2 likes/284 views; 09:09, 0 likes/54 views, both 0 reposts/0 replies. Engagement does not prove research quality.
Abstract-page authorship and version checked; '3 74-point' also appears there and is not silently corrected. Evaluations were not rerun, full text unread and Rexion affiliation not independently confirmed.

## Sources

- [Rosetta research abstract, December 9, 2026 at 11:54:33 Beijing time](https://x.com/i/status/2130511390787993682)
- [Retelling names R Chandelkar/Rexion Intelligence, December 14, 2026 at 05:11:05 Beijing time](https://x.com/i/status/2132221793905819799)
- [This-window candidate adds paper identifier, December 14, 2026 at 09:09:02 Beijing time](https://x.com/i/status/2132281677649236134)
- [Supplementary arXiv v2 abstract page: submitted December 8, revised December 9; before-window material](https://arxiv.org/abs/2612.12500v2)

[中文](../rosetta-llm-decompiler-differential-execution-rl.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
