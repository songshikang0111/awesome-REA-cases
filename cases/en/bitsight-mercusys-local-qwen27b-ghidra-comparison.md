# Mercusys firmware comparison: a Bitsight Opus/local-Qwen retelling where confident RCE claims are not validation

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-18
Stage: Needs verification

At 20:01:34 Beijing time on December 18, 2026, a Spanish post relays a Bitsight comparison using Claude Opus 5 and local Qwen3.8-27B on the same Mercusys router firmware, with Ghidra decompilation. Mercusys is a TP-Link brand. The target is cloud-versus-laptop investigation of a real firmware vulnerability and the human validation burden, not general chat quality. Both reportedly find the same unauthenticated stack overflow permitting root remote execution. No router model, firmware version or vulnerability identifier is supplied.

The retelling says Opus needed one prompt, 38 minutes and $27.14 to investigate and construct an exploit. Four-bit Qwen on an M4 Pro with 48 GB memory reportedly needed four prompts and 11.5 hours, with no per-token charge and no firmware leaving the laptop. The latter claims describe the writer's local setup, not this collection's privacy audit or measurement of total cost. The failure is important: the local model delivered 530 lines labeled confirmed RCE that did not work. Only after being directed back to assembly measurements did it determine a 560-byte offset. No exploitation instructions are provided here; identifying a flaw, measuring an offset and successfully executing code are distinct outcomes.

The sealed author field is empty. No original Bitsight report link, prompt record, code or hardware validation is supplied. All timing, cost and outcome figures remain attributed to this secondary account, including Opus exploit success, which was not independently checked. No firmware was downloaded, target executed or model rerun here. REA is not mentioned.

Sealed snapshot: 0 likes, 38 views, 0 reposts, 0 replies. The 38-minute/11.5-hour figures are not an independently measured benchmark under equal prompting conditions.

## Sources

- [Spanish retelling of Bitsight's two-model Mercusys firmware comparison, December 18, 2026 at 20:01:34 Beijing time](https://x.com/i/status/2133895445038371214)

[中文](../bitsight-mercusys-local-qwen27b-ghidra-comparison.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
