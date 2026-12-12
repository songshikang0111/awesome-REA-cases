# Stratos rebuilds Saturn Sega Rally: Claude-assisted function ports with timing caveats

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-12
Stage: Needs verification

At 12:56:21 Beijing time on December 12, 2026, The Gaming Emporium (@TheEmporium83) introduces danisandoval's Stratos v1.0.1, porting the SH-2 program of the 1995 Saturn Sega Rally Championship into native C++ for modern Windows. Retrieval of the full candidate confirms explicit attribution to Anthropic's Claude coding agents, automated accuracy checks and architectural reviews, not just a generic port announcement.

Supplementary reading pins the public README to cde08ea3a9774a6b80639cfe5fa247f99e90b6c7, committed at 08:40:45 Beijing time on December 12, 2026, before the candidate window. The author describes Claude assistance, Ghidra decompilation and hand-porting function by function, comparing every screen and race frame by frame and by memory against Mednafen's Saturn core in BizHawk, with architecture review for each change. These are project-described checks, not complete test records inspected or independently rerun by this collection.

The README lists Direct3D 12, up to 8x internal resolution and beyond 4K, widescreen, two-player Battle and a native audio mixer. The 60 Hz mode steps the game every field with converted constants rather than interpolating frames; original 30 Hz is selectable. It also acknowledges approximated native sound effects, transitions one field early or late, no attract-mode ranking table in widescreen, and experimental CRT beam simulation requiring at least 120 Hz. Claims of an exact original game do not erase those limitations.

Requirements are 64-bit Windows 10/11, a Shader Model 6.5 GPU and an owned USA CHD; other regions are unsupported. The repository says it contains no game data, BIOS or game binary and reads disc assets at runtime. GPLv3 with a section 7 exception for loading NVIDIA Streamline/DLSS at runtime does not license Sega's assets. No game or release was downloaded, code built, program run, 60 Hz performance checked or network behavior audited. REA is unmentioned.

Sealed candidate: 26 likes, 785 views, 3 reposts, 0 replies. 60 Hz describes a project mode, not a frame rate measured by this collection.

## Sources

- [The Gaming Emporium introduces Stratos v1.0.1 and Claude's role, December 12, 2026 at 12:56:21 Beijing time](https://x.com/i/status/2131614106385834011)
- [Outside-window supplementary pinned README: methods, features, known issues and asset boundaries; December 12, 2026 at 08:40:45 Beijing time commit](https://github.com/danisandoval/Stratos/blob/cde08ea3a9774a6b80639cfe5fa247f99e90b6c7/README.md)

[中文](../stratos-sega-rally-saturn-claude-native-port.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
