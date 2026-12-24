# Phantasy Star Nova on Apple Silicon: an AI-assisted Vita static-recompilation preview

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-19
Stage: In progress

The candidate at 06:41:29 Beijing time on December 19, 2026 introduces Myu-Unix's Phantasy Star Nova macOS recompilation preview, saying it was announced on December 18 and developed with AI-assisted research. The aim is native Apple Silicon Mac play for SEGA/tri-Ace's 2014 PlayStation Vita action RPG, with a possible foundation for a future Android port. Android is a suggestion, not an existing port.

Supplementary reading covers README at 5544e7f729e720042bc3876f848bb82df61204c0, a repository snapshot committed at 00:47:02 Beijing time on December 24. The README's latest modification was at 03:19:20 on December 20; both postdate the window. It describes ahead-of-time lifting of ARMv7 Thumb-2/ARM and VFP/NEON functions to C, compilation with clang, high-level replacements for system imports, and translation of SceGxm rendering and GXP shaders to Vulkan/SPIR-V through MoltenVK. SDL3 supplies input, windows and audio. Booting, reaching the title and in-game play are reported, alongside warnings about bugs, crashes and missing pieces in research code. Every import implemented is a project coverage claim, not proof of complete semantics on every path. A directory for differential lifter tests against Unicorn is listed, but no results were read or tests run here.

Optional English text builds on aggc01 and Arks-Layer; shader translation builds on Vita3K. These community contributions are not reassigned to AI. Later documentation says movies retain the user's copy's subtitles, and processing an already fan-patched copy leaves eight Japanese lines and one deleted UI texture that cannot be restored. The candidate's AI attribution names no model, prompts or allocation of work, so AI is not credited with independently performing all reversing.

An owned Japanese PCSG00351 base v1.00 and v1.05 patch are required. No prebuilt binaries are provided, and local outputs containing recompiled game material must not be shared. The repository's GPL-2.0-or-later and built-program GPLv3 explanations do not license original game assets. Only documentation and dates were checked. No game obtained, dependencies downloaded, builds or gameplay performed, frame rates measured or full playthrough validated. REA is not mentioned.

Sealed candidate snapshot: 16 likes, 664 views, 3 reposts, 1 reply. The December 18 preview date and AI-research attribution come from the candidate, not an independently checked announcement.
The later README's test directory is not a passing-test record. Booting and import-coverage claims do not establish complete game correctness.

## Sources

- [Candidate introduces Myu-Unix's AI-assisted Phantasy Star Nova preview, December 19, 2026 at 06:41:29 Beijing time](https://x.com/i/status/2134056485168513181)
- [Supplementary pinned README: static-recompilation approach, required game data and research status; README modified December 20, 2026 at 03:19:20 Beijing time](https://github.com/Myu-Unix/Myu-Unix-phantasy-star-nova-macOS-arm64/blob/5544e7f729e720042bc3876f848bb82df61204c0/README.md)

[中文](../phantasy-star-nova-ai-research-arm64-macos-recomp.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
