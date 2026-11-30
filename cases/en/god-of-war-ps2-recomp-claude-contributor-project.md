# PS2 God of War native-PC recompilation: Claude-attributed contributions and a pending full playthrough

Category: Games and preservation · Other AI-assisted work
Record date: 2026-11-30
Stage: In progress

At 16:30:09 Beijing time on November 30, 2026, yibie (@yibie) lists a PS2 God of War native-PC recompilation project, claiming 34 trailers across 30 recent commits and no AI mention in the README. Supplementary reading of the public list located KIexster/god-of-war-recomp, followed by its README and recent 30 commit metadata. Other projects found in the list were not promoted into candidates.

The project translates NTSC-U SCUS-97399 MIPS R5900 code to C++ through PS2Recomp, using Waffle565's native runtime. Documentation reports 6,414 functions, native VU1 and eight optional IRX modules, plus Windows boot, menus and ship combat. Heavy scenes on a Ryzen 7 5800XT/RX 5700 XT remain below 60 fps; a stationary camera yields a median roughly 53–56 vid::Flip calls per second. An intermittent window-thread hang is under investigation and a full playthrough is pending. Call frequency is not universal rendered frame rate, and a Linux runtime test suite is not a Linux whole-game test.

The latest inspected commit is dated November 6, 2026. The ultrawide change 889a082 explicitly carries Co-Authored-By: Claude Opus 5.5, supporting at least partial AI involvement, not AI authorship of all reversing. The post's 34-trailer statistic was not independently recalculated. These documents and commits predate the candidate window and are supplementary project evidence. The project requires an owned legal game disc and excludes game files and generated C++ from the repository. Nothing was extracted, built or run here; status remains in-progress.

Sealed candidate: 0 likes, 161 views, 0 reposts, 0 replies. The 240 stars and 34 trailers are the list author's snapshot, not independently recalculated.

## Sources

- [yibie introduces God of War and Paper Mario together, November 30, 2026 at 16:30:09 Beijing time](https://x.com/i/status/2127319258216689886)
- [Supplementary God of War README pinned to a November 6, 2026 commit: stage, performance limits and owned-disc requirement](https://github.com/KIexster/god-of-war-recomp/blob/d1d11ec545c3baf2f3fc17e2df4247ac4b732d5c/README.md)
- [Supplementary November 6, 2026 ultrawide change carrying Claude Opus 5.5 co-authorship](https://github.com/KIexster/god-of-war-recomp/commit/889a08204943509e89ef80ad93307191a3ebf75b)

[中文](../god-of-war-ps2-recomp-claude-contributor-project.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
