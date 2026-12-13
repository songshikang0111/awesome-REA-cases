# Sony A7 IV boot and photo-signing research: a Spanish post credits David Buchanan and Claude-written payload code

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 06:56:40 Beijing time on December 13, 2026, Omar Hernández (@ohernandezdev) relays David Buchanan's Sony A7 IV research in Spanish: the camera can sign photographs to attest to real capture, but someone holding the camera can allegedly copy its signing key in seconds. The post credits a $20-per-month Claude subscription without skills or subagents, saying Claude wrote a fastboot payload and USB drivers. This concerns device boot chains and content provenance, distinct from existing Sony shooting-restriction/Open Gate ideas.

According to the post, the camera lacks secure boot and permits firmware changes. A hidden chip boot mode listens through the accessory connector and is protected by a 32-bit code stored in plaintext. The post says this mode is fixed in silicon and cannot be removed by firmware updates, and relays hearsay that a modified form persists in A7 V. These are secondary claims: David's original article, firmware, hardware docs, commits and test logs were not read. Affected models, deployment configurations, authentication impact and Sony's response are therefore not confirmed. Twenty dollars is not a checked total research cost; seconds is not a timing measured here.

Supplementary original-post reading confirms the commentator's identity, but the original research date was not obtained; December 13 is only the candidate's retelling date. No key was accessed, payload downloaded, camera operated or code executed. Key extraction, forged signatures, boot security and driver functionality were not independently validated, and extraction steps are not provided. REA use is unspecified. Attribution and cross-model evidence limits are retained: a signed photograph is not treated as absolute truth, nor hearsay as a confirmed universal vulnerability.

Sealed: 0 likes, 29 views, 0 reposts, 0 replies. Original research date, subscription cost and hardware outcomes were not separately checked.

## Sources

- [Omar Hernández's Spanish retelling of Buchanan's A7 IV/Claude research, December 13, 2026 at 06:56:40 Beijing time; original unchecked](https://x.com/i/status/2131885977383714954)

[中文](../sony-a7iv-claude-boot-c2pa-buchanan-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
