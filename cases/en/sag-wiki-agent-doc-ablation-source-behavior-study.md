# SAG-Wiki source behavior and agent ablation: zhangsheng reports replacing prose contracts with static checks

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-10
Stage: Analysis test

At 12:51:45 Beijing time on December 10, 2026, zhangsheng (@zhangsheng5w) reports inspecting SAG-Wiki commit b6e87641 and having coding agents analyze and modify retrieval and HTTP behavior in isolated worktrees. The goal is to understand the real cost and interface security of embedding-free retrieval, then test whether extensive natural-language development documentation helps agents maintain implementation contracts. This is open-source behavior research, not closed-binary decompilation.

According to the author, SQLite FTS5 uses content='', storing paths, hashes, byte offsets and derived statistics and reading original files after a hit. Fast mode uses local FTS5 and C reranking; deep mode calls a Jev decision model, defaulting to Zev-1 for zero-to-two-hop expansion. Zero model cost during indexing therefore does not imply inference-free queries. The author also alleges that Linux defaults expose an anonymous HTTP workspace on all interfaces, that Host checks are insufficient and that exported configuration retains a plaintext secret. These are the post's static-audit claims: the original commit and live exposure were not checked, and current-version exploitability is not established.

The author counts 51 agent/contributor/CLI documents and skills totaling 444,969 bytes and identifies stale module paths, feature descriptions and CLI options. A purportedly preregistered ablation locks rules with SHA-256: A retains roughly 445KB, B only 3.2KB of domain constraints, and C a 449-byte AGENTS.md plus static checks. Code and gates are reportedly identical across nine worktrees, three per group. Tasks cover MCP/HTTP hop overrides, cache-key isolation, closing anonymous exposure and extracting an evidence-limit constant. Twelve deterministic probes and blinded patch scoring are reported.

The post says A's 32 docs were opened 0/96 times across three runs. C changed six core files, produced a 13.2KB patch and took a median 762 seconds, scoring the full 6.0 automated-probe points; A produced 47.1KB and took 1,320 seconds, reported as 3.57 times the patch size and 73.2% longer. Median blind scores were 9.75 for A and 9.25 for both B and C, a 0.50 difference below the preset 2.0 retention threshold. The author attributes A's extra points to additional tests and encodes shared failures—loopback validation, duplicate max_hops mutation and missing tests—as static AST/Git Diff checks, claiming sub-100-millisecond detection and elimination of 99.90% of documentation. These remain the author's experimental measures, not proof that all documentation is useless or that the gates miss nothing.

The complete post was read and attribution retrieved. Preregistration, nine traces, probes, scoring rubric, patches and scanner were not obtained; the referenced source was not inspected and the experiment was not run. Agent models, randomization and judge independence are unconfirmed; 'double blind' does not mean outside reproduction. This collection accessed no workspace, configuration or credentials and does not independently confirm security findings or causal explanations. REA is not mentioned.

Sealed snapshot: 2 likes, 408 views, 0 reposts, 2 replies. b6e87641 is the author's version identifier, not a verified full commit hash; costs, scores and timings were not measured here.

## Sources

- [zhangsheng's SAG-Wiki source audit and nine-agent documentation ablation, December 10, 2026 at 12:51:45 Beijing time](https://x.com/i/status/2130888176508051838)

[中文](../sag-wiki-agent-doc-ablation-source-behavior-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
