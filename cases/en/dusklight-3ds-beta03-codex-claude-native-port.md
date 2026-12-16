# DuskLight 3DS Beta 03: Codex and Claude assist a native Twilight Princess port for New 3DS

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-16
Stage: In progress

At 10:21:02 Beijing time on December 16, 2026, a candidate introduces EstebanPdN's DuskLight 3DS Public Beta 03, a native New Nintendo 3DS port of the 2006 GameCube game The Legend of Zelda: Twilight Princess. It builds on Twilit Realm's Dusklight and the existing zeldaret/tp decompilation, not autonomous reconstruction from scratch. The goal is adapting the game to handheld CPU/GPU limits and dual-screen controls.

Supplementary Beta 03 release notes were read. Published at 04:58:05 Beijing time on December 14 before this window, they compare the same 80 rooms in Betas 02/03: mean per-room frame rate 25.3 to 28.0 fps, median 25.8 to 28.8, rooms at 30 fps 13 to 31, rooms below 20 fps 11 to 1, and GPU time per picture 27.5 to 21.8 ms. These are project-measured room averages with continuing drops, not whole-campaign minimums or tests repeated here. Changes include a lower-screen layout redrawn from igawa6's dual-screen design, Link submitted directly to PICA200, ordered index lists, VRAM textures, earlier culling, more persistent distant NPCs and an item-wheel freeze fix.

The README and AI_DEVELOPMENT at a6f8ab0940578e69bac19b8479fc1ac39db24c50 were also read, committed at 14:23:39 Beijing time on December 4 before the window. That README still describes Beta 02 and its 25.4 fps average over 295 rooms, not the same sample as Beta 03's 80-room comparison. It retains a GX compatibility renderer; whole-game native-renderer migration is incomplete. The author credits Codex and Claude Code with code research, hardware-feasibility investigation, log and memory-dump analysis, code changes, tests and documentation. Roadmaps, final decisions, manual artwork and testing remain human responsibilities. This is AI-assisted porting of existing reverse-engineering work, not proof of autonomous agent completion.

Release notes retain 22–25 fps in large overworld areas, about 18 fps in the Palace of Twilight and graphical issues. The candidate's 60% completion estimate remains a commentator's relay. Supported targets are New 3DS, New 3DS XL and New 2DS XL, not original 3DS models. An owned USA or European revision-0 GameCube disc is required. CC0 applies to the relevant project contributions; dependencies retain their licenses, and Nintendo assets are not licensed by it. Only public documentation and release notes were read. No game or installer was downloaded, build performed, handheld tested or 80-room run repeated.

Sealed candidate: 20 likes, 1,146 views, 2 reposts, 0 replies. The 80-room comparison is the publisher's test, not whole-game coverage.

## Sources

- [Beta 03 and AI-assistance introduction, December 16, 2026 at 10:21:02 Beijing time](https://x.com/i/status/2133024571506806913)
- [Supplementary Beta 03 release notes, December 14, 2026 at 04:58:05 Beijing time, before the window](https://github.com/EstebanPdN/dusklight-3ds/releases/tag/beta-03)
- [Supplementary pinned README, committed December 4, 2026 at 14:23:39 Beijing time; still describes Beta 02](https://github.com/EstebanPdN/dusklight-3ds/blob/a6f8ab0940578e69bac19b8479fc1ac39db24c50/README.md)
- [Supplementary author AI-development account at the same pinned revision, before the window](https://github.com/EstebanPdN/dusklight-3ds/blob/a6f8ab0940578e69bac19b8479fc1ac39db24c50/AI_DEVELOPMENT.md)

[中文](../dusklight-3ds-beta03-codex-claude-native-port.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
