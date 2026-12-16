# TotK Recomp v0.5.3: Claude-assisted native PC recompilation, without validating an older 240 fps claim

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-16
Stage: In progress

At 03:33:03 Beijing time on November 1, 2026, player @sephiwsh1 thanks Claude and decompilation for The Legend of Zelda: Tears of the Kingdom on PC at 4K/240 fps, without a project, hardware, frame times or implementation link. That earlier claim remains unchecked; native port, emulator and mod cannot be distinguished, and it cannot automatically be attributed to a subsequently named implementation. The existing ID and source are retained, adding concrete project evidence for the same game's PC-reconstruction target.

A new candidate at 09:58:16 on December 16 introduces valentderah's TotK Recomp v0.5.3, statically recompiling the 2023 Switch game to native Windows/Linux x86-64 with Vulkan rendering. The README pinned to 386de5197938bc5a3ffb706262a988f7f689a857, committed December 15 at 04:05:34 Beijing time, and v0.5.3 notes, published at 03:56:12 that day, were read as pre-window supplementary evidence. The README explicitly says most code and documentation is produced by agents including Claude Code under the maintainer's direction, with the maintainer playing every build and deciding merges, not unsupervised autonomous decompilation.

Release notes compare 0.5.2/0.5.3 at default settings on an Intel i7-9750H/GTX 1050 Ti laptop: town 53.2 to 62.5 fps, sky-island flight 50.4 to 60.8, Battle Talus 58.5 to 63.6, reported as 17%, 21% and 9%. Across three town runs, frames over 25 ms fall from 676 to 189, with about 3 ms less render-thread work; first encounters with effects can still stutter as graphics pipelines rebuild. These are project measurements, not universal gains. Earlier counterbalanced tests on a Ryzen 7900X development build are not the same laptop comparison.

Changes include draw shortcuts, texture/GPU writeback, resource-completion ordering, cache writes, controller-disconnection freeze fixes and an optional update system. Draw-distance presets are off by default and can increase memory and draw load. The README lists default 60 fps, experimental 144 fps or monitor-refresh-rate support, FSR1/3.1 and FSR4 on supported Windows Radeon hardware, DLSS/DLAA on RTX, HDR and mods. Options do not verify the older 240 fps claim. The candidate's 64 contributors, 237 merged PRs, 556 closed issues and roughly 34.7 GB to 1.3 GB SSD writes over 90 minutes were not separately checked item by item; activity and benchmark figures are not proof of functional quality.

The maintainer explicitly has not personally tested Linux or DLSS and relies on community feedback. Visual bugs and crashes remain; frame generation may reduce CPU-limited performance. Users need legally obtained game files, supported 1.1.0/1.2.1/1.4.3 updates and their own console material; the repository includes no game. Windows requirements include Vulkan 1.3, SSE4.2 and about 36 GiB free during setup, 20 GiB afterwards. Linux additionally lists 6.7+ and glibc 2.34+. MIT covers project-owned code, not Nintendo content or dependencies. Only docs and release notes were read; no game/keys were obtained, builds downloaded or tests executed. REA use is unconfirmed.

Older candidate: 0 likes, 15 views; 4K/240 fps remains an unmeasured player claim. New sealed candidate: 81 likes, 2,904 views, 12 reposts, 3 replies, not independent reproduction.

## Sources

- [sephiwsh1's TOTK/Claude/decompilation comment, November 1, 2026](https://x.com/i/status/2116614445262688297)
- [TotK Recomp v0.5.3 introduction and Claude attribution, December 16, 2026 at 09:58:16 Beijing time](https://x.com/i/status/2133018844255887479)
- [Supplementary pinned README, committed December 15, 2026 at 04:05:34 Beijing time, before the window](https://github.com/valentderah/totk-pc-recomp/blob/386de5197938bc5a3ffb706262a988f7f689a857/README.md)
- [Supplementary v0.5.3 release notes, December 15, 2026 at 03:56:12 Beijing time, before the window](https://github.com/valentderah/totk-pc-recomp/releases/tag/v0.5.3)

[中文](../totk-pc-claude-decompilation-player-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
