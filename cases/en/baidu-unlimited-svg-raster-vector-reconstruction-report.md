# Unlimited-SVG: Baidu's model reconstructs structured, editable SVG from images

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-06
Stage: Related project

A December 5 digest posted at 01:25:59 Beijing time on December 6, 2026 introduces baidu/Unlimited-SVG as converting JPGs, PNGs or screenshots into structured, editable SVG. It describes a 3B-total-parameter MoE with about 0.5B active parameters per token, an MIT license and about 2,900 stars. SVG describes graphics as vector elements. The related reconstruction use case is inferring editable structure from a raster image, not recovering its creator's original vector project, layer names or intent.

Supplementary reading of the official README finds a December 1, 2026 release entry predating this window. This is background verification of the candidate's project, not a new-window discovery. The document describes a DeepSeek-OCR foundation, DeepEncoder compressing a 2048 × 2048 image into 1,024 vision tokens, and approximately 0.5B MoE parameters activated per token to handle SVG output beyond 10,000 tokens. Transformers and vLLM examples preserve aspect ratio on a gray canvas, composite transparency onto white, extract SVG and parse XML. Default greedy generation, long outputs and real-time performance are project design or performance claims, not measurements here.

Inference instructions require x86-64 Linux, a compatible NVIDIA driver and an available BF16 GPU. Examples trust remote model code; this collection read text only, installing no dependencies, downloading no weights and executing no code. Independent fidelity, text accuracy and throughput validation were not obtained. Parseable XML is not visual equivalence. REA is unmentioned; retained as an AI image-structure reconstruction related project.

Sealed candidate: 0 likes, 430 views, 0 reposts, 0 replies. The 3B and roughly 2,900 stars are digest figures; supplementary repository API reading shows MIT and 2,943 stars, neither validating functionality.

## Sources

- [December 5 digest's Unlimited-SVG introduction, posted December 6, 2026 at 01:25:59 Beijing time](https://x.com/i/status/2129266044862689651)
- [Supplementary project README: December 1, 2026 release entry, model approach and inference examples; mutable main documentation](https://github.com/baidu/Unlimited-SVG/blob/main/README.md)

[中文](../baidu-unlimited-svg-raster-vector-reconstruction-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
