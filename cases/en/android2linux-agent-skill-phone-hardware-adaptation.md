# android2linux: an agent skill organizes phone Linux adaptation, with charging and camera limits

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-11-29
Stage: Related project

At 16:51:24 Beijing time on November 29, 2026, Tom (@0x3tom) introduces android2linux, organizing phone Linux installation and hardware-adaptation knowledge scattered across wikis, forums and source for agents and people. It includes a Claude Code skill, per-device notes, ROM checks, patches, modem diagnostics and UI-adaptation scripts. The aim is an old Android phone as a controllable Linux pocket computer, not reversing every phone from scratch or a universal unlock tool.

Supplementary reading pins the project README to cb444347511bb18fbd54b18347ad7ad859170a2b, committed at 08:35:30 Beijing time on November 29, before this window. Docs say Redmi Note 9 Pro Max (excalibur, Snapdragon 720G) runs Ubuntu Touch 24.04 and postmarketOS v26.06, the latter with variant fixes. There is no charging driver, but a device-tree fix permits charging from USB-C chargers; a separate device tree enables only the macro camera. The candidate says slow charging and no camera; that secondary wording does not override the documented macro exception or establish all cameras working. Poco X8 Pro Max (dash) has no native Linux port yet, only Linux inside Android.

The stated agent role is researching the exact codename, existing ports, lock and anti-rollback state, explaining steps and helping debug. Independent recovery of proprietary modem protocols or creation of new drivers is not established. Retained as a related hardware-interoperability project. A suitable port must exist; flashing can erase data or brick hardware, modified bootloaders must not be relocked, and banking or Google-integrity-checking apps are not assured. Modem firmware stays closed and carrier location visibility remains.

The Metro-inspired interface renders are designs, not running screenshots. Hardware results are project reports not reflashed or retested here. This collection downloaded no image, executed no script and connected no device; REA is unmentioned.

Sealed candidate: 0 likes, 81 views, 0 reposts, 1 reply. Port and hardware limits are attributed to project docs, not independently retested.

## Sources

- [Tom introduces android2linux and its Claude skill, November 29, 2026 at 16:51:24 Beijing time](https://x.com/i/status/2126962217224704149)
- [Supplementary pinned README, committed November 29, 2026 at 08:35:30 Beijing time, before the window; read only](https://github.com/android2linux/android2linux/blob/cb444347511bb18fbd54b18347ad7ad859170a2b/README.md)

[中文](../android2linux-agent-skill-phone-hardware-adaptation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
