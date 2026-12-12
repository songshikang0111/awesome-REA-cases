# Goodreads internal endpoints through MCP: Samarth lets agents read and change personal shelves, ratings and reviews

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 00:14:37 Beijing time on December 13, 2026, Samarth (@awesamarth_) says he reverse-engineered Goodreads internal endpoints after its API closed on December 8, 2020. He presents @awesamarth/goodreads-mcp for users and agents to read and change shelves, ratings and reviews, with a Claude MCP registration command. The closure date is the author's background statement, not separately checked history. The concrete goal is reading-record interoperability. An AI client is clearly the consumer; the command does not establish Claude performing the reversing itself, nor is REA confirmed.

Supplementary reading covers the README and changes at public commit 976b0a34c14d7046796aa3ee67365719a412c36a, dated December 12, 2026 at 03:42:26 Beijing time, before this window and used only as background. Documentation lists book, ISBN, author, review and similar-book queries alongside personal-library reads and writes. It requires Node 22+ and a Chromium-family browser, saving a session after initial browser login. This is an unofficial personal-account tool, not restoration of an officially authorized public API. No session or account was accessed.

The docs explicitly say reading dates can be set but not cleared; rating a book moves it to read; removing a book from any of the three main shelves removes it from the library. Optional REST/HTTP MCP defaults to local port 7310; setting an access token makes it listen on all interfaces, not proof of safe public deployment. The commit fixes session handling through Node redirects and notes empty GraphQL responses above 20 items per page. These are inspected source changes, not runtime findings. No package was installed, browser or server started, Goodreads called, reading record changed, or functionality or session lifetime independently reproduced.

Sealed candidate: 10 likes, 350 views, 1 repost, 2 replies. Later engagement does not replace it.
AI involvement is explicit at the MCP-consumer end; models and methods during reversing are unspecified. Docs and commits are not independent functional verification.

## Sources

- [Samarth's internal-endpoint and Claude MCP report, December 13, 2026 at 00:14:37 Beijing time](https://x.com/i/status/2131784800688386066)
- [Supplementary pinned README: personal accounts, tools and write limitations; committed December 12, 2026 at 03:42:26 Beijing time, before the window](https://github.com/awesamarth/goodreads-mcp/blob/976b0a34c14d7046796aa3ee67365719a412c36a/README.md)
- [Supplementary pinned commit: Node redirects and GraphQL pagination fixes, December 12, 2026 at 03:42:26 Beijing time](https://github.com/awesamarth/goodreads-mcp/commit/976b0a34c14d7046796aa3ee67365719a412c36a)

[中文](../awesamarth-goodreads-internal-endpoints-mcp.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
