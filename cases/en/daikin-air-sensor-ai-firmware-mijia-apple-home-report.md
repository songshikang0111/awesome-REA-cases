# Daikin air-sensor interoperability: Tinn reports two platforms, while another user's Codex gateway stalls at verification

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-21
Stage: Needs verification

At 14:15:22 Beijing time on December 10, 2026, Tinn (@tinn) says they bought a Daikin air sensor on Xianyu and had AI follow instructions to flash new firmware, connecting it to Mi Home and Apple Home. The specific goal is continued cross-ecosystem use of a second-hand device. Included as AI-assisted device interoperability, not evidence that AI independently reversed original firmware or wrote a new implementation.

The author reports 40 yuan for temperature/humidity, CO2, PM2.5 and volatile-compound sensing, explicitly unsure whether formaldehyde detection works. Device model, firmware project, AI model, protocol, bridging method, measurement origin and calibration comparisons are absent. Forty yuan is a reported purchase cost, not a universal market price or complete conversion budget. Integration does not establish platform certification, accurate readings for every quantity or formaldehyde capability.

On December 21 at 13:11:14, 鸽子TechLife (@lishuangtong) reports a separate used third-generation Daikin BRY88BBA15G, described as measuring temperature, humidity, PM2.5, CO2 and TVOC. Discovering that the official app also needed a gateway, they wanted Home Assistant integration and a CO2 display on an owned pixel clock as a ventilation reminder. They found existing open firmware and a non-disassembly flashing tool, then spent the morning with Codex simulating a Daikin gateway on a Mac. Pairing succeeded, but certificate verification blocked progress. They planned to continue with a screwdriver; flashing, HA integration and the pixel-clock plugin were not reported complete.

These are different devices and stages from two authors. The later model must not be assigned retrospectively to Tinn's device, nor Tinn's dual-platform claim used as proof of the later attempt's success. Both original posts were retrieved for attribution. Firmware short links, attachments, integration logs and protocols were not inspected; credentials were not read and no flashing or hardware testing occurred. Certificate verification is recorded only as an obstacle, without investigating bypasses. Sensing, the 40-yuan cost and integration outcomes remain author reports, not independent reproduction or indoor-safety/medical measurement assurance. REA is unspecified.

December 10 sealed snapshot: 0 likes, 29 views, 0 reposts, 1 reply. Forty yuan is Tinn's cost; formaldehyde is uncertain and sensor accuracy was not checked.
December 21 candidate snapshot: 5 likes, 318 views, 0 reposts, 8 replies. BRY88BBA15G pairing and certificate failure are a separate author's report, not completed HA integration.

## Sources

- [Tinn reports AI-assisted firmware and interoperability for a used Daikin air sensor, December 10, 2026 at 14:15:22 Beijing time](https://x.com/i/status/2130909218526142903)
- [TechLife reports BRY88BBA15G gateway simulation with Codex and a certificate obstacle, December 21, 2026 at 13:11:14 Beijing time](https://x.com/i/status/2134879346469089385)

[中文](../daikin-air-sensor-ai-firmware-mijia-apple-home-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
