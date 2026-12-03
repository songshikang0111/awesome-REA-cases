# Forma rebuilds headless Blender workflows for agents: 95.5% is a multi-attempt result

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

Candidates at 08:31:00 and 10:18:23 Beijing time on December 3, 2026 introduce Forma, a pure-Rust modeling engine. It targets AI agents that otherwise load Blender's desktop stack and write brittle bpy scripts, replacing selected workflows with declarative Forma-Pipe, semantic edge/face selectors, booleans and local previews. The earlier post says 1.2MB and the later 1.7MB. Supplementary wrong-nebula/forma commit 2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c, committed at 08:56:37 Beijing time that day, lists approximately 1.7–1.8MB native and 0.8MB WASM against a 953MB desktop installation. This is functional reconstruction of selected workflows, not equivalence with Blender's complete plugin, animation, material or format capabilities, nor evidence that AI independently wrote the entire engine.

The README lists twelve models from ten labs across six geometry task types. Over 67 paired trials, aggregate first-attempt success is 55.2% for bpy versus 67.2% for Forma, while success within three attempts is 79.1% versus 95.5%. The 294,661 versus 84,551 figures are completion-token totals, reported as a 3.49-fold reduction, not a uniform reduction per request or across all token types. Mistral completed only one paired task before an upstream HTTP 400. Later four-model retests and a twelve-task suite are separate groups; their 100% figures cannot turn 95.5% into universal first-attempt reliability. Cold-start evaluation plus GLB export at 1,306.8ms versus 16.9ms is also a specific workload, not 77-fold acceleration of complex scenes or model generation.

Verification docs at the same pinned commit describe trimesh/scipy, geometric distances, volumetric IoU and sixteen-layer slicing, reporting 12/12 canonical meshes and Blender-import checks. Their older 1.1MB, 18.83ms and 50-fold figures use a different version/method from the README and are not silently unified. Independent there means project checks outside the engine's internal assertions, not an outside organization or this collection rerunning them. Prusa/Orca slicers were not installed, so slice checks are not successful physical printing. .blend output requires an optional Blender bridge; STEP is a planar-faceted solid, not NURBS. Only documentation was read; no dependencies, benchmarks or models were run.

The two candidates were sealed at 5 likes/510 views and 0 likes/38 views. Supplementary GitHub public API retrieval at 12:04 Beijing time on December 3 returned 1,355 stars: a point-in-time snapshot, not validation of model success rates.

## Sources

- [Earliest candidate retelling of the headless Blender alternative, December 3, 2026 at 08:31:00 Beijing time](https://x.com/i/status/2128285838916104480)
- [Named Forma, 1.7MB and benchmark retelling, December 3, 2026 at 10:18:23 Beijing time](https://x.com/i/status/2128312864037572706)
- [Supplementary pinned Forma README, committed December 3, 2026 at 08:56:37 Beijing time; project-reported methods and limits](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/README.md)
- [Verification docs at the same pinned commit, with older size/latency figures; not an outside reproduction](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/docs/VERIFICATION_REPORT.md)

[中文](../forma-rust-headless-blender-agent-modeling.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
