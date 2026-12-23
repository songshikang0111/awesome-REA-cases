# A Wasm decompilation comparison: Claude builds static tools, then test feedback guides refinement

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-17
Stage: Analysis test

At 13:56:01 Beijing time on December 17, 2026, Tanat Tonguthaisri (@gastronomy) shares the abstract of Building Better WebAssembly Decompilers with Large Language Models. Supplementary reading of Emmanuele Massidda, Davide Balzarotti and Giorgio Giacinto's December 16 arXiv v1 confirms the goal: improve C decompilation of WebAssembly modules so analysts can understand behavior, not uniquely recover original source. The paper predates the candidate window and supplements methods and evaluation; it is not another candidate.

Under human supervision, the authors iteratively used Claude Code with Sonnet 5, Fable 5, Opus 4.8 and Opus 5 to extend Ghidra's Wasm plugin and build a rule-based static cleaner. Neither invokes a model at runtime. Separate gpt-oss-120b post-processing compares one refinement pass, a compiler-error feedback loop and a test-failure feedback loop. Gemma 4 31B separately judges semantics and readability; judge verdicts are not conflated with executed test passes.

Using Emscripten 5.0.7 and Ghidra 12.0, the researchers compile 1,131 HumanEval/MBPP-derived C functions at -O0 through -O3, yielding 4,524 samples. Reported test-pass shares are 13.8% for the original plugin, 41.7% for the extended plugin and 88.1% for the static stage, versus 84.7% for single refinement, 88.8% for compiler feedback and 97.1% for test feedback. These measure function-test passing, not byte matching, all-input equivalence or complete-application success. Final cleaner development touched 63 evaluation functions; excluding them leaves a static pass rate of 87.7%. Benchmark functions may occur in model training data. They are small, compiled separately and retain function names, so the results do not directly generalize to large or obfuscated modules.

The paper notes that real reversing often lacks original tests. Differential fuzzing as a substitute is an unevaluated future direction. One refinement can break correct logic, and recompilability does not ensure correct behavior. Relevant methods, setup, results and limitations were read; no dataset, model or third-party module was run here. REA is not mentioned.

Sealed candidate: 0 likes, 11 views, 0 reposts, 0 replies. Later retrieval confirms attribution without replacing engagement.
The 4,524 samples are four optimization builds of 1,131 functions, not independent applications. The 97.1% result depends on test feedback and was not reproduced here.

## Sources

- [Tanat shares the Wasm decompilation abstract, December 17, 2026 at 13:56:01 Beijing time](https://x.com/i/status/2133441064811864300)
- [Supplementary original paper, arXiv v1, December 16, 2026: methods, evaluation and limits; before the window](https://arxiv.org/html/2612.26703v1)

[中文](../wasm-ghidra-llm-static-stage-feedback-decompilation-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
