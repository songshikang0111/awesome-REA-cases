# ReaCut: an independent editor informed by Jianying research

Category: Applications and clients · REA
Record date: 2026-12-02
Stage: In progress

Previously, @zoozoo_ai said they were reverse-engineering Jianying with REA, invited contributors and linked Xiangyu-CAS/rea-capcut. This is separate from Mehal's existing CapCut editor. On October 15, repository research and validation documents from October 13 were checked: the author used REA 6.4.0 to inspect macOS Jianying 11.0.12922, passively observe new-project creation and timelines with self-made assets, and distinguish component/string presence from actual behavior. The initial opaque draft cannot directly establish format support. The independent implementation uses its own project format and FFmpeg exports; commercial assets, original binaries and a complete native call graph are not presented as recovered results. Validation records report 293 passes and one skip for missing libx265, plus actual installed-package exports of videos with Chinese text and mixed audio and plugin-protocol tests in an isolated environment. The user confirmed Codex sidebar visibility, but complete host workflows, cross-platform support and initial CI failure retain limitations. Version 0.5.0 is an Apple Silicon preview package with only local ad-hoc signing and no notarization. This collection only read project records; author acceptance is not independent reproduction or all-green cross-platform CI.

At 16:32 and 16:41 Beijing time on October 16, two candidate replies from the same @zoozoo_ai account add that the editor itself is the smaller problem: licensed assets and AI APIs are the bottleneck and the workload remains large. This is a specific account of project gaps, not acceptance of a new release. Both replies use the same short link, so no separate case is created, and restored commercial-asset permissions or cloud AI services are not inferred.

At 19:30:37 Beijing time on December 2, 2026, the same author, ZOOZOO (@zoozoo_ai), again explicitly describes ReaCut as an open-source CapCut alternative built with REA. The author says Mac users can sign in with ChatGPT, ask a Codex agent to trim clips or add editable subtitles, and run TTS locally. Supplementary static reading covered the complete README at commit 6efefab2565b98c0ae122bc667257b3aa46e4896, originally dated December 1 at 17:42:58 Beijing time, before the candidate window. This supplies project descriptions, not new testing.

That README lists Apple Silicon Mac v0.9.0 and Windows x64 v0.9.1 preview packages: the Windows installer is unsigned and macOS may show a security prompt. The old v0.5.0 platform scope is not the scope of every current version. The docs distinguish ChatGPT sign-in/Codex editing inside the Mac app from the right-hand sidebar in a local Codex chat in ChatGPT desktop. The sidebar requires ReaCut 0.9.1 or newer; Mac v0.9.0 download users must follow the guide to build a newer app. Offline Whisper subtitles first require a downloaded, configured model, while TTS uses built-in macOS voices or voices downloaded through System Settings; not all AI operations are offline. Current-source music recommendation/preview support does not establish availability in downloaded previews. Only documentation was read: nothing was downloaded, built, signed into or export-tested. New features remain author/project descriptions without a new test count and do not resolve historical host, CI, asset-rights or full-equivalence limits.

Earlier candidate is a work-in-progress invitation; October 13 documents are retrospective supporting evidence, not newly completed results in this window.
Two same-account replies on 2026-10-16 confirm asset and AI API gaps; not independent acceptance or acquisition of commercial resources.
December 2 sealed candidate: 0 likes, 15 views, 0 reposts, 1 reply. The December 1 pinned README is earlier documentation; features and signing were not retested.

## Sources

- [Author's contribution invitation this review](https://x.com/i/status/2110633692834222460)
- [Project source](https://github.com/Xiangyu-CAS/rea-capcut)
- [October 13 research boundaries (additional source)](https://github.com/Xiangyu-CAS/rea-capcut/blob/main/docs/research/REA_FINDINGS.md)
- [October 13 project-validation records (additional source)](https://github.com/Xiangyu-CAS/rea-capcut/blob/main/docs/VALIDATION.md)
- [October 16 author reply: assets and AI APIs are bottlenecks](https://x.com/i/status/2111012473893703892)
- [October 16 author reiterates missing licensed assets and AI APIs](https://x.com/i/status/2111014760024314365)
- [ZOOZOO adds Mac sign-in, Codex editing and local TTS, December 2, 2026 at 19:30:37 Beijing time](https://x.com/i/status/2128089448437227580)
- [Supplementary pinned README, committed December 1, 2026 at 17:42:58 Beijing time: preview versions and sidebar limits, before the window](https://github.com/Xiangyu-CAS/rea-capcut/blob/6efefab2565b98c0ae122bc667257b3aa46e4896/README.md)

[中文](../reacut-jianying-open-editor.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
