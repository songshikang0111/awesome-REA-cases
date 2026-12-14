# Native 48MP portraits: enes reverses Apple Photos metadata and adds AI depth and matting

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-14
Stage: Needs verification

At 12:23:39 Beijing time on December 14, 2026, enes (@aykuterenes) reports spending 48 hours studying Apple's Portrait pipeline to enable native Photos portrait toggles, blur and lighting edits on full 48MP iPhone photos, rather than the reported 24MP output and 768×576 depth map. AI is explicitly used for single-image depth prediction and matting; there is no evidence that AI also performed the decompilation or flag investigation.

The author reports fuzzing 32 private binary flags and finding three bits controlling the UI and reversible editing. A 167-number REND metadata block is described as 159 fixed lens constants plus eight values driven by a scene-brightness S-curve, with six-decimal agreement and R²=1.000000 on 65 unseen photos. These are the author's fitting tests, not this collection confirming every device or iOS version.

The post describes Apple Depth Pro 2 producing a 12.2MP depth map, 27.5 times the cited native resolution. Widths above 4,096 pixels reportedly limit tap-to-focus; using 4,032 pixels avoids this and adds about 200KB. Turning off two legacy REND flags reportedly improves hair, with 245× hair-edge and 378× flyaway metrics whose measurement definitions are absent. BiRefNet reportedly wins nine of ten comparisons among four AI matting models, cleaning Stage Light backgrounds in about two seconds. These figures are attributed only to the author, not universal perceptual-quality gains.

The pipeline is reportedly wrapped in an iPhone Share Sheet shortcut running on a Mac Studio and returning a lossless, natively editable 48MP portrait in under 60 seconds. Retrieval confirmed attribution and full text. No demo, code, samples or measurement records were examined and no pipeline run here. The alleged hidden GPU bug's cause, open-source model revision and cross-device compatibility remain unconfirmed. REA use is unspecified.

## Sources

- [enes's account of 48MP portraits, REND and AI models, December 14, 2026 at 12:23:39 Beijing time](https://x.com/i/status/2132330653605659133)

[中文](../apple-portrait-48mp-depth-pro2-rend-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
