# open_solved_jepa: reconstructing a robot policy from public clues, with pinned documents correcting circulated numbers

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-16
Stage: Analysis test

At 19:41:09 Beijing time on December 16, 2026, a Chinese post introduces open_solved_jepa as robot-policy reverse engineering from public image clues. It claims 15.28 million parameters, 0.48 ms, 57.5% across 40 tasks with ten demonstrations, and 4.39× conversational speed control, while retaining failure when red blocks are added to a white table. Roll-JEPA in the same post is a different-method comparison, not claimed to reverse the original model, so no second case is invented. This is related research reconstructing AI behavior and architecture; an AI assistant is not established, so rea is unknown.

The README at vanwayplus/open_solved_jepa revision 83d3af6bd679f65f5573591074dbd1e550533523 was read as supplementary project evidence. Committed at 16:28:04 Beijing time on December 16 within the window, it explicitly disclaims being Junhan Sun's official release. It builds on SADL/INTACT-JEPA, ResNet-18 and SigLIP, using zero-handwritten-antonym-template centered CKA plus physical displacement Δz. It lists 15.16 million training, 10.16 million inference and 16.22 million full-class parameters; H200 isolated eager latency is 1.62 ms and CUDA Graph 0.44 ms, not complete robot-loop latency.

Its 20-shot, 360-rollout LIBERO-40 mean is 46.7%, with 23.3% on long tasks. A dedicated 800-rollout bidirectional 3D MuJoCo suite averages 75% over four pairs. One drawer demonstration gives 4.49× speed control, while strict unseen-adverb success over 160 trials is 37.5%; two-red-block clutter scores 0%. Different tasks and samples cannot be collapsed into a general 57.5% capability claim. These are README-reported results, not tests rerun here, and code plus archived JSON do not prove equivalence to the original model. No verification script was executed, simulator installed, weights downloaded or robot tested.

Candidate: 1 like, 73 views, 0 reposts, 2 replies. Post and pinned documentation differ numerically and are not pooled.

## Sources

- [Chinese comparison of open_solved_jepa and Roll-JEPA, December 16, 2026 at 19:41:09 Beijing time](https://x.com/i/status/2133165530047733933)
- [Supplementary pinned README, committed December 16, 2026 at 16:28:04 Beijing time, documenting unofficial reconstruction and task-specific self-tests](https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/README.md)

[中文](../open-solved-jepa-image-derived-robot-policy-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
