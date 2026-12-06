# Why dartc exists: shiweidu's AI-assisted compiler rebuild to shrink Dart-to-Node modules

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-06
Stage: In progress

At 20:44:50 Beijing time on December 6, 2026, shiweidu (@shiweidu) explains dartc's engineering motivation. While building napi to compile Dart into Node modules, an addition example reached 6.2 MiB. The author first optimized the official compiler, claiming the modified Dart SDK could tree-shake the C++ runtime and dart:io, then considered a separate compiler for napi. The initial prototype is described as pure vibe coding, followed by dartc to optimize more Dart programs.

The author says architecture, judgment and AI corrections remain human responsibilities, with every AI-written line reviewed and many small commits. Calling the process 50% vibe, or 100% if all AI-written code counts, explains the author's distinction rather than an auditable contribution ratio. Reported effort is two months by the author and three prototype weeks by the author's wife, with several thousand dollars in credits not precisely counted. Prioritizing object image output in the first release is tied to personal business needs. These are not standard development costs, independent reproduction or proof of compatibility with all Dart programs.

Although the post occurs in a community dispute, inclusion concerns investigation and pruning of an existing compiler and an AI-assisted alternative implementation, not adjudication of that dispute. No source, compile comparison, final module size, test suite or equivalence proof was read. Prototype success and tree-shaking capability remain author reports; REA is unmentioned. This collection built or ran nothing.

Sealed candidate: 11 likes, 633 views, 1 repost, 2 replies. Two months, three weeks and several thousand dollars are author-attributed, not precise billing.

## Sources

- [shiweidu explains napi, SDK pruning and AI collaboration on dartc, December 6, 2026 at 20:44:50 Beijing time](https://x.com/i/status/2129557678435475793)

[中文](../shiweidu-dartc-ai-compiler-napi-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
