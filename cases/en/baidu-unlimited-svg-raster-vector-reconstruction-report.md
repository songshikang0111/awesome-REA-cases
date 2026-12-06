# Unlimited-SVG: Baidu's model reconstructs structured, editable SVG from images

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-06
Stage: Related project

A December 5 digest posted at 01:25:59 Beijing time on December 6, 2026 introduces baidu/Unlimited-SVG as converting JPGs, PNGs or screenshots into structured, editable SVG. It describes a 3B-total-parameter MoE with about 0.5B active parameters per token, an MIT license and about 2,900 stars. SVG describes graphics as vector elements. The related reconstruction use case is inferring editable structure from a raster image, not recovering its creator's original vector project, layer names or intent.

Supplementary reading of the official README finds a December 1, 2026 release entry predating the earlier introduction's window; this is project background. The document describes a DeepSeek-OCR foundation, DeepEncoder compressing a 2048 × 2048 image into 1,024 vision tokens, and approximately 0.5B MoE parameters activated per token to handle SVG output beyond 10,000 tokens. Transformers and vLLM examples preserve aspect ratio on a gray canvas, composite transparency onto white, extract SVG and parse XML. Default greedy generation, long outputs and real-time performance are project design or performance claims, not measurements here.

Inference instructions require x86-64 Linux, a compatible NVIDIA driver and an available BF16 GPU. Examples trust remote model code; this collection read text only, installing no dependencies, downloading no weights and executing no code. Independent fidelity, text accuracy and throughput validation were not obtained. Parseable XML is not visual equivalence. REA is unmentioned; retained as an AI image-structure reconstruction related project.

A new commentary at 12:05:00 on December 6 gives the more specific figures of approximately 3.34B total parameters and 0.5B active per token. It criticizes the lack of a technical report or evaluation at release, required vLLM source edits, and a website night-scene example containing no text elements, with lettering represented as geometric paths. These are the commentator's checks and historical claims; this collection did not recount SVG elements or inspect release-day archives. Path-based lettering means vectorization does not guarantee editable text, but one example cannot establish that the model never outputs text. The unevaluated media comparison of 0.5B with GPT-6.2 is not adopted. Website front ends, engineering drawings, music notation and 3D-script migration are proposed uses, not delivered capabilities.

Earlier introduction's sealed snapshot: 0 likes, 430 views, 0 reposts, 0 replies. The 3B and roughly 2,900 stars are digest figures; the earlier API reading showed MIT and 2,943 stars, neither validating functionality.
December 6 12:05 commentary snapshot: 5 likes, 513 views, 0 reposts, 9 replies. The 3.34B figure is the commentary's; parameter count and engagement do not establish quality.

## Sources

- [December 5 digest's Unlimited-SVG introduction, posted December 6, 2026 at 01:25:59 Beijing time](https://x.com/i/status/2129266044862689651)
- [Supplementary project README: December 1, 2026 release entry, model approach and inference examples; mutable main documentation](https://github.com/baidu/Unlimited-SVG/blob/main/README.md)
- [New commentary on parameters, release materials and path-based lettering, December 6, 2026 at 12:05:00 Beijing time](https://x.com/i/status/2129426857766596747)

[中文](../baidu-unlimited-svg-raster-vector-reconstruction-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
