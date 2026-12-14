# aiskills before REA: analysis-overhead experiment on a 155-file Electron app

Category: Applications and clients · REA
Record date: 2026-12-14
Stage: Analysis test

In the December 14, 2026 candidate at 18:49:51 Beijing time, AbdullahBilal (@Abdullahbilal56) reports that pointing REA at an entire Electron app with a 120 KB minified bundle spent 11.21 seconds building an AST graph described as roughly 15.78 million tokens. Tokens are the author's graph-size description, not established API billing or actual model-context consumption, and are not converted into a cost claim.

The supplementary author thread at 18:49:50–56 identifies an unnamed 155-file Electron app. The author places aiskills re map before REA as an approximately 65 ms scout scanning IPC, sandbox, updater, process and endpoint clues. It reportedly creates an approximately 1,800-token map, caching unchanged files in about 30 ms. Only package.json, main.js, preload.js and flagged files then reach REA's source-path, skipping vendor.min.js while reportedly retaining IPC and boundary recovery.

The thread reports REA runtime falling from 11.21 to 2.21 seconds, about 5.1-fold, Evidence shrinking about 13.1-fold, peak RSS falling from 433.9 to 267.7 MB, about 38%, and aiskills alone at 87 MB. A pinned app sample, tool versions, repetitions, hardware configuration, raw logs and recovery accuracy are absent. Narrowed input does different work from whole-app analysis: equal-semantics speedup, absence of missed evidence and general effectiveness across Electron apps are not established.

The candidate and author thread were read. Tool short links, source and images were not examined; no analysis was run. All numbers use one author's experimental definitions. The thread supplements the original candidate rather than adding candidates. Retained as an analysis test.

## Sources

- [Candidate: 120 KB bundle and REA AST overhead, December 14, 2026 at 18:49:51 Beijing time](https://x.com/i/status/2132427846966763788)
- [Supplementary thread opener: 155 files, runtime and Evidence comparison, 18:49:50](https://x.com/i/status/2132427842705060298)
- [Supplementary thread: aiskills clue scanning and cache, 18:49:52](https://x.com/i/status/2132427850682605753)
- [Supplementary thread: narrower REA input and skipped vendor code, 18:49:53](https://x.com/i/status/2132427855036576072)
- [Supplementary thread: peak RSS comparison, 18:49:54](https://x.com/i/status/2132427858614133209)

[中文](../rea-aiskills-electron-prefilter-155file-experiment.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
