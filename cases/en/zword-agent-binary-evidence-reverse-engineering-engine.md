# Zword lets agents trace answers to original bytes: a Rust engine, paged MCP and bounded replay benchmarks

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-08
Stage: Analysis test

A program digest at 03:01:21 Beijing time on December 8, 2026 introduces Zword as agent-driven reversing tied to bytes. A promotional post at 03:03:38 lists EXE, DLL, APK and firmware analysis, functions, references and build comparisons; a reply at 03:03:55 adds MCP integration and security-research uses. Supplementary research locates sai2fast/zword and reads the README, ghidra-compare-3 results and scorecard documentation at 13399e63690f8a15fdede1657a841b2aa420dcf6. That commit is dated December 7 at 22:08:51 Beijing time, before the candidate window. These documents are supporting background, not a new experiment in this window or an independent reproduction.

The project packages reversing as the Rust CLI zword and zword-mcp, returning functions, callers, typed C pseudocode and evidence to agents such as Claude Code. It distinguishes direct file observations from inference and complete from partial outputs, retaining original instructions, name provenance and coordinates. Paged replies include next_call. Documentation also describes shared servers, build differences and analysis inside containers. ELF/PE/Mach-O, Android DEX and Apple/console packages are claimed support areas, not proof of success on arbitrary samples or uniquely recovered original source.

The README reports eight real binaries exported in 61 seconds, versus about 40 minutes for Ghidra 12.2 and five minutes for Borer. The results specify a Ryzen 9 9950X3D under WSL2, the same bubblewrap sandbox and each process pinned to one core. Ghidra uses the fastest of several configurations, with relevant rows based on one run per configuration. Function discovery differs across tools, and Zword counts partial results as decompiled. Speed is therefore not a guaranteed 39-fold improvement in equal-quality source recovery. A separate five-target scorecard runs in parallel on a 32-CPU host and is not the same single-core experiment.

The native-replay table samples 100 entries for each of eight binaries under each of two seeds, with 606 and 597 passes. The README combines these as 1,203/1,600, versus Ghidra's 974 and Borer's 918. A pass means agreement on tested inputs, not all possible inputs or whole-application equivalence; two seeded samples also do not establish 1,600 distinct functions. The scorecard's agent-route proxy replays recorded calls without running a model, so it is not an end-to-end agent success rate. The README's readability result of 53 wins, 33 losses and 18 ties uses lexical metrics on 104 scorable entries from 105 functions, not blinded accuracy judgments. A separate claim of 311 successful recompiled executions belongs to a different gate and is not added to these totals. No target was built, dependency installed, binary run or benchmark repeated. Included as a project-reported analysis test whose methods were read here.

December 8, 2026 sealed candidates respectively: 0 likes/26 views/0 reposts/1 reply; 0/19/0/1; 0/25/0/0. Promotion is not independent validation.
61 seconds, 1,203/1,600 and 47 single-call questions are project metrics, not rerun here. The agent-route proxy uses no model.
At 11:37:21 Beijing time on December 8, 2026, a user reports a four-and-a-half-minute build after cloning, then all 12,486 functions in stripped python3.13 exported in six seconds with zero failures. They say descriptions for the default 22 tools consume 75 KB of context before analysis. No commit, hardware, command, exported files or semantic comparison is supplied. This is separate from the pinned README's Python 3.12 with 12,247 functions in 6.71 seconds. The claimed 22-tool default also differs from the older pinned README's compact core with on-demand discovery; version and configuration are unknown, so project documentation is not overwritten. The new post's snapshot is 1 like, 111 views, 1 repost and 1 reply. Another promotion in this window has 472 likes, 22,994 views, 59 reposts and 17 replies; that is circulation context, not benchmark reproduction.

## Sources

- [Program digest introduces Zword's byte-grounded reversing, December 8, 2026 at 03:01:21 Beijing time](https://x.com/i/status/2130014819856056622)
- [Zword formats, functions and diff-analysis promotion, December 8, 2026 at 03:03:38 Beijing time](https://x.com/i/status/2130015395566473400)
- [Reply on MCP integration and security-research uses, December 8, 2026 at 03:03:55 Beijing time](https://x.com/i/status/2130015464437026829)
- [Supplementary pinned README, committed December 7, 2026 at 22:08:51 Beijing time, before the window](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/README.md)
- [Same-revision Ghidra/Borer results: single-core conditions, sampling and partial-output counting](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/benchmarks/results/ghidra-compare-3/summary.md)
- [Same-revision scorecard method: lexical metrics, replay and a model-free call proxy](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/benchmarks/scorecard/README.md)
- [User reports Python 3.13 exports and MCP context overhead, December 8, 2026 at 11:37:21 Beijing time](https://x.com/i/status/2130144675277251057)

[中文](../zword-agent-binary-evidence-reverse-engineering-engine.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
