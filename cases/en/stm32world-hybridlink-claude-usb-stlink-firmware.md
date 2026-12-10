# HybridLink replaces debug-probe firmware: Claude reportedly rebuilt USB behavior, with flashing risks still explicit

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-10
Stage: In progress

At 19:41:25 Beijing time on December 10, 2026, Embedded Systems / Embedsys Weekly (@embedsys) introduces STM32World's HybridLink. After ST reportedly declined to allow redistribution of its ST-Link firmware, the team used Claude Code and sniffed USB traffic to write a compatible implementation. The post says four hours produced a first version, subsequently refined. Four hours is not the development time for all current features, and this retelling is not a demonstration watched and verified by this collection.

The goal is for STM32World's STM32F103-based Jolt Connect and Streamline Connect probes to be accepted by STM32CubeIDE as ST-Link devices, while switching to CMSIS-DAP for non-ST targets such as RP2350. The post reports flashing, breakpoints, live expressions, runtime mode switching and configurable reported versions. It also says ST's official firmware can be installed and the open implementation restored. Bootloader and application are separately implemented with register-level MCU code; the public README explicitly builds on TinyUSB, so this does not mean there is no third-party code.

The complete README and MIT license were read at c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b, committed December 10 at 14:07:29 Beijing time, before this candidate window. They provide project background, not a newly collected experiment. The docs state that no ST code, HAL, CMSIS device headers or libraries are used, nor Arm's CMSIS-DAP reference implementation or SEGGER/WCH code; the J-Link protocol was reconstructed from observations of genuine hardware. They list ST-Link, CMSIS-DAP and J-Link modes, plus WCH-Link excluded from the default build. J-Link targets OpenOCD's open-source driver, not SEGGER's official Commander with its license/genuineness check. These are project provenance claims, not a whole-repository code-origin audit or legal conclusion.

The README's Status section records Jolt Connect tests against STM32F407 for connection, programming and verification, hardware breakpoints and SWV. CMSIS-DAP tests against RP2354 report an 80KB image programmed and verified in 4.0 seconds, versus 8.2 seconds for DAPLink CMSIS-DAP v1 on the same hardware. It also records bounded tests on STM32H562/C551, one cheap ST-Link/V2 clone and CH32V307. These are not evidence for every probe, chip or operating system. ST-Link mode itself cannot debug RP2350; CMSIS-DAP or J-Link is required.

The project still warns of insufficient testing and that it is not yet shipping on production Jolt/Streamline probes. Conversion is at the user's risk; interruptions can require an SWD reflash, and returning to DAPLink always requires SWD. JTAG, SWIM and USB mass-storage drag-and-drop are not implemented. Windows and multidrop TARGETSEL are untested, and the web manager was tested only in Brave on Linux. The retelling also notes that the team sells the probes. Only public docs and the post were read: no dependencies were installed, firmware built, probe flashed or tests repeated. Included as an in-progress interoperability project.

Sealed candidate: 2 likes, 164 views, 0 reposts, 0 replies. Four hours is the retold initial-version time; 4.0 and 8.2 seconds are specific project tests, not reproduced here.

## Sources

- [Embedsys retells the four-hour Claude prototype and demonstration limits, December 10, 2026 at 19:41:25 Beijing time](https://x.com/i/status/2130991272592568336)
- [Supplementary pinned README, committed December 10, 2026 at 14:07:29 Beijing time, before the candidate window](https://github.com/STM32World/hybridlink/blob/c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b/README.md)
- [Same-revision MIT license for the project's original code](https://github.com/STM32World/hybridlink/blob/c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b/LICENSE)

[中文](../stm32world-hybridlink-claude-usb-stlink-firmware.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
