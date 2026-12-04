# TsukiREbuild reconstructs Tsukihime's engine: mostly Claude-written JS/WebGL2, with limited save interoperability

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-04
Stage: In progress

At 05:42:32 Beijing time on December 4, 2026, The Gaming Emporium (@TheEmporium83) introduces waifwu's TsukiREbuild: a JavaScript/WebGL2 rewrite of the engine for TYPE-MOON's 2021 Tsukihime -A piece of blue glass moon-, playing original scripts and media rather than emulating the console. Claude reportedly wrote most code under human direction, with humans setting goals and playing and judging results. Supplementary pinned README reading confirms that attribution.

The inspected revision 8c3fd2661db2bb702864e39b8c229224ea793b8e was committed at 01:58:28 Beijing time on December 4, before the candidate. It credits Ghidra decompilation, a native port based on SuperMarioWonderRecomp and offline use of Ryujinx's shader translator, not AI recovering everything from nothing. The project describes frame-by-frame comparisons and links script tests and a parity audit. This collection did not inspect the complete reports or run tests; whole-game equivalence is not certified.

Chrome/Firefox are supported and desktop apps use Electron. Windows has a package; macOS/Linux require source builds; Android requires version 8 or later; Safari is unsupported. The candidate calls Portuguese and Russian partial, whereas the pinned README says a complete Portuguese story pack arrived December 3. Russian covers all of Arcueid's route and Ciel's through the first branch on day 14, with the rest falling back to English; Spanish is planned for early 2027. Updates preserving progress are project claims, not migration acceptance here.

Cross-platform save advertising particularly must not be read as complete Switch-slot interchange: the README says savedata000 imports/exports settings and global progress, leaving the original file's 140 save records unread and unwritten, byte-preserved on round trips. Web saves, quick saves and autosaves remain separate. Media are absent from the source repository, but the site and apps describe distributing converted original assets. Non-commercial status and encouragement to support the official release do not establish copyright permission. This collection links research documentation only, without obtaining, distributing or running game assets. No build or running demonstration was verified here. REA is unmentioned; recorded as in progress.

Sealed snapshot: 5 likes, 496 views, 0 reposts, 0 replies. Project README only was read; frame comparisons and update protection are project statements, not independently repeated tests.

## Sources

- [TheEmporium83's TsukiREbuild platforms, Claude and save account, December 4, 2026 at 05:42:32 Beijing time](https://x.com/i/status/2128605833055379694)
- [Pre-candidate README pinned at 01:58:28: AI attribution, save scope, translations and asset boundaries](https://github.com/waifwu/TsukiREbuild/blob/8c3fd2661db2bb702864e39b8c229224ea793b8e/README.md)

[中文](../tsukirebuild-tsukihime-claude-js-webgl-engine.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
