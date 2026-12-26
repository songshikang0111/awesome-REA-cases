# emu-mcp: a reported project exposing CPU-emulation state and an IDA bridge to AI

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-21
Stage: Related project

At 20:49:46 Beijing time on December 21, 2026, a Chinese post introduces emu-mcp: CPU-emulation sessions for Cursor, Claude, Windsurf and Codex, intended to let agents read registers, memory and execution traces rather than only disassembly. It reports a December 19 repository creation, MIT licensing, approximately 35 stars and v0.2.0, built on Unicorn, Capstone and LIEF, supporting x86, x64, ARM, ARM64 and MIPS, with shellcode and PE/ELF/Mach-O inputs.

The introduction lists Windows environment/API stubs, an IDA Pro 9.x plugin, a local HTTP bridge, memory inspection, Tenet .trace export and IDB-comment writeback, plus native-dependency and MCP-handshake diagnostics. These are recorded as advertised tool interfaces. No unpacking, decryption or protection-evasion procedure is provided, and correct execution of arbitrary targets is not inferred.

No named analysis sample, model-task log, pinned source or validation output is supplied. The repository short link was not expanded, dependencies not installed, emulation not run and IDA not connected. Version, licensing and stars remain the commentator's reports. REA is unmentioned; status is related-project.

## Sources

- [Introduction to emu-mcp multi-architecture emulation and its IDA bridge, December 21, 2026 at 20:49:46 Beijing time](https://x.com/i/status/2134994736704635047)

[中文](../emu-mcp-unicorn-ida-agent-emulation-workbench.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
