# A custom Namco 2X fork: Claude Code-assisted arcade ports built on upstream work and MAME

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-04
Stage: In progress

The candidate posted at 08:59:11 Beijing time on December 4, 2026 introduces PantaRei1983's Namco 2X v0.11.1f, claiming 28 Namco arcade games run natively on Windows, Linux and Steam Deck, with Claude assisting additional decompilation and graphics improvements. Supplementary public-repository reading covers README commit e2b51b3481f01761afa9fe075af8be4c577499df, dated 10:31:05 Beijing time that day and already labeled v0.11.1f2. This is documentation updated after the candidate, not the version originally reported in the post.

The background is aging 1990s System 21/22/Gorgon/23 boards, scarce replacements and linked cabinets depending on failing boards. spacestate1's original namco22-decompile rebuilds the games; LuKa-86's fork adapts cabinets and networking. PantaRei1983 started by fixing bugs such as those in Prop Cycle, adding ports of 500 GP, Ridge Racer, Panic Park and Downhill Bikers and texture filtering. The README explicitly credits Claude Code with this fork's changes, new ports and launcher, while its heading names Claude Opus 5.5 support. Years of upstream research are not reassigned to AI.

The pinned document describes Ghidra translation and corrective work: Ridge Racer's missing road relates to cmp2/chk2 bounds reads, an extra minute on lap times to the 68000 X flag, and the decimal countdown to abcd/sbcd lifting. MAME and arcade footage are behavioral references. This is more concrete than declaring decompilation complete, but no all-function byte matching or all-input equivalence proof is supplied. Playability, attract modes and graphics fixes for 500 GP and the added games remain project reports; Downhill Bikers' post-win name entry in widescreen is explicitly untested.

The candidate claims 28 games; no per-platform/per-game support matrix was checked here, and release packages are not proof of complete playthroughs on three platforms. Documented link tests use four instances on one PC with injected network faults, not four verified physical cabinets. This is a hobby project without regular support. Legally obtained ROMs are required; the repository says it includes no game data. MIT covers project code, not permission to distribute game assets. Only documentation and commit metadata were read; no ROMs obtained, dependencies installed, builds performed or games run. REA is unmentioned; status remains in-progress.

Sealed candidate: 32 likes, 1,054 views, 3 reposts, 2 replies. The 28-game count is the candidate's claim, not independently tested compatibility.
Pinned documentation credits Claude Code while retaining Ghidra, MAME, spacestate1 and LuKa-86 contributions; AI is not credited with independently doing all reversing.

## Sources

- [Candidate: Namco 2X v0.11.1f introduction and Claude attribution, December 4, 2026 at 08:59:11 Beijing time](https://x.com/i/status/2128655321472311369)
- [Supplementary pinned README: v0.11.1f2, Claude Code credits and test boundaries, committed December 4, 2026 at 10:31:05 Beijing time](https://github.com/PantaRei1983/namco2x-decompile-custom/blob/e2b51b3481f01761afa9fe075af8be4c577499df/README.md)

[中文](../namco2x-custom-claude-arcade-decompilation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
