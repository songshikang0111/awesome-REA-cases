# 3D Model Anything: LiDAR and photos guide an agent's editable Three.js room reconstruction

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-11-29
Stage: Needs verification

At 13:50:36 Beijing time on November 29, 2026, @0xzouzou's project roundup introduces 3D Model Anything: scan a room with a LiDAR-equipped iPhone, have an agent rebuild a browsable, editable Three.js scene, then correct shapes and materials against photographs. The objective is not merely displaying a scan mesh but recovering an editable interior from physical measurements and images. The candidate supplies no personal scan or accuracy test; roughly 2K stars is its relayed snapshot.

Supplementary public-project lookup found wesbos/3d-model-anything. The README was read at commit 31b2dc9da3fb541e501f2f0936e55b32afb70ee8, dated October 22, 2026 at 13:10:20 UTC, before this window. It is supporting project evidence; the candidate's shortened-link mapping was not directly confirmed. Documentation includes an iPhone capture app, Three.js viewer, scan-to-threejs skill and Wes's office example. The app records geometry and photographs, while the skill guides an agent through measurement, modeling and matched-camera render/photo comparisons.

The README explicitly describes an iterative reconstruction workflow, not a one-click perfect conversion, currently focused on rooms and interiors. Scanning requires a LiDAR-equipped iPhone or iPad; non-LiDAR devices can import and review scans. Source availability does not establish an App Store release. The skill still needs the repository's companion viewer/runtime. The distributed office example includes selected textures but no original scans or photo collection, so Scan and Overlay are disabled there; those modes require users' own reference assets. Code and skill are MIT licensed, with separate terms for office images/textures.

No dimensional errors, photo-alignment metrics or independent reconstruction outcomes were obtained. The candidate's visual praise and documented workflow are not acceptance tests by this collection or a guarantee of automatically recovering arbitrary objects or rooms. Only documentation was read; no dependencies were installed, space captured or agent run. Status remains unverified; REA is unmentioned. CleanYourTV, also in the roundup, already has a record and no new experiment, so is not duplicated.

Sealed candidate: 2 likes, 285 views, 0 reposts, 4 replies. Roughly 2K stars is the candidate's approximate project claim, not an independent count.
Original scans are not distributed, so the public office demo alone does not permit independent repetition of the entire capture-to-reconstruction workflow.

## Sources

- [0xzouzou introduces LiDAR-to-Three.js scene reconstruction, November 29, 2026 at 13:50:36 Beijing time](https://x.com/i/status/2126916718354161952)
- [Supplementary pinned same-name project README: iteration and capture/distribution limits, committed October 22, 2026 at 13:10:20 UTC](https://github.com/wesbos/3d-model-anything/blob/31b2dc9da3fb541e501f2f0936e55b32afb70ee8/README.md)

[中文](../wesbos-3d-model-anything-lidar-agent-threejs-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
