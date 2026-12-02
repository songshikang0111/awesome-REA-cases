# Three studio lights into Home Assistant: Claude uses ordinary Bluetooth instead of failing smart sockets

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-02
Stage: Needs verification

At 22:23:43 Beijing time on December 2, 2026, nick.eth (@nicksdjohnson) describes three Bluetooth studio lights used for office podcasts and video calls. Initially limited to a proprietary app with no available protocol implementation, they were switched together through Zigbee smart sockets, without individual control, brightness or color-temperature adjustment. Sockets later failed to turn off, prompting another look with Claude.

An open-source solution now existed but required buying a Bluetooth-mesh development board. The author required an existing ordinary Bluetooth adapter instead and says Opus 5.5 took about half an hour to consult existing solutions, log into the vendor API to obtain their mesh keys, learn packet formats from public examples and write a Home Assistant extension. They report faster switching, full individual control and one less smart device to maintain. This is not Claude independently cracking every protocol from scratch, nor fully offline operation when keys require vendor login.

Retrieval confirms attribution and text, not the image, source or earlier open-source solution. Light models, adapter, API, extension repository, measurements and long-term reliability are absent. Faster has no timed comparison, and half an hour was not measured here. No accounts, keys or vendor services were accessed; no code was run, devices connected or tests repeated. REA is unmentioned.

Sealed candidate: 4 likes, 540 views, 0 reposts, 1 reply. Supplementary retrieval checked attribution/text only; live views do not replace the sealed snapshot.

## Sources

- [nick.eth's Claude studio-light/Home Assistant interoperability account, December 2, 2026 at 22:23:43 Beijing time](https://x.com/i/status/2128133011719815235)

[中文](../nick-johnson-claude-bluetooth-mesh-studio-lights.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
