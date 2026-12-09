# Game Release Guard: AI skills and local MCP audit reverse-engineering exposure across five engines

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-09
Stage: Related project

At 07:10:43 Beijing time on December 9, 2026, a Japanese candidate introduces BoBopig's Game Release Guard, grg v0.8.2, and five-engine testing. Supplementary discovery identifies huangzhuzhu75-bit/game-release-guard. The README was read at commit 80398463b27e01c1f01057d9a1f31f3a9de42673, dated December 8, 2026 at 20:12:46 UTC. That document calls itself v0.8.5, separately from the candidate's v0.8.2; newer features are not retroactively presented as tested in the older version.

The project audits pre-release exposure for Unity 6, Unreal 5, Godot 4, Cocos Creator and GameMaker. AI skills guide Claude Code, Codex and other assistants through engine-specific symbols, source maps, packages and leaked keys, with local CLI/offline stdio MCP planning, hardening and verification. The pinned document lists a 7–8MB native tool and 14 MCP tools: twelve read-only and two double-confirmed write tools. Cloud AI data handling still needs separate review; a skill is not a permission sandbox. Included as a specific AI-assisted release-package exposure and defense workflow, not an AI reversing-success score across all five engines.

The README reports an original Unity 6 build unpacked in 2.83 milliseconds and one-click tooling blocked after hardening, adding 15.7KB/0.17% to global-metadata.dat and 65KB/0.21% to GameAssembly.dll. For Cocos 3.8.8 it reports 895 source files recovered in 398.67 milliseconds before .map removal neutralized that automatic recovery. For Godot 4.7.2 it reports 177 renamed symbols, fourteen encrypted PCK packs and 23/23 tampered packs blocked. These are project table results. This collection did not read all individual acceptance records or rerun them; resistance to every unpacker or dedicated human reversing is not established.

The document explicitly limits GameMaker 2024.14.4.222 to read-only scanning of a real .yyp project and synthetic data.win VM/YYC checks. Live IDE compilation needs authentication and there is no local automated encryptor. UE5 Pak/IoStore configuration, rollback and fail-closed checks are automated tests; actual engine packaging/encryption remains NOT_VERIFIED. Security boundaries distinguish configuration, build artifacts and runtime behavior; RECORDED_PASS is not independent acceptance, and client-side unbreakability is not guaranteed. Default local/no-upload descriptions also have an explicitly authorized Steam DRM EXE-upload exception. No tool binary, game target or dependencies were downloaded, and no engine, key or agent configuration was operated. Only pinned documentation was read. Status is related-project.

December 9, 2026 sealed candidate: 1 like, 125 views, 0 reposts, 1 reply. The candidate says v0.8.2 while the pinned document says v0.8.5.
Five engines describes coverage, not verified real builds across all five. Project timings, overhead and 23/23 were not independently rerun.

## Sources

- [Candidate: BoBopig's grg v0.8.2 and five-engine testing introduction, December 9, 2026 at 07:10:43 Beijing time](https://x.com/i/status/2130439964546445511)
- [Pinned README: v0.8.5 AI skills/MCP, measured-results table and security boundaries, committed December 8, 2026 at 20:12:46 UTC](https://github.com/huangzhuzhu75-bit/game-release-guard/blob/80398463b27e01c1f01057d9a1f31f3a9de42673/README.md)

[中文](../game-release-guard-ai-five-engine-exposure-audit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
