# OpenSARAC: Claude Code writes an underwater game's new engine, with release-date and account caveats

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-17
Stage: In progress

At 19:14:10 Beijing time on December 17, 2026, the candidate introduces OpenSARAC, a reimplementation of The SARAC Project, a 1999/2000 underwater trading, harvesting and combat game with a persistent online world. The goal is to restore single-player play across platforms and build an authoritative multiplayer server, not redistribute the original. The post says v1.0.0 is out and most code, tests and documentation were written by Claude Code, directed, reviewed and tested by one human maintainer. Supplementary identification of rparitydev/opensarac finds that attribution in the v1.0.0 README, which also admits large files, excessive coupling and duplicated logic; architectural cleanup remains future work.

Official supplementary release metadata dates the first v1.0.0 publication to December 19 at 14:18:32 Beijing time, after the candidate window. The December 17 'out' claim therefore does not prove release packages existed then. The later release and tagged documentation identify the project and its limitations; they are not new in-window candidates. The README says the engine reads users' own terrain, models, textures, sounds and texts at runtime and ships no original game files. The engine is listed as GPLv3 or later; original asset rights do not transfer with it.

The v1.0.0 docs list macOS/Linux/Windows clients, single-player gameplay, a SQLite-persistent server, checks on state-changing messages and software rendering at 640×480 and above. The German edition, build July 5, 2000, version 78, is project-tested; the English edition follows naming rules but is untested, and Japanese loads without its specific layouts or double-byte input. Crucially, the initial server identifies players by name without passwords, and the docs explicitly advise against public-internet exposure. Authoritative state checks do not establish account security.

The tagged README and release notes were read. No dependencies were installed, assets or binaries downloaded, game or server built or run, or behavior compared against the original. Complete single-player play, platform coverage and tests remain project reports, not reproduction here or byte matching. Original-file protection mechanisms were not investigated. REA is not mentioned.

Sealed candidate: 0 likes, 23 views, 0 reposts, 0 replies. Later release pages and current repository engagement do not replace this snapshot.
The current main README is already 1.0.2; this entry uses v1.0.0's original release boundaries, not newer account mechanisms.

## Sources

- [OpenSARAC/Claude Code reimplementation introduction, December 17, 2026 at 19:14:10 Beijing time](https://x.com/i/status/2133521128505201047)
- [Supplementary v1.0.0 tagged README for the December 19 release, after the window: AI attribution and limits](https://github.com/rparitydev/opensarac/blob/v1.0.0/README.md)
- [Supplementary official v1.0.0 release notes, first published December 19, 2026 at 14:18:32 Beijing time, after the window](https://github.com/rparitydev/opensarac/releases/tag/v1.0.0)

[中文](../opensarac-claude-code-underwater-game-reimplementation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
