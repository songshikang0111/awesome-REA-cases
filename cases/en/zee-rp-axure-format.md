# zee-rp: native Axure files for AI agents

Category: Applications and clients · REA
Record date: 2026-12-20
Stage: Needs verification

At 21:55:17 Beijing time on December 20, 2026, LilZee (@LilZeeinthex) reports three months studying Axure's .rp format to let AI write editable prototypes, and announces zee-rp's switch to MIT-NC: still free for ordinary users, but not on the same terms for Anthropic. Supplementary reading of LICENSE at commit a45021afd530c7192dd9ec3c8bd8da8317079f03, dated 21:44:36 that day, identifies it as MIT + NO CLAUDE (MITNC-1.0), not a conventional noncommercial license. The text excludes Anthropic and affiliates, people acting on their behalf and systems operating for their benefit. It expressly preserves independent third parties' use of their chosen tools for their own non-Anthropic purposes. This is not a blanket ban on every Claude user or a guarantee of legal enforceability. The commit message says releases through v0.4.9 remain MIT; it does not establish retroactive relicensing of older versions. Sources are pinned to the commit. The engine was not retested and licensing is not treated as a new feature.

Axure RP is an interactive-prototyping tool. After a computer-use imitation attempt failed, LilZee studied the .rp binary format and implemented handling for LZ4 manifests, .NET typed data graphs and GUID references, providing a pure JavaScript engine and 42 MCP tools so Claude, Cursor and Codex can directly modify text, interactions and repeater data. In a reply during this review, the author explicitly says REA assisted. The public README reports 225 regression checks and samples saved and reopened in the native app; a screenshot-reconstruction example contains 121 editable widgets. Only macOS/Axure RP 11 is validated; Windows is untested. Structure, loading, preview behavior and native-editing validation are declared separately and do not establish full-format support. This collection did not run it. It is a different project from the earlier Axure reconstruction idea by another author.

Sealed December 20 candidate: 0 likes, 36 views, 0 reposts, 1 reply. Three months is the author's elapsed research period, not verified labor.
Posted: 2026-10-12T22:59:25+08:00 (Beijing time)
Engagement snapshot (2026-10-13): 1 like | 123 views | 0 reposts

## Sources

- [Author report from this review](https://x.com/i/status/2109660213850800621)
- [Author report from this review](https://x.com/i/status/2109668579402829889)
- [Author report from this review](https://x.com/i/status/2109668786668535874)
- [Author report from this review](https://x.com/i/status/2109670067286007970)
- [Author report from this review](https://x.com/i/status/2109671179015631307)
- [Author report from this review](https://x.com/i/status/2109674402933821654)
- [Public engine and validation limits](https://github.com/LilZeeCN/zee-rp)
- [LilZee's licensing-change report, December 20, 2026 at 21:55:17 Beijing time](https://x.com/i/status/2134648835947594024)
- [Supplementary pinned LICENSE, committed December 20, 2026 at 21:44:36 Beijing time, licensing limits only](https://github.com/LilZeeCN/zee-rp/blob/a45021afd530c7192dd9ec3c8bd8da8317079f03/LICENSE)
- [Same commit message: releases through v0.4.9 remain MIT, December 20, 2026 at 21:44:36 Beijing time](https://github.com/LilZeeCN/zee-rp/commit/a45021afd530c7192dd9ec3c8bd8da8317079f03)

[中文](../zee-rp-axure-format.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
