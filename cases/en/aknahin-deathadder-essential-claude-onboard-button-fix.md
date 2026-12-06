# DeathAdder Essential side-button repair: AK Nahin and Claude inspect HID and onboard settings without flashing firmware

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-06
Stage: Needs verification

At 07:52:58 Beijing time on December 6, 2026, AK Nahin (@NahinAk) reports that a Razer DeathAdder Essential's side buttons did not work on macOS or Linux and Mac Synapse did not support the mouse. Third-party remappers previously suggested by Claude and Codex saw no clicks, and the author had suspected a UGREEN hub. With Claude Opus 5.5, raw USB HID inspection showed normal clicks but no side-button reports. Reading onboard assignments found both disabled. Razer's USB control protocol reportedly restored them without a background remapper. The author explicitly says firmware was not modified and credits Claude for turning the fix into a small open-source macOS app.

Supplementary reading of DeathAdder Fix's README at 96a32f331596fdfc8d9c52e07d2f8302177e19d8 finds a commit date of November 19, 2026 at 07:38:05 Beijing time, predating this window. It is implementation background, not code newly written on December 6. The document describes IOKit access to a 90-byte HID feature report using the Synapse/OpenRazer protocol, transaction ID 0x1f, commands 02/8c to read and 02/0c to write button actions, and XOR of bytes 2–87 for the CRC. Changes are written to both onboard profiles and read back, not merely intercepted as operating-system events. The README suggests Windows Synapse can leave an action disabled as 00 while supplying software behavior; that does not establish the cause for every mouse of this model.

The project specifies Swift 5.9+ and macOS 13+, a CLI and local web UI, shortcut assignments without remapping the primary left/right buttons, and settings reportedly retained across reboots and computers. Only DeathAdder Essential USB 1532:0098 is documented as tested; other Razer models may use different button and transaction IDs. The app is ad-hoc signed, not notarized, and requires Input Monitoring permission; those are not security certification. The README explicitly says its demo GIF renders the real UI against a fake mouse, not a hardware experiment recording. Only posts and documentation were read here: implementation review, unit tests, app installation, mouse access and persistence checks were not performed. Repair remains an author/project report. REA is unmentioned; discovery of the protocol from scratch or support for all Razer devices is not claimed.

Sealed candidate: 0 likes, 7 views, 0 reposts, 0 replies. The 90-byte protocol, two profiles and readback are project documentation, not executed here; the demo GIF explicitly uses a fake device.

## Sources

- [AK Nahin's Claude/DeathAdder Essential button-repair report, December 6, 2026 at 07:52:58 Beijing time](https://x.com/i/status/2129363431887360127)
- [Supplementary pinned README, committed November 19, 2026 at 07:38:05 Beijing time: protocol, single-model limit and fake-device demo disclosure](https://github.com/aknahin/mac-razer-deathadder-essential-fix/blob/96a32f331596fdfc8d9c52e07d2f8302177e19d8/README.md)

[中文](../aknahin-deathadder-essential-claude-onboard-button-fix.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
