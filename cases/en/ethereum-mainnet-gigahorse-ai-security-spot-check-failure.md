# An unfinished Ethereum-mainnet security sweep: Gigahorse preprocessing, then AI refusals and false negatives

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-05
Stage: Needs verification

At 05:37:21 Beijing time on December 5, 2026, an author reviews an unsuccessful 2026 goal of security-spot-checking every code-bearing Ethereum-mainnet address. The target is finding paths by which an unprivileged external caller can extract assets, not proving all contracts secure. The sealed material supplies no confirmed byline or repository; this is the author's account of their pro-bono spot-check project.

They report a per-block local database of contracts and EIP-7702 delegations, mapping on-chain keccak hashes to preimages and their shapes to infer ERC20/vault balances, NFT ownership, authorized addresses and allowances from storage slots. Target and asset discovery explicitly involves no human or LLM and needs no verified source. A modified faster Gigahorse then reportedly decompiles newly created contracts, including internal-transaction creations; databases record entrypoints, SENDER/ORIGIN authorization gates, branch exit/revert conditions and up to four successful on-chain observations per entrypoint for ABI inference. Stripping runtime-bytecode metadata groups families for one decompilation each. Asset-to-ETH routes estimate value at risk. All are unchecked implementation claims.

The next stage would rank targets by value at risk and give an AI in an isolated container the target, database context, a mainnet fork and test ETH for gas/capital, with token and wall-time budgets and a call trace required on success. The author says this failed: frontier models refused or, in their interpretation, sandbagged/sabotaged, while open models produced too many false negatives. That attribution of intent is not established here. No model names, prompts, sample counts, budgets, findings, traces or false-negative benchmark are supplied; complete mainnet coverage and quantitative model capability cannot be inferred. They say donations funded the effort but decline to release messy code partly reused for MEV, hoping stronger open models can continue it. Finances and code were not checked. No account, on-chain call or target download/execution was accessed here. Retained as an unverified failed attempt, not a successful audit or actionable vulnerability list.

Sealed candidate: 7 likes, 383 views, 0 reposts, 3 replies. Up to four observations per entrypoint is the author's design; coverage and model false negatives are unchecked.

## Sources

- [Author account of an unsuccessful full-mainnet Gigahorse/AI security spot check, December 5, 2026 at 05:37:21 Beijing time](https://x.com/i/status/2128966916505325853)

[中文](../ethereum-mainnet-gigahorse-ai-security-spot-check-failure.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
