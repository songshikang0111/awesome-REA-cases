# UltimateVibeController: a report of raw MiraBox HID reversing to manage six Claude sessions with LCD keys

Category: Hardware and interoperability · REA use unconfirmed
Record date: 2026-12-07
Stage: Related project

At 19:01 Beijing time on December 7, 2026, the candidate introduces Kajamaz (DandanITman)'s UltimateVibeController. The single-purpose positioning of the $230 Codex Micro reportedly led him to a roughly $40 MiraBox/VSD N1 macro pad, USB ID 5548:1002, with 15 LCD keys, two buttons and a rotary dial. Rather than run its proprietary driver, he reportedly disassembled the transport library, investigated raw USB HID in Node.js and published an implementation. Included as a reverse-engineered interoperability project serving AI sessions. AI performing the reverse engineering is not established, and a Claude interface does not imply REA.

The post describes CONNECT before MOD: reversed ordering reportedly leaves brightness working but key events and display updates silent. The 15-key device addresses 18 LCD slots, with the last three serving the top status strip; dial frames always have 0x00 in byte 10. It also warns that a LOG opcode may write boot ROM. These are the reporter's protocol descriptions without captures or source inspection here, not flashing or wiring guidance.

Reportedly claude-deck-hook.mjs assigns six LCD keys to six Claude Code sessions, blue when running and yellow awaiting tool approval, plus Approve, Reject, push-to-talk voice and reasoning-effort dial controls. No repository URL, revision, demonstration attachment or six-session log was obtained. State synchronization, platform compatibility and approval safety are not confirmed; $40/$230 are post prices, not market quotes. No controller, driver or hardware was run here.

Sealed snapshot: 0 likes, 21 views, 0 reposts, 2 replies. Author identity follows the post's attribution; the exact repository is unconfirmed.

## Sources

- [Project report on UltimateVibeController and MiraBox HID, December 7, 2026 at 19:01 Beijing time](https://x.com/i/status/2129893936265400636)

[中文](../ultimate-vibe-controller-mirabox-claude-hid.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
