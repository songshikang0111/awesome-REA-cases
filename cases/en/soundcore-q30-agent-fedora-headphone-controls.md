# Soundcore Q30 beyond the phone app: Vlad Tarko reports agent-discovered controls and a Fedora mode script

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-04
Stage: Needs verification

At 06:48:58 Beijing time on December 4, 2026, Vlad Tarko (@vladtarko) says most Soundcore Q30 settings depend on a phone app, which he dislikes, so he asked an AI agent to investigate. He reports trial and error finding specific control triggers and now configuring the headphones from a computer. The script targets Fedora; easy adaptation to other systems is his expectation, not completed cross-platform testing. No model name or original discovery session is supplied.

The short link resolves to vladtarko/Soundcore-Q30. Supplementary reading covers the README at ea18eacd73fe7bdee4bd7dcfadc0fd8e72a5f619, committed at 06:40:44 Beijing time that day, before the candidate. It limits the target to Life Q30 A3028, using a Bluetooth RFCOMM control service with a CLI, rofi menu and optional user service that restores Normal on connection. Modes are Normal, Outdoor noise cancellation and full Transparency; queries include mode, firmware, serial and battery. Setting commands wait for a device ACK before reporting success, rather than treating transmission alone as applied state.

The README reports testing with firmware 05.24, Fedora and BlueZ 5.87, and notes that the phone's Soundcore app can hold the control channel. This does not establish support for every Soundcore model, equalizer or setting, and no success-rate or latency measurements are given. Public documentation only was read; no dependencies installed, services enabled, headphones paired or scripts executed. Tests remain project reports, not independent reproduction here. REA is unmentioned.

Sealed snapshot: 1 like, 131 views, 0 reposts, 0 replies. Pinned documentation reports firmware 05.24/BlueZ 5.87; no independent hardware test.

## Sources

- [Vlad Tarko's agent trial-and-error and Fedora headphone-control report, December 4, 2026 at 06:48:58 Beijing time](https://x.com/i/status/2128622548665385467)
- [Pre-candidate README pinned at 06:40:44: A3028, three modes, ACK and test environment](https://github.com/vladtarko/Soundcore-Q30/blob/ea18eacd73fe7bdee4bd7dcfadc0fd8e72a5f619/README.md)

[中文](../soundcore-q30-agent-fedora-headphone-controls.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
