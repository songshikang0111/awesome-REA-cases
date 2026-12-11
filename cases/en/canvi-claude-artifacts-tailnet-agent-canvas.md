# Canvi: bringing a Claude-artifacts-style collaborative canvas to a tailnet and any agent

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-12
Stage: In progress

A tool roundup posted at 00:30:01 Beijing time on December 12, 2026 says 0xSero reverse-engineered Claude artifacts to make that agent-generated-page and human-feedback workflow available to any agent. The target is bringing interactive outputs and session feedback to a private Tailscale network, not recovering Claude weights or server source. It describes agents publishing pages or reports with one command, people editing and commenting in a browser, and comments returning to the publishing agent session. AI involvement is in the artifact/feedback workflow; the model, tools and method used for the reversing itself are unspecified.

Supplementary reading of sybil-solutions/canvi's public README is pinned to d60390e5ec738a1cc60ec40be32b0fd74fb921e4, committed at 09:14:20 Beijing time on December 11, 2026, before the candidate and used only for project context. The docs describe one Go binary, one data folder and Tailscale identity as login, HTML pages plus five editor kinds: design, slides, doc, sheet and whiteboard. Published versions can be reopened or restored. CLI and skill interfaces are not tied to a model or harness. Deployment requires a tailnet with MagicDNS and HTTPS certificates; installation writes agent rules and starts services, none of which was performed here.

The docs also report four attacking agent sessions in December 2026 finding 31 issues, with 26 fixed and five retained as design limits. They describe 60 end-to-end tests using the actual server, CLI and Chromium, replacing only the t3 command with a stub. These are project claims: execution records were not checked and tests were not rerun, nor are they Claude-artifacts behavior-equivalence tests. Sandboxing, identity isolation and signed comments are documented designs, not a security certification by this collection.

Status remains in progress. Pinned documentation was read, but no code was run, dependencies installed, tailnet joined or comments sent to agents. Reversing notes, original-target comparisons and an any-agent compatibility matrix were not obtained. The roundup's backup, GDPR and human-review tools are not all treated as reversing projects merely because they share a post. REA use is unspecified.

Sealed December 12, 2026 candidate: 9 likes, 1,273 views, 3 reposts, 2 replies. These apply to the entire five-tool roundup, not Canvi alone.

## Sources

- [Candidate roundup: credits 0xSero with reversing Claude artifacts and introduces Canvi, December 12, 2026 at 00:30:01 Beijing time](https://x.com/i/status/2131426285612052704)
- [Before-window project README pinned to a December 11, 2026 09:14:20 Beijing-time commit: functions and reported security tests](https://github.com/sybil-solutions/canvi/blob/d60390e5ec738a1cc60ec40be32b0fd74fb921e4/README.md)

[中文](../canvi-claude-artifacts-tailnet-agent-canvas.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
