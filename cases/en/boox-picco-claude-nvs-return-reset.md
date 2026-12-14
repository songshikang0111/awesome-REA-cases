# Cleaning a BOOX Picco before return: Moji asks Claude to locate and erase personal NVS data

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-14
Stage: Needs verification

At 16:51:04 Beijing time on December 14, 2026, Moji (@mojibuilds) reports preparing to return a BOOX Picco e-reader: an email remained visible after account unbinding and no factory-reset option was found. The author identifies an ESP32-S3, making ordinary BOOX reset guides inapplicable, and connects the device to a Mac for Claude to investigate. The purpose is removing personal information before return while preserving firmware, not a universal flashing procedure for other models.

The author reports first backing up all 16 MB of flash, searching the dump, and locating an email, a login token valid until 2027, a device secret and a plaintext Wi-Fi password in the NVS partition. After checking for other copies, only that partition was erased, leaving firmware untouched. The device reportedly rebooted to initial language selection in under five minutes overall. These are the author's actions and observations: a language screen does not independently prove complete credential erasure, cloud-session revocation or full factory-state restoration.

Retrieval confirmed attribution and full wording. Partition maps, tool logs, sanitized dumps and before/after checks are absent; Claude's version and REA use are unspecified. No flash backup or credentials were obtained, no device erased and nothing reproduced here. Retained as an unverified single-device case. The author's comparison with hours or days in the past is not a controlled experiment.

## Sources

- [Moji's BOOX Picco, Claude and NVS cleanup report, December 14, 2026 at 16:51:04 Beijing time](https://x.com/i/status/2132397950122725839)

[中文](../boox-picco-claude-nvs-return-reset.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
