# Theo's ts-rust compiler: a report of an Opus rewrite followed by eleven ineffective Astra optimization days

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-15
Stage: Needs verification

At 07:59:44 Beijing time on December 15, 2026, Marvin Tang (@MarvinTangAI) relays @theo's model-use feedback, including ts-rust, a Rust rewrite of TypeScript. The target is rebuilding an existing compiler's behavior and then optimizing it. This is distinct from the post's Outer Wilds level task and is not merged into Max Schwenk's oxc-project/tsrs merely because the target is similar.

The retelling says earlier OpenAI generations spent over $300,000 in token costs without getting it working; Opus then did so in under two weeks for about $20,000. During seven days of performance work, 6.2 Astra reportedly made no effective improvement, fixated on an incidental size request and made the compiler 56% slower. After being told to stop optimizing size and focus on speed, it reportedly spent four more days without effective results, eleven days total. These are the reporter's account of Theo's experience, not audited bills, controlled comparisons or proof of correctness for all inputs.

Supplementary retrieval finds two firsthand Theo posts before this window. At 19:07:37 Beijing time on October 7, 2026 he announces tsc-rs, also called ts-rust, covering the compiler, type checker and LSP. He says agents worked for five months, about $400,000 of Codex tokens got nowhere and about $20,000 of Opus got it working in two weeks, while he had not read the code. At 06:42:10 on September 29, he corrects his account: Opus did not continue Astra's work but created a new crate and rewrote it, reportedly making more progress in ten hours than Astra in two weeks. These older posts establish the project and earlier attribution. Costs and time remain author claims, not validation of December's 56% regression or eleven failed optimization days. The older $400,000 is not substituted for the candidate's over-$300,000 wording. A public GitHub directory lookup locates pingdotgg/ts-rust; repository contents were not read or executed.

The candidate supplies no pinned commit, conformance tests, input size, baseline time or execution environment. Getting it working is not full TypeScript compatibility, and 56% is not generalized model regression. The opening $25,000 monthly saving concerns a separate reverse-proxy task, not this compiler. Explanations invoking training effects are opinions. The reporter and original text were confirmed, but Theo's original letter was not obtained, the compiler was not run and benchmarks were not repeated. Retained as an unverified behavior-reconstruction and failed-optimization report; REA is unspecified.

Candidate: 0 likes, 172 views, 0 reposts, 0 replies. Costs, two weeks, eleven days and 56% are unaudited secondhand claims.

## Sources

- [Marvin Tang relays Theo's ts-rust costs, regression and failed optimization, December 15, 2026 at 07:59:44 Beijing time](https://x.com/i/status/2132626624008925390)
- [Supplementary before-window Theo announcement: tsc-rs/ts-rust and reported costs, October 7, 2026 at 19:07:37 Beijing time](https://x.com/i/status/2107789940482621795)
- [Supplementary before-window Theo correction: Opus rewrote in a new crate, September 29, 2026 at 06:42:10 Beijing time](https://x.com/i/status/2104703240680133115)

[中文](../theo-ts-rust-opus-astra-optimization-failure-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
