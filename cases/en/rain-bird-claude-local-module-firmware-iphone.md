# Lawnbreak replaces Rain Bird's cloud module: Nicholas Page and Claude inspect the wire protocol while retaining the controller

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

At 12:14:16 Beijing time on December 7, 2026, Nicholas Page (@andbobyouruncle) reports using Claude to investigate a Rain Bird sprinkler controller: three weeks after never having soldered, his own module, firmware and iPhone app control it. His supplementary December 6 article names Lawnbreak and targets the ESP-Me3's LNK2 Wi-Fi accessory. The original controller and schedules stay; only the cloud module is replaced, rather than rewiring valves to generic relays. He has 17 years of backend experience and is not a programming novice.

He found sjwright's prior ESP-TM2 ESPHome work, followed by adidooo's published ESP-Me3 handshake; Claude used it to write Pi capture tools. Page built an isolated Y-shaped tap HAT with a power-cycling relay to observe original LNK2 startup and valve commands. Boards reportedly arrived November 24; after capturing the handshake, the next day his encoder reproduced all 57 captured messages identically. He then removed the LNK2 and saw zone 11 water for about ten seconds. Encryption is on the Wi-Fi/cloud side; the wire carries command bytes after a handshake. This is not Claude independently cracking all protocol logic or encryption.

An ESP32-S3 and two PC817 optocouplers shrink the module. Page reports a communicating breadboard on December 5, while kit PCBs are in transit and an LNK2-sized v1 remains planned. Failures matter: Claude assigned the bridge rectifier's pins incorrectly, tripping a fuse; Page eventually substituted four separate diodes. There were also a mirrored chip drawing, an incorrect Pi-power assumption and errors in capture tools themselves. This account is not verified wiring guidance.

Page describes one C++ core for Pi, ESP32 and a simulator, local web control, MQTT/Home Assistant and weather skips, plus iPhone/iPad/Mac/Watch interfaces. Schedules remain in the controller and local control needs no Lawnbreak cloud. Sharing, notifications and optional remote access still involve iCloud or a personal Cloudflare account, so not every feature is wholly offline. App Review requested a real-device video and the app remained under review at article time; demo mode uses a simulated controller. Only his ESP-Me3 was hardware-tested, not compatibility with other models. This collection read the article and pinned README but ran no code and connected no hardware. Three weeks, 57/57 and watering are author reports. REA is unmentioned.

Sealed candidate: 0 likes, 7 views, 0 reposts, 0 replies. Three weeks is not measured labor; 57/57 checks captured-message encoding, not the whole protocol.
The pinned README lists only ESP-Me3 as working; other controllers are untested or require firmware work. The article says LNK2 fits six models but the README lists differently; no verified compatibility total is adopted. Lawnbreak is source-available: free to read, build and modify for home/noncommercial use, with a commercial license required for selling kits or paid services. MIT prior work does not make this project MIT. Documentation was read statically, without implementation review or tests.

## Sources

- [Nicholas Page reports replacing Rain Bird's cloud module with Claude, December 7, 2026 at 12:14:16 Beijing time](https://x.com/i/status/2129791578286014933)
- [Supplementary author article: Lawnbreak hardware, prior work, failures and single-model limits, December 6, 2026, before the window](https://blog.nickpage.tech/post/2026-12-06-replaced-my-sprinkler-controllers-cloud-dongle-with-claude)
- [Supplementary pinned project README: compatibility limits, code structure and noncommercial licensing, committed 2026-12-07T03:58:12Z, before the window](https://github.com/AndBobsYourUncle/lawnbreak/blob/438100db9ad6e6af4328f8ebff4082b7c69fe65a/README.md)

[中文](../rain-bird-claude-local-module-firmware-iphone.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
