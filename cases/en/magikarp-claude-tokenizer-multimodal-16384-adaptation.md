# Reusing a reversed Claude tokenizer: a 16,384 vocabulary and shift/caps for heterogeneous modalities

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-03
Stage: Related project

At 03:09:08 Beijing time on December 3, 2026, a poster discussing one model handling heterogeneous data formats says experiments led them to adapt the Claude tokenizer reverse engineered by @magikarp_tokens, reducing the vocabulary to 16,384. This reuses research into an existing closed tokenizer for a new model; the candidate does not itself recover every Claude tokenization rule.

The post describes modality-agnostic preprocessing in recent Anthropic models, using keyboard-like <shift> and <caps> markers for individual and repeated uppercase characters, reducing casing distinctions. Exact models, the original repository, vocabulary file, training data, preprocessing rules, example mappings and multimodal performance were not obtained. This does not establish official implementation, better compression or higher accuracy. AI is the target and application; assistance in the original reversing process is unstated, so classification is unknown. No tokenizer was executed and no model trained.

Sealed candidate: 5 likes, 54 views, 0 reposts, 1 reply. Token-for-token equivalence with any Anthropic revision was not verified.

## Sources

- [Account of a 16,384-vocabulary adaptation of a reversed Claude tokenizer, December 3, 2026 at 03:09:08 Beijing time](https://x.com/i/status/2128204838953480468)

[中文](../magikarp-claude-tokenizer-multimodal-16384-adaptation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
