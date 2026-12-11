# HDCP identities in monitor firmware: two reports trace Xusheng Li's study from an AI discovery to hardware checks

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-11
Stage: Needs verification

At 14:00:02 and 14:02:52 Beijing time on December 11, 2026, two candidates relay security researcher Xusheng Li's monitor-firmware study. The first dates the article to December 10 and an accidental AI-agent discovery of an HDCP 2.x receiver certificate and private key in a public firmware update to October. Dahaozi (@dahaozi130), in the later post, describes the initial task as a smart-TV ACR audit. HDCP protects video between computer and monitor. The ACR context and October discovery remain secondary claims, not publication dates of new candidates in this window.

The reports describe a follow-up investigation of 814 firmware images, with twelve receiver identities covering 303 models from 31 brands, including 71 Samsung and 68 LG models. The later post says the researcher uses a logic analyzer to confirm retail Pixio and Samsung devices actually use affected identities in handshakes, then builds a receiver on a ZCU104 FPGA board to decrypt protected HDMI video. It also mentions investigation of another required material in a OnePlus 7 Pro TEE application. This collection does not access, retain or distribute keys, or provide extraction or bypass steps.

AI attribution is explicit for the initial firmware finding; subsequent surveying, hardware checks and receiver work are attributed to the researcher, not all described as autonomous AI work. The first post says a checked revocation list contained no identities, while the later one distinguishes the issue from a mathematical break of HDCP 2.3. These remain time-specific secondary reports, not a current revocation check or evidence that every listed model was physically tested.

Retrieval confirms the later account, and supplementary search corroborates the same narrative. Xusheng's first-hand article, firmware inventory, device records and verification code were not obtained. No firmware was downloaded, video received or experiment reproduced. The 814, 303 and twelve figures count different things and are not added or treated as independently validated units. Included as a specific secondary AI-assisted firmware-investigation report; REA use is unspecified.

## Sources

- [Candidate retelling of Xusheng Li's monitor HDCP investigation, December 11, 2026 at 14:00:02 Beijing time](https://x.com/i/status/2131267748088988136)
- [Candidate follow-up: Dahaozi relays 814 images and handshake/FPGA checks, 14:02:52](https://x.com/i/status/2131268461083177115)

[中文](../xusheng-li-ai-monitor-firmware-hdcp-identity-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
