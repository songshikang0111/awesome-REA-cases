# evm-decompile: agent-led Solidity recovery from EVM bytes, with a metadata exception

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-01
Stage: In progress

At 01:16:27 Beijing time on December 1, 2026, @aaronjmars announces open-source evm-decompile, aiming to recover compilable Solidity from EVM contracts without published source for auditing, integration or recovering one's own lost-source deployments. The announcement claims any chain, any agent and identical bytes. Supplementary reading covered the public README and commit metadata at db81a177ac2eee9f8ddbe15c3b0bdf32c748b138, committed at 01:13:29 Beijing time on December 1, before the announcement and used as project context.

The README describes fetching live code and the deployment transaction, identifying the compiler from trailing metadata, and having an agent recover functions, storage, constants and events. It searches compiler settings and iterates on byte diffs for roughly 30 rounds or until progress stalls. The documented requirement is identical runtime and creation code except the metadata hash, followed by 10,000+ random calls comparing results, storage and events. Sourcify submission requires user approval and a subsequent readback of match. These are project design and requirements, not successful-contract counts or fuzz results produced here.

The docs explicitly distinguish recovered code from the author's original: comments, variable names and internal structure are reconstructed. A four-byte selector collision does not recover the original function name; unknown full event or error hashes can block a full match. The metadata hash differs because source text differs, giving a partial Sourcify match rather than exact_match. Proxies are untested; zkSync Era and other nonstandard-compiler chains are unsupported. Claude Code, Codex, OpenCode, Droid and pi are project-marked tested, while Gemini CLI, Cursor and Copilot are not yet live-tested. Foundry, Python 3.10+ and RPC access are required; hours/cents cost expectations are project estimates only. No skill, RPC call, target execution or Sourcify submission was performed here, nor independent validation of byte matching or generality. REA is unmentioned.

Sealed candidate: 35 likes, 1,210 views, 3 reposts, 3 replies. The 10,000+ calls are a documented validation design, not tests run by this collection; retain the metadata exception and partial-match limitation.

## Sources

- [aaronjmars announces evm-decompile, December 1, 2026 at 01:16:27 Beijing time](https://x.com/i/status/2127451706120159645)
- [Supplementary pinned README, committed December 1, 2026 at 01:13:29 Beijing time; methods and limits](https://github.com/aaronjmars/evm-decompile/blob/db81a177ac2eee9f8ddbe15c3b0bdf32c748b138/README.md)

[中文](../evm-decompile-agent-solidity-byte-matching-project.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
