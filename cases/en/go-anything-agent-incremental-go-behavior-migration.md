# Go Anything: agents incrementally port to Go while recordings check original behavior

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-06
Stage: In progress

At 18:17:32 Beijing time on December 6, 2026, Ram Maheshwari (@rammcodes) introduces Go Anything: analyze existing code, identify bottlenecks, have AI rewrite functions in Go, compare against originals, run tests and benchmarks, and switch incrementally. The target is behavior-preserving application migration, not closed-source binary decompilation. The writer calls it experimental, links boracomet/go-anything at 18:17:33 in the thread and thanks Bora. These are supplementary sources, not additional candidates.

Supplementary reading covers the main README and STATUS pinned to 480f29035512c392365a939171adf1f260bcc5cc. The checked HEAD was committed December 5, 2026 at 13:42:26 UTC, before this window. The project credits itself as a Go port of Erkam Yaman's rust-anything and connects to agents including Claude Code and Codex. record captures returns, thrown errors and printed output; gate combines replay with formatting, static checks, tests and anti-hardcoding checks. Error types must match, but message text is not compared. Whole CLI/HTTP workflows can record exit codes, output, files and responses and gradually reduce fallback. Finite recordings are not proof of equivalence for all inputs.

The README lists 59 byte-identical Prettier files and 4.6% fallback; STATUS separates the corpora: 19 fallbacks among 413 replay cases (4.6%), versus zero fallback on the 59-file benchmark. It also reports 11,149 matching ESLint runs with 3.4% fallback and 58 identical Laravel API requests with zero fallback and the PHP entry point removed. These are separate project-reported examples, not retests here or universal success rates. The README still says no language meets its verified tier, while STATUS retains older wording that no production library has been ported, not fully synchronized with the later real-world table. Most importantly, STATUS explicitly says the one-command go workflow has only been tested with scripts standing in for an agent and has never run with a real coding agent. Interface support is not acceptance of autonomous migration.

The language list includes TS/JS, Python, Rust, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift, but profiling, automatic enabling and bridging have differing coverage. README limits in-place automatic enabling mainly to TS/JS and Python; the language list does not establish full support at every step. Recording executes the real original, without a sandbox by default. An earlier STATUS table says the Linux bubblewrap path has not run, but later text records one CI-only test refusing repository writes and connections to the local machine. This is treated as a limited CI report, not a production-isolation guarantee. Some installation channels are not yet published. No tool was installed, original run, demo built or test repeated here. REA is unmentioned; status remains in progress.

December 6 sealed candidate: 33 likes, 1,008 views, 4 reposts, 4 replies. Reading docs and commit metadata is not independent migration reproduction.

## Sources

- [Ram Maheshwari introduces Go Anything, December 6, 2026 at 18:17:32 Beijing time](https://x.com/i/status/2129520608933564474)
- [Supplementary author reply with repository, December 6, 2026 at 18:17:33 Beijing time](https://x.com/i/status/2129520612070834604)
- [Supplementary project README, mutable main read on December 6](https://github.com/boracomet/go-anything/blob/main/README.md)
- [Supplementary pinned STATUS: test scope, real-agent and sandbox limits; HEAD committed December 5, 2026 at 13:42:26 UTC](https://github.com/boracomet/go-anything/blob/480f29035512c392365a939171adf1f260bcc5cc/docs/STATUS.md)

[中文](../go-anything-agent-incremental-go-behavior-migration.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
