# Silent Hill Rust Remaster: Claude-assisted native Mac rebuilding from community decompilation, with v1.5 build caveats

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-14
Stage: In progress

At 05:37:04 Beijing time on December 14, 2026, The Gaming Emporium (@TheEmporium83) introduces Majbal87's Silent Hill Rust Remaster v1.5: the 1999 PlayStation game's community-decompiled C is translated into Rust and connected to a custom Metal engine for native Apple Silicon Mac execution. The post credits Claude with extensive translation, engine, automated-testing and optimization assistance, while the developer tunes visuals and controller feedback. This does not attribute the original community decompilation entirely to AI. Retrieval confirms the publisher and full text; the video was not watched.

Supplementary reading covers README at 605a4444742fcb2d308179d5a3b248f3f1bee5a7, committed December 14 at 04:36:14 Beijing time before the candidate, and the v1.5 release notes, published December 13 at 07:44:56 Beijing time before the window. Neither is another candidate. The docs say early versions still modeled a PlayStation before a native-engine restart in November. They report about 180,000 lines of game rules including tests/notes, 50,000 engine lines, 19,000 disc-reader lines, two final weeks of optimization, roughly 1,800 automated tests and full playthrough comparisons before releases. Counts, duration and outcomes are project reports, not measurements or reruns here. The silent-hill-decomp authors are neither involved in nor endorsing this port.

v1.5 describes widened scenery rather than stretching, doubled draw distance, an Original audio mode, room-gap fixes, map zoom and DualSense refinements. Game simulation remains 30 steps per second; 60–240 Hz concerns picture refresh, and up to 4K does not establish sustained performance on every Mac. Original graphics are not pixel-identical PS1 output and still use a depth buffer. Updating from 1.4 reportedly preserves saves/settings but asks for the disc again; compatibility was not tested here.

The release says GitHub Actions builds from tag v1.5 with provenance attestations. However, two prebuilt drawing-program/baked-grounding files are carried from the v1.4 release image with hash checks because generating them needs a user's disc and a Mac GPU. The entire DMG is therefore not claimed to be built solely from public source on a clean runner. No DMG was downloaded, attestation verified, build run or playthrough performed here.

Requirements are the user's own US SLUS-00707 v1.1 Redump BIN/CUE, Apple Silicon with macOS 14 or later and about 2 GB storage. The app lacks an Apple developer signature; Windows, Linux and Intel Macs are unsupported. A documented GPL-3.0 declaration does not license game assets; the complete license was not separately audited. Included as an in-progress game-preservation port, not an official remaster, exact-equivalence proof or independent safety certification.

Sealed candidate: 196 likes, 4,132 views, 27 reposts, 7 replies. Retrieved 200 likes/4,151 views do not replace it. Roughly 1,800 tests and playthroughs are project-reported; provenance is not game correctness or safety.

## Sources

- [The Gaming Emporium relays Claude involvement and v1.5 features, December 14, 2026 at 05:37:04 Beijing time](https://x.com/i/status/2132228335296196863)
- [Supplementary pinned README, committed December 14, 2026 at 04:36:14 Beijing time before the candidate](https://github.com/majbal87/silent-hill-rust-remaster/blob/605a4444742fcb2d308179d5a3b248f3f1bee5a7/README.md)
- [v1.5 release notes, published December 13, 2026 at 07:44:56 Beijing time, before-window supplementary evidence](https://github.com/majbal87/silent-hill-rust-remaster/releases/tag/v1.5)

[中文](../silent-hill-rust-remaster-majbal87-claude-v15.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
