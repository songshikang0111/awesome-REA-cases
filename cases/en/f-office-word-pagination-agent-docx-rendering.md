# F-Office: a Rust/Wasm Word-pagination rebuild with agent editing and DOCX render checks

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-05
Stage: Related project

At 19:21:31 Beijing time on December 5, 2026, Goge (@niandwo) introduces f-office as a Rust black-box reconstruction of Word pagination, floating pictures and nested tables, with compatifont metrics and agent editing/render checks. The target is preserving DOCX line and page breaks outside Windows, not merely extracting text. Pixel-level recreation, no Microsoft code and 1:1 glyph widths are the post's claims, not a clean-room or equivalence certification here.

Supplementary reading covers osolmaz/f-office's README at 9777c1f687a7d51fc073e33b2a068fc79b56e1a9, committed December 5, 2026 at 05:27:38 UTC, before the window. It defines an early 0.x Rust layout, rendering and editing engine targeting word-win DOCX. Documented features include reading stable paragraph/table addresses, atomic edit lists, identifying affected pages, PNG/PDF rendering and cropped diffs, with CLI, MCP, skills and JavaScript/Wasm paths. The CLI bundles metric-compatible open fonts; the library requires caller-supplied fonts. Those distributions are not conflated.

The pinned roadmap marks charts, comments/tracked changes and East Asian layout incomplete; XLSX and PPTX are future plans. Full Office or universal Chinese-document compatibility is not established. A Fidelity Check compares with Word, with user approval required before uploads. No document was uploaded, nothing installed, run or tested, and no comparison corpus reviewed here. The README supports an agent-workflow design but does not establish how AI assisted black-box reversing. Classification is therefore unknown/related-project, without equating an AI interface to autonomous AI completion.

The older anonymous Word/Rust course claim provides no shared team or project identity, so a common product target is insufficient for merging. This retains the named project and pinned documentation; test coverage and layout fidelity remain unmeasured here.

Sealed December 5, 2026 candidate: 3 likes, 149 views, 0 reposts, 6 replies. Later retrieval showed 69 likes, 7,633 views, 10 reposts and 20 replies; that is a post-window observation, not within-window engagement.

## Sources

- [Goge's f-office and Word-layout reconstruction introduction, December 5, 2026 at 19:21:31 Beijing time](https://x.com/i/status/2129174321851412983)
- [Pre-window pinned README: agent interfaces, fonts, 0.x status and incomplete features; committed December 5, 2026 at 05:27:38 UTC](https://github.com/osolmaz/f-office/blob/9777c1f687a7d51fc073e33b2a068fc79b56e1a9/README.md)

[中文](../f-office-word-pagination-agent-docx-rendering.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
