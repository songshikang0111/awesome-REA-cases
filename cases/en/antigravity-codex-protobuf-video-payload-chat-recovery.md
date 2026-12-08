# An Antigravity chat freezes: author credits Codex with Protobuf parsing and video-payload removal to recover text

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-08
Stage: Needs verification

At 18:55:39 Beijing time on December 8, 2026, an author reports that Antigravity froze an entire old conversation after analyzing five screen recordings, with even /compact failing. They say investigation found raw MP4 bytes embedded directly in SQLite and duplicated in subsequent snapshots, leaving one record near 300 MB. The target is studying stored conversation formats and removing blocking payloads to recover existing text, not breaking a model or modifying a remote service.

The author credits Codex with parsing Protobuf and explicitly says video payloads were removed in an isolated copy, successfully restoring text exchanges. Five recordings and nearly 300 MB are this author's case-specific figures, not proof that every version behaves this way. Restored text does not mean recovery of videos, all session state or an intact original database.

No database schema, Protobuf definitions, repair script, revision, before/after comparison or reproducible sample is supplied, and attribution and attachment contents are unavailable. This collection did not access user conversations or execute a repair, and does not confirm the failure mechanism or recovery completeness. Included as an unverified case with a clear target, format-analysis operation and author-reported result.

December 8, 2026 snapshot: 2 likes, 29 views, 0 reposts, 1 reply. Five recordings, a record near 300 MB and recovery are author claims.

## Sources

- [Author reports Codex recovering an Antigravity text conversation, December 8, 2026 at 18:55:39 Beijing time](https://x.com/i/status/2130254976568197340)

[中文](../antigravity-codex-protobuf-video-payload-chat-recovery.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
