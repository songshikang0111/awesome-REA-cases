# Google WiFi's purple boot loop: a physical write-protect screw corrects Claude's dead-end assessment

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-11
Stage: Needs verification

At 22:27:00 Beijing time on December 10, 2026, Embedded Systems / Embedsys Weekly (@embedsys) retells an attempt to install OpenWrt on six discontinued Google WiFi AC-1304 units, codename Gale, using Qualcomm IPQ4019. One reportedly worked in twenty minutes; five booted, answered ping for about seven seconds and returned to a purple LED loop. Forum advice was to buy a CH341A and find old coreboot firmware.

The reported investigator used a roughly $7 SuzyQ cable for USB-C debugging and the full vboot trace. The USB SPI bridge was disabled in software with status 0x0005; all 1,024 vendor control transfers returned STALL, and USB descriptors lacked a GSC console. Physical inspection then found a write-protect screw beside the H1 chip. Enabling USB developer boot through a chronos shell on the debug UART reportedly restored the normal OpenWrt flow. The retelling attributes the failure to auto-updated firmware lacking flashrom, causing the unlock-flag script to silently do nothing. The numbers, diagnosis and outcome are retold claims, not original USB traces read or flashing reproduced here.

The post explicitly says Claude and the forum considered the path closed until a human inspected the board. This is a stalled AI-assisted investigation corrected by hardware inspection, not Claude autonomously unlocking devices. Another candidate at 23:09:35 merely repeats seven pings, the purple light and John Connolly's name without new verification, so it is not a separate case.

A new candidate at 07:46:36 on December 11 again retells the ollyconn blog, adding a $7.32 SuzyQ price, a silver screw with a conductive washer beside H1, and the name enable_dev_usb_boot. It first says one unit took twenty minutes, then says the first took an afternoon and subsequent units ten minutes each. These may refer to different stages, but the text does not explain; the first-unit durations are not forced into agreement or used to calculate total hours for six units. A $30 SPI programmer was Claude's proposed purchase, not actual spending.

The new account calls AI a rubber duck that kept the investigator looking rather than the source of the answer; human correction remains central. Its HN score of 189 is a relayed popularity figure, not separately verified. The original blog, final outcomes for all six units, boot logs and firmware were not inspected, and no hardware was touched. A new retelling is not independent reproduction. REA is not mentioned; status remains unverified.

December 10, 2026 sealed candidate: 1 like, 250 views, 0 reposts, 0 replies. Twenty minutes, $7 and 1,024 transfers are values in the retelling.
December 11, 2026 new sealed candidate: 0 likes, 16 views, 0 reposts, 0 replies. $7.32 and ten minutes per subsequent unit remain secondhand; the twenty-minute/afternoon stages are unexplained, and HN points were not checked.

## Sources

- [Embedsys retells Gale debugging, the write-protect screw and Claude's dead end, December 10, 2026 at 22:27:00 Beijing time](https://x.com/i/status/2131032940486283309)
- [New retelling: $7.32 SuzyQ, conductive washer and per-unit time, December 11, 2026 at 07:46:36 Beijing time](https://x.com/i/status/2131173768705749065)

[中文](../google-wifi-gale-claude-write-protect-openwrt-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
