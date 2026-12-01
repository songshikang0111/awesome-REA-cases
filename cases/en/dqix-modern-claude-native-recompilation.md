# Dragon Quest IX Modern: Claude-assisted DS recompilation, single-screen UI and a Windows startup fix

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-01
Stage: In progress

At 09:34:36 Beijing time on December 1, 2026, The Gaming Emporium (@TheEmporium83) introduces Dragon Quest IX Modern. Building on sackchief's dqix-enhanced, recompsmith and TitanFr199 adapt the 2009 Nintendo DS RPG for Windows, Linux and Steam Deck, explicitly crediting Claude assistance. Goals include single-screen exploration, battles, shops and character creation, 16:9/21:9 layouts, map markers, five languages and rendering at up to 12 times DS resolution. These are project features, not measurements here.

Supplementary reading covers README at aad40b5e2f2e553975a7f5c43b01d6bbb0628cb0, committed November 30 at 07:39:47 Beijing time, before the candidate. It describes recompiling ARM code from an owned European or American ROM into C, linked with SDL3/OpenGL and a runtime rebuilding DS hardware behavior. That runtime does not make it an ordinary emulator, nor establish recovery of all original source. The document calls the current base a draft/test bed; full decompilation and a separate Godot remake remain in progress. It confirms Claude attribution. Linux/Steam Deck are listed as running, but automatic updates and the HD pack are Windows-only at this point.

The v4.7 release, published November 30 at 07:39:53 Beijing time, specifically fixes v4.5/v4.6 updates failing to start because libiconv-2.dll was missing. It says SDL3 dependencies now ship together and a check starts the game outside the build tools. The promotional post does not establish that every enhancement first appeared in v4.7. The same README still labels its version section v3.2, so the release is used for version identification.

Users need a ROM from their own legally held cartridge and must not share ROMs or build folders containing game data. This collection read the post, pinned docs and release only: no build, ROM download, story, performance, multiplayer or platform tests. AI responsibility for each individual component is unconfirmed. Status remains in progress.

Sealed candidate: 41 likes, 1,093 views, 1 repost, 0 replies; not independent game testing.

## Sources

- [The Gaming Emporium introduces DQIX Modern and Claude attribution, December 1, 2026 at 09:34:36 Beijing time](https://x.com/i/status/2127577068128891062)
- [Supplementary pinned README, committed November 30, 2026 at 07:39:47 Beijing time, before the candidate](https://github.com/recompsmith/Dragon-Quest-IX-Modern/blob/aad40b5e2f2e553975a7f5c43b01d6bbb0628cb0/README.md)
- [Supplementary v4.7 release: missing-DLL fix, November 30, 2026 at 07:39:53 Beijing time](https://github.com/recompsmith/Dragon-Quest-IX-Modern/releases/tag/v4.7)

[中文](../dqix-modern-claude-native-recompilation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
