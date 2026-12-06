# ZCode Link: AI-assisted local-data research brings desktop tasks to an Android console

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-06
Stage: In progress

At 23:59:14 Beijing time on December 6, 2026, vgcil7 (@vgcil7) introduces csjad/zcode-mobile, an Android console initially built with AI to check ZCode tasks away from the computer. It exposes tasks, reasoning, tool calls and todos and accepts instructions. The author contrasts it with official cloud relay, coarse Bot summaries and remote desktop, without changing ZCode executables or bypassing authorization. No AI model or REA use is named.

Supplementary reading covers README pinned to 4ab2060f3b0970b5f1e509c0edb32519bdba38bc, committed December 6 at 23:15:16 Beijing time, before the candidate and used as project background. A Python-standard-library bridge queries session/message/part/todo read-only and pushes incremental updates through SSE; UDP discovery and six-digit pairing support LAN connections. Android is a native shell plus WebView, not an entirely native-widget rewrite. Screenshots explicitly use fictional demo data and do not establish live-task operation.

Read-only applies to session task data, not the entire bridge: scheduler management writes automations and automation_runs in another SQLite database, with backups and transactions. Model selection changes default configuration; per-request selection temporarily changes it and restores it after 15 seconds. Docs report checking scheduler SQL claim conditions but explicitly not triggering an actual immediate run. The CLI cannot append in place, so it creates a continuation task with recent dialogue and todos: by default up to 80 text fragments and 6,000 characters, not lossless continuation of the entire session.

Limitations include a powered-on computer with ZCode running, the same subnet or separately arranged Tailscale/tunneling, a 20-schedule cap, no replacement for desktop permission approval and filename-only attachments. The Android badge and post say 8.0+, while the limitations section says 7.0+; the minimum version is unchecked. The post claims every unauthenticated endpoint returns 401, but README lists public health and pairing-info endpoints; disabling pairing permits anyone on the subnet to pair. This is not established universal authentication or inherently safe LAN access.

This collection read only the post and README. It accessed no local ZCode data, credentials or configuration and installed no APK, started no bridge, ran no target self-tests and triggered no tasks. Features, AI contribution and security remain project-attributed; status is in progress.

Sealed candidate: 0 likes, 3 views, 0 reposts, 0 replies. Open documentation and demo screenshots are not independent hardware validation.

## Sources

- [vgcil7's AI-assisted ZCode mobile-console introduction, December 6, 2026 at 23:59:14 Beijing time](https://x.com/i/status/2129606600940003777)
- [Supplementary pinned README, committed December 6, 2026 at 23:15:16 Beijing time: architecture, demo screenshots and untested immediate execution](https://github.com/csjad/zcode-mobile/blob/4ab2060f3b0970b5f1e509c0edb32519bdba38bc/README.md)

[中文](../zcode-link-ai-sqlite-android-console.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
