# archcore: a reported Rust Archlord 64-bit server emulator with Ghidra research and Claude-coauthored commits

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-21
Stage: In progress

At 22:07:18 Beijing time on December 21, 2026, an English post introduces archcore, a from-scratch Rust/MariaDB server emulator for the 64-bit Archlord Episode 8 client. It says the protocol was rebuilt by investigating the client binary with Ghidra and recent commits are coauthored by Claude Opus 5.5. Coauthor attribution is evidence claimed for AI participation, not proof that AI recovered the entire protocol.

Reported working features against the real client include a handshake, login, character creation across all ten classes, 567 NPCs and shops. It also describes a built-in client simulator and the companion Rust archbot module for autonomous server-side playerbots. Handshaking is recorded only as interoperability scope, without cryptanalytic or cracking methods; NPC counts do not establish acceptance of every behavior.

The introduction states GPL-3.0 licensing and requires an owned 64-bit client, but provides no repository URL, pinned commit, logs, combat/persistence coverage or concurrency data. Commit attribution and licensing were not checked, no client obtained or server run, and bots not validated. These remain the presenter's reports, not independent reproduction. REA is unmentioned.

## Sources

- [Introduction to archcore's Archlord protocol rebuild, Claude attribution and real-client interoperability, December 21, 2026 at 22:07:18 Beijing time](https://x.com/i/status/2135014251035287906)

[中文](../archcore-archlord64-ghidra-claude-server-emulator.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
