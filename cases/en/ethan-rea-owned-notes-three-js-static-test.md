# Testing REA on three owned JS files: correct imports, 140 unknowns and an Electron misclassification

Category: Applications and clients · REA
Record date: 2026-12-03
Stage: Analysis test

At 19:21:56 Beijing time on December 3, 2026, Ethan (@Ethan_zhh) reports giving REA three self-written JavaScript files to check whether its static graph explains a known notes webpage, rather than treating a map of unknown commercial software as ground truth. He reports completion in 4.4 seconds, correct resolution of four imports from main to search/store, searchNotes located at search.js lines 1–10, and recovery of the storage key owned-notes-v1.

Limitations are concrete: 140 unknowns remain; filtering and sorting have line references but no semantic explanation; a 250ms debounce is null at the semantic layer; and an ordinary webpage is labeled electron-main. He asks whether this is an evidence ledger or a code-navigation map, rather than equating correct module relationships with recovered functionality. A supplementary reply in the same thread at 19:23:54 asks readers to check graph.edges imports/exposes, count unknowns separately and remember that a static graph does not prove runtime execution, restricting use to owned or authorized software. That reply is supporting evidence, not another candidate. The three source files, REA version, complete output and timing environment were not obtained; screenshots were not individually verified. 4.4 seconds is not a cross-project performance conclusion. No sample was run here.

Sealed candidate: 0 likes, 32 views, 0 reposts, 2 replies. Thread retrieval confirms authorship without refreshing engagement.

## Sources

- [Ethan's REA test on a three-JS notes webpage, December 3, 2026 at 19:21:56 Beijing time](https://x.com/i/status/2128449653242822855)
- [Supplementary same-thread static-graph and authorization caveats, December 3, 2026 at 19:23:54 Beijing time; not another candidate](https://x.com/i/status/2128450146182869283)

[中文](../ethan-rea-owned-notes-three-js-static-test.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
