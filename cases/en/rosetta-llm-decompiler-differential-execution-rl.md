# Rosetta: training an LLM decompiler refiner with differential execution and crash parity

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-14
Stage: Analysis test

A candidate at 11:54:33 Beijing time on December 9, 2026 supplies the full abstract of Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution. The goal is not merely prettier or compilable decompilation: an LLM rewriting Ghidra 12.2 pseudocode should preserve binary behavior rather than invent symbols or silently erase memory-safety vulnerabilities, termed Crash Absence in the abstract. This is decompiler-model research, not the older, similarly named compatibility-layer project.

The abstract describes Rosetta, zero-thinking Rosetta-Fast and optional same-weight Rosetta-Repair as rank-32 LoRA variants of Inkling-2-Mini with 3.4B active parameters. It reports 5,908 training tasks with no duplicate or near-duplicate rows found by its audit. Four-stage training involves GSPO, privileged-teacher Decomp-SDPO and KL-anchored GSPO. Each rollout is graded in bubblewrap using four gates combining differential fuzzing, ASan/UBSan, explicit Crash Parity, behavior-gated readability and AST anti-invention checks. This describes the experiment, not a sandbox run or isolation assurance by this collection.

For stripped binaries in HumanEval-Decompile Track B, the abstract reports 85.37% re-execution passes versus 76.83% for the backbone at the same prompt and inference effort, with 62% fewer generated tokens; higher effort gives 86.59%. Across eight benchmarks, N=1,481, differential-fuzz exact agreement is 81.09%. A separate 454 out-of-distribution builds spanning 169 functions reach 91.41%. The stated gain over the base model is printed as '3 74-point', with a paired, function-clustered 95% confidence interval of 0.66–6.77 points; this malformed value is not silently repaired. Under an independent Qwen3.8-27B security-auditor model, 78/108 PoCs are reported live and ASan-verified, claimed as 3.39 times Raw Ghidra. Independent here means a different auditor model, not reproduction by this collection or an outside researcher. With up to two repair rounds using binary feedback and no ground-truth signatures, the abstract reports 90.48% across eight benchmarks and 95.59% on out-of-distribution builds. Post-repair results are separate from single-model results.

All training, counts, statistics and outcomes come only from the candidate abstract. The full paper, supplementary code, data audit and verifier logs were not read; the short-link destination, author identity and paper version were not confirmed. No training, binary execution or benchmark reproduction was performed. Agreement on test inputs is not all-path equivalence or proof that every vulnerability survives. Included as an analysis-test research report with a concrete verification design, not an independent certification.

December 9, 2026 sealed snapshot: 0 likes, 1 view, 0 reposts, 0 replies. Circulation is not research quality. Original-post retrieval confirms publisher Tanat Tonguthaisri (@gastronomy) and the abstract text. The account does not establish paper authorship; unconfirmed author identity in the description refers to research attribution. Sealed engagement is retained.
The abstract's '3 74-point' is preserved rather than repaired into a confirmed 3.74. Evaluations and repair settings remain separate.
A new candidate at 05:11:05 Beijing time on December 14, 2026 lists R Chandelkar [Rexion Intelligence] (2026) under the identical title and subtitle. This adds a research-attribution lead, not a check of the paper's title page or institutional identity. Short-link destination and paper version remain unconfirmed, with no new evaluation output. Earlier unconfirmed authorship means no first-hand attribution check, not absence of a secondary lead. New sealed candidate: 2 likes, 284 views, 0 reposts, 0 replies.

## Sources

- [Rosetta research abstract, December 9, 2026 at 11:54:33 Beijing time](https://x.com/i/status/2130511390787993682)
- [New retelling names R Chandelkar/Rexion Intelligence, December 14, 2026 at 05:11:05 Beijing time](https://x.com/i/status/2132221793905819799)

[中文](../rosetta-llm-decompiler-differential-execution-rl.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
