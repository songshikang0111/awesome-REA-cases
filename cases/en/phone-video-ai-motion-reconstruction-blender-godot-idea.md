# Phone video to Godot animation: three AI-reconstructed motions and a Muse/Codex cleanup-tool idea

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-18
Stage: Needs verification

At 15:43:47 Beijing time on December 18, 2026, a game-development post proposes a concrete experiment: film original clips of walking, turning in place and squatting, apply monocular human-motion reconstruction, adapt bones and correct and bake animation in Blender, then import it into Godot. The target is recovering motion from live-action footage into reusable character animation, not decompiling a game. Suggested measurements are total processing time, support-foot sliding distance, joint continuity, manual repair time and engine import/reuse success. No measured values are supplied.

MediaPipe, WHAM and FreeMoCap illustrate different routes: keypoint detection is not bone rotation, WHAM addresses monocular world motion and foot contact, while FreeMoCap also involves multiview calibration and synchronization. They are not represented as an integrated pipeline the author has already built or three independently completed projects. WHAM's SMPL dependency has a separate license requiring review for commercial use.

The author further proposes using Muse and Codex to develop a local utility reading keypoints and skeletal data, flagging low-confidence frames and abnormal joints, and assisting temporal smoothing, foot locking, bone mapping and clip segmentation into walking, running and turning libraries. This is a workflow and tooling idea without code, samples, demonstrations, hardware budgets or success data, not evidence that phones replace professional motion capture or solve occlusion and sliding. The sealed author field is empty. No models were downloaded, videos filmed or processed, or target code run. REA is not mentioned.

Sealed snapshot: 7 likes, 102 views, 4 reposts, 5 replies. Thirty-three keypoints and a ten-second, thirty-fps example illustrate data scale, not completed experimental data.

## Sources

- [Phone motion reconstruction into Blender/Godot and a Muse/Codex utility idea, December 18, 2026 at 15:43:47 Beijing time](https://x.com/i/status/2133830570480484506)

[中文](../phone-video-ai-motion-reconstruction-blender-godot-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
