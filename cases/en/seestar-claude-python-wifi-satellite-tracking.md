# Tracking satellites with Seestar: Claude and Python extend Wi-Fi dual-axis control

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-03
Stage: Needs verification

At 11:17:42 Beijing time on December 3, 2026, a Portuguese candidate explains adapting a Seestar smart telescope, designed for stars and galaxies, to follow low-orbit satellites crossing the sky within minutes. The author says a custom Python program takes over the mount through Wi-Fi, continuously calculates satellite position from orbital elements, varies both axes' speeds rather than hopping between points, and reads mount position every two seconds for corrections. Live timing and pointing offsets further refine a pass.

The tools credited are Python, seestarpy, Skyfield and Claude AI, with Heavens-Above pass planning. The author describes real-time video without stacking or post-production tricks: the satellite stays point-like while stars trail. They also acknowledge genuine image jumps because Seestar firmware briefly stops an axis after sustained motion, after which the program recovers. The video was not viewed; code, orbital/device logs and accuracy measurements were not obtained. No Seestar model is named, so this is not merged with Rafael's existing S50 firmware-analysis project. It does not claim Claude cracked the protocol from scratch or replaced firmware. Retained as an author-reported AI-assisted extension of device control; no hardware was connected or run here.

December 3 sealed snapshot: 0 likes, 10 views, 0 reposts, 0 replies. Real-time video and tracking quality were not verified by this collection.

## Sources

- [Seestar satellite tracking, dual-axis control and firmware-stop account, December 3, 2026 at 11:17:42 Beijing time](https://x.com/i/status/2128327789543657629)

[中文](../seestar-claude-python-wifi-satellite-tracking.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
