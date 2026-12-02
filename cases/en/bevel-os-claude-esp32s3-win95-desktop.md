# Bevel OS: Claude builds a 1990s-style desktop for ESP32-S3, not Windows 95

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-02
Stage: Related project

At 10:47:47 Beijing time on December 2, 2026, a three-project roundup introduces Bevel OS: an ESP32-S3 N16R8 with resistor-based 640×480 VGA, about 11,000 lines of C written by Claude Fable 5.2 in Claude Code, windows, Alt+Tab, a text browser and Doom. Running a Win95 desktop should be understood as a visual style, not a Windows 95 port or binary compatibility.

Supplementary reading covers the full README at andrisgauracs/bevel-os commit f620228140f1cb07a0647fbc23925ab8b220e09f, originally dated 2026-11-14T14:17:29Z, before the window. It explicitly uses ESP-IDF 5.5.3/FreeRTOS for boot, USB, FAT, networking and scheduling, with the visible interface written from scratch and original mid-1990s-style fonts/icons. Claude participated in hardware bring-up and software; beyond wiring, plugging and printing, the human measured, approved rewiring, chose no SD card and entered passwords. This is not exclusively manual labor. The agent injected input and read framebuffer dumps through a serial channel.

Docs report a 0.7-second boot, about 32fps on E1M1, 34/34 keyboard steps and 12/12 intact-drive boots after resets during writes on N16R8 chip v0.2. These are project measurements, not tests here or twelve actual power cuts. Limits include unsuccessful simultaneous separate USB devices, no browser images/JS/CSS/POST, plaintext Wi-Fi passwords and potential system resets from bad pointers in OS calls. Doom saves and simultaneous Doom/browser use were untested.

Retained as a related AI-assisted embedded desktop reconstruction, not Windows 95 reverse engineering or a full PC. No build, flashing, game-asset download or script execution was performed here. REA is unmentioned.

Whole three-project post: 5 likes, 422 views, 0 reposts, 0 replies at sealing, not per-project engagement or hardware reproduction.

## Sources

- [Bevel OS in an ESP32 three-project roundup, December 2, 2026 at 10:47:47 Beijing time](https://x.com/i/status/2127957874844541009)
- [Supplementary pinned Bevel OS README, committed 2026-11-14T14:17:29Z, before the window](https://github.com/andrisgauracs/bevel-os/blob/f620228140f1cb07a0647fbc23925ab8b220e09f/README.md)

[中文](../bevel-os-claude-esp32s3-win95-desktop.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
