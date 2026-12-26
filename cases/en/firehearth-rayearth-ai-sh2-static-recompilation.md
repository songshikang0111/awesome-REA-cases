# FireHearth rebuilds Magic Knight Rayearth: AI-assisted SH-2 recovery, not whole-program byte matching

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-21
Stage: In progress

At 00:48:36 Beijing time on December 21, 2026, The Gaming Emporium introduces DanimanX's FireHearth v0.0.1: SH-2 decompilation and static recompilation of SEGA's 1995 Saturn action RPG Magic Knight Rayearth for Windows, Linux, macOS and PortMaster ARM64 handhelds. It expressly credits AI assistance and the Taitof3Decomp methodology, without naming a model or REA. The introduction reports 99.99% native recompilation across both SH-2 processors and 16 stage overlays, up to 8x resolution, widescreen bezels, Japanese voices with English text, save states and SDL_GPU/Vulkan/Metal. None was tested here.

The README at commit 04adab2c, dated December 22, 2026 at 08:04:19 Beijing time, was read as post-window documentation. Ghidra identifies 1,285 functions; 1,280 functions, 200,702 bytes, have C implementations. The remaining five entries totaling 64 bytes are explained as mid-function symbol mis-splits. Only 128 functions, 3,388 bytes or 1.7% of function code, are marked MATCHING, with 138 DIFFERS entries needing review. The rounded 100.0% decompiled figure must not become a whole-program byte-identical claim. The project describes Ghidra 12.1.4, SHC 5.0r32 and GCC compile-back comparisons and reproducible linking; this does not mean these checks were executed here.

The candidate dates the initial release December 20, lists Android as planned and says the Unworked Designs ROM hack is untested. The later README also lists Japanese, undub and Brazilian Portuguese translation support; that is not projected backward onto the initial release or treated as validation of every disc, stage or device. Legally owned original disc data is required; MIT for project work does not license original assets. Only text and pinned docs were read. No GIF was watched, disc obtained, tools installed or game run. Retained as in progress.

Sealed candidate: 88 likes, 2,425 views, 14 reposts, 1 reply. The introduction's 99.99% native-recompilation claim is not a function byte-match rate.

## Sources

- [The Gaming Emporium introduces AI-assisted FireHearth v0.0.1, December 21, 2026 at 00:48:36 Beijing time](https://x.com/i/status/2134692452703383728)
- [Post-window pinned README separating C recovery, MATCHING and DIFFERS, December 22, 2026 at 08:04:19 Beijing time](https://github.com/DanimanX/FireHearth/blob/04adab2cea38de17ca201e6f0476f230310c78f1/README.md)

[中文](../firehearth-rayearth-ai-sh2-static-recompilation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
