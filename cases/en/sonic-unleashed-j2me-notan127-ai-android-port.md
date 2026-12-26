# Sonic Unleashed Java: NotAn127's Claude/ChatGPT-assisted Android and Windows port

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-23
Stage: In progress

At 07:03:24 Beijing time on December 22, 2026, the candidate credits NotAn127 (AI-Decomps-or-Ports), Claude and ChatGPT for porting Gameloft's 2009 Sonic Unleashed J2ME phone game. Version 0.2.5 rebuilds eight Java classes from the English 176x220 v1.2.9 edition and reimplements phone APIs for Android 7.0 and newer, reporting instruction matches for 447 of 451 methods (99.11%). This is not the console game and is not merged with an earlier PC announcement whose source edition was unspecified.

The candidate lists widescreen, 60/120 FPS interpolation, optional 240x320 artwork, touch and controller input, dual-screen display and experimental Advance physics. Version 0.2.5 fixes invisible widescreen boss boundaries. It reports gameplay on Samsung phones, Retroid Pocket Duo and vivo V25; desktop ports, an editor and the larger-screen edition's extra stages were then planned or unsupported.

Supplementary reading uses the public README pinned at a5aa5089, updated December 23 at 08:34:40 Beijing time, after the candidate window. Its functionality must not be backdated to v0.2.5. It lists v0.3.5, Windows from v0.3.0, a stage editor and optional Mazuri 1 and Chun-Nan 3 with an owned 240x320 v1.2.5 JAR; the Mazuri 2 night stage remains excluded. The device table attributes Windows ROG Xbox Ally X testing to the owner and vivo testing to a player, not this collection. Other devices and combinations were not individually checked.

The AI disclosure credits Claude with most API-layer, application, input, widescreen, physics and test code, and ChatGPT with reviews and some documentation. The 447/451 figure comes from method checks in the underlying decompilation, not correctness of all port features. Four nonmatching methods require the decompilation's explanations, not individually checked here. The README describes FreeJ2ME references, fixed-input regression and local frame hashes; tests needing the game skip without its JAR. Even default Classic contains a bridge-floor level fix; Advance and interpolation do not establish byte-identical original behavior. Users need a legally owned original game. Original port code is MIT and documentation CC BY 4.0, not licenses for the game or every third-party component. This collection read documentation only and obtained no JAR, built nothing and played nothing.

December 22, 2026 candidate snapshot: 94 likes, 4,031 views, 10 reposts, 1 reply. Later supplementary documentation does not advance the continuous evidence cutoff.

## Sources

- [NotAn127 Sonic Unleashed Java/Android v0.2.5 introduction, December 22, 2026 at 07:03:24 Beijing time](https://x.com/i/status/2135149163939504395)
- [Supplementary pinned README: AI roles, device table, Windows and testing limits; updated December 23, 2026 at 08:34:40 Beijing time, after the window](https://github.com/AI-Decomps-or-Ports/Java-Unleashed-Port/blob/a5aa5089e5c106b36cc68c4dadc12319768ff641/README.md)

[中文](../sonic-unleashed-j2me-notan127-ai-android-port.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
