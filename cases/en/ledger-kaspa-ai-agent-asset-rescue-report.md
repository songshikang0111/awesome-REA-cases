# Ledger biased-signature incident: secondary reports of an AI agent moving at-risk Kaspa assets

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 17:16:06 Beijing time on December 13, 2026, a candidate relays Cobo co-founder bitfish's claim that an AI agent moved roughly $37.60 million in KAS from fifteen Kaspa addresses into Unlost custody for original holders to reclaim. The post links the risk to biased signing nonces in older Ledger software: reused addresses leave signatures from which a private key might be inferred. Only high-level AI risk identification and asset-protection claims are recorded, without key-recovery, transfer or reclamation procedures.

At 17:19:43, a second post says the team connected agents to a full node and protected roughly $37.65 million across 67 wallets ahead of attackers, preserving over 99.97% of funds. It names a pre-2.6.0 BIP340 implementation and BTC Taproot/Kaspa. Addresses and wallets are different units, amounts differ and overlap is unknown; figures are neither added nor silently reconciled. A fixed signature threshold inferred from bias-bit counts in the second post lacks original cryptanalysis and is not treated as a safety boundary.

No AI model, analysis traces, authorization evidence, transaction inventory, Ledger notice or custody verification is provided. Whether AI discovered the issue, researched it or merely orchestrated execution is unclear. Protection/rescue is the retellers' attribution, not proof that all transfers were authorized or funds returned. No wallet, credentials, on-chain private keys or target firmware were accessed and no code run. Vulnerability, assets and affected scope were not independently verified. REA use is unspecified.

## Sources

- [Candidate relays bitfish's fifteen-address protection account, December 13, 2026 at 17:16:06 Beijing time](https://x.com/i/status/2132041865843053046)
- [Later retelling of 67 wallets and biased-signature explanation, December 13, 2026 at 17:19:43 Beijing time](https://x.com/i/status/2132042776011489333)

[中文](../ledger-kaspa-ai-agent-asset-rescue-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
