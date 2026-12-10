# ArtCraft: not proven Adobe or Office reverse engineering

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-10
Stage: Related project

ArtCraft's website describes creative software written from scratch in Rust, with several products in early testing/development. Circulating posts do not establish complete Adobe reverse engineering. WordCraft, GridCraft and DeckCraft rebuild Word-style word processing, Excel-style spreadsheets and PowerPoint-style slides with corresponding Office formats and MCP; READMEs still label them alpha. October 12 PhotoCraft materials describe PSD support from Adobe's public specification and over 500 commands shared by UI, CLI, JSON and MCP. The reported 307 of 309 psd-tools samples render identically after open/save, not byte-identically in all cases. This is neither a professional everyday Photoshop replacement nor evidence of Adobe decompilation.

A user in the October 13, 04:00–08:00 window criticizes non-floating PhotoCraft panels, opaque color management, missing compression/save options, slow PSD opening, image-focus/mask readings and text controls, finding it unsuitable for professional work. That is one experience, not an official admission or rerun here. An unidentified third party on October 14 claims an REA-like workflow, not author confirmation. October 15 accounts add public format specifications, observed buttons, pixel-render comparisons and independently implemented codecs. At 20:48 a user reports launching all thirteen apps on Ubuntu, relaying a maintainer's HN statement that the team does not decompile, prohibits Ghidra and rebuilds from public information and behavior. Launching is not full functionality. The HN wording, pixel validation and codec scope were not additionally checked and do not guarantee legal compliance or suite-wide compatibility.

A candidate at 23:44:34 Beijing time on November 3, 2026, says the poster tried Filmcraft and found it identical to Adobe Premiere, while describing all ArtCraft Office/Adobe apps as Claude reverse-engineering results. Only the Filmcraft experience supplements this existing suite record. No version, project, codec, effect or export comparison is provided. 'Identical' is an impression, not feature parity or evidence that every product was decompiled. No independent method, code or new test supports that broader claim. The from-scratch/early-alpha boundary remains; this does not invent a suite-wide reversing success. No software, user project or operating-system coverage was tested.

At 08:27:33 Beijing time on November 18, a candidate relays Brandon Thomas's 'Let's Open Source the World' talk at AI Engineer CODE Summit 2026. The described approach gives the model a photo editor's basic shape, then uses a large prompt separating interface from functionality and requiring MCP and command-line interfaces. The speaker reportedly saw a familiar, decent Photoshop approximation after roughly 24 hours, starting about ten times faster, but immediately acknowledged less than 100% parity. These are relayed development and performance claims without timing records, versions, devices or feature acceptance, not independent reproduction.

The account also lists ongoing InDesign, Premiere, core Office, Figma-like collaboration and CAD directions and says the speaker considers PDFCraft usable; this does not establish suite-wide replacement. As background on the same suite's production workflow, it describes internal Autocraft handling issues, triage, agent implementation and decision feedback for evaluation/training. The speaker calls open-sourcing imminent; the relayer says a repository is visible today. Those time-specific states must not be merged into a formal summit release. Human ownership of backend data structures/interfaces, greater desktop-agent autonomy and overloaded CI being replaced internally are likewise relayed claims. The talk and linked Autocraft repository, releases and capabilities were not checked here.

At 23:19:30 Beijing time on December 10, @Kuifjesdream says they installed PhotoCraft and FilmCraft, found both usable and free with weekly updates, and attributes them to AI reverse engineering. This is user feedback rather than developer confirmation. Supplementary pinned READMEs were read: PhotoCraft revision 1e4efdde8cf13feac2ef81a7a303feaead228358, committed December 6 at 18:28:47 Beijing time, and FilmCraft revision 22521ab4e01768cc5ccb681430754f53c904be3f, committed December 9 at 10:25:04 Beijing time. Both predate this window and supply background only.

PhotoCraft docs describe pure-Rust layers, masks, adjustments, type, vectors and brushes rebuilt from public specs and observed behavior, with a shared UI/CLI/JSON/MCP engine; it remains early alpha. The project reports preserved renders after re-saving 307/309 psd-tools files and 169/170 mixed-corpus files. The application rewrites resources, layers and the composite, so files are not byte-identical. Only the standalone craft-psd crate claims byte-identical round trips for parseable corpus files. A further 116/116 shape-layer pixel match does not establish arbitrary PSD or complete Photoshop behavior equivalence.

FilmCraft provides pure-Rust nonlinear editing, grading, audio, captions and export through a shared UI/CLI/JSON/MCP engine and remains alpha. Its 86% feature breadth and 56% real-work readiness estimates, labeled re-measured October 10, 2026, are project assessments, not new window benchmarks or independent success rates. Native .prproj import is absent; sequences must use FCP7 XML/AAF/OTIO. VST3, Audio Units and OpenFX hosting are absent. Docs list large-footage performance, some CPU processing, hardware-encoding limits and insufficient real-camera testing; Windows/Linux receive less testing than macOS.

MIT/Apache-2.0 licensing does not authorize Adobe software or assets, and agent-operable interfaces do not prove autonomous AI development. No installation, project import, PSD/pixel comparison or codec test was run here. The existing ArtCraft ID, related-project status and early-stage boundaries are retained; positive user feedback does not erase earlier negative experiences.

Office follow-up posted: 2026-10-12T14:33:01+08:00 (Beijing time)
Office follow-up engagement snapshot (2026-10-12): 0 likes | 19 views | 0 reposts
PhotoCraft follow-up posted: 2026-10-12T16:08:50+08:00 (Beijing time)
PhotoCraft follow-up engagement snapshot (2026-10-12): 2 likes | 69 views | 0 reposts
Follow-up posted: 2026-10-13T05:58:20+08:00 (Beijing time)
Additional evidence: specific third-party usage feedback; software not independently run.
New usage report at 20:48 on October 15: the poster says all 13 apps from the website were installed on Ubuntu and opened. This is only a launch experience, not proof of complete functionality. The poster also recounts a maintainer saying on Hacker News that they do not decompile binaries, prohibit Ghidra on the team, and use public information and observed behavior for clean-room reconstruction. This collection did not additionally check the original HN statement, so it remains secondhand; launch, method and legal boundaries are not upgraded to independent acceptance.
2026-10-14: third-party post claims PhotoCraft uses an REA-like reverse-engineering workflow; poster identity unconfirmed, not project-author confirmation, not independently verified.
October 15, 16:00–20:00 follow-up: a new circulating post describes public PSD/Office specifications, observed button behavior and pixel-by-pixel comparison with Photoshop renders as the reconstruction approach, and claims independently implemented video codecs. Public specifications and implementation from scratch do not mean Adobe decompilation. Pixel validation and codec scope remain that post's account, not proof of suite-wide compatibility, a legal guarantee or tests by this collection. Its star-count promotion is not a new engagement snapshot.
November 3 Filmcraft candidate snapshot: 0 likes, 16 views, 0 reposts. The Premiere comparison is only a user impression without feature tests.
November 18 summit-retelling snapshot: 1 like, 619 views, 1 repost, 12 replies. Twenty-four hours, roughly ten times and usable PDFCraft are relayed claims without the original talk or outputs checked.
December 10, 2026 sealed candidate: 1 like, 33 views, 0 reposts, 0 replies. 307/309, 169/170, 116/116 and 86%/56% are distinct project tests or estimates, not combined or rerun here.

## Sources

- [Original record](https://x.com/iamdavidhill/status/2107248003543384170)
- [Official website status](https://getartcraft.com/apps)
- [This review: WordCraft introduction](https://x.com/realfxw/status/2109465865221550341)
- [WordCraft project and development stage](https://github.com/storytold/wordcraft)
- [This review: Office reconstruction introduction](https://x.com/OLD9Gaming/status/2109532775170859138)
- [GridCraft project and stage](https://github.com/storytold/gridcraft)
- [DeckCraft project and stage](https://github.com/storytold/deckcraft)
- [This review: PhotoCraft file interoperability and agent control](https://x.com/i/status/2109556887645479114)
- [PhotoCraft project testing definitions and early-alpha limits](https://github.com/storytold/photocraft)
- [This window: third-party PhotoCraft usage experience](https://x.com/i/status/2109765636750532915)
- [Third-party post: claimed PhotoCraft REA workflow (poster identity unconfirmed, not author confirmation)](https://x.com/i/status/2110249246138245143)
- [This October 15 window: account of format specifications and validation workflow](https://x.com/i/status/2110655957436965228)
- [October 15, 20:48: Ubuntu installation experience and secondhand non-decompilation boundary](https://x.com/i/status/2110714534591713611)
- [November 3: third-party Filmcraft experience and suite promotion, parity unverified](https://x.com/i/status/2117644109037085025)
- [ArtCraft summit retelling: a 24-hour approximation, incomplete replacement and production workflow, November 18, 2026 at 08:27:33 Beijing time](https://x.com/i/status/2122849152648528045)
- [Kuifjesdream's PhotoCraft and FilmCraft installation feedback, December 10, 2026 at 23:19:30 Beijing time](https://x.com/i/status/2131046151906283672)
- [Supplementary pinned PhotoCraft README: preserved PSD renders versus byte round trips; committed December 6, 2026 before the window](https://github.com/storytold/photocraft/blob/1e4efdde8cf13feac2ef81a7a303feaead228358/README.md)
- [Supplementary pinned FilmCraft README: alpha, prproj and plugin limitations; committed December 9, 2026 before the window](https://github.com/storytold/filmcraft/blob/22521ab4e01768cc5ccb681430754f53c904be3f/README.md)

[中文](../artcraft-boundary.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
