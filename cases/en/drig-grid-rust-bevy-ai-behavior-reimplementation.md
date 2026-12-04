# DRIG: AI-assisted Rust/Bevy reconstruction of Race Driver: GRID behavior

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-04
Stage: In progress

At 16:30:09 Beijing time on November 28, 2026, yibie's list update introduces DRIG: a Rust/Bevy engine reconstruction of Codemasters' 2008 racing game Race Driver: GRID, reading data from the player's own PC installation. The same candidate also introduces Sonic 2006, a separate target.

Supplementary reading covers PipeKnight/drig-race-driver's README at 8b360088b4f250871d8380d564613ef0231e1fc2, committed November 27 at 20:50:23 UTC, before the window. The author explicitly credits AI coding agents with most code and mentions a Claude subscription. The workflow studies grid.exe using Ghidra and other tools, rewrites behavior in Rust, and compares original driving, AI and audio recordings plus individual bit-exact routines. Documentation reports driving, events, damage, career and replays working, but calls the project early and experimental, with possible crashes, physics blow-ups, missing features and visual differences. Some replay audio remains missing. At that time Linux testing was reported only under WSLg, not native Linux hardware.

At 05:34:55 Beijing time on December 4, 2026, The Gaming Emporium (@TheEmporium83) relays v0.1.1, listing Windows, Linux, Apple Silicon macOS and experimental Android; rebuilt driving, suspension, tires, damage and opponent AI; circuit racing, drifting, Touge, demolition derby, time trials and Le Mans 24 Hours; and a GRID World career with prizes, recruitment and vehicle purchases. It also lists slow-motion replays, Flashback rewinding and resuming, dynamic resolution, steering wheels, custom liveries, mods and RecompLauncher integration. DLSS, DLAA and ray tracing are only being explored, not implemented features here. The post still warns of crashes, inconsistent graphics and missing features, limited native Linux hardware testing and experimental Android support. Players need the original Steam or GOG 2008 PC game; original assets are not included. Retrieval confirms only attribution and full wording, without checking the v0.1.1 package, current source or new-platform tests. The new list is attributed separately from older pinned documentation, not taken as acceptance on every platform.

One-to-one behavior is the goal, not established whole-game byte matching. Backlog completion and fixed headless-scenario pass percentages exclude full graphics, audio and interactive races; some driving scenarios still lack automated checks. This collection read documentation only, without building, running or replaying tests. New versions are described as GPL-3.0-or-later, while older Apache 2.0 releases retain those terms. Original game data must be legally supplied by the player and is not distributed here.

November 28 candidate snapshot: 0 likes, 176 views, 0 reposts, 0 replies. The introduction's 4,005 files do not measure completion.
December 4 v0.1.1 account: 11 likes, 611 views, 3 reposts, 0 replies. No new measured test record; exploratory graphics enhancements are not treated as available features.

## Sources

- [yibie introduces DRIG and Sonic 2006, November 28, 2026 at 16:30:09 Beijing time](https://x.com/i/status/2126594483777323455)
- [Pre-window pinned README: AI attribution, trace comparisons, status and platform limits, November 27, 2026 at 20:50:23 UTC](https://github.com/PipeKnight/drig-race-driver/blob/8b360088b4f250871d8380d564613ef0231e1fc2/README.md)
- [TheEmporium83 relays v0.1.1, Flashback, platforms and experimental limits, December 4, 2026 at 05:34:55 Beijing time](https://x.com/i/status/2128603916510326795)

[中文](../drig-grid-rust-bevy-ai-behavior-reimplementation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
