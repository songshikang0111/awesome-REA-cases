# A Go mongosh replacement: mlsx credits Gemini with rebuilding the client and adding SQL-to-MongoDB

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 18:34:36 Beijing time on December 13, 2026, mlsx (@01mlsx) says AI revisions turned his mongosh replacement into a 17 MB single binary with millisecond startup, a SQL engine supporting CTEs, subqueries, UNNEST and UPSERT, and a live browser SQL-to-MongoDB playground. The goal is rebuilding a MongoDB interactive client's core features and extending query access, not recovering official source.

Supplementary reading of his December 12 main post at 18:35:18, outside this window, identifies Go and Gemini: with spare Gemini quota, he says he matched official core features, then added SQL queries and create/update/delete support, validating against production MongoDB and supporting versions 4.0–8.0. This is context for AI/language attribution and project history, not another candidate. Production validation is an author claim without a version matrix, tests, JavaScript-shell compatibility or failures.

Retrieval confirmed attribution. Project/playground short links and source were not reviewed; no tool was installed or database connected. Seventeen MB is reported artifact size; millisecond startup lacks a timing setup. Neither full mongosh equivalence, all-version guarantees nor an independent performance comparison is established. REA use is unspecified.

## Sources

- [mlsx updates the 17 MB client and playground, December 13, 2026 at 18:34:36 Beijing time](https://x.com/i/status/2132061618339279332)
- [Pre-window background: Go/Gemini and claimed production tests, December 12, 2026 at 18:35:18 Beijing time](https://x.com/i/status/2131699406768599137)

[中文](../mlsx-ai-mongosh-replacement-sql-mongodb.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
