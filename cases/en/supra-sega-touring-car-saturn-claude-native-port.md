# Supra's Saturn Sega Touring Car rebuild: Claude/Ghidra porting and the 30/60 Hz boundary

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-26
Stage: Analysis test

At 07:10:53 Beijing time on December 22, 2026, the candidate introduces danisandoval's Supra v1.0.0: rebuilding the 1997 Saturn adaptation of the 1996 arcade Sega Touring Car Championship as a native Windows C++/Direct3D 12 program, with a first release reportedly dated December 21. The author's Stratos Saturn Sega Rally project has a different game target. The candidate explicitly credits Claude-assisted development, Ghidra reversing and automated accuracy comparisons, not AI working alone.

Supplementary reading uses the README pinned at 3c146e76, updated December 26 at 18:42:25 Beijing time, after the candidate window. It says Ghidra decompiled the SH-2 program, followed by manual function-by-function porting, with Claude coding agents under strict automated checks. Every mode and screen reportedly underwent frame and memory comparisons against Mednafen's Saturn core in BizHawk, including byte-for-byte saves. Comparisons were not rerun here, all check code was not audited and independent retesting was not obtained. The project's every/exactly wording is not proof for every possible input path.

Documentation lists Championship, Time Attack, two-player split screen, tuning, replays and saves, plus beyond-4K rendering up to eight times original resolution, ultrawide presentation, longer draw distances and CRT modes. Default GAME LOGIC=60 converts the original 30 Hz step and constants to 60 Hz rather than interpolating; 30 Hz is the original rate. Replays/ghosts recorded and played at different logic rates drift slightly. Exact same-rate replay is still a project claim. Small CPU timing differences are not modeled, transitions can move by one field, and the clock-check screen is skipped. Original-resolution rendering, HD floating-point rendering and enhanced default logic must not be conflated into one accuracy metric.

Only an owned USA CHD is supported, on Windows 10/11 x64 with D3D12 Shader Model 6.5. No Saturn BIOS is needed and the project says it distributes no game content. Its native mixer approximates console effects and music comes from the user's disc; CRT beam simulation remains experimental. GPLv3 code does not license original game assets. This collection read public documentation only, without downloading a game, running a build or testing hardware.

December 22, 2026 candidate snapshot: 257 likes, 9,498 views, 56 reposts, 8 replies. Later documentation is neither a new in-window candidate nor independent reproduction.

## Sources

- [Supra v1.0.0, Claude/Ghidra and feature introduction, December 22, 2026 at 07:10:53 Beijing time](https://x.com/i/status/2135151045441733105)
- [Supplementary pinned README: function-by-function port, reference comparisons and known differences; updated December 26, 2026 at 18:42:25 Beijing time, after the window](https://github.com/danisandoval/Supra/blob/3c146e76aa9bc79e277f609f0d95aed9780a6bae/README.md)

[中文](../supra-sega-touring-car-saturn-claude-native-port.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
