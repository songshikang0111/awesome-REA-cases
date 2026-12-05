# ScreenBench: an author reports REA tracing keypress-to-database behavior across three JS files in 24 seconds

Category: Applications and clients · REA
Record date: 2026-12-05
Stage: Analysis test

At 13:13:36 Beijing time on December 5, 2026, an author reports pointing an agent advertised as reversing anything at an application they had never read and tracing one feature from keypress to database in 24 seconds. A reply at 13:16:16 identifies morluto/rea, ScreenBench files src/mcp.js, server.js and project.js, and analyze-javascript-application. The two candidates describe one analysis test, not two reproductions.

The method reply separates 36 seconds for npx rea-agents setup from 24 seconds of analysis, reporting 13,247 AST nodes, zero parse failures, $0 and no signup. AST means abstract syntax tree. Node count and parsing success describe the claimed static-processing scale, not accurate call tracing, an actual database write, whole-application coverage or a successful rebuild. The author explicitly says no Ghidra/IDA, only JS static analysis. Installing the CLI does not install binary engines; binary analysis requires the user's own engine.

The main post's 489k stars is a promotional snapshot, not capability verification. The candidates supply no verifiable author identity, pinned repository commit, full command output, traced feature name, call graph, runtime trace or database comparison. Timings and scope remain author reports, not a claim that every app takes 24 seconds or that every workflow is cost-free. No installation command, REA or target code was executed here and nothing was independently reproduced.

Sealed main post: 0 likes, 12 views, 0 reposts, 1 reply. Method reply: 1 like, 3 views, 0 reposts, 0 replies. The 36-second and 24-second figures are author reports, not measurements here.

## Sources

- [Main post: a 24-second keypress-to-database feature trace, December 5, 2026 at 13:13:36 Beijing time](https://x.com/i/status/2129081732276408514)
- [Method reply: REA, three JS files and AST statistics, December 5, 2026 at 13:16:16 Beijing time](https://x.com/i/status/2129082404795277657)

[中文](../screenbench-rea-javascript-keypress-database-trace.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
