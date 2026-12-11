# Redis source becomes queryable architecture: raulk credits DeepSeek for AEL, with anchor checks distinct from test execution

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-11
Stage: Analysis test

At 06:02:15 Beijing time on December 11, 2026, raulk (@raulvk) releases the Agentic Engineering Language (AEL), citing a Redis AEL visualization reverse-engineered by DeepSeek Flash v4.1 as a concrete example. Redis is a C data-store system. Reverse engineering here means recovering queryable intent, architecture, behavior and reasoning from public source, not decompiling closed-source Redis or rewriting a database. The author says Rust, TypeScript and C are supported, with Go, Python and others planned.

In the supplementary same-day thread, the author describes AEL as an intermediate representation of intention, architecture and behavior and says evaluations are still being checked and polished. Public example-repository revision 0a42875fcb005b493c416cb77d7953a23bfdcc34 was additionally inspected: committed at 04:26:15 Beijing time on December 11, 2026, before the candidate post. The root README and Redis README were read and system.k sampled. These are supplementary documents, not additional candidates or results executed by this collection.

The Redis example pins upstream e88f6acb94c77c9a5b81f0b2a8bd132b2a5c3d3c. Docs report 469 entities, 26 internal components plus seven external libraries, 5,006/5,006 public-symbol coverage and 306/306 resolvable verifier anchors. Boundaries for append-only AOF logs, RDB snapshots, replication and I/O threads are linked to source so agents can read edit contracts before making changes. Zero errors, warnings and depth advisories are the project's expected check results, not a rerun here.

The docs explicitly say ael check resolves anchors and checks the lockfile without executing Redis's Tcl test suite. Vendored dependencies under deps are ignored, and the server.h umbrella header limits how internal forbidden-dependency rules are expressed. Symbol coverage therefore does not prove correct behavioral descriptions, passing upstream tests, formal correctness or equivalent reconstruction. DeepSeek attribution comes from the author's post; the specifications do not establish that the model independently produced every item. AEL was not installed, Redis was not fetched or executed, checks were not run and the interactive workbench was not viewed. REA is not mentioned; this remains an analysis-test record.

December 11, 2026 sealed candidate: 60 likes, 2,106 views, 6 reposts, 9 replies. Retrieval counts changed; sealed values are retained.
469 entities, 33 components, 5,006/5,006 symbols and 306/306 anchors are pinned-document claims, not rerun here or 306 executed tests passing.

## Sources

- [raulk reports AEL's release and DeepSeek Redis analysis, December 11, 2026 at 06:02:15 Beijing time](https://x.com/i/status/2131147509338632587)
- [Supplementary author thread: evaluations are still being polished, December 11, 2026 at 06:07:00 Beijing time](https://x.com/i/status/2131148704874746168)
- [Pinned example-repository root README, committed December 11, 2026 at 04:26:15 Beijing time](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/README.md)
- [Pinned Redis README: source bindings, coverage and non-execution caveats, same revision](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/redis/README.md)
- [Sampled Redis system.k: requirements, boundaries and verifier anchors, same revision](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/redis/.ael/system.k)

[中文](../raulk-ael-redis-deepseek-architecture-visualization.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
