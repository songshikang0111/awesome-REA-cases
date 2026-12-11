# HDCP identities in monitor firmware: Xusheng Li's AI discovery, image survey and two-device testing boundary

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-11
Stage: Needs verification

Two posts at 14:00:02 and 14:02:52 Beijing time on December 11, 2026 relay Xusheng Li's monitor-firmware study: the article reportedly appeared December 10, following an accidental AI-agent discovery of an HDCP 2.x receiver identity in a public update in October. Dahaozi (@dahaozi130) describes the original task as a smart-TV ACR audit. HDCP protects video between computer and monitor. The discovery date and ACR context remain secondary claims, not dates of new posts in this window.

The accounts say the researcher surveyed 814 images and found twelve identities across 303 models from 31 brands, including 71 Samsung and 68 LG models. A logic analyzer reportedly confirmed affected identities in retail Pixio and Samsung handshakes. The researcher built a receiver on a ZCU104 FPGA and decrypted protected HDMI video, also investigating a OnePlus 7 Pro TEE application. This collection does not access, retain or distribute keys or provide extraction or bypass instructions.

The new candidate at 21:55:17 names the tested Pixio PX278 Wave and Samsung U32J590 and says Pixio is working on a fix. It adds that LC128 is a global 128-bit constant used in HDCP 2.x session mechanisms, reportedly recovered through a OnePlus TEE oracle and subsequently found in 627 firmware files. Only high-level investigation results are recorded, without the constant or operational steps. The 627 figure counts files, not additional brands or tested devices. The 303 models were not all physically tested, and no retail LG test is confirmed.

AI is explicitly connected to the initial finding; subsequent surveying, handshakes and receiver work are attributed to the researcher, not autonomous AI completion. Earlier posts say the checked revocation list then contained no identities and distinguish the issue from a mathematical break of HDCP 2.3; current status was not checked. Retrieval and cross-search supported attribution of the earlier account; the new candidate uses sealed text. The first-hand article, firmware inventory, device records and verification code were not obtained. No firmware was downloaded, video received or experiment reproduced. Different statistical units are not added. This remains a specific secondary report; REA use is unspecified.

## Sources

- [Candidate retelling of Xusheng Li's monitor HDCP investigation, December 11, 2026 at 14:00:02 Beijing time](https://x.com/i/status/2131267748088988136)
- [Candidate follow-up: Dahaozi relays 814 images and handshake/FPGA checks, 14:02:52](https://x.com/i/status/2131268461083177115)
- [Later candidate: two retail models, Pixio response and 627-file count, December 11, 2026 at 21:55:17 Beijing time](https://x.com/i/status/2131387346398359916)

[中文](../xusheng-li-ai-monitor-firmware-hdcp-identity-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
