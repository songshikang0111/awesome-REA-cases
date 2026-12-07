# Project Veronica enhances a PS2 native PC port with rendering, controls and achievements over community decompilation

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

A report at 15:22:17 Beijing time on December 7, 2026 introduces Project Veronica, a Windows/Linux enhanced native PC port of Resident Evil Code: Veronica X by camybiohazard, building on aikatore's enhanced port and AshfordFamily's PS2 decompilation. It explicitly states AI assistance in the underlying project, without naming a model, REA, contribution share or which decompilation work AI performed. Existing community work is not all credited to AI.

The expanded link identifies camybiohazard/Project-Veronica, not the same author's separate Xbox 360 Project-VeronicaX. Supplementary README reading pins 1cb902e42a1fb2b8bb9b88623059ab13c1d3f436, committed 2026-12-06T23:10:17Z, before the window. The document describes compiling the game and PS2 platform code for PC while emulating GS, VU, DMA, sound, disc, memory-card and controller boundaries, replacing expensive paths with native implementations. Native port does not mean no emulation anywhere.

The report and docs list per-pixel lighting, four lighting modes, a rechargeable flashlight and screen-space shadows, ambient occlusion, bloom, grading, HDR, FSR 1, SMAA, up to 8x internal resolution and PCSX2 texture packs. Logic retains the original 30 FPS; higher display rates use interpolation, not faster simulation. Options include over-the-shoulder view, free aim, screen-relative fixed-camera movement, rebinding, models and enemy changes, while original fixed cameras remain. The report limits RetroAchievements to casual unlocks on Normal with gameplay-altering cheats restricted. The pinned latest commit also concerns Normal-only synchronization, not an achievements test by this collection.

A legally obtained PS2 US SLUS-20184 disc image is required; game data is not included. Docs specify a 32-bit i686 Linux program with multilib dependencies, Windows 10 or newer and OpenGL 3.3. No build was downloaded, game run, rendering or achievements checked, or full playthrough completed here. Underlying AI involvement remains the reporter's attribution; documented functionality is project-reported, not verified through screenshots or stars.

Sealed candidate: 24 likes, 559 views, 4 reposts, 0 replies. AI contributions are not broken down, and functionality, compatibility and achievements were not tested here.

## Sources

- [Project Veronica enhancement report and underlying-AI statement, December 7, 2026 at 15:22:17 Beijing time](https://x.com/i/status/2129838892819866088)
- [Supplementary pinned README: PS2 boundary emulation, requirements and features, committed 2026-12-06T23:10:17Z, before the window](https://github.com/camybiohazard/Project-Veronica/blob/1cb902e42a1fb2b8bb9b88623059ab13c1d3f436/README.md)

[中文](../project-veronica-code-veronica-x-enhanced-native-port.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
