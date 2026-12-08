# SC64 Link puts an N64 cartridge on Wi-Fi: Claude-assisted ESP32 firmware with distinct achievement and netplay limits

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

At 23:53:37 Beijing time on December 7, 2026, a Portuguese-language author reports using Claude to connect a 1996 Nintendo 64 to the internet: a twenty-real ESP32 plugs into a cartridge's USB-C port, with firmware written from scratch, web ROM/save management and RetroAchievements on the TV. Mario Kart online play is their goal. The short link resolves to 99retro/sc64-link. Supplementary README reading uses pinned 8e0f00b1f7e9b58310d68b305c2658a76c186752, committed December 4 at 23:53:12 UTC, before the candidate. It identifies a SummerCart64 cartridge and ESP32-S3 USB-host-to-Wi-Fi bridge, not rewritten N64 motherboard firmware or AI recovery of Nintendo source.

Documentation lists browser management, local save copies and optional Google Drive, MQTT and TV interfaces. The project reports checking a Mario Kart 64 save against EEPROM on real hardware and two achievement unlocks displayed on TV; Vigilante 8 only loaded its achievement set without an unlock. These are project reports, not hardware tests by this collection. A small agent in the menu fork mirrors required RAM ranges to cartridge memory each frame, rcheevos evaluates them on the ESP and an achievement box goes back to the TV. Seeing about 55 of 60 frames per second can miss single-frame conditions or incorrectly grant conditions requiring something not to happen, so support is softcore only. ROMs above 56MiB leave no mirror space and receive no agent; universal game compatibility is not claimed.

The candidate presents netplay as a goal, while the earlier pinned docs already list experimental mupen64plus/RMG-compatible online play, tried only with Mario Kart 64 and never between two real consoles. These sources describe different levels of detail; neither supports generally completed dual-hardware netplay. About 250KiB/s Wi-Fi throughput and ten seconds for a 1.8MiB upload are project measurements, not rerun here.

The README specifies GPL-3.0 and credits SummerCart64, N64FlashcartMenu, rcheevos and other prior work. Claude attribution comes only from the candidate; community achievements are not all credited to AI. Documentation warns of no password by default, unencrypted HTTP and an unauthenticated port-9064 bridge. Nothing was installed, flashed, acquired as a ROM or signed into on achievement/cloud services. Safety and all-game performance are not certified. Twenty reais is the post's purchase figure, not a market quote.

Sealed candidate: 0 likes, 35 views, 0 reposts, 0 replies. Twenty reais and Claude attribution come from the author; two unlocks, 55/60 frames, 56MiB and transfer figures come from pinned documentation, not independent reproduction.

## Sources

- [Author credits Claude for N64-cartridge ESP32 firmware and describes a netplay goal, December 7, 2026 at 23:53:37 Beijing time](https://x.com/i/status/2129967575941431568)
- [Supplementary pinned SC64 Link README: architecture, project hardware checks, netplay and security limits, committed December 4, 2026 at 23:53:12 UTC](https://github.com/99retro/sc64-link/blob/8e0f00b1f7e9b58310d68b305c2658a76c186752/README.md)

[中文](../sc64-link-claude-esp32-n64-network-firmware.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
