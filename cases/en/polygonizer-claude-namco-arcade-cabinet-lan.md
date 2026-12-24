# Polygonizer: Claude Code-assisted PC replacements for aging Namco boards with cabinet LAN play

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-19
Stage: In progress

The candidate at 06:25:19 Beijing time on December 19, 2026 introduces LuKa-86's Polygonizer v0.14.0: a unified launcher reportedly supports 37 Namco arcade games, adding Final Furlong 2, four-player links/split-screen and RecompLauncher entries. The goal is not simply playing old games on a PC. Aging 1990s System 21/22/Gorgon/23 boards and scarce spares make a linked installation vulnerable to a single failed board. The project began by restoring four-player Tokyo Wars, replacing each cabinet's board with a modern PC connected over wired LAN.

Supplementary reading covers README at c7f51ed881cf5eef99a89af9b6605fe6ca43cc95. That repository snapshot was committed at 21:47:23 Beijing time on December 23; the README's latest modification was at 19:50:27 that day and already documents 0.17.1. Both postdate the window. It explicitly builds on spacestate1's namco22-decompile and merges PantaRei1983's ports and graphics fixes. Claude Code is credited with this fork's changes, new ports and launcher, not years of upstream research. Original programs are lifted to C with Ghidra and project tools alongside reimplementation of hardware behavior, not claimed recovery of uniquely original source. The PantaRei1983 fork already has a separate case; this entry concerns LuKa-86's cabinet/LAN target.

The candidate's nineteen network-multiplayer games and thirty-seven total are project-introduction claims, not independent game-by-game or platform-by-platform tests. Later documentation reports LAN tests across real PCs, while explicitly leaving party mode with real controllers and a full arcade installation untested. Included network-fault tests use four instances on one machine; neither statement establishes four completely validated physical cabinets. Linux packages have only been built on GitHub machines, not played on real Linux hardware; macOS also lacks real-hardware play testing. Eight-machine Victory Lap is unreliable and four-machine Gunmen Wars remains experimental. The candidate also warns that old save states are incompatible with v0.14.0.

Users need legally obtained game ROMs. The project says it contains no original game data; MIT covers project code only. Public documentation and commit metadata were read, but no ROMs, release packages or dependencies were downloaded, and no build, gameplay or cabinet test was performed here. Hobby maintenance and reported features do not establish independent validation or permanent support. REA is not mentioned.

Sealed window snapshot: 8 likes, 421 views, 2 reposts, 0 replies. Thirty-seven games and nineteen network-multiplayer titles are introduction claims, not itemized validation.
The supplementary project snapshot postdates the window. Features and later tests for 0.17.1 are not backdated as verified v0.14.0 results.

## Sources

- [Candidate introduces Polygonizer v0.14.0, 37 games and Claude Code participation, December 19, 2026 at 06:25:19 Beijing time](https://x.com/i/status/2134052417436086276)
- [Supplementary pinned README: cabinet background, upstream credits, 0.17.1 and testing limits; README modified December 23, 2026 at 19:50:27 Beijing time](https://github.com/LuKa-86/polygonizer-arcade-lan/blob/c7f51ed881cf5eef99a89af9b6605fe6ca43cc95/README.md)

[中文](../polygonizer-claude-namco-arcade-cabinet-lan.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
