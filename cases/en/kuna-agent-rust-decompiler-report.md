# Kuna: an agent-refined Rust decompiler, with its maintainer reflecting on six months of research and limits

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-10
Stage: Related project

At 09:19:57 Beijing time on October 29, 2026, Dopax (@tensorstaff) introduces Kuna as a Rust decompiler ported from Ghidra and evolved independently, exposing CLI, browser WASM and a Ghidra backend to agents. This is binary-analysis infrastructure, not a completed application reconstruction.

An October 29 supplementary reading of Noelo-Lab/kuna's README confirms an agent-refinement experiment with phased design, natural-language specifications, configurable features and Claude Code/Codex/OpenCode skills. Documentation says browser WASM processes locally without uploading binaries. The Ghidra GUI plugin lacks some native features and is not automatically effective headless; a separate backend replacement is project-tested with Ghidra 12.1.2/REA 3.1.0. These are documentation checks, not privacy or compatibility validation.

The older post claims about three minutes for 19 MB, a leading optimized-C DecBench position and 731 stars as of October 29. The README lists 83 files/675 assertions and multiple regression gates. Configurations, inputs and logs were not checked; comparable speed, semantic correctness and full source recovery are not inferred.

A Japanese secondary account at 19:03:03 Beijing time on December 4, 2026 describes v1.1008, claiming new deobfuscation for VM-protected functions and recovery of Android JNI function types and registered native methods, while retaining incomplete Ghidra-feature support. It explicitly attributes under-three-minute/19 MB and DecBench leadership claims to the developer, without samples or new-feature validation. Deobfuscation is not universal defeat of every VM. New release source was not reread or tools run at that time.

At 10:20:21 Beijing time on December 10, maintainer Zion Leonahenahe Basque (@mahal0z) asks whether AI produces novel decompilation research or a series of local-maxima fixes. He says the team's six-month Kuna research indicates both, but with a limit, linking an Unprompted talk. The post supplies no new benchmark figures, experimental definition or concrete limit; an innovation rate or solved autonomous research cannot be inferred. A supplementary reading of the public README that day confirms the same project and its agent-first/autonomous-refinement goals, while explicitly retaining human design insight. This was static documentation reading, not viewing the talk or rerunning tests. REA stays unknown; compatibility documentation or a showcase badge does not establish that REA built it.

Older candidate: 0 likes, 23 views, 0 reposts. The 731 stars and performance are October 29 roundup claims.
December 4 candidate: 1 like, 282 views, 0 reposts, 0 replies. v1.1008 capabilities are secondary reporting, not retested.
December 10 sealed snapshot: 11 likes, 526 views, 3 reposts, 0 replies. Six months is the maintainer's wording, not working hours measured by this collection.

## Sources

- [Dopax's roundup including Kuna and SuperGhidra, October 29, 2026](https://x.com/i/status/2115614583184638042)
- [Project README: first read October 29, reread December 10 for agent-first goals and human design limits](https://github.com/Noelo-Lab/kuna/blob/main/README.md)
- [Japanese secondary account of v1.1008 VM deobfuscation/JNI recovery, December 4, 2026 at 19:03:03 Beijing time](https://x.com/i/status/2128807288203059436)
- [Maintainer Zion on six months of Kuna research and limits, December 10, 2026 at 10:20:21 Beijing time](https://x.com/i/status/2130850072468300031)

[中文](../kuna-agent-rust-decompiler-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
