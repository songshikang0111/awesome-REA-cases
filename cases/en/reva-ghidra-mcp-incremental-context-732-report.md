# ReVa 7.3.2: a Ghidra MCP server for incremental AI exploration of decompiler output

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-01
Stage: Related project

At 11:19:03 Beijing time on December 1, 2026, Takashi Yoshikawa (@MalwareBibleJP) introduces the free ReVa 7.3.2 MCP server. It divides Ghidra decompilation into smaller fragments with namespaces and cross-references, letting AI progressively explore large binaries and firmware like a human investigator, aiming to reduce context degradation over long tasks. This is a concrete AI reversing-tool design, not a completed sample analysis or REA itself.

The post describes tolerance for inputs outside schemas, recoverable errors returned to the LLM and hints for subsequent exploration. GUI interaction and headless/CI modes are listed. Version 7.3.2 mainly migrates to MCP SDK 2.0 and updates dependencies, requiring Ghidra 12.0 or later, Java 25 for 12.2 onward and Java 21 for earlier versions. Version 8.0.0 is described as upcoming. These are the post's version claims, not installation tests here.

The post highlights exposure risks from PyGhidra script execution: localhost binding by default, with API-key authentication or disabled scripting recommended if exposed. Local binding is not a security audit. Only post attribution and text were checked; no corresponding pinned source, release or compatibility tests were obtained. Context improvements were not measured, and no sample or server was run. REA use is unconfirmed; included as a related project.

Sealed candidate: 0 likes, 294 views, 1 repost, 0 replies; no analysis-success rate or timing comparison.

## Sources

- [Takashi Yoshikawa introduces ReVa 7.3.2, compatibility and risks, December 1, 2026 at 11:19:03 Beijing time](https://x.com/i/status/2127603354817954267)

[中文](../reva-ghidra-mcp-incremental-context-732-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
