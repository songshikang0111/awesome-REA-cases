# An ESP32-S3 DECT cordless-phone base: Claude/Codex attribution and one reported hardware setup

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-20
Stage: In progress

At 13:03:03 Beijing time on December 20, 2026, M.e (@mswnlz) introduces a project turning an approximately $5 ESP32-S3 into a DECT cordless-phone base. Rather than adding a DECT chip or radio module, it treats the existing Wi-Fi radio as software-defined radio so an ordinary GAP handset can register. A PC bridge routes calls to an echo test, internet radio, Home Assistant Assist or SIP. Most code and documentation are attributed to Claude Code and Codex under human direction, followed by hardware testing. This is protocol interoperability between existing radio hardware and a cordless phone, not recovery of vendor source or defeat of communications protections.

The first account reports two-way audio, incoming ringing and caller number, in-call keypad digits and outgoing SIP calls. It limits testing to one M5Stamp S3/Gigaset A415 combination, about 5–10 metres through walls at the lowest transmit gain, without verified multiple-handset use. A Chinese candidate at 14:31:19 adds the EU band, Linux, ESP-IDF 6.1-dev and G.726 at 32 kbit/s, saying only one handset works at a time and contacts/call history remain absent. Its clock-error and slot-synchronization explanation is secondary technical reporting, not measurement here. The first post's 6.1-or-newer requirement and the later dev setup do not establish testing across all stable releases.

Both warn that the radio lacks DECT type approval and band use is governed locally. Low power, short distance and brief operation do not automatically make transmission legal; this is not a recommendation to transmit or access other people's phones. The first post also claims eight repository stars, AGPL-3.0 and a minimum 4 MB of flash; these are its snapshot and relayed documentation, not repository checks here. Retrieval identifies the first commentator, not the project author. The original author's identity, repository and test logs were not obtained. No dependencies were installed, code run, handset connected or radio transmission made.

Sealed candidates: first post 0 likes, 42 views, 0 reposts, 0 replies; Chinese post 4 likes, 410 views, 0 reposts, 4 replies. Two retellings are not two independent hardware tests.

## Sources

- [M.e relays the ESP32-S3 DECT project, AI attribution and single-setup limits, December 20, 2026 at 13:03:03 Beijing time](https://x.com/i/status/2134514895571898723)
- [Chinese technical retelling of the same target and approval limits, December 20, 2026 at 14:31:19 Beijing time](https://x.com/i/status/2134537109016904175)

[中文](../esp32s3-ai-dect-cordless-base-station.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
