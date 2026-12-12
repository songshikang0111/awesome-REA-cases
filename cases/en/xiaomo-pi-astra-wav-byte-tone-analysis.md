# Pi did not pass native audio: xiaomo reports Astra inferring a 440 Hz tone from WAV bytes

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-12
Stage: Analysis test

At 12:53:58 Beijing time on December 12, 2026, 小墨同学 (@xiaomovps) describes tests of GPT-6.3 Astra through Pi. This case concerns an audio-transport boundary: the author says Pi's model table still capped context at 272K and exposed text/images only, so forcing in a WAV passed binary text. The author says 6.3 read the byte header and calculated a 440 Hz pure tone, but did not natively hear audio or watch video. Without API access, the author explicitly cannot tell whether the limitation came from the provider or Pi Agent. Included as a specific audio-byte interpretation test, not evidence of native audio capability.

A normal WAV header mainly describes format, sample rate and related properties; a tone's frequency generally requires samples or other context. 'Read the byte header' is retained as the author's wording without inventing a derivation. No WAV bytes, complete prompt, tool calls, algorithm, spectrum or comparison output is supplied, so the actual data visible to the model and calculation versus contextual inference cannot be determined. Retrieval confirms attribution, full text and two images, without inspecting images or audio, running a model or recomputing 440 Hz. The same post's Web synthesizer, 32-line debugging task and Git cleanup are ordinary programming evaluations, not separate reversing results. REA use is unspecified.

Candidate snapshot: 5 likes, 1,926 views, 0 reposts, 3 replies. 440 Hz is author-reported; no audio or calculation trace was obtained.

## Sources

- [xiaomo's Pi/Astra tests including WAV-byte analysis, December 12, 2026 at 12:53:58 Beijing time](https://x.com/i/status/2131613507842097423)

[中文](../xiaomo-pi-astra-wav-byte-tone-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
