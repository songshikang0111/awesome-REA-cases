# RenHDrum: Claude/Gemini-assisted Switch haptics across different controllers

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-17
Stage: In progress

At 15:27:01 Beijing time on December 17, 2026, The Gaming Emporium (@TheEmporium83) introduces Three-Dola's (trzz1214) RenHDrum v0.8.0. It aims to preserve Switch HD Rumble frequencies, amplitudes and detail in emulators and native PC recompilations rather than reducing them to ordinary rumble intensity. The README pinned to commit 493dfddc7967bd184423d16b84287882e0e363ec explicitly credits Claude and Gemini, alongside prior Switchbrew, DualSense, SDL and emulator-community research. Protocol discoveries cannot all be attributed to AI.

The project describes a Rust engine reconstructing signals every five milliseconds with a C ABI for C/C++/C# hosts. DualSense combines haptics, speaker output and reactive triggers; Xbox One/Series uses four-motor translation. v0.8.0 adds two-motor translation for DualShock 4, Xbox 360 and similar pads, plus 25 one-shot effects, six continuous layers and a tone channel. Listed integrations include Brontide, Longshot and several game recompilations, but compatibility depends on each host's integrated version, not tests of those games by this collection.

The supplementary v0.8.0 release was first published at 01:38:04 Beijing time on December 11, before the window, and is used to check version scope. Its notes describe 0.8 as a drop-in for 0.6/0.7 hosts, while old 0.5 bridges accept only 0.5.0; the latest library is not universal for older builds. Windows x64, Linux x64/ARM64 and macOS ARM64 artifacts are listed but were not downloaded. The README calls Windows Tier 1 and Linux/macOS CI-built Tier 2; the introduction explicitly calls the latter experimental pending physical-pad testing. Switch 2 Pro and the 2026 Steam Controller also retain experimental limits.

Documentation and release text were read; no library, emulator or game was run, and the five-millisecond cadence, waveforms, Bluetooth transport and physical feel were not tested. Core licensing is MIT OR Apache-2.0, documentation/site text CC BY 4.0, and patches retain upstream licenses, rather than every file sharing one dual license. REA is not mentioned and AI's exact share of implementation or research is unspecified.

Sealed candidate: 1 like, 152 views, 1 repost, 0 replies. Five milliseconds and effect counts are project claims, not measurements here.

## Sources

- [The Gaming Emporium introduces RenHDrum v0.8.0, December 17, 2026 at 15:27:01 Beijing time](https://x.com/i/status/2133463963744506014)
- [Supplementary pinned v0.8.0 README commit, December 11, 2026 Beijing time: AI credits, platforms and licenses](https://github.com/trzz1214/RenHDrum/blob/493dfddc7967bd184423d16b84287882e0e363ec/README.md)
- [Supplementary v0.8.0 release notes, first published December 11, 2026 at 01:38:04 Beijing time: compatibility boundaries](https://github.com/trzz1214/RenHDrum/releases/tag/v0.8.0)

[中文](../renhdrum-switch-haptics-claude-gemini-controller-bridge.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
