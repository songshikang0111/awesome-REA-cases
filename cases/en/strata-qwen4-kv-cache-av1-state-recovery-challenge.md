# Model memory in an AV1 video: a retelling of Strata KV-cache compression and Qwen4 state recovery

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-10
Stage: Needs verification

At 15:26:49 Beijing time on December 10, 2026, Jack (@Jackmudr) retells a Strata experiment: arrange Qwen4-35B-A3B's 8K-context KV cache—the key/value attention state retained during inference—as images or video, compress it, then restore it for continued inference. A similarly named local-model adaptation record is not merged merely because it says Strata. This entry's specific reversing target is implicit model state in encoded video, not recovery of trained model weights.

The post claims a single RTX 3090 experiment in which AV1 retains four FP16 anchor tokens and reorders channels, reaching 12.78-fold compression and 1.25 bits per element, against 3.76-fold for INT4. JPEG reportedly takes 268 milliseconds on a CPU and compresses 6.80-fold while answering all ten recall and six reasoning questions correctly; scalar INT2 reaches 6.40-fold but fails reasoning. These are secondary figures under different codec conditions. A few correct answers do not establish numerically lossless KV reconstruction, identical text generation in general or the same reduction in total VRAM.

The reversing challenge allegedly embeds a manifesto and bounty code in a 16MB AV1 video, inviting users to restore it into Qwen4-35B and ask for the secret for a $50 cryptocurrency reward. The post says full code is not yet public and expected the next day, and warns that evidence is limited to one GPU and 8K context with channel ordering and anchors; long contexts, complex code and total codec overhead remain open. Challenge rules, sample availability, payment and any successful solution were not confirmed here.

The retelling was read and attribution retrieved. The original creator's post, video, tool code, compression settings, questions and logs were not read. Nothing was decoded, no model was run and no challenge assets downloaded. The 1992 JPEG reference is background rhetoric, not the experiment's start date; the future source-release date is only the poster's expectation. Status remains unverified; REA is not mentioned.

Sealed snapshot: 1 like, 147 views, 0 reposts, 2 replies. Later engagement does not overwrite it; compression ratios, the 16MB sample and $50 bounty were not verified.

## Sources

- [Jack retells Strata KV compression and an AV1 recovery challenge, December 10, 2026 at 15:26:49 Beijing time](https://x.com/i/status/2130927199624794166)

[中文](../strata-qwen4-kv-cache-av1-state-recovery-challenge.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
