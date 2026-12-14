# syntec-plc-ladder: binary SYNTEC ladder programs become readable for offline AI-assisted maintenance

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-14
Stage: In progress

At 17:51:48 Beijing time on December 14, 2026, a candidate introduces panming's syntec-plc-ladder, an MCP for Claude Code, Claude Desktop, Cursor and other clients to read, modify and generate binary .lad ladder programs for SYNTEC CNC machines. The purpose is understanding series/parallel topology, explaining coil conditions and offline maintenance. AI consumes reversed-format tooling and skills; this does not establish autonomous model discovery of every format rule. REA is not mentioned.

The supplementary README at commit 29cde41d, dated November 4, 2026 at 14:59:38 Beijing time, predates this window and is not a new release. It describes editor-created samples, hex diffs and real-program regressions, cross-checked against decompiled MLCEdit.exe opcode tables and component classes. Conflicts are resolved against the official assembly and byte evidence. Thirteen MCP tools cover reading/writing, address lookup, comments, structural validation and per-load Boolean expressions through path enumeration. Rows that cannot be faithfully relaid out remain locked as raw bytes so untouched regions are preserved.

Docs list 11 public samples with 60 rungs: structural round-trip and self-checks both 60/60, matching geometry 58/60, including 51 byte-identical rungs. Adding two private 87 KB/99 KB machine programs yields 1,188 rungs: 1,187/1,187 structurally matching, with one bridge preserved unchanged; 1,188/1,188 self-checks, 778/1,188 geometry matches, including 751 byte-identical rungs. Unmodified whole-file preservation and geometric matches of regenerated rungs are different metrics. Neither 65% geometry means logic failure nor 100% structure means safety on every machine.

GitHub Actions run 41789184062 from November 4 was read: all four Windows/Ubuntu and Python 3.10/3.12 jobs succeeded, including MCP end-to-end and round-trip steps. Nothing was rerun, local raw validation text was not read and private machine programs were not obtained. Docs acknowledge bridges that can be explained but not necessarily generated, unknown tool-magazine/communications encodings and uncertain address permissions. validate does not replace opening saved files in the official editor for human review; production use also requires engineering and physical tests.

The project declares MIT while the .lad format belongs to SYNTEC. Two stars are only the candidate's contemporaneous report. Public docs and CI status were read, without installation, target-code execution or machine access. This is not a safety certification.

## Sources

- [Introduction to syntec-plc-ladder, December 14, 2026 at 17:51:48 Beijing time](https://x.com/i/status/2132413234586038329)
- [Supplementary pre-window pinned README, commit November 4, 2026 at 14:59:38 Beijing time](https://github.com/panming/syntec-plc-ladder/blob/29cde41df688055f11fb7b33a5db782b92c7e4d7/README.md)
- [Supplementary pre-window project CI: four platform/version jobs successful, November 4, 2026](https://github.com/panming/syntec-plc-ladder/actions/runs/41789184062)

[中文](../syntec-plc-ladder-mcp-binary-offline-maintenance.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
