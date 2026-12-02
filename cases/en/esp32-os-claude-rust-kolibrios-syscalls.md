# ESP32-OS: Claude-assisted Rust reconstruction of KolibriOS system interfaces for P4

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-02
Stage: Needs verification

At 10:47:47 Beijing time on December 2, 2026, a three-project roundup says Claude Code spent sixty to seventy hours on ESP32-OS for a five-inch Waveshare ESP32-P4 touch board, rewriting KolibriOS system calls in Rust rather than using an emulator. It claims 5.4MB, 3.5-second desktop startup, Doom at 55fps and Quake at 27.5fps. Effort and 5.4MB are relayed claims, not established coverage of all KolibriOS functions.

Supplementary reading checks README at TheUnkn0wnC0DE/ESP32-OS commit 433c44f7699847a615dde44d94bae78f1244570d, originally dated 2026-11-29T16:58:16Z, before the window. It explicitly credits Claude Code and says original KolibriOS C programs are recompiled for RISC-V and run without source changes, not as original x86 binaries. On Waveshare ESP32-P4-WIFI6-Touch-LCD-5, v1.x silicon at 360MHz, it reports a 1.0.7 image of 5.7MiB (5,957,424 bytes), unlike the candidate's 5.4MB. Version differences are retained rather than silently unified. It also reports 3.5-second desktop startup, Doom at 55 and Quake at 27.5 frames per second. Two 75-minute endurance runs belong to 1.0.6 work; there was no new 1.0.7 run, so they are not current-version endurance tests.

Docs list NetSurf/QuickJS-ng, PDF and music features, but allocate only 10.5MB to the browser and exclude large web applications. Wi-Fi passwords are plaintext; all programs share an address space, so a faulty program can still disturb the system. Prebuilt images target v1.x; v3.x requires a separate source build, and building is Windows-only. The document explicitly says distribution licensing for combined GPL-2.0 and ESP-IDF Apache-2.0 images is still being clarified, not resolved.

This is a concrete system-interface reconstruction and AI-assisted porting project. Figures and compatibility remain project reports, not reproduction here. No dependencies were installed, builds run, hardware flashed or game data downloaded. REA is unmentioned.

Whole roundup: 5 likes, 422 views, 0 reposts, 0 replies at sealing. Sixty to seventy hours is secondhand without an execution ledger.

## Sources

- [ESP32-OS in an ESP32 three-project roundup, December 2, 2026 at 10:47:47 Beijing time](https://x.com/i/status/2127957874844541009)
- [Supplementary pinned ESP32-OS README, committed 2026-11-29T16:58:16Z, before the window](https://github.com/TheUnkn0wnC0DE/ESP32-OS/blob/433c44f7699847a615dde44d94bae78f1244570d/README.md)

[中文](../esp32-os-claude-rust-kolibrios-syscalls.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
