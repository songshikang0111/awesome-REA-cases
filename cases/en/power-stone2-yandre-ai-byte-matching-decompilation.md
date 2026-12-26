# Power Stone 2: Yan credits Neon/Opus for byte-matching decompilation, with original-disc bytes still required

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-21
Stage: Needs verification

At 10:10:04 Beijing time on December 21, 2026, Yan (@yandre) says his Power Stone 2 project was built using a Neon Orchestrator and Opus/Neon subagents with a decompilation pipeline. His parent post at 10:09:04, not a supplied candidate, is supplementary context: he says he spent time during the past month on this childhood Dreamcast game and announces 100% byte matching and an open repository. A month is not pure model runtime, and 'entirely using AI' does not erase human decisions, tools or community contributions.

The short link identifies FrescoFlacko/power-stone-2. The full README was read at pinned commit dea4d1c53c2dc4dae6fcba9b89480553f08577a8, committed December 14, 2026 at 07:06:13 Beijing time, before the window. It targets the 2000 USA release T1211N and says the original Hitachi SHC toolchain rebuilds 1ST_READ.BIN byte for byte against the user's disc. It specifies 10,145 of 10,339 functions compiled from C, representing 96.71% of function bytes, with 194 functions kept as assembly, representing 3.28%. This is not all game logic recovered as C or unique recovery of the original source.

For the 3,097,497-byte file, the documented input accounting assigns 1,930,412 bytes to C units and 1,167,085 to the user's disc, including original data and functions not converted to C. C units also contain inline assembly and post-compilation instruction patches; their 62.32% file share is not pure-C semantic coverage. The project separately describes +0x20/+0x40 relocation checks, a modern GCC/SH4ZAM build and Flycast screenshots. A matching-build byte comparison does not validate all-input behavior of the GCC version. Only documentation was read here; no build or test was executed.

The README credits dc-decomp-kickoff, reshaped projects, Ghidra, wibo, decomp.me, SH4ZAM, Flycast and other prior tools. Users need a legally obtained game disc and permission to use the toolchain. The project says game assets and SDK files are not distributed; this collection does not adjudicate all material permissions. No game or compiler was downloaded and no target run. REA use is unspecified. Retained as an AI-assisted decompilation report for a named game, not independently verified here.

Sealed candidate: 0 likes, 15 views, 0 reposts, 0 replies. The 100% match is an author/project report, not rebuilt here.
96.71% is the C share of function bytes; 62.32% is the file share supplied by C units. Their denominators differ. Documentation percentages are preserved as reported.

## Sources

- [Yan describes Neon orchestration and the Opus/Neon decompilation pipeline, December 21, 2026 at 10:10:04 Beijing time](https://x.com/i/status/2134833752119681376)
- [Supplementary parent post: Yan announces Power Stone 2 byte matching and the repository, December 21, 2026 at 10:09:04 Beijing time](https://x.com/i/status/2134833500440199563)
- [Pre-window pinned README: C/disc byte accounting, matching and relocation limits, committed December 14, 2026 at 07:06:13 Beijing time](https://github.com/FrescoFlacko/power-stone-2/blob/dea4d1c53c2dc4dae6fcba9b89480553f08577a8/README.md)

[中文](../power-stone2-yandre-ai-byte-matching-decompilation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
