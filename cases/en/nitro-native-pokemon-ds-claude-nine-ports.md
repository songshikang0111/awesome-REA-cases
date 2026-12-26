# Nitro-Native: nine native DS Pokémon ports, separating Claude attribution from community decompilation

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-21
Stage: In progress

At 00:12:31 Beijing time on December 21, 2026, The Gaming Emporium (@TheEmporium83) introduces somefosterkid's Nitro-Native v0.2.8 and attributes extensive development to Claude Code. The target is native execution of Game Freak's 2006–2012 DS Pokémon games through C decompilation and libntr, rather than running a DS emulator. The nine are Diamond, Pearl, Platinum, HeartGold, SoulSilver, Black, White, Black 2 and White 2. The introduction claims one application for Windows, Linux, macOS, Android and iOS, 120 fps interpolated rendering, up to 8x resolution, widescreen, separate battle/movement/text acceleration and save import/export. Interpolation is not a change in original game speed.

The pinned README at commit 30522ac8, dated December 22, 2026 at 10:47:32 Beijing time, was read as post-window documentation, not another candidate. It reports approximately 96% matching for Black's 34,300 of 35,650 functions, with working but not-yet-matched C among the remainder; this is not a nine-game match rate. It reports scripted new-game-to-credits runs for the first seven games, with HeartGold/SoulSilver continuing through Kanto's eight gyms to Red on Mt. Silver. These are project tests, not rerun here. Widescreen was explicitly checked only in Black/White, not the other games. The v0.2.8 introduction says Diamond/Pearl have not been tested on physical mobile devices and online/DSi-only features are unsupported. Later documentation does not establish that those limits disappeared.

Community work remains essential: Black 2/White 2 use patched pokebw2; Platinum uses pret's pokeplatinum; HeartGold/SoulSilver and Diamond/Pearl build on pret's unfinished projects with further C recovery and 64-bit adaptations. Claude attribution does not establish independent, from-scratch recovery of all nine games. The project requires legally owned North American cartridge ROMs. GPL-3.0 covers its own work, with upstream licenses listed separately. Original-post retrieval confirms attribution. Only documentation was read; no ROMs or release packages were obtained, and nothing was built, run or gameplay-tested. REA use is unspecified. Retained as in progress.

Sealed candidate: 563 likes, 26,911 views, 50 reposts, 2 replies. Engagement does not prove port correctness.
AI contribution is attributed by the introduction. The 96% concerns Black's function matching only; scripted completions are not all-platform, all-path validation.

## Sources

- [The Gaming Emporium describes Nitro-Native v0.2.8 and credits Claude Code, December 21, 2026 at 00:12:31 Beijing time](https://x.com/i/status/2134683373452861800)
- [Post-window supplement: pinned README, per-game provenance and test limits, December 22, 2026 at 10:47:32 Beijing time](https://github.com/somefosterkid/Nitro-Native/blob/30522ac8b1dd285d1ffc48a4baf33db1f6685e15/README.md)

[中文](../nitro-native-pokemon-ds-claude-nine-ports.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
