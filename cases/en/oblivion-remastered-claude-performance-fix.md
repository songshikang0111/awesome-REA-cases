# Oblivion Remastered Performance Fix: Claude-assisted patches with bounded 2.0 developer benchmarks

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-08
Stage: Needs verification

An October 21, 2026 secondary account at 01:30 Beijing time introduces Oblivion Remastered Performance Fix: about 40 engine patches for CPU work, memory, rendering and streaming rather than deliberately lowering graphics settings. A 05:16 report quotation names LTSharpe and describes two weeks of human-directed Claude investigation into Unreal, the original Gamebryo engine and AMD frame-generation code, repeatable benchmarks and machine-code patches checked against game behavior. Older original logs were not obtained. This is not unguided AI repairing a game.

Older developer numbers relayed by the posts include a 4K Imperial City run with frame generation averaging 72 to 102 FPS, described as 41.7%, and another test's 1% low rising from 26 to 43. Up to 48% growth and 90% fewer stutters are older headline claims without independent cross-system support. A new candidate at 14:03:28 on December 8 reports 2.0. Supplementary reading pins the LTSharpe README to 6cb716ab23ec504a8b38fcb6747fb7a69b837b91, committed December 6 at 15:18:52 UTC, and reads v2.0.0 release notes published December 6 at 14:59:01 UTC, both before this window. README explicitly credits Claude Code for profiling, reversing, fixes, benchmarks and docs, while LTSharpe sets goals and rules, makes every decision and plays every build. Other code contributors are also credited.

The 2.0 project benchmark uses a Ryzen 7 5800X, RX 9070 XT and 32 GB RAM on a noon Imperial City flight at 4K, FSR Performance, ray tracing on, Shadows High and otherwise Ultra, without frame generation or a frame cap. The author reports averages of 51 to 64 FPS, 1% lows of 18 to 46 and frames of at least 33.3 ms falling from 302 to zero. Release notes specify that stock is the mean of two flights whereas the 2.0 figures are one visible recording; two hidden runs give 65 FPS/48 at the low with one 37–40 ms frame remaining. Zero stutters is therefore an observation for the recorded path, not all runs, and cannot be combined with the older frame-generation numbers as one experiment.

The release targets Steam build 19115871 and keeps Game Pass experimental. README advertises multiple platforms and AMD/NVIDIA/Intel support, not platforms tested here. Code is described as MIT, in-memory and preserving the look, but 2.0 notes explicitly say the default-off FoliageDetailTrim can simplify foliage geometry and UnfreezeClothCarry can briefly change cloth motion. No lowered settings is not a guarantee of pixel- and behavior-identical results for every option. Public repository and author docs are now available, resolving older missing hardware/build details, but source was not audited, the license file not checked, releases and benchmarks not run, recordings not watched and safety/compatibility claims not reproduced. REA is not explicit. Status remains unverified; performance and correctness are project reports.

December 8, 2026 sealed candidate: 1 like, 81 views, 0 reposts, 1 reply. The mod and benchmark package were not downloaded or run.

## Sources

- [Secondary account of Claude work and benchmarks for Oblivion Remastered Performance Fix](https://x.com/i/status/2112597320084996380)
- [05:16 report quotation: LTSharpe, human direction, two weeks of benchmarks and machine-code patches](https://x.com/i/status/2112654176735928651)
- [In-window 2.0 version, hardware and no-frame-generation benchmark account, December 8, 2026 at 14:03:28 Beijing time](https://x.com/i/status/2130181447667581057)
- [Supplementary pinned README, committed 2026-12-06T15:18:52Z before the window: Claude attribution and one-PC results](https://github.com/LTSharpe/OblivionRemasteredPerformanceFix/blob/6cb716ab23ec504a8b38fcb6747fb7a69b837b91/README.md)
- [Supplementary v2.0.0 author release notes, published 2026-12-06T14:59:01Z before the window: visible/hidden runs and option limits](https://github.com/LTSharpe/OblivionRemasteredPerformanceFix/releases/tag/v2.0.0)

[中文](../oblivion-remastered-claude-performance-fix.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
