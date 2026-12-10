# Updating an HP Envy BIOS on Omarchy: Gemini finds signed capsules and firmware-behavior differences

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-10
Stage: Needs verification

At 22:21:36 Beijing time on December 10, 2026, Optional Rule (@optionalrule) reports that after moving home systems to Omarchy in August, the HP Envy BIOS updater still required Windows. Claude, ChatGPT and Gemini Neon's initial suggestions all failed. The author says Neon continued researching until it found a working route, speculating that search access rather than inherent model ability explained the difference; this is not a controlled model ranking.

The route matches the machine's System Firmware ESRT GUID to an HP firmware CAB in the Microsoft Update Catalog, extracts InsydeSystemFirmware.bin and stages a signed UEFI capsule through fwupd. The author says HP advertises Capsule-on-Disk but ignores it on reboot, requiring NVRAM/BootNext instead. An optional fwupd-ux-capsule and EFI variable also caused rejection; after addressing these, a normal reboot reportedly updated the BIOS, Intel ME and TPM. This investigates an existing update mechanism and vendor behavior, not BIOS-source recovery, signature cracking or rewritten security controls.

The post lists an exposed ESRT GUID, AC power, Secure Boot disabled to run the updater, and a LUKS passphrase for TPM auto-unlock users as prerequisites. These are reported risk conditions, not a general recommendation here to disable protection or allow passwordless sudo. The original also suggests temporary passwordless sudo, which is not recommended here as necessary. No exact Envy model, before/after versions, logs or other-machine comparison is supplied. The full post and attribution were checked, but no firmware fetched, system changed or device flashed. Results remain one author's account; REA is not mentioned.

Sealed snapshot: 0 likes, 33 views, 0 reposts, 0 replies. Update success and applicability to other HP models were not independently checked.

## Sources

- [Optional Rule reports HP Envy/Omarchy updates and failed paths, December 10, 2026 at 22:21:36 Beijing time](https://x.com/i/status/2131031582085435476)

[中文](../hp-envy-gemini-omarchy-signed-uefi-capsule-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
