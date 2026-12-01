# clip2fly: ask Claude or Codex to turn seconds of GTA 6 footage into a navigable 3D scan

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 20:49:38 Beijing time on December 1, 2026, Phosphen (@phosphenq) shares clip2fly and a workflow to paste into Claude Code or Codex. The goal is a navigable 3D scan from seconds of a continuous drone shot in a GTA 6 trailer. The prompt asks the agent to check the GPU, verify the OOOSplat installer digest, prepare clip2fly, select a two-to-seven-second shot without cuts, scan and inspect angles, then follow the original camera for half a second before departing into a three-second flight and compositing it. This is the author's proposed workflow, not an execution performed here.

Supplementary phosphenq/clip2fly README reading is pinned to b514c4a57bc6a2b423519216079648078f88d981, committed 2026-12-01T12:16:29Z inside the window but used only as supplementary documentation, not another candidate. The project uses OOOSplat's COLMAP and Brush for Gaussian-splat reconstruction, Spark for camera-path rendering and ffmpeg for assembly. Footage is the only input: no game files or mods. Docs require Windows 11, an NVIDIA RTX GPU and at least 8GB VRAM, report testing on RTX 5080, and label the scan example ten to forty-five minutes.

Static buildings, streets and docks with orbiting or sideways camera movement are suitable; straight-ahead driving, cuts, titles and close-up water are not. Moving cars and people become ghosts. Views must stay close to the original camera: unseen areas break down. This does not recover GTA 6's complete scene or original geometry. No trailer was downloaded, dependencies installed, code run or rendered output retested. Time, hardware and quality claims belong to the author's docs. Use authorized footage; REA is unmentioned.

Sealed candidate: 2 likes, 266 views, 0 reposts, 0 replies. Neither the agent prompt nor scene reconstruction was executed.

## Sources

- [Phosphen's Claude Code/Codex workflow, December 1, 2026 at 20:49:38 Beijing time](https://x.com/i/status/2127746947985330631)
- [Supplementary pinned clip2fly README, committed 2026-12-01T12:16:29Z](https://github.com/phosphenq/clip2fly/blob/b514c4a57bc6a2b423519216079648078f88d981/README.md)

[中文](../phosphen-clip2fly-gta6-footage-gaussian-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
