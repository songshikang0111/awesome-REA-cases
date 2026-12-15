# Recovering ComfyUI production parameters: KenFish and Gemini turn PNG nodes into Excel scripts

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-15
Stage: Needs verification

At 21:41:59 Beijing time on December 15, 2026, KenFish SFW (@KenFishSFW00) describes a personal comic-automation tool written with Gemini. To avoid adjusting prompts across hundreds of pages, it reads a previously satisfactory PNG sequence, extracts embedded ComfyUI node parameters such as main_prompt action/camera descriptions, resolution and LoRA switches, and exports a standardized page-ordered Excel action script for character and clothing substitution. This recovers reusable workflows from the author's existing outputs, not uniquely inferring models from pixels or recovering prompts after metadata loss.

The author says the console reads Excel notes to split clothing ranges, for example everyday clothes on pages 1–16 and a change from page 17, queues multiple stories with cooling breaks, and drives ComfyUI through a local API. An 8B local vision model with YOLO crops hands/feet and checks four image quadrants, isolating failed pages and redrawing with new seeds. A separate YOLO/OpenCV tool applies batch masking. The author explicitly admits frequent errors from the untrained 8B checker, plus false detections and misses in masking. Unattended quality and privacy protection are not guaranteed.

Time saved is a subjective report without source, sample PNGs, node mappings, spreadsheets, error rates or before/after timing. This records parameter recovery and batch processing without reproducing image content. No works were accessed, tools installed or generation executed here; REA is unmentioned.

## Sources

- [KenFish's Gemini/ComfyUI parameter-recovery and error report, December 15, 2026 at 21:41:59 Beijing time](https://x.com/i/status/2132833552240877771)

[中文](../gemini-comfyui-png-workflow-excel-recovery.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
