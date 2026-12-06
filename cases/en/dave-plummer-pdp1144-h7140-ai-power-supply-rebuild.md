# Replacing the PDP-11/44 H7140 supply: Dave Plummer credits Claude and ChatGPT with signal and protection design

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

At 03:25:51 Beijing time on December 7, 2026, Dave W Plummer (@davepl1968) describes designing an H7140 replacement supply for a PDP-11/44. Of his three original supplies, only one works, and it fails XXDP, motivating a plug-and-play replacement. The goal is more than voltage delivery: reproducing signals, status and behavior across a 28-pin flex backplane connection. He credits Claude and ChatGPT with directly operating browser-based EasyEDA and helping select components, safety margins and design. REA is unmentioned.

He lists the original 5V, 12V, 5B, 12B, -5V and -12V outputs, plans two Meanwell supplies for the main rails and separate generation for the rest, and retains feedback, current limits and overvoltage crowbars. BUS AC LO/DC LO require correct ordering and delays and prompt power-loss assertion for CPU state saving. Other requirements include a line-time clock, AC fan drive, remote sensing and status lines. He chooses discrete circuitry rather than a microcontroller because behavior must remain correct during supply ramp-up. This post is not a reviewed schematic or electrical construction guide.

His PIC-based QBUS clock/reset/run panel from the previous week is experience providing context, not evidence that this Unibus supply passed tests. The board is intended to follow the H7140 motherboard footprint, while mechanical mounting remains undecided; he explicitly gives first-attempt success low odds. No completed fabrication, power-on, load, fault-injection, protection-trip or passing XXDP record is supplied. Original-post retrieval confirms attribution and the full sealed candidate was read. No schematic was inspected, design tool run, supply connected or safety checked here. This is an in-progress behavior-compatible hardware reconstruction, not proof of reliable power or protection.

Sealed candidate: 9 likes, 1,216 views, 0 reposts, 1 reply. Engagement is not electrical safety or compatibility validation.

## Sources

- [Dave Plummer's H7140 replacement-supply design and AI-contribution report, December 7, 2026 at 03:25:51 Beijing time](https://x.com/i/status/2129658595709178234)

[中文](../dave-plummer-pdp1144-h7140-ai-power-supply-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
