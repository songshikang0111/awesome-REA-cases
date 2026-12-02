# ida-ttd: a Claude-written IDA time-travel plugin for value origins and unpacked code

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-02
Stage: Needs verification

At 12:24:03 Beijing time on December 2, 2026, Takashi Yoshikawa (@MalwareBibleJP) introduces HullaBrian's ida-ttd, intended to bring execution recordings into IDA Pro for forward/backward stepping, value-origin tracing and finding unpacked code. Retrieval confirms attribution. Supplementary static reading covers the complete README at commit 700617c376219f407876e66b5570d98a54ccf856, originally dated 2026-11-30T02:52:23Z, before this window and used only as supporting project evidence.

The README explicitly says Claude wrote project code, with testing limited to the maintainer's own use cases and possible issues remaining. It requires Windows x64 and IDA Pro 9.5, reading Microsoft TTD .run and the TTD-Club Sogen fork's .sogttd recordings without the original binary; Microsoft recordings additionally need the TTD runtime. Features include bidirectional navigation, thread/module timelines, pattern-based queries for every function call with decoded arguments and return values, address-range read/write/execute queries, register-value origins, syscalls/handles/memory maps, strings/buffers and self-modifying code, resolved indirect calls, executed-code highlighting and a Python API.

Examples find a buffer's writer, enumerate CreateFileW calls and locate unpacked code through colored executable memory outside loaded modules. Sogen recordings can also fork at a chosen point after register or memory changes, record onward and compare runs; this is not promised for Microsoft recordings. Linux support is future work, not implemented support. Licensing is Apache-2.0 OR GPL-2.0-only, with the Sogen backend GPL-2.0-only.

This is a concrete AI-assisted reverse-engineering-tool development project, not evidence Claude autonomously analyzed a particular malware sample. No plugin, target or recording was run here. Capabilities and test scope remain project statements, not guaranteed compatibility with every recording or IDA release. REA is unmentioned.

Sealed candidate: 1 like, 526 views, 1 repost, 0 replies. Author testing is not independent reproduction.

## Sources

- [Takashi Yoshikawa on ida-ttd and Claude attribution, December 2, 2026 at 12:24:03 Beijing time](https://x.com/i/status/2127982100016210375)
- [Supplementary pinned README: Claude disclosure, usage and limits; commit November 30, 2026 at 02:52:23Z, before the window](https://github.com/HullaBrian/ida-ttd/blob/700617c376219f407876e66b5570d98a54ccf856/README.md)

[中文](../ida-ttd-claude-time-travel-debugger-plugin.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
