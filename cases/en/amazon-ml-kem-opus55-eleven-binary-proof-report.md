# Post-quantum library machine-code acceptance: reports of Amazon using Opus 5.5 to verify and optimize eleven binaries

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-17
Stage: Needs verification

At 06:29:06 Beijing time on December 17, 2026, a Chinese post says Amazon had Claude Opus 5.5 verify ML-KEM machine code rather than only C source. ML-KEM is a post-quantum key-encapsulation algorithm. The concrete purpose is functional-correctness acceptance of the compiler's delivered binaries: AI-assisted machine-code analysis/verification, not original-source recovery or cryptanalysis. The earlier post says eleven GCC/Clang binaries were individually proved functionally correct, the slowest taking three days.

A candidate at 20:20:43 that day explicitly names both mlkem-native and mldsa-native and questions responsibility for model-generated proofs, without new verification artifacts. At 22:30:01 another candidate relays multiple optimization levels, at most three days per binary, and LLM cross-function optimization directly in machine code, claiming binaries 1.2–1.6 times as fast as a highly optimized baseline while retaining correctness proofs. It also compares over a year of manual mlkem-native routine verification with less than a quarter for AI-assisted mldsa-native. Work scopes, hardware, staffing and test conditions are absent, so these are not equal-work productivity comparisons.

The newer post names two libraries but calls the specification ML-KEM without allocating the eleven builds or mapping specifications. ML-DSA is a signature standard, not ML-KEM, so no mapping is invented and the earlier eleven-ML-KEM claim is not expanded into verified whole-library proofs. At most three days each is not total effort; one week is a headline claim without a complete schedule. The original article, binaries, proof artifacts, specifications, compiler options, optimization benchmarks and verifier records were not obtained. Model versions, counts, durations and performance remain attributed retellings, not established all-input coverage, implementation security or constant-time behavior. This entry records functional correctness and implementation performance, not research into weaknesses in cryptographic protections. No algorithm, model or verifier was run. REA use is unspecified and the report remains unverified.

Sealed 20:20 candidate: 0 likes, 27 views, 0 reposts, 1 reply; 22:30 candidate: 0 likes, 16 views, 0 reposts, 0 replies. Two retellings are not two independent verifications.

## Sources

- [Chinese retelling of Amazon/Opus 5.5 ML-KEM verification, December 17, 2026 at 06:29:06 Beijing time](https://x.com/i/status/2133328592847167716)
- [Retelling naming mlkem-native/mldsa-native and questioning proof responsibility, December 17, 2026 at 20:20:43 Beijing time](https://x.com/i/status/2133537877963506124)
- [Retelling of machine-code functional verification, optimization and durations, December 17, 2026 at 22:30:01 Beijing time](https://x.com/i/status/2133570416459628669)

[中文](../amazon-ml-kem-opus55-eleven-binary-proof-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
