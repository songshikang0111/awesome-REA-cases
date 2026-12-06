# Giving Claude hardware hands: a NetBurner/Efinix MCP bench with reported flashing and dual-serial checks

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-06
Stage: In progress

At 13:07:19 Beijing time on December 6, 2026, an author introduces a personal bench for automating hardware bring-up and testing with AI coding tools. Sixteen I/O lines form four voltage domains, each selecting 1.2, 2, 2.5, 3, 3.3 or 5 V with 750 mA power and current measurement, plus programmable 4.7K pull-ups per pin. An Efinix FPGA crosspoint routes lines to RS-232 DCE/DTE, isolated USB serial, RS485 and CAN with programmable termination, an onboard CPU, I2C master and SWDIO.

Reversing uses include routing DB9 receive/transmit signals to CPU UARTs for serial snooping, timer capture for baud-rate measurement, and 16-wide 50 MHz, 4K-deep logic capture. MCP over HTTP lets Claude Code manipulate physical levels and protocols. Other reported hardware includes PoE or 12 V power, four 2 A/60 V solid-state relays and a 480 × 240 LVGL touchscreen. The panel works but its UI is unwritten.

The concrete test gives Claude an MSPM0C1104 and SWCLK, SWDIO, reset and TX pin assignments. It requests identification at 3.3 V, programming Hello World at 9600 baud, checking output on PC COM1 and USB COM16, then reducing voltage to 1.8 V, resetting and confirming serial operation. The author says Claude did it. No logs, firmware, captured traces or hardware tests here establish the result or general autonomous reversing across targets.

The author asks whether to launch crowdfunding and estimates $150–250 per unit, not an available retail price. FPGA and custom code are intended for MIT release, but NetBurner's core networking and RTOS are proprietary. The CPU is an NXP1061-based NetBurner SOMRT1061; an NNDK development license is planned only if crowdfunded. The whole device is not fully open source. REA is unmentioned. No dependencies were installed or device code executed here.

December 6 candidate snapshot: 3 likes, 305 views, 0 reposts, 1 reply. Tests are author-reported; pricing and open-sourcing are future plans.

## Sources

- [Author's MCP hardware bench specifications, MSPM0C1104 test and crowdfunding question, December 6, 2026 at 13:07:19 Beijing time](https://x.com/i/status/2129442540529279409)

[中文](../netburner-efinix-mcp-claude-embedded-io-bench.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
