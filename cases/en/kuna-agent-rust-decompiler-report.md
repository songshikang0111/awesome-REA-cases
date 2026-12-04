# Kuna: an agent-refined Rust decompiler, with a report of v1.1008 VM and JNI recovery

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-04
Stage: Related project

At 09:19:57 Beijing time on October 29, 2026, Dopax (@tensorstaff) introduces Kuna as a Rust decompiler ported from Ghidra and evolved independently, exposing CLI, browser WASM and a Ghidra backend to agents. This is binary-analysis infrastructure, not a completed application reconstruction.

An October 29 supplementary reading of Noelo-Lab/kuna's README confirms an agent-refinement experiment with phased design, natural-language specifications, configurable features and Claude Code/Codex/OpenCode skills. Documentation says browser WASM processes locally without uploading binaries. The Ghidra GUI plugin lacks some native features and is not automatically effective headless; a separate backend replacement is project-tested with Ghidra 12.1.2/REA 3.1.0. These are documentation checks, not privacy or compatibility validation.

The older post claims about three minutes for 19 MB, a leading optimized-C DecBench position and 731 stars as of October 29. The README lists 83 files/675 assertions and multiple regression gates. Configurations, inputs and logs were not checked; comparable speed, semantic correctness and full source recovery are not inferred.

A Japanese secondary account at 19:03:03 Beijing time on December 4, 2026 describes v1.1008, claiming new deobfuscation for VM-protected functions and recovery of Android JNI function types and registered native methods, while retaining incomplete Ghidra-feature support. It explicitly attributes under-three-minute/19 MB and DecBench leadership claims to the developer, without samples or new-feature validation. Deobfuscation is not universal defeat of every VM. New release source was not reread or tools run here. REA remains unknown; compatibility docs do not establish that REA built it.

Older candidate: 0 likes, 23 views, 0 reposts. The 731 stars and performance are October 29 roundup claims.
New candidate: 1 like, 282 views, 0 reposts, 0 replies. v1.1008 capabilities are secondary reporting, not retested.

## Sources

- [Dopax's roundup including Kuna and SuperGhidra, October 29, 2026](https://x.com/i/status/2115614583184638042)
- [Supplementary project README: agent-refinement goals, interfaces and regression scope, statically read October 29](https://github.com/Noelo-Lab/kuna/blob/main/README.md)
- [Japanese secondary account of v1.1008 VM deobfuscation/JNI recovery, December 4, 2026 at 19:03:03 Beijing time](https://x.com/i/status/2128807288203059436)

[中文](../kuna-agent-rust-decompiler-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
