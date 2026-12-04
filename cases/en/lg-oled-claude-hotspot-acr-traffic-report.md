# LG OLED HDMI fingerprinting: Suprik reports Claude traffic analysis and periodic reports disappearing after disconnection

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-04
Stage: Needs verification

At 05:03:36 Beijing time on December 4, 2026, Suprik (@Supriik_) reports connecting an LG OLED to a laptop hotspot, recording 24 hours of traffic and giving it to Claude in read-only mode to ask what the TV sends. HDMI 1 carries Apple TV, HDMI 2 a work MacBook, and an iPhone supplies AirPlay. The author says Live Plus content recognition was disabled in March but a November 12 firmware update re-enabled it, without a settings history or firmware-version comparison. Retrieval confirms the same post's attribution and wording.

The author reports ACR traffic to an advertising partner every fifteen seconds, covering six hours ten minutes of MacBook input and three hours thirty minutes of Apple TV, but zero AirPlay reports. Standby check-ins allegedly occur every five minutes. Further figures are 2,320 reports, about 3.5 million screen fingerprints at one per ten milliseconds, and 91 check-ins while asleep. These are the author's counts and interpretations, without a pcap, endpoints, decryption method, fields or script. Encrypted network metadata alone does not establish screen contents, much less uploaded banking information, email or calls. Denominators and sampling periods are insufficient to reconstruct the counts independently here.

The author says disabling Live Plus and Viewing Information, disconnecting TV Wi-Fi entirely and leaving smart functions to Apple TV eliminated fifteen-second reports in another night's recording. Changing settings and connectivity together does not isolate either effect; removing the network path does not establish that local sampling stopped. Behavior across all LG TVs, inputs or updates is not established. Recorded as an author's concrete device/network-behavior investigation with a comparison plan, not a certified privacy-leak finding. No device was connected, traffic obtained or target run here. REA is unmentioned.

Sealed snapshot: 5 likes, 285 views, 1 repost, 2 replies. All frequencies and counts are the author's statistics without published raw traffic, not independent measurements.

## Sources

- [Suprik's LG OLED hotspot capture, Claude analysis and disconnected retest report, December 4, 2026 at 05:03:36 Beijing time](https://x.com/i/status/2128596031684116669)

[中文](../lg-oled-claude-hotspot-acr-traffic-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
