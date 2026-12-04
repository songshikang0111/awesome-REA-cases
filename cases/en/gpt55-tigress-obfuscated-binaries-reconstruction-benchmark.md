# GPT 5.5 reconstructs Tigress-obfuscated binaries: ten behavioral tests behind a reported 91.7%

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-04
Stage: Analysis test

At 11:39:13 Beijing time on December 4, 2026, Tanat Tonguthaisri (@gastronomy) shares the abstract of From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries. Supplementary reading covers the arXiv v1 metadata and paper by David Schmidt and colleagues. It was submitted at 08:18:11 UTC on December 3, before this window; the paper says experiments used GPT 5.5 in June 2026. The candidate's sharing date is neither the experiment date nor the original publication date.

The goal is measuring how native-binary obfuscation resists LLM reconstruction, rather than merely checking whether generated C compiles. Forty textbook-style sorting, hashing and conversion programs each gain a hidden backdoor triggered by a particular input. Tigress supplies ten transformation families, 18 obfuscation configurations and an unobfuscated baseline; GCC builds use -O3 and stripped symbols. GPT 5.5 in Codex accesses Ghidra or Binary Ninja through MCP and outputs C. Each program has nine ordinary behavior tests and one backdoor test; any failure rejects the reconstruction. Syntax, Halstead complexity and CodeBLEU similarity are assessed separately. Single-layer medium runs are repeated three times, with separate extra-high and two-layer evaluations.

Table I reports 78.4% to 79.8% behavioral passes for single-layer medium obfuscated samples, and 1,284/1,400, or 91.7%, for extra-high; two-layer medium achieves 71.0%. The two virtualization configurations reach 78.8% and 83.3% under extra-high, not a single failure rate for all obfuscation. Passing ten tests establishes only this study's behavioral coverage, not all-input equivalence, uniquely recovered original source or performance on large commercial software. The declared 12,120 dataset size is the construction target; the body separately records generation and compilation failures, so it is not the count of successfully evaluated samples.

For medium reasoning, the body gives average token counts of 101,313 for Binary Ninja and 251,097 for Ghidra: the former is 59.7% lower relative to the latter. The abstract says Ghidra uses 59.7% more, which has a different denominator and is not adopted here. The authors suggest schema overhead from 251 versus 56 MCP tools could explain some of the difference; this does not prove the decompiler itself is inherently cheaper. Extra reasoning improves test passes, but the authors' tests, model choice and small-program scope limit generalization. The paper was read; no samples downloaded, targets executed, dependencies installed or evaluations rerun. REA is unmentioned.

Sealed candidate: 0 likes, 1 view, 0 reposts, 0 replies. Same-post retrieval confirms attribution without replacing sealed engagement.
91.7% means 1,284/1,400 test passes in the paper's single-layer extra-high setting, not independent reproduction or an all-input proof. The abstract's token-percentage wording differs from the body's denominator; this entry uses the body counts and Binary Ninja's 59.7% reduction.

## Sources

- [Tanat Tonguthaisri shares the paper abstract, December 4, 2026 at 11:39:13 Beijing time](https://x.com/i/status/2128695593778213124)
- [Supplementary original arXiv v1, December 3, 2026 at 08:18:11 UTC, before the window](https://arxiv.org/abs/2612.05213v1)
- [Original paper PDF: methods, Table I and token denominator; read, not rerun](https://arxiv.org/pdf/2612.05213v1)

[中文](../gpt55-tigress-obfuscated-binaries-reconstruction-benchmark.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
