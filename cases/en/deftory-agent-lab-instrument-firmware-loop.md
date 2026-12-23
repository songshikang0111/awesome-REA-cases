# deftory's instrument box: from agent instrument access to a reported Codex/ESP32 PWM correction loop

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-18
Stage: Related project

At 19:30:28 Beijing time on December 13, 2026, Omar Hernández (@ohernandezdev) relays @ichirowo's sighting of a deftory box at Shenzhen Maker Faire: connect Claude Code, Codex or Cursor to an existing oscilloscope, PSU and J-Link so AI measures a board, changes firmware, flashes and measures again. It is an AI hardware/firmware investigation loop, not demonstrated full reversing of a named board.

The post says voltage/current-limit changes await user approval, with a $349 preorder and March 2027 shipping. Earlier retrieval confirmed the reteller and complete wording, but official product pages, protocols, model coverage, firmware logs, hardware isolation and approval implementation were not checked. Safety promises are not validated protection and shipping is not completed.

A new candidate at 02:05:49 on December 18 replies to @framesag and credits @deftoryhq. It says the demonstrator deliberately flashed incorrect firmware onto an ESP32, then asked Codex for a specific PWM signal. Codex reportedly measured the actual pin output, corrected the code, reflashed the board and checked again with the oscilloscope. This turns general instrument access into a concrete measurement-feedback scenario with an injected known error, but remains a retelling, not recovery of source from unknown firmware. The board model, PWM frequency or duty cycle, original waveforms, before/after firmware, execution records and acceptance tolerance are absent. Signal compliance, full autonomy and safety are not confirmed.

The original demonstration linked by the new post was not obtained. No device was accessed, firmware flashed or agent installed/run, and the test was not independently repeated. Implementation identity with Jan's personal lab is unestablished, so the cases are not merged. REA use is unspecified and status remains related-project.

December 18 sealed candidate: 0 likes, 48 views, 0 reposts, 1 reply. The feedback loop is a retelling; waveforms and execution logs were not obtained.

## Sources

- [Omar Hernández relays the deftory instrument box, December 13, 2026 at 19:30:28 Beijing time](https://x.com/i/status/2132075678665232668)
- [Retelling of Codex correcting ESP32 PWM and rechecking with an oscilloscope, December 18, 2026 at 02:05:49 Beijing time](https://x.com/i/status/2133624723129225338)

[中文](../deftory-agent-lab-instrument-firmware-loop.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
