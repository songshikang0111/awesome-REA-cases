# Sculta, formerly Forma: rebuilding headless Blender workflows with multi-attempt benchmark limits

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-10
Stage: Analysis test

Candidates at 08:31:00 and 10:18:23 Beijing time on December 3, 2026 introduce Forma, a pure-Rust modeling engine. It lets AI agents avoid Blender's desktop stack and brittle bpy scripts through declarative Forma-Pipe, semantic edge/face selectors, booleans and local previews. The earlier post says 1.2MB and the later 1.7MB. Supplementary wrong-nebula/forma commit 2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c, committed at 08:56:37 Beijing time that day, lists approximately 1.7–1.8MB native and 0.8MB WASM against a 953MB desktop installation. This reconstructs selected workflows, not Blender's complete plugins, animation, materials or formats, and does not prove AI independently wrote the engine.

The old README lists twelve models from ten labs across six task types. Over 67 paired trials, first-attempt success is 55.2% for bpy versus 67.2% for Forma, and success within three attempts is 79.1% versus 95.5%. The 294,661 versus 84,551 figures are completion-token totals, reported as a 3.49-fold reduction, not a uniform per-request or all-token reduction. Mistral completed only one paired task before an upstream HTTP 400. Later four-model retests and a twelve-task suite are separate groups; their 100% results do not turn 95.5% into universal first-attempt reliability. Cold-start evaluation plus GLB export at 1,306.8ms versus 16.9ms is a specific workload, not 77-fold acceleration of complex scenes or model generation.

Verification docs at the old commit use trimesh/scipy, geometric distances, volumetric IoU and sixteen-layer slicing, reporting 12/12 canonical meshes and Blender-import checks. Their 1.1MB, 18.83ms and 50-fold figures differ from the old README and are not unified. Independent means project checks outside internal engine assertions, not an outside organization or this collection. Prusa/Orca slicers were not installed, so slice checks are not physical printing. .blend requires an optional Blender bridge; STEP at that time was a planar-faceted solid rather than NURBS.

At 14:26:17 Beijing time on December 10, why tree (@whytree2) introduces the project as Sculta, claiming 1.2MB, 16.9ms and 15.8K stars. Supplementary public GitHub API retrieval confirms that wrong-nebula/forma now redirects to wrong-nebula/sculta; the existing ID and sources are retained instead of opening a new project. The README at 00e82449f6bc806a746f0d839e329c84250fed1c was read: its commit is December 10 at 02:40:23 Beijing time, before this window and used only as supporting evidence. It calls the language Sculta-Pipe but still lists 1.7–1.8MB native and 0.8–0.99MB WASM, so the post's 1.2MB is not unified across builds. New docs describe analytic B-rep AP214 STEP with planes, cylinders, cones, spheres, tori and LINE/CIRCLE/ELLIPSE/C¹ B_SPLINE_CURVE edges, retaining planar-facet fallback for deformed or imported meshes. This updates the old version's STEP limit, not proof of all NURBS support or lossless arbitrary CAD interoperability.

The new README retains 67 paired trials at 67.2% first-attempt and 95.5% three-attempt success but says nine labs rather than the old ten. Separately it lists four models over twelve tasks and 144 trials at 81.2%/97.9%, 100/100 cross-native/WASM/trimesh scene checks, four MCP tools consuming 900 o200k tokens, and a five-run median of 15.25ms in an eight-model CSG suite. These are separate suites. The new header's 15.3ms or 3.9ms batch figure is not combined with the old 16.9ms as one cold-start measure. OpenCASCADE 8.0 validation and GPL-3.0-or-later are new README claims; license history and underlying implementation were not audited. Only docs/API were read: no dependencies, benchmarks, models or printers were run. Current functions and results remain project reports.

The December 3 candidates were sealed at 5 likes/510 views and 0 likes/38 views. GitHub API retrieval at 12:04 Beijing time that day returned 1,355 stars, an old snapshot rather than validation of pass rates.
December 10 candidate sealed snapshot: 0 likes, 56 views, 0 reposts, 2 replies. The post says 15.8K stars. Supplementary GitHub API retrieval returned the same repository as Sculta with 16,400 stars, a later retrieval snapshot that does not overwrite the candidate.

## Sources

- [Earliest candidate retelling of the headless Blender alternative, December 3, 2026 at 08:31:00 Beijing time](https://x.com/i/status/2128285838916104480)
- [Named Forma, 1.7MB and benchmark retelling, December 3, 2026 at 10:18:23 Beijing time](https://x.com/i/status/2128312864037572706)
- [Supplementary pinned Forma README, committed December 3, 2026 at 08:56:37 Beijing time; project-reported methods and limits](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/README.md)
- [Verification docs at the same pinned commit, with older size/latency figures; not an outside reproduction](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/docs/VERIFICATION_REPORT.md)
- [why tree introduces Sculta, December 10, 2026 at 14:26:17 Beijing time](https://x.com/i/status/2130911965195514181)
- [Supplementary pinned Sculta README, committed December 10, 2026 at 02:40:23 Beijing time, before the window; new STEP capabilities and separate benchmark suites](https://github.com/wrong-nebula/sculta/blob/00e82449f6bc806a746f0d839e329c84250fed1c/README.md)

[中文](../forma-rust-headless-blender-agent-modeling.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
