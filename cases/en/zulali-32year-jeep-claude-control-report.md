# A 32-year-old Jeep: a new relay-and-MCP body-control account beyond SCI diagnostics

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-04
Stage: Needs verification

At 01:19:29 Beijing time on November 11, 2026, Muhammad (@zulali) says Claude reverse-engineered his 32-year-old Jeep and started controlling it. Fable 5.2 edited the video, which does not identify the vehicle-research model. Replies at 03:31:50, 03:32:09 and 03:37:37 describe a weekend experiment, a repository in the video description and intended session uploads. These are historical background; intended uploads are not a public trace.

At 10:18:15 on November 11, Mia Sardinella (@MiaSardinella) emphasizes existing documentation and open-source contributions: component diagnostics are not steering, braking or autonomous driving. At 12:52:01, fly (@dailingfei3), citing a ten-minute video and repository, identifies a 1994 Cherokee 4.0L, OBD1 and SCI, and credits a $3 Arduino with Claude Code/Codex for wiring diagnosis, drive logs and reading the computer's program. A resistor reportedly suppressed the signal; removing it produced readings at 01:38. Roughly a week of work, programming hardware made four months earlier but missing parts, loading a small program over three wires and EEPROM writing remain attributed reports, not checked read/write capabilities.

fly says ChryslerScanner interpreted raw 110 as +21.6% (initially about +22%), whereas this firmware's disassembly supported -4.7%, citing the calculation routine and a reset writing 128. Neither disassembly nor formulas were checked here. A fuel pump activated for about ten seconds and AGENTS.md requiring individual human confirmation for clearing codes, resetting trims and actuator tests are also reported; written rules are not enforced isolation and reads are not universally safe. fly reports NOx of 702 against a 539 limit at 25 mph, roughly $100 per inspection and retests of 13 at both 15 and 25 mph. The final write is unclear and passing inspection does not prove compliance. The owner's claim of avoiding legally questionable hidden controls, California Vehicle Code 27156 and BAR software/Cal ID/CVN references were not checked against law, inspection documents or code; neither legality nor illegality is concluded.

The historical November 14 candidate at 19:39:47 names xj-scanner, reporting SCI at about 7,800 baud, inverted signaling, $15 of materials and Codex-written EEPROM code. Previously read MZULALI/xj-scanner README 9239683, committed November 10, 2026 at 17:03:04 UTC, reports testing only one 1994 Cherokee XJ 4.0L with computer 56030117; other 1991–95 SBEC units are only expected to be similar. It lists $15 of materials, a $3 Nano, fault codes, live data, logs and built-in tests, warning about 12 V at the connector and not relying on wire colors. Parameter IDs, scaling, OBD1 messages and fault codes are credited to László Dániel's ChryslerScanner, and fuel-trim scaling to existing disassembly in AR1972/jeep_2.5L. The project is GPLv3. This document does not independently establish EEPROM writes, 7,800 baud, emissions results or compliance.

This window's candidate at 11:35:40 Beijing time on December 4 adds Xurong (@xurongxyz)'s secondary account of body controls: AI reportedly read a 348-page factory wiring/service manual and identified contradictions; ESP32, relays, 44 original wires and MCP on a Jetson Nano connect 41 body switches. Examples include windows, air conditioning and fuel-level queries, with ChatGPT, Claude or Grok named as clients. Relays parallel to original switches are the reporter's description, not a fail-safe design validated here. New counts and control functions come from a secondary report; no corresponding body-control source, wiring diagram or new owner statement was reviewed, and old xj-scanner documentation is not used to validate them. Body electrics and earlier SCI diagnostics are different layers; neither is autonomous driving or proof of safe unattended operation.

Retrieval confirms the new post's attribution and wording. Video, full source, firmware, sessions and inspection documents remain unreviewed. Older sources and engagement are retained rather than replaced by the new retelling. No car was connected, target downloaded, firmware modified or commands executed here. REA is unmentioned; status remains unverified.

Older sealed candidate: 341 likes, 15,417 views, 25 reposts. Age and weekend duration are author descriptions, not measurements here.
Criticism candidate: 0 likes, 21 views, 0 reposts. No reviewable vehicle tests were supplied to this collection.
fly's sealed candidate: 1 like, 136 views, 0 reposts. The quoted original-post snapshot at 12:20 of 647,000 views and 5,387 bookmarks is secondary and does not replace older sealed metrics.
New November 14 candidate: 0 likes, 31 views, 0 reposts, 1 reply. The primary README reports only one tested car, not cross-model certification.
December 4 sealed candidate: 0 likes, 15 views, 0 reposts, 0 replies. The 348 pages, 44 wires and 41 functions are secondary claims; the body-control layer is unchecked.

## Sources

- [Muhammad's old-Jeep/Claude reversing and control report, November 11, 2026 at 01:19:29 Beijing time](https://x.com/i/status/2120204711790023128)
- [Earlier supplementary author thread: weekend experiment and repository in video description, 03:31:50 that day](https://x.com/i/status/2120238017524928838)
- [Earlier supplementary author: repository link and intended session uploads, 03:37:37 that day](https://x.com/i/status/2120239476366864803)
- [Mia Sardinella distinguishes diagnostic commands from autonomous driving, November 11, 2026 at 10:18:15 Beijing time](https://x.com/i/status/2120340296147873894)
- [fly's detailed SCI, firmware fuel-trim and inspection/compliance account, November 11, 2026 at 12:52:01 Beijing time](https://x.com/i/status/2120378991718650300)
- [New candidate: Jeep/xj-scanner SCI and EEPROM report, November 14, 2026 at 19:39:47 Beijing time](https://x.com/i/status/2121568773425520720)
- [Pre-window pinned xj-scanner README: single-car testing and prior-research credits, commit November 10, 2026 at 17:03:04 UTC](https://github.com/MZULALI/xj-scanner/blob/9239683e5743b9294f26358366a9c5a744a329d5/README.md)
- [Xurong's secondary account of a 348-page manual and 41 body controls, December 4, 2026 at 11:35:40 Beijing time](https://x.com/i/status/2128694701784256752)

[中文](../zulali-32year-jeep-claude-control-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
