# CleverGit: LLM-assisted Git rebuilding, then a three-model audit of benchmark equivalence

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-12
Stage: Analysis test

At 23:47:44 Beijing time on December 12, 2026, Robert Penner (@robertpenner) describes CleverGit as an LLM-assisted reimplementation of much of Git in the new CleverLang language. He says he checked its published source and benchmarks with Astra, Claude and Neon. Git is a version-control system; this investigation concerns whether an alternative preserves behavior and whether performance comparisons do equivalent work, not merely enthusiasm for a language.

Penner says the up-to-16.5-times-faster fsck checks pack checksums but skips ordinary-file content checks against object IDs that C Git performs. For gc --prune=now, advertised as up to 11.7 times faster on Linux and using 22.3 times less RAM on Chromium, it skips pruning unreachable packed objects, leaves 23,737 extra objects on Zed and omits the reachability bitmap rebuilt by C Git in all four runs. For archive, advertised as up to 8.9 times faster, it uses parallel chunks and a simpler gzip encoder while C Git defaults to a single stream; archive sizes and matching contents were not compared. These are the author's inspection conclusions. This collection did not read the target source or rerun the tests and does not present independently confirmed defects.

The author still credits 32,335 passing upstream Git tests and says the differences need not be intentional. Passing tests does not prove uncovered semantics or compatibility with all repositories. Supplementary retrieval of the same thread finds Max Kupriianov (@its_xlab) replying at 23:55:59: the report's .6 version also regressed on small operations, and testing across 400 GB and more than 2,000 real repositories is underway to catch shortcuts. This is ongoing reported work, not a completed fix. The reply is a supporting source, not another candidate. Lookup did not locate a reliably identified CleverGit repository; same-name GUI or coursework repositories are not used to infer features. No target or benchmark was executed, and test denominators, model revisions and conversations were not checked. REA use is unspecified.

Sealed candidate: 1 like, 55 views, 0 reposts, 1 reply. Retrieval confirms attribution without replacing the sealed engagement.
16.5×, 11.7×, 22.3×, 8.9× and 32,335 tests are numbers from the report under discussion, not measurements repeated by this collection.

## Sources

- [Candidate: Robert Penner's three-model source/benchmark audit, December 12, 2026 at 23:47:44 Beijing time](https://x.com/i/status/2131778036165165564)
- [Supplement: Max Kupriianov on .6 regressions and expanding tests to 400 GB of repositories, December 12, 2026 at 23:55:59 Beijing time](https://x.com/i/status/2131780108633743377)

[中文](../clevergit-llm-git-reimplementation-benchmark-audit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
