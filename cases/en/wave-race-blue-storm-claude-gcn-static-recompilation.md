# Wave Race: Blue Storm native recompilation: Claude-tagged development, VR and motion-platform telemetry

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

An introduction at 09:49:29 Beijing time on December 15, 2026 describes Ethan Nicholas bringing Nintendo's 2001 GameCube game Wave Race: Blue Storm to Windows, Apple Silicon macOS, Meta Quest 3 and Apple Vision Pro through gcn-recomp static recompilation, crediting Claude-assisted development history. The purpose is preserving the original racer while adding first person, VR and motion-platform telemetry, not creating a new AI-generated game.

Supplementary reading checks the README and four recent commits at ethannicholas/bluestorm-recomp revision 3d864805fb781354d59c95a5a9715302b62984ab, originally October 28 at 23:58:07 Beijing time, before the candidate window. These provide existing implementation context only. The README describes ahead-of-time PowerPC-to-C translation with a virtual-hardware runtime: running without an emulator does not mean graphics, audio and registers are not modeled. gcn-recomp is a submodule, while game-specific layouts, translation steering tables and VR responses live here. All four inspected commits carry Claude Opus 5.5 co-author tags, establishing attribution rather than autonomous model implementation or research of every feature.

Documentation supports only North American GWRE01 and checks the original executable's hash. Windows lists x64/ARM64, macOS requires Apple Silicon, PCVR uses OpenXR and motion platforms receive SimRacingStudio-format UDP telemetry. Optional 60 fps retains a known-issues warning, and first-run shader compilation may stutter. Feature lists are not tested compatibility for every course, headset and platform. The candidate says source compilation is currently required with no precompiled release package; the current releases page was not checked.

The project distributes no game code/assets and requires a legally obtained disc image; MIT covers its original implementation only. Pinned documentation and commit attribution were read, but no game, submodule or build artifact was downloaded, dependencies installed or recompilation, VR or telemetry tested. Included as ongoing AI-assisted game preservation; REA is unspecified.

Candidate: 14 likes, 764 views, 0 reposts, 1 reply. Inspected commit tags do not prove autonomous completion or runtime correctness.

## Sources

- [Introduction to Wave Race: Blue Storm native recompilation and Claude attribution, December 15, 2026 at 09:49:29 Beijing time](https://x.com/i/status/2132654243437838568)
- [Supplementary pinned README, revised October 28, 2026 at 23:58:07 Beijing time, before the window](https://github.com/ethannicholas/bluestorm-recomp/blob/3d864805fb781354d59c95a5a9715302b62984ab/README.md)
- [Same-revision commit's Claude co-author tag, attribution evidence only](https://github.com/ethannicholas/bluestorm-recomp/commit/3d864805fb781354d59c95a5a9715302b62984ab)

[中文](../wave-race-blue-storm-claude-gcn-static-recompilation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
