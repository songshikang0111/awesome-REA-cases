# AsmEvo: Claude edits recovered AMDGPU assembly without source, with differential checks before timing

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-11-30
Stage: Analysis test

At 12:50:06 Beijing time on November 30, 2026, peak (@1nhkjltx) introduces AsmEvo, saying AMD and Southern University of Science and Technology use AI to reverse-engineer, rewrite and test compiled GPU binaries, improving 29 of 30 kernels with a 3.88x maximum. Another same-window candidate at 14:12:35 adds the AMDGPU rather than CUDA scope, geometric means and production-kernel results. Both relay a paper, not experiments reproduced by the posters.

Supplementary reading examined Ji Liu et al.'s AsmEvo: Agentic Assembly-Level Optimization of AMD GPU Kernels with Functional Equivalence Verification, pinned arXiv:2608.20711v1, originally dated August 21, 2026. This predates the window and supplies primary research context, not a new candidate. The goal is optimizing deployed AMDGPU code objects, compiled GPU-loadable kernels, without editable source, not recovering unique original source. The system recovers reassemblable AMDGCN and checks round-trip fidelity, localizes hot instruction windows through profiling, lets a long-horizon agent edit them, and preserves launch ABI and metadata. When synthetic inputs are inadequate, it captures actual dispatch arguments, geometry and device memory for replay.

The paper names Claude Opus 4.8 as the search agent, defaulting to four GPU workers and a 12-hour budget per kernel. Candidates must pass differential checks before warmed median-latency measurement, rejecting incorrect speedups. Floating-point checks use tolerances and similarity thresholds; integers and opaque state use byte comparisons. Each candidate is checked three times. The authors explicitly limit this to empirical differential equivalence, not formal verification, over evaluated inputs and launch configurations. New shapes need new inputs or captures; current recovery/rebuilding targets AMD CDNA. Shared hardware and unlocked clocks also limit measurement.

On MI308X, 29 of 30 KernelBench L1/L2 kernels improve, with a 1.35x geometric mean and 3.88x maximum. On MI300X, four AITer binaries and four Triton JIT objects emitted by vLLM/SGLang report geometric-mean/maximum gains of 1.09x/1.31x and 1.18x/1.34x respectively. Production results concern these eight objects, not every production workload or universal end-to-end service speedup. KernelBench reference objects were compiled after high-level optimization; AsmEvo receives only the compiled objects as its reference.

Claims that CUDA's moat has fallen or that equivalence is absolute exceed the study: it demonstrates neither CUDA-to-AMD porting, universal safety nor mathematical equivalence on all inputs. This collection read methods, results and limitations without downloading target kernels, running agents, installing dependencies or rerunning GPU tests. Status is analysis-test for project-reported research, not independent reproduction. REA is unmentioned.

Sealed November 30, 2026 candidates, respectively: 3 likes/455 views/0 reposts/4 replies and 3/288/0/5. The 3.88x figure is a single maximum, not a mean or CUDA performance.

## Sources

- [peak relays AsmEvo's 29/30 improvements and 3.88x maximum, November 30, 2026 at 12:50:06 Beijing time](https://x.com/i/status/2127263882712698930)
- [Same-window commentary adds AMDGPU scope, geometric means and production results, November 30, 2026 at 14:12:35 Beijing time](https://x.com/i/status/2127284636648960382)
- [Supplementary primary paper v1: methods, setup and empirical-equivalence limits, originally August 21, 2026, before the window](https://arxiv.org/html/2608.20711v1)

[中文](../asmevo-ai-gpu-binary-optimization-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
