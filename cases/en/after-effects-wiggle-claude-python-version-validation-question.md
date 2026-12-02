# After Effects wiggle to Python: Claude-assisted noise-function research and questions about versions and fitting

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-02
Stage: Needs verification

At 17:00:52 Beijing time on November 30, 2026, WallStreetAdvisor (@WSAdvisor_) questions Mick West about After Effects' wiggle function. The comment describes Claude measuring video shake, reading AE machine code, extracting a 4,096-entry noise table, writing a Python version and running 150,000 searches, plus making tools, tests, figures and documentation. The target is a batch-callable noise function for comparison with shake in footage called UAV/Drone, not a whole After Effects rebuild.

The commenter asks why testing does not use AE itself, how a version reversed in 2026 is shown equivalent to 2014, and whether parameter searches fit a known trajectory. At 18:07:29 West replies that he updated Questions and argues that a long numeric trajectory cannot be arbitrarily produced from so few inputs, using an information-compression analogy. This is the author's argument, not proof here; the questions do not establish failure either.

At 05:31:28 on December 1, West clarifies that AI does not directly stabilize or denoise footage: the method subtracts wiggle output reversed from 2014 AE and noise output from 2026 AE. He says 2014 uses the same algorithm and concludes the footage was fabricated. At 07:06:57 he says grain is generated mathematically by AE or Python, not extracted from footage, and suggests Grok explanations or a stronger AI audit, without providing a completed audit or independent reproduction. Retrieval confirmed both older sources' attribution. Noise and wiggle remain related but distinct function arguments, not a version comparison or provenance verdict performed here.

At 03:48:16 on December 2, i11umin8ed relays multi-version wiggle reversing: 4,096 gradients and a permutation table from fixed seed 0x496347CD, scaling 3.0 in 2014 and 2.4 in 2025–2026, with a pre-June-2014 negative-bias bug as a fingerprint. The post claims two settings searched on frames 0–119 predicted held-out frames 120–239 and canceled shake. This is a specific hold-out claim, so it would be wrong to say none was reported, but tables, parameters, errors, alignment methods and original validation files are absent. It alternates between sizes including 256 and 4,096; no single data structure is inferred before reading the implementation.

At 06:01:02 the same day, WSAdvisor_ objects that target frequencies of 12Hz and 13Hz were extracted from footage before searching, claims native AE 2026 achieved only r=0.56 and 0.67, and argues that guiding AI disassembly of 2014 with the known target may overfit. He lists six quadratic-drift parameters, four cross-axis gains, a +0.25-frame clock adjustment and deletion of frame steps above six MADs, alleging mismatches at frames 240–359, 960–1079 and 1320–1679 and failed cross-platform reproduction. Retrieval of the full post confirms these as the critic's claims, not scripts read or mismatches verified here. They do not erase the previously reported 120–239 hold-out claim. The dispute concerns parameter/data-processing independence, alignment and generalization to longer windows, requiring original implementation and complete validation materials.

The specific repository, noise table, original AE versions, search code, footage and validation data were not obtained. Neither impossible-to-refute nor outright-fabrication conclusions are adopted. No independent video-provenance verdict, 2014 equivalence, hold-out prediction, reproducibility of 150,000 searches or validation of the criticism is established. No AE, Python tool or target file was run here. REA is unmentioned; status remains unverified.

Original sealed candidate: 1 like, 21 views, 0 reposts, 1 reply. The 4,096 and 150,000 figures are relayed in the question; implementation and version validation were not obtained.
December 1 sealed candidates respectively: 187 likes/9,664 views/17 reposts/38 replies and 8 likes/151 views/1 repost/1 reply. Version equivalence and mathematical generation are author claims; engagement is not validation.
Early December 2 supplementary candidate: 0 likes, 3 views, 0 reposts, 0 replies. Seed, scaling and held-out prediction remain secondary claims without reproduction materials.
06:01:02 criticism post, sealed snapshot: 30 likes, 608 views, 3 reposts, 2 replies. Figures and failing windows are critic-reported, not retested.

## Sources

- [WallStreetAdvisor's specific questions about Claude/AE wiggle reversing, November 30, 2026 at 17:00:52 Beijing time](https://x.com/i/status/2127326986532237510)
- [Supplementary Mick West response on parameter count and Questions, November 30, 2026 at 18:07:29 Beijing time](https://x.com/i/status/2127343751756652694)
- [Mick West clarifies algorithm subtraction and 2014/2026 version claims, December 1, 2026 at 05:31:28 Beijing time](https://x.com/i/status/2127515881781751868)
- [Mick West adds that Python generates noise mathematically rather than extracting video, December 1, 2026 at 07:06:57 Beijing time](https://x.com/i/status/2127539910735450374)
- [i11umin8ed relays version fingerprints and the frames 0–119/120–239 hold-out test, December 2, 2026 at 03:48:16 Beijing time](https://x.com/i/status/2127852298407911805)
- [WSAdvisor_'s specific objections about prior frequencies, post-hoc adjustments and later windows, December 2, 2026 at 06:01:02 Beijing time](https://x.com/i/status/2127885711726764304)

[中文](../after-effects-wiggle-claude-python-version-validation-question.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
