# Antigravity Turbo: studying Gemini client differences and bridging background tasks through native accessibility

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-15
Stage: Related project

At 16:07:45 Beijing time on December 15, 2026, Keep_Liu (@Keep_Liu) shares an Antigravity Turbo article. The retrieved full text identifies keepliu28/antigravity-turbo, reportedly rebuilt from hejingzhouai/geminidock to delegate long-log analysis, research and other Antigravity work to the official Gemini desktop client rather than proxying a private model API. AI-assisted installation and task delegation are explicit uses, but AI participation in interface research itself is unestablished. REA is unknown; retained as a related interface-research project.

The author reports AXUIElement on macOS and a rewritten C# UIAutomation helper on Windows. Inspecting Windows Electron v1.27.4 reportedly revealed local-folder capability with account-dependent rollout, motivating W1-Local file access versus W1-Bridge result delivery into result.md. Automatic triage, dispatch_async/collect/stats and multiple task slots are described. The article mentions both four and six slots, so no single concurrency limit is inferred. Two Mac tasks reportedly took 73.84 and 38.86 seconds, totaled 112.7 seconds and saved roughly 8,816 tokens. These are author measurements without raw logs, not total wall-clock latency or proof of doubled quota.

System-csc Windows compilation, dual-platform CI, backup/uninstallation and never touching cookies/tokens are author claims; source, CI and configuration were not separately audited. Accessibility automation does not establish immunity from bans, platform authorization or absence of data leakage. The article's categorical safety assurance is not adopted. Only the post and article were read; no repository cloned, helper installed/run, desktop authorized or account accessed.

Sealed candidate: 0 likes, 217 views, 0 reposts, 0 replies. Six rebuild areas and MIT licensing are author descriptions; repository not audited.

## Sources

- [Keep_Liu's Antigravity Turbo article entry, December 15, 2026 at 16:07:45 Beijing time](https://x.com/i/status/2132749440645496954)
- [Full article reporting Windows client differences and background-task measurements](https://x.com/i/article/2132747487119065088)

[中文](../antigravity-turbo-gemini-ui-automation-bridge.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
