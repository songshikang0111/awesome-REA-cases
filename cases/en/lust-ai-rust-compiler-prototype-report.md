# Lust: an AI-assisted compiler prototype in a discussion of Rust toolchain forks

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

At 08:57:19 Beijing time on December 15, 2026, 美国攻略 (灯塔国, @dengtaguo) relays an article listing Lust among five AI-assisted Rust compiler prototypes targeting Rust compilation behavior. AI involvement is attributed by the article, not evidence of unattended completion or a named model. Collective shortcomings of the five prototypes are not assigned individually.

Supplementary reading checks the opening and benchmark explanations of t3dotgg/lust-lang's README at f7cb290bd8b23bc3a713938e5666a4de131dda95, committed October 18, 2026 at 08:12:10 Beijing time, before this window and used only as background. It experiments with a Rust subset, a warm daemon and dropping LLVM in development builds to shorten check/build loops. Accepted programs are required to be valid Rust 1.99/edition 2024 with rustc-equivalent output; unsupported programs should be rejected. This is a design requirement, not proof for all inputs.

For a modified ts-rust v0.7.0, the README's October 17 census reports 18 check targets and 11 built bins, with matching Cargo-built behavior on 540 fixture runs, seven integration-test bins, 12 tool runs and 683 unit tests. It also discloses rewrites of dependencies and async usage. Most crates.io libraries still cannot compile: async, unsafe and ordinary procedural macros are absent, with only 18 dependency adapters. This is not a general Rust replacement. The document identifies warm single-function edits as favorable samples and cold checking as only about 2.5 times faster. Generated programs run slower than rustc debug builds; reduced compilation latency is not faster program execution.

This review checks documentation purpose, dates and selected result explanations, not reproduced project comparisons, complete code or installed dependencies. The other four independent compilers remain separate without transferring features or results. Retained as in progress; REA is unmentioned.

Candidate: 2 likes, 528 views, 0 reposts, 3 replies. Supplementary feature/performance data is project-reported; warm edits, cold checks and generated-program speed are distinguished.

## Sources

- [美国攻略's retelling lists the Lust prototype, December 15, 2026 at 08:57:19 Beijing time](https://x.com/i/status/2132641117740933332)
- [Supplementary first-party Lust README, committed October 18, 2026 at 08:12:10 Beijing time, before this window](https://github.com/t3dotgg/lust-lang/blob/f7cb290bd8b23bc3a713938e5666a4de131dda95/README.md)

[中文](../lust-ai-rust-compiler-prototype-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
