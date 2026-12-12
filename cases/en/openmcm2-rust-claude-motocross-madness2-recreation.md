# OpenMCM2: Claude-assisted Rust reconstruction of Motocross Madness 2 with replacement assets

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-12
Stage: In progress

At 07:12:26 Beijing time on November 26, 2026, The Gaming Emporium (@TheEmporium83) introduces crspytopgn's OpenMCM2 v0.8.3, a from-scratch Rust reconstruction of Rainbow Studios' 2000 motocross game Motocross Madness 2. It credits Andrew Boudreau's earlier decompilation project and Claude Code-assisted development. Listed features include multiple platforms, rebuilt physics, up to 240 FPS, FSR, track creation/export, gyro controls, replay editing, online leaderboards and drivable scenery vehicles. These are the introducer's claims, not tests performed by this collection.

Earlier supplementary reading pins the public README to b39aae728be0dd71edf634976706da160c9625fe, committed at 07:32:10 on November 26, after the old candidate. It belongs to that earlier window, not this window's candidates. The README identifies one fan developing with Claude Code and testing ride by ride against the original. No quantified equivalence tests establish complete physics recovery or stable 240 FPS. It confirms macOS Metal, Windows DX12/Vulkan, Linux Vulkan and WebGPU, track building, replays, browser/desktop networking, and 38 new tracks and replacement art in the Free Pack.

The engine repository contains no original game files. Original graphics require an owned game or a separately obtained free demo; the replacement pack can avoid original assets. Other demo tracks use original routes and scenery but new project-created ground and jumps, not complete original-track recovery. Asset licensing and local-only/no-upload behavior were not audited.

At 12:45:08 Beijing time on December 12, 2026, the same introducer reports v0.9.10. New explicit descriptions include importing tracks, bikes, riders, animations and engine sounds from 1998's Motocross Madness, offline browser play after initial setup, optional AI-assisted texture enhancement, mobile touch controls, HDR, ambient occlusion, skin editing, leaderboards and ghost races. The account again credits Claude Code and original-game comparisons, and thanks Daniel for fixes and enhancements. The 38 free tracks are not 38 newly added tracks in this update. Retrieval confirms full text, attribution and a video attachment, without watching it or reading v0.9.10 source, releases or tests. The old pinned README does not establish all new features. First-game support does not establish byte or physics equivalence to the entire first game, and optional AI texture enhancement does not mean all textures were AI-made. No game was downloaded, dependencies installed, engine run or browser demo played. REA is unmentioned.

Old sealed candidate: 3 likes, 149 views, 1 repost, 0 replies. 240 FPS is an old relayed upper limit, not measured performance.
December 12, 2026 candidate: 16 likes, 656 views, 3 reposts, 0 replies. New features are reported by the introducer, not independently run.

## Sources

- [The Gaming Emporium introduces OpenMCM2 v0.8.3, November 26, 2026 at 07:12:26 Beijing time](https://x.com/i/status/2125729354743222498)
- [Supplementary pinned README: Claude's role, platforms, replacement assets and original-game boundaries; November 26, 2026 at 07:32:10 Beijing time commit](https://github.com/crspytopgn/openmcm2/blob/b39aae728be0dd71edf634976706da160c9625fe/README.md)
- [The Gaming Emporium introduces v0.9.10 and first-game asset imports, December 12, 2026 at 12:45:08 Beijing time](https://x.com/i/status/2131611283619246497)

[中文](../openmcm2-rust-claude-motocross-madness2-recreation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
