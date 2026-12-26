# Two LG monitors without fighting the remote: KewkD reports a 239-byte patch and agent control

Category: Hardware and interoperability · REA use unconfirmed
Record date: 2026-12-22
Stage: Related project

At 14:55:38 Beijing time on December 22, 2026, @KewkD says sharing a remote between two identical LG monitors was frustrating, prompting firmware research to enable software and AI control over ordinary DisplayPort or USB-C cables. The author says v3.11 firmware already contains an internal engine for inputs, PIP/PBP picture-in-picture or split-screen layouts, per-window sources, true power on/off and remote buttons, but its DDC path is hidden or broken. No monitor model is supplied, so this is not generalized to all LG devices.

The author reports placing a 239-byte patch in an unused secondary flash bank without touching the factory bootloader, stock firmware or calibration, testing both monitors and taking about five minutes to flash over USB-C, with DP slower. They also describe a one-in-256 CRC collision during testing that made Area 2 unbootable, followed by roughly one-second hardware force-recovery. These are the author's implementation and test claims, not an independent safety audit, a guarantee against bricking or proof that any device can recover in one second.

The post says a patcher, flasher, CLI, documentation and agent SKILL.md are provided so AI can assist with setup and control. Agent interoperability is an explicit use; AI participation in the original firmware reversal, the model and REA use are unspecified. Retained as a related project with rea unknown. Retrieval confirmed the author, but the project is supplied only through a short link: no expanded address, pinned source or test log was obtained. No flashing tool was run, monitor modified or control verified here.

Sealed candidate: 0 likes, 59 views, 0 reposts, 0 replies. The 239 bytes, about five minutes, about one second and one-in-256 figures are author claims, not independently checked.

## Sources

- [KewkD's LG v3.11 patch, two-monitor tests and agent-control report, December 22, 2026 at 14:55:38 Beijing time](https://x.com/i/status/2135268004674093196)

[中文](../lg-v311-monitor-ddc-239byte-patch-ai-control-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
