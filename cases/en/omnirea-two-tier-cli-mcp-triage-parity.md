# OmniREA's two tiers: CLI triage first, REA and differential checks on demand

Category: Applications and clients · REA
Record date: 2026-12-10
Stage: Analysis test

At 19:33:49 Beijing time on December 10, 2026, YASH (@yashh2313) reports OmniREA. Connecting a 213-tool reversing MCP server reportedly sent 3.39MB of JSON for tools/list alone, prompting a zero-MCP CLI triage tier and escalation to an isolated --permission VM plus REA MCP only for harder work. The aim is to avoid consuming substantial context before inspecting target bytes without mistaking simple string searches for full behavior recovery.

The complete README was read at yashh1323/omnirea revision 930ea9f17c8e23c846aad57f9b73a874184a60ad, committed December 10 at 19:21:15 Beijing time. It precedes the candidate post within the same window and is supplementary project evidence, not another candidate or independent experiment. Tier 1 describes format headers, entropy and chunked window searches returning files, byte offsets and context. Tier 2 connects rea-agents 6.7.0 with 213 tools or 7.0.0 with 274 tools on demand, alongside ReAgent-style checks, Unicorn workflows and 16 REAP domain playbooks. The docs credit REA, ReAgent, REA-Prompts and leanrea rather than claiming every component as original.

The project describes Windows 11, Ryzen 7 7435HS and Node 22.23.2 comparisons with REA 6.7.0. tools/list is 3,550,285 bytes; input schemas alone are separately 856,979 bytes. Approximately 887,571/214,245 tokens are estimates using bytes divided by four, not actual tokenization or model consumption. For JS sample-app, REA cold startup plus AST analysis is 15,633.3ms and warm RPC 5,296.4ms, against OmniREA triage at 70.2ms with 3,228 output bytes versus a 940,831-byte AST graph. Information returned and task scope differ: this is not equally accurate decompilation made 222.7 times faster. In the cmd.exe PE comparison, REA's warm RPC at 30.2ms is actually below OmniREA's cold 66.5ms triage. Three fresh MCP sessions, five cold-process averages and separate microbenchmarks are distinct reported conditions.

The verifier describes ten static heuristics plus a 200-vector node:vm differential check with --reference, counting both sides as 400 VM checks. Missing references and native binaries should be marked SKIPPED. The post mentions permission-isolated VMs and the docs say zero-permission, but node:vm and finite tests are not established safe sandboxing, all-input semantic equivalence or formal proof. Only the README was read: implementation and permission boundaries were not audited, benchmarks were not run, setup was not installed and client settings were untouched. The 70ms timing, 400 checks and payload reductions remain author/project reports.

Sealed snapshot: 0 likes, 8 views, 0 reposts, 1 reply. Initialization wire payload, input schemas, estimated tokens and analysis output are different measurements; none was rerun.

## Sources

- [YASH reports OmniREA's two-tier architecture and initialization cost, December 10, 2026 at 19:33:49 Beijing time](https://x.com/i/status/2130989358421623177)
- [Supplementary pinned README, committed December 10, 2026 at 19:21:15 Beijing time: benchmark conditions and capability limits](https://github.com/yashh1323/omnirea/blob/930ea9f17c8e23c846aad57f9b73a874184a60ad/README.md)

[中文](../omnirea-two-tier-cli-mcp-triage-parity.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
