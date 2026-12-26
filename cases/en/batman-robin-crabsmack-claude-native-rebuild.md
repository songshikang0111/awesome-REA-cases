# Batman & Robin rebuilt natively: Claude Code, 1,343 C functions and layered behavior comparisons

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-22
Stage: Analysis test

At 03:36:30 Beijing time on December 22, 2026, an introduction credits crabsmack with Claude Code and segagenesisrecomp work on the 1995 Genesis/Mega Drive The Adventures of Batman & Robin. It reports v1.7.2 native Windows/Linux ports, interpolated rendering up to 1,000 fps with 60 Hz logic, rollback co-op and achievements. Linux executable permissions, launcher integration and settings-preserving upgrades are reported v1.7.2 changes.

Supplementary README reading uses commit 8af379f7ef23f8dd4e3d0b5be3d16c4940f927de, dated December 24, 2026 at 09:42:27 Beijing time. This is post-window documentation, not asserted as v1.7.2-day content. It lists 1,343 named disassembly functions and corresponding C implementations. First the disassembly rebuilds the ROM byte for byte; recompilation is then checked frame by frame against an emulator; finally C/native state is compared across 209 TAS, branching-fuzz and twelve-boss recordings, totaling 12.7 million sync points. The complete TAS's 130,772 frames are a different validation layer, not added to sync points as independent samples.

Pinned docs also list Android support, not backdated to the candidate's release. Native execution does not emulate the 68000 CPU but still needs data from the user's own US ROM. Default widescreen gameplay activates enemies over a wider area, while automated checks use original 4:3. Passing original-mode checks does not establish full equivalence of enhancements. 1,000 fps is an interpolation setting limit, not thousand-Hz gameplay logic.

Network checks use real processes on one machine, simulated 120 ms each-way latency/10% loss and Windows/Linux builds connecting; they are not broad real-world internet testing. MIT original code grants no game rights, and the PolyForm Noncommercial engine makes port builds noncommercial. Docs were read but no ROM obtained, build performed, audio played or comparisons rerun. All tests remain project-reported; REA is unmentioned.

Sealed candidate: 108 likes, 2,891 views, 21 reposts, 2 replies. Supplementary documentation is not independent reproduction.

## Sources

- [Introduction to crabsmack/Claude Code Batman & Robin v1.7.2, December 22, 2026 at 03:36:30 Beijing time](https://x.com/i/status/2135097095107563959)
- [Post-window pinned README: layered comparisons, Android and behavior limits, December 24, 2026 at 09:42:27 Beijing time](https://github.com/crabsmack/batmanrobin-pc/blob/8af379f7ef23f8dd4e3d0b5be3d16c4940f927de/README.md)

[中文](../batman-robin-crabsmack-claude-native-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
