# RecoPocket: Claude/MiniMax-assisted NGPC static recompilation, with 116 images reaching code rather than proven compatibility

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

At 09:40:31 Beijing time on December 15, 2026, The Gaming Emporium (@TheEmporium83) introduces Chris Kincaid's (some-gamer-dude) RecoPocket v0.1.0 for SNK's 1999 Neo Geo Pocket Color handheld. It statically lifts TLCS-900/H machine code into C basic blocks and supplies reconstructed CPU, K2GE graphics, Z80/sound, timers and other system components to run cartridges natively on Windows. This is not unique original-source recovery, nor does native execution eliminate the need for hardware models.

Supplementary reading checks the README at some-gamer-dude/recopocket commit 30766ca6b24eec07f0c31a8516024a61b4d1e846, originally December 15 at 13:12:02 Beijing time, after this window's 12:00 cutoff. It is later documentation, not another candidate or in-window progress. The document explicitly credits Claude Sonnet 5.5 and MiniMax-m3.1 for general implementation/troubleshooting, Caio Luders for physical link-cable research and ares for differential testing. The author says he has never owned the handheld and cannot compare his own model with physical hardware. Inherited community measurements are not this project's hardware validation.

The README reports 116 images reaching cartridge code, not 116 completely playable games. Eighteen TCP transport fixture cases, ordered bidirectional streams and loopback connections establish transport properties only. There is no independently measured 60-second linked-gameplay acceptance and no latency, jitter or loss sweep. Two historical linked titles are inconclusive because scripts were not retained; Crush Roller traffic remains unexplained. Default RTS polling may miss brief deassertions, and model-clock and flag questions remain open. Some XInput behavior was physically tested, while DirectInput, analog sticks, POV and disconnection remain physically unchecked; the rebinding dialog cannot capture bindings by clicking.

Users must supply legally obtained BIOS and cartridge images. The Windows x64 development path uses Clang/MinGW and Python 3.8+, with MIT applying to the project's own code. Documentation and commit dates were read, but no BIOS/ROM was downloaded, software built, installed or run, or tests and hardware independently checked. Retained as in progress: detailed published limitations define availability more accurately than a feature list. REA is unmentioned.

Candidate: 0 likes, 302 views, 0 reposts, 0 replies. The 116-image census, 18 transport cases and hardware fidelity are different evidence levels, not additive whole-game acceptance.

## Sources

- [The Gaming Emporium introduces RecoPocket v0.1.0 and AI attribution, December 15, 2026 at 09:40:31 Beijing time](https://x.com/i/status/2132651987908919456)
- [Later supplementary pinned README, committed December 15, 2026 at 13:12:02 Beijing time, after the 12:00 window cutoff](https://github.com/some-gamer-dude/recopocket/blob/30766ca6b24eec07f0c31a8516024a61b4d1e846/README.md)

[中文](../recopocket-ngpc-ai-static-recompilation-v010.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
