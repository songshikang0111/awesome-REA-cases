# Cherry MX 8.3 on Mac: Codex diagnoses a silent Fn key and maps right Ctrl to Apple's function key

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-14
Stage: Needs verification

At 23:25:35 Beijing time on December 14, 2026, Atang (@Atang2026) describes adapting a Cherry MX 8.3 mechanical keyboard to a MacBook. The goal was to retain its feel while obtaining Apple-style key combinations, such as Fn + Control + arrow keys for moving windows. The author says its dual-system modes did not suffice: Gemini suggested fixes that the author tried and reported back, including Karabiner-Elements, without solving the issue over two days. Buying a $150 Magic Keyboard was considered.

The author says Codex was authorized to run a local key-signal detector and found that pressing Fn alone sent no event to the Mac. The keyboard firmware handled Fn internally and sent signals only for combinations. The reported solution maps the rarely used right Ctrl to Apple's Fn and reconfigures function keys with Karabiner-Elements. The author credits Codex with the investigation, download, installation and configuration, and reports the desired experience. This is host-side adaptation based on observed input behavior, not keyboard-firmware reversing or flashing, nor a new independent event from the original Fn.

Retrieval confirms the author and post text. No detector, event log, Karabiner configuration, macOS version or exhaustive shortcut test was obtained. Two days describes the overall effort; $150 is an avoided purchase quote, not measured engineering cost or revenue. The account does not establish equivalence for every Cherry keyboard or Apple shortcut. No tool was run, system permission granted or hardware tested here. REA is not mentioned.

Candidate snapshot: 2 likes, 37 views, 0 reposts, 4 replies. A single author's machine report, not independently verified.

## Sources

- [Atang's Cherry MX 8.3 signal diagnosis and mapping report, December 14, 2026 at 23:25:35 Beijing time](https://x.com/i/status/2132497236043174362)

[中文](../atang-cherry-mx83-codex-mac-fn-signal-mapping.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
