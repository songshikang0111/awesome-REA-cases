# Opening Pleiades to find candidate biomarkers: Goodfire tests model-derived features in small cohorts

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-17
Stage: Analysis test

At 14:03:02 Beijing time on December 17, 2026, Pukerainbow (@pukerrainbrow) recounts Goodfire finding candidate Alzheimer's biomarkers by reverse engineering Prima Mente's epigenetic model. Supplementary reading of Goodfire's January 28, 2026 article, Using Interpretability to Identify a Novel Class of Alzheimer's Biomarkers, identifies the target as 7B-parameter Pleiades and its blood cell-free-DNA (cfDNA) disease classifier, not the future Qwen plan. The article predates the window and is supplementary research evidence, not a new experiment on the candidate date.

The researchers use supervised probes to inspect accessible biological information, then a BatchTopK sparse autoencoder (SAE) and gradient attribution to trace features actually driving classification. They report around nine major SAE features predominantly encoding fragment length, contrary to their expectation of methylation dominance, prioritizing fragmentomics as a testable hypothesis. Distilling length features into simple logistic regression turns AI internals into hypotheses to test, rather than recovering software source.

The article reports an 81-person training cohort and 25-person independent OPTIMA test cohort. A fragment-length-only proxy achieves AUROC 0.78 (95% CI 0.56–0.95); adding methylation and cell-type deconvolution yields 0.84 (0.66–0.97). The latter two feature classes alone score approximately 0.55 and 0.54. Selection retains 11 of 2,478 candidate features appearing in at least 90% of bootstrap samples. The independent cohort is the researchers' held-out validation, not independent reproduction by this collection, and AUROC is not clinical diagnostic accuracy.

The authors emphasize small samples, limited geographic/demographic diversity and wide intervals. Predictive signals could reflect pathology or collection confounders; causality requires further experiments. This does not establish diagnostic efficacy, suitability for personal testing or regulatory approval. The research webpage's methods, results and limitations were read, but not underlying data or clinical trials; no biological samples were obtained or models run. Funding, Qwen budgets and OpenAI collaboration do not validate this experiment. REA is not mentioned.

The shared candidate's sealed snapshot: 18 likes, 938 views, 1 repost, 4 replies. Engagement belongs to the entire post, not this biological study separately.

## Sources

- [Pukerainbow recounts Goodfire/Prima Mente epigenetic-model research, December 17, 2026 at 14:03:02 Beijing time](https://x.com/i/status/2133442828772770015)
- [Supplementary original Goodfire research webpage, January 28, 2026: Pleiades, cohorts and limitations; before the window](https://www.goodfire.com/research/interpretability-for-alzheimers-detection)

[中文](../goodfire-prima-mente-epigenetic-model-biomarker-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
