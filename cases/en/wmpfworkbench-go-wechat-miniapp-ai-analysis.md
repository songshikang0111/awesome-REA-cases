# WMPFWorkbench-go: expose WeChat mini-app launching, debugging and code research to agents

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-01
Stage: Related project

At 20:09:16 Beijing time on December 1, 2026, 娜美知识库 (@fhwofjow51260) introduces WMPFWorkbench-go, describing mini-app launching outside the WeChat client and AI access to traffic, reconstructed code and wxapkg exports. The concrete goal is a workbench joining otherwise separate entry discovery, runtime observation and code acquisition, not an AI rewrite of WeChat from scratch.

A name search located yiyihuohuo/WMPFWorkbench-go. Supplementary README reading was associated with its latest documentation commit, 5b005685e8647e427b41afbf96bd4a21f6687f5e, dated 2026-12-01T03:44:13Z before the candidate window. Docs describe a custom WMPF host with GUI and MCP access. Agents can read runtime scripts through CDP, observe requests and exceptions, or reconstruct existing wxapkg files offline. The project reports hidden-window screencasting and concurrent-bridge acceptance tests; none were run here, and documentation does not establish compatibility with every mini-app.

Windows x64 only: independent launching and debugging require the complete WMPF Runtime 5.10.7300.414. Search or reconstruction working without it does not establish successful launching. Direct-launch envelopes are issued by Tencent's Yingyongbao service, not generated from server keys by this project. Search, export and bridge-based launching of unlisted targets depend on online services, package availability and a usable bridge. README sections differ on export coverage and tool counts; no claim of exporting every package is adopted. Reconstructed runtime output is not the official original project; workers, plugins and media support remain compatibility-dependent. Only public docs were read: no sign-in, ticket access, runtime download, build or execution. Research only owned or explicitly authorized targets. REA is unmentioned.

Sealed candidate: 6 likes, 1,455 views, 3 reposts, 1 reply. Features and acceptance results are attributed to project docs, not independently reproduced.

## Sources

- [娜美知识库 introduction, December 1, 2026 at 20:09:16 Beijing time](https://x.com/i/status/2127736786864771205)
- [Supplementary pinned README, committed 2026-12-01T03:44:13Z before the window](https://github.com/yiyihuohuo/WMPFWorkbench-go/blob/5b005685e8647e427b41afbf96bd4a21f6687f5e/README.md)

[中文](../wmpfworkbench-go-wechat-miniapp-ai-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
