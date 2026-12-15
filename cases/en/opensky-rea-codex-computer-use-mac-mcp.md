# OpenSky: REA studies Codex Computer Use interfaces for a Mac control layer that yields the keyboard

Category: Applications and clients · REA
Record date: 2026-12-15
Stage: In progress

At 01:14:13 Beijing time on December 15, 2026, Ihusan Adam (@ihusanadam00) says he used REA to investigate Codex Computer Use, then built OpenSky with GPT-6.3 Astra in persistent mode. He reports Cursor, Codex and T3 using his Mac together while he continued typing, and personally considers it better. The goal is shared Mac control for different MCP agents with fewer interruptions, not a new reasoning model. Better is the author's opinion, not a controlled benchmark.

The public name on GitHub account StoicEnso matches the author and project. Supplementary reading covers README and research notes at 3318dc3f524a0be303ec8a36352f60fb3176b80a, committed December 13, 2026 at 18:59:12 Beijing time, before the candidate. The research note itself is dated October 17. It records REA 6.5.0 static inspection of ChatGPT.app's ASAR and @oai/sky package, focusing on interfaces, wrappers, Mac client and native-pipe files. Many files were unselected; some integrity contradictions were recorded before continuing. No Hopper, Ghidra or IDA engine was present and native internals remain unknown: this is not full decompilation. The prototype began in Antigravity, and this older record does not establish the complete Astra workflow claimed in December.

Docs describe a local Swift layer for macOS 14+, MCP/CLI/JavaScript interfaces, Accessibility trees, screenshots and on-device OCR. A Chrome extension supports background-tab form entry and uploads. Auto borrows the desktop after two idle minutes and yields shared input when the user returns. Background control depends on application support; physical keyboard/mouse actions remain serialized. Multiple pointers do not make simultaneous use of one keyboard safe. The research note reports six early automated tests, 37 packaging assertions and nine real-window checks. These are October milestones, not tests rerun this window or proof of three-client concurrency.

README explicitly excludes a standalone autonomous agent, a driver-enforced spending cap, calls to OpenAI's private control service and guaranteed drop-in compatibility. macOS consent and host rules still apply; builds are ad-hoc signed. Local screenshots can be sent to a model provider by a connected agent. Public docs were read, but nothing was installed, authorized or used to control a desktop, and no tests were rerun. The candidate video was not watched. This is not independent reproduction or universal superiority over Codex.

Candidate snapshot: 3 likes, 66 views, 0 reposts, 1 reply. Concurrent use and superiority are author reports, not independently exercised.

## Sources

- [Ihusan Adam's REA/Astra and OpenSky report, December 15, 2026 at 01:14:13 Beijing time](https://x.com/i/status/2132524574159843488)
- [Supplementary pinned README, committed December 13, 2026 at 18:59:12 Beijing time, before the candidate](https://github.com/StoicEnso/opensky-computer-use/blob/3318dc3f524a0be303ec8a36352f60fb3176b80a/README.md)
- [Pinned investigation and verification note dated October 17, 2026: early interface research](https://github.com/StoicEnso/opensky-computer-use/blob/3318dc3f524a0be303ec8a36352f60fb3176b80a/artifacts/2026-10-17-opensky-research-and-verification-Codex.txt)

[中文](../opensky-rea-codex-computer-use-mac-mcp.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
