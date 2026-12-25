# Road Rash: Jailbreak: Claude-assisted matching of 1,717 game functions, with Windows and Switch ports still in alpha

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-20
Stage: In progress

At 06:59:44 Beijing time on December 20, 2026, The Gaming Emporium introduces toxicUnicorn's Road Rash: Jailbreak decompilation v0.5.2 Alpha. It aims to recover EA Redwood Shores' 2000 PlayStation motorcycle-combat racer as C and port it to Windows and a Nintendo Switch capable of running homebrew. Retrieval of the full post reveals explicit Claude-assisted development attribution near the end, beyond the truncated feature list in the sealed material.

Supplementary reading covers the README at commit 41cba9b0bbb797a99142217e170b1f2972d3e1ed, dated 04:23:28 Beijing time that day: before the candidate but inside the same window. This is supporting repository documentation, not another candidate. It explicitly credits Claude Opus 5.5 as a coding assistant, reporting 673 EXE game functions plus 319, 528 and 197 functions in overlays F/G/I, totaling 1,717/1,717 matches, and byte-identical rebuilt copies of the original EXE and three overlays. The count excludes crt0 and PsyQ libraries, still assembled from original assembly in the matching build and replaced in the ports. One hundred percent does not establish uniquely recovered original source or verified behavior on every platform.

The ports use the same C with PsyCross, SDL2 and OpenGL; Switch graphics use deko3d. The project reports 60 fps racing, 16:9, up to four times the environment draw distance and ten times the shadow distance, modern controllers, saves and other features. The post says v0.5.2 finishes the last 188 functions and fixes controls and several crashes, while acknowledging occasional Windows frame-rate drops and minor widescreen issues. The README explicitly says nobody has played through to the ending yet. Linux/macOS remain planned. Function matches do not prove campaign completion. The post names Claude; the specific Opus 5.5 attribution comes from project documentation. Neither autonomous AI completion nor labor savings or hours is established.

A legally obtained North American SLUS-01053 disc image is required; other regions are unsupported. MIT covers the project's own code, not rights in original game assets. Only the posts and pinned README were read here: no image obtained, release binary downloaded, dependency installed, build or matching comparison executed, or game played. All results remain project/secondary reports. REA is unmentioned; included as in progress.

Sealed candidate: 16 likes, 1,300 views, 2 reposts, 0 replies. The 1,717 functions, 60 fps, 4× and 10× figures are project/secondary reports, not independent tests.

## Sources

- [The Gaming Emporium's full v0.5.2 Alpha introduction, December 20, 2026 at 06:59:44 Beijing time](https://x.com/i/status/2134423463842419059)
- [Supplementary pinned README: Claude Opus 5.5, matching counts and no full playthrough, December 20, 2026 at 04:23:28 Beijing time](https://github.com/toxicUnicorn/roadrash-jailbreak-decomp/blob/41cba9b0bbb797a99142217e170b1f2972d3e1ed/README.md)

[中文](../roadrash-jailbreak-claude-matching-decomp-windows-switch.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
