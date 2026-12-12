# SC64 Link: Claude-assisted SummerCart64 research turns an ESP32-S3 into an N64 Wi-Fi bridge

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-12
Stage: In progress

At 23:30:03 Beijing time on December 12, 2026, Hudson Brendon (@hudsonbrendon) shows an ESP32-S3 in a case printed on a Bambu A1. He explicitly credits Claude with reverse-engineering SummerCart64 firmware and says the ESP firmware was written from scratch. SummerCart64 is a Nintendo 64 flash-cartridge project. Here the ESP acts as its USB host, eliminating the need for a PC beside the console. Supplementary reading of the author's 23:30:02–06 thread describes SC64 Link providing Wi-Fi, RetroAchievements overlays on the TV, Google Drive saves and phone-based management. He reports playing Mario Kart 64 against his nephew on an emulator without perceptible lag, but only that game was tried and netplay remains experimental. Other thread posts are supporting sources, not additional candidates.

Public repository lookup locates 99retro/sc64-link and a Home Assistant integration by the same author. The README was read at commit 8e0f00b1f7e9b58310d68b305c2658a76c186752, dated December 5 at 07:53:12 Beijing time, before this window; it supplies project background and validation limits. Documentation reports real-console checks of a Mario Kart save matching EEPROM, two achievement unlocks and TV popups. Vigilante 8 was also tracked, without an unlock. Netplay between two real consoles was not tested. An agent injected by a customized menu copies memory into the cartridge for rcheevos on the ESP to evaluate achievements. Sampling about 55 of 60 frames per second can miss or incorrectly grant achievements; only softcore is supported, and ROMs above 56 MiB get no agent.

The documentation reports roughly 250 KiB/s over the Wi-Fi bridge and 1.1 MiB/s on USB, not measurements made here. Returning to the menu once caused a black screen; after revision, eight trials across two games passed, not all games. The web interface and API have no password by default. Even with one, HTTP is unencrypted and the port-9064 bridge is not protected by that password; this is not a public-Internet security guarantee. Firmware, the menu fork and case are GPL-3.0 and reuse SummerCart64 boot work, N64FlashcartMenu and rcheevos; these components are not all AI-original work. Documentation was read, but demonstrations not watched, boards not flashed, services not connected and tools not run or results independently reproduced. The Claude revision and conversations are unavailable; REA use is unspecified.

Sealed candidate: 0 likes, 11 views, 0 reposts, 1 reply. Low circulation does not exclude a named device with a concrete use.
The author thread and pinned documentation are project reports, not hardware verification by this collection. No game, firmware or account was accessed.

## Sources

- [Candidate: Hudson Brendon's Claude-assisted firmware research and USB-host explanation, December 12, 2026 at 23:30:03 Beijing time](https://x.com/i/status/2131773583609520169)
- [Supplementary author-thread start: N64 networking, achievements and saves, December 12, 2026 at 23:30:02 Beijing time](https://x.com/i/status/2131773580363100280)
- [Supplementary author thread: experimental Mario Kart 64-only netplay, December 12, 2026 at 23:30:04 Beijing time](https://x.com/i/status/2131773588277723457)
- [Supplementary pinned README: hardware checks, achievement sampling, security and licensing; committed December 5, 2026 at 07:53:12 Beijing time, before the window](https://github.com/99retro/sc64-link/blob/8e0f00b1f7e9b58310d68b305c2658a76c186752/README.md)

[中文](../sc64-link-summercart64-claude-esp32-usb-wifi.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
