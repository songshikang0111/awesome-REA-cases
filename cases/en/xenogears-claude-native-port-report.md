# Xenogears PC: a native port over matching decompilation, with Claude-credited maintenance

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

At 22:03:33 Beijing time on November 20, 2026, whyamas (@whyamas) introduces @ether_aura's native Linux/Windows Xenogears port over matching decompilation, claiming 68 of the last 70 commits credit Claude Opus 5.5 and no game data is included. Supplementary review used EtherAura/xenogears-pc at b7b74fbba565af44446b96a57653c4c00eab9a28, committed at 12:35:33 Beijing time that day before that candidate. Five sampled commits credited Claude, covering release workflows, default pad-mapping tests and packaging audits. The 68/70 count was not repeated and does not establish an entirely AI-made port.

A new candidate at 09:30:56 on December 7 introduces the same EtherAura/Project Exodus native port of the 1998 PlayStation game Xenogears. It claims 100% byte matching across 25 code modules for the US/Japanese releases and full playability on both discs. It lists 60FPS, widescreen, up to 12x internal resolution, lighting/shadows, free/first-person cameras, difficulty/speed options, boss gauntlets/retries, a bestiary, New Game+, ten save slots, 30-second rewind, backups, two-player local/online arena battles, map/model viewers, gallery and music extras. An 8x artwork pack is still in development. These are the introduction's claims, not tests or item-by-item confirmation by this collection.

Supplementary README reading pins f49efae0fda42a29999dd58c7d2e40755d96fd2d, originally committed 2026-12-07T03:50:23Z, or 11:50:23 Beijing time, after the candidate. It explicitly credits Claude with native code written from documented hardware behavior and project measurements, describing emulators as factual references without incorporating their code, tables or constants. Clean-room/original-work statements are project claims, not legal audits. It reports both discs playable from New Game to credits, requiring owned US/Japanese or patched disc images, including no game data and not bypassing disc copy protection. Extras are optional and defaults preserve PlayStation presentation.

Pinned docs list Android 13+ arm64/x86-64, tested on Pixel 10 Pro XL and an Android 17 x86-64 emulator; native FreeBSD 15 amd64 packages, previously installed/launched in a FreeBSD 15.1 amd64 VM with software Vulkan; and Linux x86-64/Windows x64 downloads. Platform installation/launch is not a hardware playthrough of both discs. Public CI still covers only checks without game data; full builds and retail checks run locally. The 25-module matching ledger was not read this time, and a matching base does not prove all-path equivalence of the enhanced native port. No demo was watched, game data obtained, code built or game run here. REA is unmentioned; status remains in progress.

November 20 sealed candidate: 0 likes, 5 views, 0 reposts, 0 replies. 68/70 is relayed, with only five commits sampled.
December 7 sealed candidate: 143 likes, 3,753 views, 19 reposts, 3 replies. The 25-module/100% claim and both-disc playability were not checked by this collection.

## Sources

- [whyamas relays the Xenogears native port, November 20, 2026 at 22:03:33 Beijing time](https://x.com/i/status/2123779280949887216)
- [Pinned pre-candidate README, November 20, 2026 at 12:35:33 Beijing time](https://github.com/EtherAura/xenogears-pc/blob/b7b74fbba565af44446b96a57653c4c00eab9a28/README.md)
- [Claude-credited release-workflow commit at the same pinned revision](https://github.com/EtherAura/xenogears-pc/commit/b7b74fbba565af44446b96a57653c4c00eab9a28)
- [New both-disc, matching and multiplatform introduction, December 7, 2026 at 09:30:56 Beijing time](https://x.com/i/status/2129750475721351348)
- [Supplementary pinned README: Claude's role, both-disc report and platform tests; committed December 7, 2026 at 11:50:23 Beijing time, after the candidate](https://github.com/EtherAura/xenogears-pc/blob/f49efae0fda42a29999dd58c7d2e40755d96fd2d/README.md)

[中文](../xenogears-claude-native-port-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
