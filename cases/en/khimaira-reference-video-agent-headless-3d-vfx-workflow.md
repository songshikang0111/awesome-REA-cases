# From a reference video to a 3D compositing skill: an agent-assisted Blender, masking and road-tracking workflow

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-09
Stage: Needs verification

At 11:30:00 Beijing time on December 9, 2026, an author explains adding 3D effects to a video: reverse-engineer a reference post by @KhimairaStudio to learn rendering, then find headless open-source equivalents to professional tools. The target is deriving an executable production workflow from a finished visual example, not recovering its creator's source files, original camera parameters or proprietary software. The author credits an agent and tokens for learning and iteration without naming a model or REA.

The reported chain uses Blender 4.4 for models, Cycles and OpenImageDenoise for lighting/shadows, rembg/BiRefNet for background removal with OpenCV mask cleanup, and OpenCV, NumPy and SciPy for camera tracking and the road curve. Early objects stuttered and failed to track the slope. Depth Anything road mapping proved excessive for the task, so the author switched to tracking the camera onto a simple road plane with OpenCV and NumPy, iterating until it looked right. No ground-truth depth or geometric error is reported; this choice does not establish that plane tracking generally beats depth models.

The author says the workflow became a reusable skill and all edits took under 48 hours, while explicitly calling the result non-professional VFX and identifying as a non-professional editor. No skill code, prompts, tracking data, render project or timing log is supplied. This collection did not expand the attached link, inspect the video or render anything. Included as an unverified author report of visual-workflow reconstruction. Duration and quality judgments are not independent measurements.

December 9, 2026 sealed snapshot: 129 likes, 5,597 views, 8 reposts, 17 replies. Engagement does not establish render quality.
Original retrieval confirms author Matt Palmer (@mattyp), December 9 at 11:30 Beijing time and the stated toolchain. A video attachment exists but was not viewed. Later engagement growth does not overwrite the sealed snapshot.

## Sources

- [Author's KhimairaStudio reference analysis and headless 3D-effects workflow, December 9, 2026 at 11:30:00 Beijing time](https://x.com/i/status/2130505213253718043)

[中文](../khimaira-reference-video-agent-headless-3d-vfx-workflow.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
