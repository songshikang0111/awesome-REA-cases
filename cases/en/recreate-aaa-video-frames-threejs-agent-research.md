# Recreate-AAA: agents rebuild Three.js game segments from observed footage

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-02
Stage: In progress

At 04:33:58 Beijing time on December 2, 2026, Weijia Zhang (@CharlieDreemur) clarifies that Recreate-AAA is non-commercial research opening only its agent workflow/skill; game and footage rights remain with their owners. He explicitly states there is no decompilation and no original game files, source code or ripped assets: an agent writes Three.js from scratch by observing video frames. The aim is to infer visuals, rules and interaction from recorded segments for a browser reconstruction, not recover original source.

Supplementary reading covers the project README and commit 4025b9271a1d8eff1724170c29ed463fdd9826d0, originally dated 2026-12-01T21:34:33Z, or December 2 at 05:34:33 Beijing time. These are supplementary sources, not additional candidates. The workflow samples frames, optionally researches a wiki to write a behavioral contract, then has the user's own coding agent, such as Claude Code or Codex, build, replay original inputs, compare against footage and iterate from a mismatch list. Without input recordings it may infer inputs from frames; cinematic material such as trailers may use an empty trace. Matching inputs therefore does not establish original controller data for every showcase. Tripo models and Gaussian splats are optional, not assets extracted from the original game.

The README shows Elden Ring, GTA VI, NieR and other segments, and reports Celeste chapter one in 2 h 21 min and six minutes of matching-input Cyberpunk footage. These are demonstrations of one workflow, not multiple complete game ports here. The promotional Same input. Same game. wording is not adopted as equivalence proof. Independent visual errors, coverage of all states and complete original-game validation were not obtained. The commit message reports 916 passing tests and two Windows failures present before and after the change; this was not rerun, and unit tests do not establish complete game behavior.

Only the post, documentation and commit information were read here. No dependencies were installed, code run, game material downloaded or demos played. Status remains in-progress and REA is unmentioned. Apache-2.0 licensing of the workflow does not license original game IP.

Sealed candidate: 4 likes, 865 views, 0 reposts, 0 replies. An open workflow and project demos do not establish original-game rights or full equivalence.

## Sources

- [Weijia Zhang's no-decompilation and rights clarification, December 2, 2026 at 04:33:58 Beijing time](https://x.com/i/status/2127863798908555746)
- [Supplementary pinned README, commit originally dated 2026-12-01T21:34:33Z](https://github.com/Recreate-AAA/Recreate-AAA/blob/4025b9271a1d8eff1724170c29ed463fdd9826d0/README.md)
- [Supplementary commit message with project-reported tests, December 2, 2026 at 05:34:33 Beijing time](https://github.com/Recreate-AAA/Recreate-AAA/commit/4025b9271a1d8eff1724170c29ed463fdd9826d0)

[中文](../recreate-aaa-video-frames-threejs-agent-research.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
