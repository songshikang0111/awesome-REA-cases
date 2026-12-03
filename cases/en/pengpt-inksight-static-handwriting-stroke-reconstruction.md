# PenGPT: reconstruct strokes from scanned handwriting, then fit style with Claude and InkSight

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

At 07:05:00 Beijing time on December 3, 2026, lifcc (@mylifcc) introduces Sam Greydanus's PenGPT, emphasizing VLM page screening/reading and InkSight reconstruction of static scanned handwriting into strokes for small autoregressive models. The post lists a 6M-parameter handwriting model, a 54M drawing model and adaptation from one to three real words. Supplementary reading of the README pinned to commit 1f53c20, dated November 30 at 13:51:28 Beijing time, confirms the project and photo workflow: Claude reads words, the clearest eight are traced with InkSight, and a style vector is fitted while the model is frozen. One to three words describes demonstration prompts, not a universal upper limit for the photo workflow.

The docs list 495,590 handwritten words, 1,255 dataset writers and 477,670 drawings, with datasets unreleased. The trained handwriting model offers 1,192 styles; dataset writers are not interchangeable with available model styles. The candidate simplifies all 477,670 drawings as coming from Quick, Draw!, whereas the docs list ten drawing sources, with Quick, Draw! one of the largest, keeping its best 0.5% of fifty million. A shared tokenizer also needs qualification: the docs use a common eight-direction/pen-up/pen-down representation but 512 BPE merges for handwriting and 1,024 for drawings, not one identical trained vocabulary.

The candidate additionally relays ablations: removing augmentation lowers prompt matching from 43% to 6%; removing multiword sequences worsens Style Rank from 1.9 to 6.0, versus random 8.5. It describes 156 moves becoming 47 tokens, a 3.2-fold compression, and effort split as 80% data, 15% speed and 5% architecture. These remain relayed figures without table-by-table paper verification. The README supports only the broader finding that data and augmentation matter while BPE and model size offer limited gains. Drawing demonstrations select the best third by eye, not a random success-rate sample. Static ink admits multiple movement histories; inferred strokes do not recover the writer's true historical order. Only docs and commit metadata were read. No weights, dependencies, Claude calls, training or tests were run. The pre-window document is supplementary evidence, not another candidate. REA is unmentioned.

Sealed candidate: 5 likes, 448 views, 0 reposts, 1 reply. Project docs were read; datasets are unreleased, and ablations and true pen order were not tested.

## Sources

- [lifcc relays PenGPT's scanned-handwriting reconstruction and ablations, December 3, 2026 at 07:05 Beijing time](https://x.com/i/status/2128264197129834526)
- [Supplementary pinned README, commit dated November 30, 2026 at 13:51:28 Beijing time; outside-window docs, not executed](https://github.com/greydanus/pengpt/blob/1f53c20efb2d652c7bba2e7ed80ccfcbdcb6c72c/README.md)

[中文](../pengpt-inksight-static-handwriting-stroke-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
