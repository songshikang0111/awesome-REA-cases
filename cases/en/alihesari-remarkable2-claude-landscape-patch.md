# Full-interface landscape on reMarkable 2: Ali and Claude Code work around the physical-keyboard condition

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 06:08:38 Beijing time on December 1, 2026, Ali Hesari (@alihesari) wants his reMarkable 2 sideways under his monitor for handwritten notes, without buying or attaching a Type Folio to rotate the home screen and menus. He describes investigating the Linux xochitl app with Claude over USB SSH. A simulated rM_Keyboard input device first triggered landscape but hid the on-screen keyboard. The final approach changes orientation selection in an app copy without a fake keyboard, reportedly aligning pen and touch and surviving reboots. One evening is his experience, not logged working time.

Supplementary reading covers the author's README at db33cbb77538402cd20f679ff8550792e7554f0d, committed December 1 at 05:56:05 Beijing time, before the candidate, as evidence of project method and scope. It explicitly credits Claude Code and describes replacing two angle-loading instructions in OrientationWrapper::setOrientation with a constant, seven bytes total, with 90, 270 or 180 degrees selectable. The test table lists only reMarkable 2 firmware 3.29.1.0: 270 degrees and 90 degrees through the keyboard path. The 180-degree mode is experimental and untested; Paper Pro and Move are unsupported. Selectable angles are not all demonstrated test passes.

The docs describe unique-pattern matching that refuses an unmatched binary, preserving original xochitl and starting a patched copy, with backup, checksums, post-restart checks and rollback. These are project designs, not a security audit. Firmware updates undo landscape and version binding restores the stock app; a new version may need fresh investigation. The author's choice to remain offline without updates is not security advice: old firmware misses fixes, and backups may contain Wi-Fi passwords and must stay private. Only public text and commit metadata were read; no firmware, device connection, script execution or verification of the seven-byte patch occurred here.

Sealed candidate: 0 likes, 28 views, 0 reposts, 1 reply. Two instructions, seven bytes and one evening are author reports; the 3.29.1.0 compatibility table and automatic rollback are project documentation, not hardware checks here.

## Sources

- [Ali Hesari's Claude landscape investigation, December 1, 2026 at 06:08:38 Beijing time](https://x.com/i/status/2127525235234676931)
- [Supplementary author reply: public script and prompt for other versions, December 1, 2026 at 06:08:48 Beijing time](https://x.com/i/status/2127525277207330878)
- [Supplementary pinned README, committed December 1, 2026 at 05:56:05 Beijing time; compatibility, method and untested scope](https://github.com/alihesari/remarkable-landscape/blob/db33cbb77538402cd20f679ff8550792e7554f0d/README.md)

[中文](../alihesari-remarkable2-claude-landscape-patch.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
