# Atomic Bomberman in a browser: Daniel Downes' decompilation-guided recreation and Opus attribution

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-12
Stage: Needs verification

The candidate posted at 02:49:54 Beijing time on December 12, 2026 introduces Daniel Downes' unofficial recreation of Interplay/Hudson Soft's 1997 Atomic Bomberman. This is distinct from oerg866's Mega Bomberman/Bomberman 94 port. Its target is bringing Atomic Bomberman to modern browsers through new code guided by the decompiled original executable, retaining graphics, music, sounds and mechanics. The post says the developer confirms Claude Opus 5.5 helped recreate and refine it. The identified danieldownes/AtomicBomberman repository description also says 'recreated and tuned with Opus 5.5', but supplies no conversations, division of AI labor or per-change attribution.

Supplementary README reading is pinned to 375550b6342b3cdf1f656c84f93c7e8c24d344fe, committed at 19:59:39 Beijing time on December 1, 2026, before the window and used as project background. It describes a reimplementation and iteration rather than an emulator, using the original CD's assets, arenas, tuning tables and decompiled logic. Its directory guide lists pseudo-C for BM95.EXE in decompiled and asset-conversion tools; individual files were not audited. Documented additions include browser lobbies, peer-to-peer WebRTC for up to five computers and ten players, the hidden original single-player campaign, about 1,050 unused recordings, voice presets, cut idle animations, new 8-bit Classic and Bedrock arenas, Bad Bomber post-elimination attacks, stronger computer opponents and the CD's intro movie.

The README says web/index.html opens locally without a local server, with about 4 MB on first load and about 4 MB of sounds per round. Network computers need the same commit, except development copies. No local server does not mean every network environment avoids a relay; the repository also lists an optional Cloudflare relay. These are documented features and limits, not evidence of gameplay, ten-player synchronization or frame-level fidelity tested by this collection.

The docs say CD images and extracted files are not included and rebuilding requires one's own CD. Original content remains its owners' property. No assets were downloaded, game run, dependencies installed or original-content authorization checked. Only the candidate and pinned README were read. Status remains unverified: no gameplay comparison, regression tests or original model-work records were obtained, and repository existence is not independent reproduction or byte matching. REA use is unspecified.

Sealed December 12, 2026 candidate: 1 like, 198 views, 0 reposts, 0 replies; not a player count or number of independent tests.

## Sources

- [Candidate retelling: Daniel Downes' Atomic Bomberman HTML5 version and Claude Opus 5.5 attribution, December 12, 2026 at 02:49:54 Beijing time](https://x.com/i/status/2131461490058174505)
- [Before-window README pinned to a December 1, 2026 19:59:39 Beijing-time commit: features, network limits and asset rights](https://github.com/danieldownes/AtomicBomberman/blob/375550b6342b3cdf1f656c84f93c7e8c24d344fe/README.md)
- [Public repository: its description says recreated and tuned with Opus 5.5; not execution validation](https://github.com/danieldownes/AtomicBomberman)

[中文](../daniel-downes-atomic-bomberman-html5-claude-recreation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
