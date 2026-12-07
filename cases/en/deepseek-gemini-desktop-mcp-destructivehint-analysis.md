# Gemini desktop's repeated MCP prompts: an author credits DeepSeek with separating sandbox access from tool declarations

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-07
Stage: Needs verification

At 19:57:57 Beijing time on December 7, 2026, the author reports previously building X-Studio and Pi Agent MCP servers to use Gemini desktop app quota, yet still needing to click Allow even with Full Access enabled. They say DeepSeek scanned the app binary with strings and located destructiveHint within tens of seconds: file access controls the process sandbox, while tool declarations separately affect confirmation cards. This is the author's explanation, not this collection's binary-analysis finding. No app revision, platform, string context or call trace is supplied, so the behavior is not generalized to every client.

The author then removed the two specialized servers in favor of a generic terminal run interface declared non-destructive. The post uses both destructiveHint and the Python-style destructive_hint=False; these are preserved as distinct forms, not universal SDK syntax. After reportedly removing prompts, Gemini added jobs that wait 12 seconds by default, at most 18, before moving into the background, addressing an approximately 25-second client timeout claimed by the author. Logs and completion markers go into a readable directory, with basic dangerous-command regex checks and persistent audit logs. These are feature reports without server source, revisions, execution logs or before/after approval traces; nothing was executed here.

A generic terminal can modify and delete data. Labeling it non-destructive does not remove that capability. Regex checks can miss commands, and persistent logs support retrospective auditing rather than prevent dangerous actions. This is not recommended as a safe approval-free workflow: tool capabilities should be declared accurately and appropriate user authorization retained. The model revision and REA use are unmentioned. The sealed material lacks author attribution; no identity is inferred.

Sealed snapshot: 0 likes, 12 views, 0 reposts, 0 replies. Tens of seconds and the 12/18/approximately 25-second figures are author reports, not timings here or universal timeout contracts.

## Sources

- [Author reports DeepSeek investigating Gemini desktop MCP confirmations, December 7, 2026 at 19:57:57 Beijing time](https://x.com/i/status/2129908268227289379)

[中文](../deepseek-gemini-desktop-mcp-destructivehint-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
