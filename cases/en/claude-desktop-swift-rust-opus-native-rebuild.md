# Rebuilding Claude Code's desktop app: a directed Opus team writes Swift UI and a Rust daemon around the official CLI

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-06
Stage: Needs verification

At 10:41:04 Beijing time on December 6, 2026, a poster says they reverse-engineered the Claude Code desktop app and rebuilt it natively for Mac: Swift UI above a Rust daemon, with the official Claude CLI doing the actual model work. Subscription, settings, skills, hooks, MCP servers and history reportedly carry over. The original app's 71 agent tools are served under the same names and the same sessions appear in both apps. The goal is retaining the existing CLI ecosystem while improving desktop performance, not replacing the model or claiming an official client.

The author reports a 76 MB disk footprint instead of 712 MB, instant opening, 120 Hz scrolling through thousands of messages, idle agents sleeping at 0 MB and waking on the next message, and continued daemon work after window closure. Search over their 3,600 past sessions totaling 15 GB reportedly takes 15 ms rather than an approximately 33-second scan, supports words, code fragments and embedding-based meaning, and covers other coding-agent sessions. Agents get the same search to retrieve details dropped by compaction. Hardware, warm/cold caches, indexing costs, memory-accounting scope and matched conditions are absent. In particular, 0 MB is not evidence that the entire daemon or system consumes no memory.

The implementation is described as 19,000 Rust lines and 40,000 Swift lines written by an Opus 5.5 agent team under human direction. Project name, public repository, tool-mapping tests, CLI version, migration checks and performance logs are absent; line counts are not an independent code audit. This records a concrete compatibility-rebuild and search-design account, not complete official-behavior equivalence, security validation or universal performance. This collection accessed no private sessions, ran no client and reproduced no benchmark. REA is unmentioned.

December 6 sealed candidate: 5 likes, 152 views, 0 reposts, 2 replies. The 71 tools, footprints, 120 Hz, 0 MB and 15 ms are author reports without matched-condition tests here.

## Sources

- [Author's Swift/Rust Claude Code desktop rebuild and Opus-team account, December 6, 2026 at 10:41:04 Beijing time](https://x.com/i/status/2129405734328959451)

[中文](../claude-desktop-swift-rust-opus-native-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
