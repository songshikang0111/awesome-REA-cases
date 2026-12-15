# Saad's Opensky: Astra and public APIs rebuild Skydive-style voice control

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

The December 15, 2026 review at 15:07:48 Beijing time also introduces Saad Kamal's saadkamal/opensky, a public-API alternative modeled on Skydive interactions, not StoicEnso/opensky-computer-use or Freefall. The complete README at 647fc0ca4ef5788a09e205302eed31bd5a32a4dc was read, committed at 15:05:21 Beijing time that day before the candidate. The author explicitly credits GPT-6.3 Astra in Codex with the app, tests, latency reduction and three-platform packaging.

Docs list Mac/Linux0.6.2 and Windows0.6.3; signing/notarization is project-reported. Gemini Live streams continuously, the Codex subscription path sends speech/screenshots after a pause, and local commands bypass models. On an M3 Max48GB, warmed Whisper scrolling took 369 ms and 309 ms on a repeat; Qwen3-VL2B placed seven controls 7/7 with a 1.14 s median. Gemini4 Live's first action took 1.31 s and 3.8 Live's 1.16 s using generated speech and a simulated desktop, four trials each, ending at the request before clicking. This is not Skydive's perception-to-click metric; 1 fps also delays seeing changes.

A 33-second shopping demo was edited from a 73-second run with waits shortened and voiceover added; another desktop demo combines runs. Gemini Live shares the primary screen/mic during silence and on launch if automatic listening is enabled. Hyprland is experimental/single-display; Windows cannot control elevated windows. Selecting a local model does not stop an existing stream automatically. Docs are not this collection's tests; REA is unspecified. No installation, API execution or desktop operation occurred.

Shared candidate snapshot: 2 likes, 185 views, 0 reposts, 0 replies. Distinct timings cannot be combined into universal latency.

## Sources

- [Review introducing Saad's Opensky, December 15, 2026 at 15:07:48 Beijing time](https://x.com/i/status/2132734352668885161)
- [Full review distinguishing separate alternatives](https://x.com/i/article/2132732943059820544)
- [Supplementary pinned README, committed December 15, 2026 at 15:05:21 Beijing time, before the candidate](https://github.com/saadkamal/opensky/blob/647fc0ca4ef5788a09e205302eed31bd5a32a4dc/README.md)

[中文](../saad-opensky-astra-public-api-desktop-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
