# Reverse API Engineer: generating typed API clients from browser traffic

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-21
Stage: In progress

At 05:41:19 Beijing time on December 21, 2026, Laban (@lunkertw) introduces kalil0321/reverse-api-engineer, describing a Python tool that turns websites into typed API clients for Claude Code, Codex, Cursor and OpenCode, with 256 stars gained that day. This is a reported engagement figure, not a GitHub historical count measured here. The goal is extracting interfaces from actual website network interactions to reduce manual traffic inspection and client wrapping.

The README at pinned commit 3a4443a404ac90fe197e6cfadc04840a462d7c4c, committed December 25, 2026 at 05:03:43 Beijing time, was read as post-window documentation, not proof that every feature existed on December 21. It describes human-driven or agent-driven browsing followed by model-generated clients in multiple languages. HAR-backed captures can be regenerated, but the default chrome-mcp path saves no HAR and cannot be regenerated with engineer. The README also describes a desktop Airbnb demonstration returning 18 New York stays; only the text was read, without watching the video or calling the website.

Permissions and privacy matter. The docs say manual recordings hold cookies and tokens from the visited window; ordinary agent browsing can reuse signed-in sessions, and the Codex backend runs without its sandbox or approval prompts by default. Optional sandboxing has SDK/platform restrictions and does not hold a generated client when the user later runs it. Optional isolated generation sends value-reduced structure only to a local model and does not execute its output, but currently refuses capture and resumption. Names in URL paths or JSON keys can still survive as structure. These are documented design claims, not a security audit.

The README identifies MIT and Python 3.11+, neither permission to copy arbitrary site data or bypass access controls nor recovery of server source. No dependencies were installed, capture browser opened, credentials accessed, generated client run or demonstration repeated. REA is not mentioned. Retained as an in-progress project with these limits.

Shared sealed candidate: 2 likes, 235 views, 0 reposts, 2 replies. The 256-star daily increase is the presenter's report only.
The pinned documentation postdates the candidate window. The 18 stays are a project demonstration claim, not a test here or a general interface-compatibility guarantee.
A new introduction at 10:51:27 Beijing time on December 21, 2026 reports 6,466 stars, MIT and 10 languages, listing manual/agent/engineer, chrome-mcp/auto/agent-browser, RAE Desktop and clients including Hermes. These are that day's presenter claims. The December 25 pinned README cannot establish that every feature was available on December 21, or compatibility with any website. Sealed candidate: 0 likes, 44 views, 0 reposts, 0 replies.

## Sources

- [Laban introduces reverse-api-engineer and reports a 256-star increase, December 21, 2026 at 05:41:19 Beijing time](https://x.com/i/status/2134766117893873757)
- [Post-window pinned README: capture paths, generation modes, credentials and isolation limits, committed December 25, 2026 at 05:03:43 Beijing time](https://github.com/kalil0321/reverse-api-engineer/blob/3a4443a404ac90fe197e6cfadc04840a462d7c4c/README.md)
- [New candidate: Reverse API Engineer modes, languages and a reported 6,466 stars, December 21, 2026 at 10:51:27 Beijing time](https://x.com/i/status/2134844165498278316)

[中文](../reverse-api-engineer-browser-traffic-typed-client.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
