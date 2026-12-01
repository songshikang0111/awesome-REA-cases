# Unreadable DC2000 tapes: Dmitry Brant uses Claude for ROM investigation and an unknown flux format

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 17:51 Beijing time on December 1, 2026, Embedded Systems (@embedsys) relays Dmitry Brant's DC2000 mini-QIC recovery. His supplementary article, Reading unreadable tapes, was published November 28 with November 29 also listed as an update, before the strict window and used as original-author background only. The target is a batch rejected by all his existing drives, with the original recording system unknown. Its physical format predates QIC-40 standardization and cannot be assumed compatible.

Brant says he dumped the Colorado 250 ROM with an XGecu T48 and asked Claude to disassemble it, finding a diagnostic command to disable reference-burst detection. Diagnostic code execution was also possible but unnecessary for recovery. He manually located flux output at U2 pin 22 and captured it with sigrok and a $5, nominally eight-channel, 24MHz analyzer. Claude helped decode unfamiliar segmentation, CRC and ECC, and map tracks and direction from a one-microstep-per-second head sweep. The first trace yielded only tiny fragments and many CRC errors; later each track was read twice one microstep apart and combined.

He reports about 2GB of raw capture per track, roughly 40GB for a tape holding about 40MB, and ultimately 100% recovery of these tapes with ECC corrections. The article links ftape orchestration and ftape-roms-doc analysis scripts, but only the article was read here, not scripts or captures. Only a Colorado 250 was tested; this is not universal damaged-tape recovery. Five dollars buys the analyzer, not all equipment, programmer and effort. No ROM download, decoding execution or drive access occurred here; REA is unmentioned.

Sealed candidate: 10 likes, 431 views, 0 reposts, 0 replies. Complete recovery is the author's result for these tapes, not a universal recovery rate.

## Sources

- [Embedded Systems relays DC2000/Claude recovery, December 1, 2026 at 17:51 Beijing time](https://x.com/i/status/2127701991820276130)
- [Supplementary original article: Reading unreadable tapes, published November 28 with November 29 update listed, before the window](https://dmitrybrant.com/2026/11/28/mini-qic-universal-reader)

[中文](../dmitry-brant-dc2000-claude-flux-recovery.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
