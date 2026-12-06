# Local Mitsubishi control with HA: j2rs's Claude shopping list and Oliver's ESPHome adaptation plan

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: Needs verification

At 22:15:58 Beijing time on November 17, 2026, j2rs (@j2rs_off) replies to a discussion of local heat-pump and air-conditioning control, saying he simply asked Claude how to control his equipment locally and received a shopping list, firmware and HA integration. His supplementary parent reply at 22:14:50 identifies Mitsubishi, an Atom Lite (ESP32) and a €1 cable. HA means Home Assistant here. Another participant's LG heat pump must not be substituted for his target, and €1 is not the total system cost.

A same-author reply at 22:17:05 calls identifying pin 1 of a JST connector the hardest part. The thread supplies concrete interoperability context and a hands-on wiring step, but no model number, protocol-research procedure, original-driver attribution, full firmware or control logs. Claude may have used an existing ecosystem solution. The text does not establish from-scratch recovery of Mitsubishi's protocol, independent discovery or complete cloud-free coverage.

A new candidate at 02:32:55 Beijing time on December 7 comes from another author, Oliver (@oliver_mrw), with Mitsubishi heat-pump/AC units and spare ESP32s. He is adapting open-source ESPHome firmware to his ESP model with AI. He explicitly credits others with reversing the serial protocol, not AI with its first discovery, and wants Apple Home control through Home Assistant. Unreliable local discovery initially suggested MQTT, but he now considers direct connections with static addresses. Testing awaits networking decisions and voltage-divider preparation. The AI model, exact AC/ESP models and firmware repository are absent. His untested plan is not merged into j2rs's claimed outcome; almost-free cost is a hope, not a complete bill.

Retrieval confirms Oliver's attribution. Older supplementary posts provide same-day background; the new post is another author's approach to the same target. The material was read, but no hardware was connected, firmware reviewed, electrical compatibility checked or device control reproduced. Wiring steps are not repeated. Both the existing report and the new plan retain independently unverified boundaries.

November 17, 2026 sealed candidate: 0 likes, 5 views, 0 reposts, 1 reply. €1 describes the cable, not the total cost.
December 7 sealed candidate: 0 likes, 7 views, 0 reposts, 0 replies. Oliver explicitly has not tested the setup yet.

## Sources

- [j2rs credits Claude for a local-control list, firmware and HA integration, November 17, 2026 at 22:15:58 Beijing time](https://x.com/i/status/2122695242189042175)
- [Supplementary same-author parent: Mitsubishi, Atom Lite and cable, 22:14:50](https://x.com/i/status/2122694960289915041)
- [Supplementary same-author JST pin-identification difficulty, 22:17:05](https://x.com/i/status/2122695525845586142)
- [Oliver's ESPHome/AI adaptation and untested Apple Home plan, December 7, 2026 at 02:32:55 Beijing time](https://x.com/i/status/2129645274595287090)

[中文](../j2rs-mitsubishi-claude-atom-lite-home-assistant-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
