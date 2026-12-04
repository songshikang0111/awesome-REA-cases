# ATK-Logic MCP: exposing an analyzer's protocol and archives to agents, with trigger limitations intact

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-04
Stage: Related project

At 18:01:03 Beijing time on December 4, 2026, a candidate introduces atk-logic-mcp for Codex and Claude Code to acquire ATK-Logic-Analyzer waveforms, compute statistics, decode buses and read/write .atkdl. Supplementary lookup identifies hugelzhang/atk-logic-mcp. Its README and test report were read at 77320addfb34d3973d09a7af663de76023034587, committed September 12, 2026 at 18:48:14 UTC, before the window; these are supplementary materials, not a new experiment.

Documentation credits vendor-source reversing, USBPcap comparisons and hardware calibration for framing, triggering and RLE, plus a Python reconstruction of the sigrok decoder host. It lists sixteen channels, 1–200 MHz, thirteen MCP tools, UART-to-Modbus/I²C-to-EEPROM stacking and timestamp-ordered transactions. The 208 decoders load from an installed vendor directory and are not bundled; this does not mean all 208 protocols were tested. Hardware acquisition requires the device and configuration such as Windows WinUSB, not universal plug-and-play.

The September 11 report claims seventeen hardware checks passed with zero failures. CH0 is wired to PWM0; other channels float, and the current online UART test is skipped without wiring. The 200 MHz setting is checked against a 1 kHz period. One 200 MHz/eight-million-point RLE example reports about 15.9 MB/3.48 seconds reduced to 99,632 bytes/0.10 seconds on the same signal, not every waveform. A July 31 UART record is separately historical; neither generation is a reproduction by this collection.

A key limitation is that constant input still fills the buffer on the tested firmware: waiting for a trigger is not a data gate. Post-depth residual data formerly inflated frequency; the project truncates it and uses median periods. Device access is exclusive. Documentation calls it unofficial and MIT, with separate third-party driver/decoder licenses. Only documents were read; no tests, driver installation or device connection occurred here. Its agent interface is clear, but AI participation in the original protocol investigation is unproven.

Sealed candidate: 0 likes, 13 views, 0 reposts, 0 replies. Four stars is the post's snapshot, not rechecked.
Seventeen hardware checks, 200 MHz and RLE performance are project reports. Only CH0 is wired; not independently reproduced.

## Sources

- [Candidate introducing atk-logic-mcp, December 4, 2026 at 18:01:03 Beijing time](https://x.com/i/status/2128791685048008792)
- [Pre-window pinned README, committed September 12, 2026 at 18:48:14 UTC](https://github.com/hugelzhang/atk-logic-mcp/blob/77320addfb34d3973d09a7af663de76023034587/README.md)
- [Project test report at the same revision: September 11 regression and July 31 historical UART; not rerun](https://github.com/hugelzhang/atk-logic-mcp/blob/77320addfb34d3973d09a7af663de76023034587/atk-logic/TEST-REPORT.md)

[中文](../atk-logic-mcp-agent-waveform-protocol-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
