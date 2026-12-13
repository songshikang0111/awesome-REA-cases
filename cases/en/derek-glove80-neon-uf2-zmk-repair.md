# Glove80 disconnects: Derek credits Neon with UF2 firmware diagnosis and a keymap patch

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 12:49:32 Beijing time on December 13, 2026, Derek (@Derekc000) reports a Glove80 keyboard dying over USB after approximately 71 seconds and dropping Bluetooth every 35.8 seconds. He says he gave AI terminal access to examine macOS kernel/BLE logs, perform bootloader A/B tests and reverse raw UF2 dumps, finding mismatched 2024 ZMK builds. It then reportedly flashed v26.09 and binary-patched his keymap. A final neon tag identifies the AI, without a full product/model version.

This is firmware diagnosis and modification for a specific keyboard communication fault. The 71- and 35.8-second figures describe failures, not repair duration or A/B sample statistics. A build mismatch does not independently establish the disconnection's root cause. The post gives no continuous post-repair runtime, reboot checks, firmware versions for both keyboard halves or recovery results, so permanent repair is not inferred.

Original-post retrieval confirms attribution and text, but no logs, UF2 files, patch, tests or code were obtained. No keyboard was accessed, flashed or retested. Actions and results remain the author's report; REA use is unspecified.

Sealed snapshot: 1 like, 6 views, 0 reposts, 0 replies; no reach inference is made.

## Sources

- [Derek's Glove80/Neon firmware diagnosis report, December 13, 2026 at 12:49:32 Beijing time](https://x.com/i/status/2131974781818085584)

[中文](../derek-glove80-neon-uf2-zmk-repair.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
