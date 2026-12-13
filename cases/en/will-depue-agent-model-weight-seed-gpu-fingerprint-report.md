# GPU fingerprints in model weights: a report of Will DePue investigating initialization seeds with agents

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-13
Stage: Needs verification

At 22:05:41 Beijing time on December 5, 2026, Arjun (@clipsofcrypto) posts a video-backed retelling that former OpenAI researcher Will DePue inspected Chinese AI-model weights to crack their birth seed or initial pattern and unexpectedly found clues to GPU type. The reversing target is initialization traces remaining in trained weights, not system-prompt recovery from answers or GPU-driver reconstruction.

Quoted remarks describe a few days of back-and-forth with multiple agents, saying it kind of worked, and running it on all the models in his unspecified set, leading him to think many Chinese labs use these chips. An undefined set is not the whole industry. The earlier post lacks model names, weight versions, GPU models, seed-recovery method, code, control hardware, thresholds, false positives and independent reproduction. Agent names and REA use are unspecified; classification remains other-ai/unverified.

At 15:55:39 on December 13, Black K (@BIANHAI123) says DePue published Weight Forensics 2 that morning. The promoted translation mentions a 152-SM fingerprint, new models from six vendors, ID conflicts across 201 logs, Mellanox networking and an inference of 126,000 GPUs. The 152-SM item is a claimed fingerprint; six vendors and 201 logs describe reported scope; 126,000 GPUs is explicitly an inference, not a verified inventory. The article, model list, logs and methods were not opened, so these keywords do not establish a specific training-hardware conclusion.

The earlier account quotes DePue as not being an export-control expert. A fingerprint would not, from these retellings alone, establish training dates, complete configurations, procurement routes, end users or illegal exports. Retrieval confirms both posters, the earlier quotations and video attachment, and the new text. The video and original interview were not reviewed; recording date is unknown. December 5 dates the retelling, not the experiment; the new claim of publication that morning is also unchecked. This collection downloaded no weights, ran no detector and audited no lab.

Earlier sealed candidate: 3 likes, 285 views, 0 reposts, 1 reply. A few days is approximate effort, not a timing log.
New sealed candidate: 1 like, 40 views, 0 reposts, 2 replies. The claimed 177,000 views in ten hours concerns the linked article, is unchecked and is not combined with this post's engagement.

## Sources

- [Arjun quotes Will DePue on model weights and GPU fingerprints, December 5, 2026 at 22:05:41 Beijing time](https://x.com/i/status/2129215637788491779)
- [Black K relays Weight Forensics 2 fingerprints, logs and scale inference, December 13, 2026 at 15:55:39 Beijing time](https://x.com/i/status/2132021619866685726)

[中文](../will-depue-agent-model-weight-seed-gpu-fingerprint-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
