# A web-shader extraction idea: agents locate canvases, recover uniform dependencies and port GLSL

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-06
Stage: Needs verification

At 13:15:04 Beijing time on December 6, 2026, a poster describes giving AI a URL and using an extraction skill for front-end visual effects. The target is reconstructing minified or obfuscated production WebGL/GLSL logic as a locally adjustable module, not merely imitating a screenshot.

The four steps are locating the canvas and scripts and extracting vertex/fragment shaders and initialization; tracing time, mouse, resolution, RenderTarget/Ping-Pong and texture dependencies; restoring readable names, separating expressions and adding comments; and porting to native WebGL, Three.js ShaderMaterial/onBeforeCompile, React Three Fiber or standalone canvas with uniforms and scaling wired correctly. The writer warns about UV direction, linear/sRGB color spaces, external textures, multipass dependencies and mobile fragment/frame-rate costs.

The post claims an automated fetch-to-port pipeline but names no skill, model, source site, repository, original shader, output or visual/performance test. Retained as a concrete idea and workflow, not demonstrated arbitrary-site portability. A generic half-day saving is not adopted. This collection fetched no target site and executed no shader; code and asset reuse requires separate permission checks. REA is unmentioned.

December 6 candidate snapshot: 8 likes, 305 views, 1 repost, 7 replies. No success rate, measured duration or pixel comparison is supplied.

## Sources

- [Web-shader extraction, deobfuscation and porting workflow, December 6, 2026 at 13:15:04 Beijing time](https://x.com/i/status/2129444490633265618)

[中文](../webgl-glsl-agent-skill-extract-deobfuscate-port-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
