# Decepticon Reverser: REA/Ghidra evidence and a reported CLI stack with on-demand workloads

Category: Applications and clients · REA
Record date: 2026-12-14
Stage: Related project

At 01:28 Beijing time on October 18, 2026, @chaitanyamkj introduces Decepticon, describing REA/Ghidra integration in its Reverser, 16 specialists and 102/104 XBOW results. Earlier supplementary reading of BitterSecurity/Decepticon's README and reversing document confirms an authorized-scope security-investigation system, not an Adobe reconstruction tool. Main then corresponded to commit 0647e8bd24110960a8c8e3654a8a944647bee3d0, dated October 17 at 19:34 Beijing time. These pinned materials establish historical implementation boundaries, not automatically December behavior.

That document specifies REA 6.3.0 and Ghidra 12.1.4. For a binary already in the workspace, the Reverser checks status, discovers that session's tools and schemas and invokes selected tools. Before returning results, the gateway preserves original Evidence and an integrity manifest tied to the analyzed bytes. This does not replace Ghidra's decompiler or imply other providers are installed. Static results do not prove runtime paths executed or preserve user-edited Ghidra projects; unavailable workloads fall back to local radare2 and triage tools. The README publishes 102/104 overall and 7/8 hard XBOW scores, but these are project pentesting results, not arbitrary-target compromise rates or REA reversing accuracy. This collection did not rerun them.

A new introduction at 20:39:37 on December 8 describes a local engineering stack undergoing a Rust transition. Three-platform desktop applications remain planned; the actual local entry is a Docker Compose-launched CLI, with LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph and a sandbox as base services. BloodHound CE, Sliver C2 and REA/Ghidra specialist workloads start on demand. The writer describes red/blue-team and planning modes, resumable sessions, and says connecting Claude Code or Codex requires running local services before registering MCP and the matching skill. These are integration details, not evidence of a particular binary successfully recovered.

The new post especially warns that some documented shortcuts and slash commands exist only in unpublished main-branch changes. Merged source does not automatically update installed images. Documentation, main-branch existence and installed-image availability must not be conflated, nor is the desktop application presented as ready for double-click use. December source, releases and images were not rechecked here; current-state claims remain attributed to the writer rather than proved by October documents. Versions and architectures are kept separate. This collection started no agent, service, attack or target code and installed no dependencies.

Historical candidate: October 18, 2026, 01:28; pinned repository commit: October 17, 2026, 19:34 Beijing time.
Historical documentation specifies REA 6.3.0/Ghidra 12.1.4 and Evidence retention; static results do not establish runtime execution.
XBOW 102/104 overall and 7/8 hard are project pentesting results, not independently rerun or reversing-accuracy measurements.
December 8, 2026 new-candidate snapshot: 4 likes, 246 views, 0 reposts, 6 replies. CLI, Rust transition and desktop status are the writer's account, without image verification.
A new retelling at 04:00:10 Beijing time on December 14, 2026 qualifies cycle-four XBOW 102/104: Decepticon received descriptions and vulnerability tags, Strix descriptions only, and Shannon white-box access with hints removed. This is not an equal-conditions ranking. Per-challenge traces, Apache-2.0, 11,600 stars and chart values of 100 each for Strix/Shannon Lite, 90 for PentestGPT and about 85% for commercial XBOW are the writer's claims; current repository and traces were not checked here. Counts and percentages must not be conflated. The target is web CTF, not a live network or reversing accuracy. Listed examples are XSS in 14 challenges, command injection/default credentials in eight each and IDOR/template injection in seven each, not exhaustive outcomes or universal capability. The attack/defend/verify loop is still described as planned. Sealed candidate: 1 like, 108 views, 0 reposts, 3 replies.

## Sources

- [Historical window candidate: Decepticon and Reverser introduction](https://x.com/i/status/2111509697211806150)
- [Public repository and project benchmark account](https://github.com/BitterSecurity/Decepticon)
- [Historical pinned commit: REA integration and static-analysis boundaries](https://github.com/BitterSecurity/Decepticon/blob/0647e8bd24110960a8c8e3654a8a944647bee3d0/docs/features/rea-reversing.md)
- [New introduction: CLI stack, on-demand workloads and main/image boundaries, December 8, 2026 at 20:39:37 Beijing time](https://x.com/i/status/2130281141747982514)
- [New retelling: unequal XBOW hints and planned features, December 14, 2026 at 04:00:10 Beijing time](https://x.com/i/status/2132203950023827893)

[中文](../decepticon-reverser-rea-project.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
