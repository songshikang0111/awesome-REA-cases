# ARTEX Arsenal Kit: reversing MCP presets and untrusted-artifact approval rules, not a security guarantee

Category: Applications and clients · REA
Record date: 2026-12-19
Stage: Related project

At 20:41:26 Beijing time on December 19, 2026, a candidate introduces JoasASantos's artex-arsenal-kit against the risk of security agents treating malicious intermediate artifacts from a target as executable material and being compromised themselves. It describes skills, reversing-tool connections and protection for an existing ARTEX installation, not a standalone agent. REA, IDA, Ghidra, Binary Ninja and Frida are among the MCP integration templates.

Supplementary reading pins README commit 413aab2, dated December 21, 2026 at 20:32:57 Beijing time, after the strict window and used only for later documentation clarification. It lists 29 skills, 29 custom tools, 12 MCP presets and six hardening rules, tested against ARTEX v0.7.2/9c5069c6 with Python 3.9+. MCP presets start disabled and underlying servers/tools must be supplied separately; the reversing playbook routes to REA, Ghidra and patch-diff. One MCP section heading still says ten while the list and overview say twelve. Copy counts are not integration tests performed here.

The candidate describes all six rules as preventing malicious artifacts from ever running. The pinned documentation is more limited: third-party code, cloning, package installation, remote content passed to shells and suspect artifacts mostly trigger approval requests; server-key or DSN access is denied. It explicitly says approval tripwires do not replace sandboxing, egress proxies and target gates. Installation is therefore not claimed to prevent compromise, and the candidate's cited honeypot numbers of 36 trials, 33 compromises and 27 seconds are not a retest of this kit. Its 168 stars and 56 forks are merely a relayed snapshot. The README was read, not the entire implementation; no tests were run, tools installed or credentials accessed. Only defensive isolation and reversing bridges in authorized environments are collected. REA is a documented preset, not evidence of a successful invocation.

Sealed candidate: 72 likes, 5,992 views, 13 reposts, 0 replies. Honeypot and repository popularity figures were not remeasured here; later documentation does not expand the candidate window.

## Sources

- [ARTEX Arsenal Kit reversing integrations and protection introduction, December 19, 2026 at 20:41:26 Beijing time](https://x.com/i/status/2134267866711273637)
- [Post-window supplementary pinned README, committed December 21, 2026 at 20:32:57 Beijing time; clarifies approval rather than absolute blocking](https://github.com/JoasASantos/artex-arsenal-kit/blob/413aab20d096f55ab07b0598690df4662326ab7a/README.md)

[中文](../artex-arsenal-kit-defensive-mcp-presets.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
