# Tracing two USB Blaster CPLDs: Doug Brown and Claude iterate Quartus and report all 30,682 fuses matching

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: Analysis test

At 17:43:45 Beijing time on December 7, 2026, the candidate retells Doug Brown's investigation of CPLD bitstreams in two cheap Altera USB Blaster clones. His supplementary article is dated December 6 at 15:35:11 on the site, 23:35:11 UTC, or December 7 at 07:35:11 Beijing time, before the candidate window. The targets are Waveshare and generic AliExpress EPM3064A designs. In 2024 Brown had already adapted the open-source ixo-jtag design to fix premature TDO/ASDO readback on Linux. A shared bug suggested provenance but did not prove copying. This investigation traces factory logic; the earlier manual repair is not all credited to AI.

Brown asks Claude Fable 5.1 in Claude Code to use Quartus II 13.0sp1, compile many controlled designs, infer fuse meanings from differences and recover HDL from readbacks. He requests repeated self-review and comparison with the MAX 3000A datasheet. The model recognizes a four-bit state machine and eight-bit tristate data bus, although Brown notes filenames may have hinted at USB Blaster use. The first result is unreadable Verilog primitives that the model considers logically equivalent, differing at 90 of 30,682 fuses. Logical equivalence is not confirmed here, and the first attempt is not an exact rebuild.

Brown then supplies context from his own ixo-jtag-based repair repository and repeatedly pushes for further investigation. He reports that small changes to original jtag_logic.vhd and matching pin settings ultimately reproduce all 30,682 stock fuses for each clone. Waveshare changes pin mappings, swaps two enum states and configures unused pins as tristate inputs. The AliExpress design changes pins and adds an inverted B_OE copy on pin 21, unrouted on the PCB. Enum ordering affects synthesis even without changing logic. The exact match is an author-reported deterministic comparison, not unique recovery of original source; Quartus and hardware readbacks were not rerun here.

Brown strongly suspects derivation from ixo-jtag and possible GPL 2.0-or-later violations absent another license agreement, explicitly allowing that such an agreement might exist. This is not a court finding. He also reports expanding the work over intermittent months into fuse-map documentation for the MAX 3000/7000 families and publishing Linux jtagd fixes, as related resources rather than per-chip tests in this window. Only the article and candidate were read. Related repositories, all-family coverage and raw comparison logs were not audited, and downloaded code was not run. REA is unmentioned.

Sealed candidate: 4 likes, 506 views, 2 reposts, 3 replies. The 30,682/90, four-bit/eight-bit and months figures are attributed to the author. No programmer wiring or flashing guidance is provided.

## Sources

- [Candidate retells the two CPLDs and 30,682 matching fuses, December 7, 2026 at 17:43:45 Beijing time](https://x.com/i/status/2129874495636726255)
- [Supplementary Doug Brown article: initial failure, human prompting, ixo provenance and licensing caveats, December 6, 2026 at 23:35:11 UTC, before the window](https://www.downtowndougbrown.com/2026/12/final-cheap-altera-usb-blaster-clones-follow-up-where-did-their-cpld-bitstream-come-from/)

[中文](../doug-brown-usb-blaster-cpld-fuse-identical-claude.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
