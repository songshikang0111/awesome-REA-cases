# Rebuilding radar monitoring without Home Assistant: ojhmpz's Claude Code and ESP32 replacement

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-12
Stage: In progress

At 11:12:56 Beijing time on December 12, 2026, 跋锋寒 (@ojhmpz) reports replacing a home Home Assistant setup with lightweight monitoring for an ESP32 and HLK-LD2410 presence radar. With over a decade of network/operations experience but no previous ability to write microcontroller C firmware, the author found ESPHome plus YAML tied to Home Assistant too heavy and restrictive. Claude Code was asked to write from scratch using ESP-IDF 5.3, reportedly getting firmware and a cloud Web console running in half a day. Included as rebuilding an existing device use with a replacement, not decompiling Home Assistant or discovering a closed protocol.

Reported figures are 1.05 MB firmware and around 130 KB free memory, collecting illuminance, presence and target distance to the centimeter. An onboard HTTP server works offline; an MQTT client connects a cloud console with one-hour to thirty-day charts. The author also lists dual partitions, an OTA firmware library, remote deployment, selected-version rollback and automatic partition rollback on failure. A night-time illuminance threshold marks lights on; no presence for over ten minutes flags possibly forgotten lights. WiFi and memory are also charted. Directly controlling light switches is explicitly the next step, not accomplished behavior.

Retrieval confirms attribution, text and the presence of three image attachments; images, source, firmware, interface documentation and logs were not inspected. No device was connected and no agent run. Half a day is the author's time estimate, not independent timing. The size, memory, centimeter-level readings and rollback were not tested. 'No fear of bricking' is an informal expectation, not a zero-risk guarantee; replacing every Home Assistant function is not established. REA use is unspecified; status remains in progress.

Sealed December 12, 2026 candidate: 2 likes, 168 views, 0 reposts, 1 reply. The sealed snapshot is retained rather than refreshed from retrieval.

## Sources

- [ojhmpz reports Claude Code rebuilding ESP32/HLK-LD2410 monitoring and a console, December 12, 2026 at 11:12:56 Beijing time](https://x.com/i/status/2131588082432614744)

[中文](../ojhmpz-claude-esp32-ld2410-ha-replacement.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
