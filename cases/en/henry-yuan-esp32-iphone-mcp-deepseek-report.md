# ESP32 iPhone Agent: from Henry Yuan's MCP controller to a Manina AI architecture account

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 04:45:04 Beijing time on November 7, 2026, Vaibhav Sisinty (@VaibhavSisinty) introduces Henry Yuan's ESP32 hardware agent: plug into an iPhone, flash firmware and use Claude Code over MCP to read, tap, swipe and type, with new firmware reportedly supporting DeepSeek Harness and running fast. A 12:37:22 post repeats web flashing and MCP/CLI; a 14:10:33 community reply specifies an ESP32-S3 with native USB and PSRAM, AssistiveTouch, firmware v0.2.2 or later for desktop MCP/CLI, and Bluetooth or Wi-Fi without a phone app on that path. It warns about cloud-vision costs and screen-data flows. These older sources were not checked against original docs.

A new Chinese account on December 1 at 15:27:40 calls the project ESP32 iPhone Agent/Manina AI and describes a phone-app path without an always-on computer. The board's Wi-Fi hotspot receives AirPlay H.264 mirroring and forwards it to the phone app without board-side decoding; BLE carries commands/status, USB HID emulates mouse/keyboard, and AssistiveTouch supplies the pointer. The app sends frames to an OpenAI-compatible vision model, with planner and executor operating the screen. Audio reportedly returns over AirPlay for iPhone transcription. This supplements the older unexplained image-return path with secondary architecture claims, not verified protocol implementation.

The article describes corner homing and pointer localization to calibrate relative movement, waiting for stable frames after actions, pausing/resuming on disconnection and locally replayable traces. It lists a regular Seeed XIAO ESP32S3 with 8 MB PSRAM around $7, excluding Sense/Plus, browser flashing, a TestFlight app and esp32agent CLI/MCP. A complete Duolingo lesson and an autonomous call are retold project demos, not universal app compatibility or reliability. The stated 480×1040 image, maximum five frames per second and seconds per action are article figures, not measurements here. The older no-phone-app claim applies only to desktop control, not this added standalone-phone path.

Original project docs, pinned firmware, MCP schema and run records were not obtained this window; device compatibility, permissions and actual latency remain independently unchecked. No jailbreak, Mac, Xcode/developer-account requirements remain author/community claims, not iOS permission bypass or freedom from account risk. Older retrieval confirmed a video attachment without viewing it. Hardware and flashing are still required; this is not fully offline operation or DeepSeek running on the chip. No firmware execution, phone connection, screen upload or key access occurred here. REA is unspecified.

Older sealed snapshot: 6 likes, 1,180 views, 1 repost. Fast has no measurement.
Two other November 7 candidates: 8 likes/357 views/0 reposts and 0 likes/19 views/0 reposts. Installation limits were not checked against the original project.
December 1 sealed candidate: 0 likes, 106 views, 0 reposts, 1 reply. Around $7, five FPS and demo outcomes are secondary claims.

## Sources

- [Vaibhav's account of Henry Yuan's ESP32 phone control and DeepSeek firmware, November 7, 2026 at 04:45:04 Beijing time](https://x.com/i/status/2118806898917188086)
- [Older-window MCP/CLI hardware-controller introduction, November 7, 2026 at 12:37:22 Beijing time](https://x.com/i/status/2118925756911018087)
- [Community hardware, AssistiveTouch and firmware-version requirements, November 7, 2026 at 14:10:33 Beijing time](https://x.com/i/status/2118949204391567679)
- [This window's ESP32 iPhone Agent/Manina AI architecture and phone-app path account, December 1, 2026 at 15:27:40 Beijing time](https://x.com/i/status/2127665920986239191)

[中文](../henry-yuan-esp32-iphone-mcp-deepseek-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
