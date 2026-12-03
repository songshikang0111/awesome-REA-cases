# CameraLogBench: infer a camera's Log curve from video after removing metadata

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

Item sixteen of the December 3, 2026 AI digest at 10:34:16 Beijing time introduces CameraLogBench, the first MediaStormBench subset from MediaStorm and university collaborators. Its concrete inverse problem is identifying a capture Log curve from video appearance after metadata removal. A Log curve is a camera's nonlinear encoding used to retain dynamic range; this is not reconstruction of all scene lighting or camera-software decompilation.

The retelling reports 330 real ungraded clips from twenty devices and twelve Log curves, sampling three frames per clip and testing thirteen models. Gemini 4 Carbon leads at 25.9%, Kimi K3.1 Pro scores 19.6%, and seven models fall below a 16.4% baseline that always guesses DJI D-Log. Even with technical specifications, the best real-footage result is reportedly 27%. These are project figures relayed by a digest. The paper, data splits, confusion matrix and original predictions were not obtained; attribution and model execution were not independently checked. They do not establish reliable device identification, exact color restoration or generalization to unseen material. Low success and task limitations are retained; unrelated digest stories are not evidence for this benchmark.

The entire December 3 digest was sealed at 1 like, 621 views, 0 reposts and 2 replies, not CameraLogBench-specific engagement or independent validation.

## Sources

- [CameraLogBench dataset and results in item sixteen of an AI digest, December 3, 2026 at 10:34:16 Beijing time](https://x.com/i/status/2128316861440032847)

[中文](../cameralogbench-video-log-curve-inference.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
