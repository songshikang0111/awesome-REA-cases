# A Claude Code reversing-lab idea: layered tools, then SPEC, verification and retry

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-16
Stage: Related project

At 05:29:03 Beijing time on December 16, 2026, an English course-promotion post proposes a research lab combining Opus 5.5, Claude Code and free open-source reversing tools. Its static layer lists Ghidra, radare2, rizin, ImHex, ILSpy and dnSpyEx; AI bridges include GhidraMCP, ida-pro-mcp, binja MCP and x64dbg MCP; capa and binwalk handle triage. It also lists x64dbg, pwndbg, Frida and angr, plus mitmproxy, Wireshark, jadx and Apktool. The proposed use is for a coding agent to connect analysis stages, not for one model to replace all tools.

The proposed workflow moves from binary triage and decompilation to SPEC.md, then verification and retry. It claims any CTF binary can be made to explain itself. This entry retains the concrete layering and verification-loop idea without accepting universal effectiveness. The author calls it twenty repositories but supplies no pinned component versions, bridge configuration, CTF sample, SPEC content, actual calls or acceptance logs. Listing tools does not establish interoperability or support for the same model. The author identity and linked course were not verified. No components were installed, MCP connected or binaries executed here. REA is not mentioned.

## Sources

- [Claude Code layered reversing-lab and SPEC workflow proposal, December 16, 2026 at 05:29:03 Beijing time](https://x.com/i/status/2132951093437149544)

[中文](../claude-code-layered-reverse-engineering-lab-spec-workflow.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
