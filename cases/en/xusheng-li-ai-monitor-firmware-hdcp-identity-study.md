# HDCP identities in monitor firmware: Xusheng Li's AI discovery, image survey and two-device testing boundary

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

Two posts at 14:00:02 and 14:02:52 Beijing time on December 11, 2026 relay Xusheng Li's monitor-firmware study: the article reportedly appeared December 10, following an accidental AI-agent discovery of an HDCP 2.x receiver identity in a public update in October. Dahaozi (@dahaozi130) describes the original task as a smart-TV ACR audit. HDCP protects computer-to-monitor video. Discovery date and ACR context remain secondary claims, not new-window post dates.

The accounts report 814 images and twelve identities across 303 models from 31 brands, including 71 Samsung and 68 LG models. Earlier posts also report retail Pixio/Samsung handshake tests, a ZCU104 FPGA receiver decrypting protected HDMI video and OnePlus 7 Pro TEE research. This collection does not access, retain or distribute keys or provide extraction/bypass instructions.

The earlier December 11 source at 21:55:17 names Pixio PX278 Wave and Samsung U32J590 and says Pixio is working on a fix. It describes LC128 as a global 128-bit constant in HDCP 2.x session mechanisms, recovered through a OnePlus TEE oracle and found in 627 firmware files. Only high-level results are retained, without the constant or operations. The 627 figure counts files, not additional brands or tested devices; 303 models were not all physically tested and no retail LG confirmation is available.

A new candidate reply at 13:35:19 on December 13 adds a material qualification: recovering a receiver identity from firmware does not mean every display uses it in handshakes; one of the few tested units reportedly presented a certificate different from the firmware copy. The reply does not identify which unit, so no model is guessed. This corrects the earlier summary's possible impression that both units were confirmed to use their firmware identities, without negating public-firmware exposure or a specific receiver experiment. The new reply's author was not obtained; thread retrieval reported it unavailable, so the objection is retained from the sealed full text only.

AI is explicitly linked only to the initial discovery; subsequent surveying, handshakes and receiver work belong to the researcher. Earlier posts say the then-checked revocation list lacked the identities and distinguish the issue from a mathematical break of HDCP 2.3; current status is unchecked. Earlier attribution was retrieved and cross-searched. No first-hand article, image inventory, device records or code was obtained, and no firmware downloaded, video received or experiment reproduced. Different statistical units are not added. This remains a secondary report; REA use is unspecified.

## Sources

- [Candidate retelling of Xusheng Li's monitor HDCP investigation, December 11, 2026 at 14:00:02 Beijing time](https://x.com/i/status/2131267748088988136)
- [Candidate follow-up: Dahaozi relays 814 images and handshake/FPGA checks, 14:02:52](https://x.com/i/status/2131268461083177115)
- [Later candidate: two retail models, Pixio response and 627-file count, December 11, 2026 at 21:55:17 Beijing time](https://x.com/i/status/2131387346398359916)
- [Reply qualification: firmware identity may differ from the tested certificate, December 13, 2026 at 13:35:19 Beijing time](https://x.com/i/status/2131986300689408503)

[中文](../xusheng-li-ai-monitor-firmware-hdcp-identity-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
