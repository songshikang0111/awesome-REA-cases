# optics-agent-skills: Claude/Codex analyze Zemax lenses and diagnose differences across engines

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-02
Stage: Related project

At 11:28:07 Beijing time on December 2, 2026, HaruhI (@CommunismHaruh1) introduces optical agent skills for Codex/Claude Code: parsing Zemax files, ray tracing, aberrations, PSF/MTF, wave-optical inverse design, wavelength calibration and STEP export. The post stresses independent Optiland/RayOptics calculations on the same lens, followed by discrepancy diagnosis, and mentions Hubble focal-length validation. The target is reconstruction, interoperability and computational diagnosis of existing optical models, not recovery of lens geometry directly from hardware.

Supplementary reading checks README at laweit-lxy/optics-agent-skills commit 3744248baf6a9fca9a1d5d4c1f55f90fdd728e65, originally dated 2026-11-23T12:42:32Z, before the window. Docs require read-only .zmx inputs and separate pinned Python 3.12 engine environments. Optiland 0.6.3 and pinned RayOptics recompute EFL and paraxial F-number; diagnosis compares prescriptions surface by surface and tests glass catalogs, object distance, aiming, vignetting and pupil coordinates. In the Cooke example, Hikari versus Schott F2 causes an index difference of about 4.6e-6; correcting it gives 50.000394mm focal length. The Hubble example lists 57600.081mm in OpticStudio, RayOptics and Optiland. These are project-documentation reports, not reruns or independent measurements here, or physical Hubble inspection.

README also lists differentiable inverse design with Chromatix/Prysm, wavelength calibration on synthetic lamp spectra and nominal CadQuery optomechanical parts. Synthetic qualification is not testing real lamp data. Parts lack tolerance, thread and collision checks; focal-length/F-number checks on five classic lens forms do not qualify field illumination or manufacturability. Core MCP tools do not expose every script. Two engines can reveal import differences, not guarantee all results or a completed automatic requirements-to-lens design loop.

Retained as a concrete related AI-analysis and engineering-interoperability project. The post's two stars is a contemporaneous dissemination snapshot. This collection installed no skills, ran no engines, read no user lens files and manufactured no parts. REA is unmentioned.

Sealed candidate: 6 likes, 361 views, 0 reposts, 4 replies. Two stars is the poster's viewing snapshot; dual-engine comparisons were not run here.

## Sources

- [HaruhI introduces optical skills and dual-engine checks, December 2, 2026 at 11:28:07 Beijing time](https://x.com/i/status/2127968022799483076)
- [Supplementary pinned optics-agent-skills README, committed 2026-11-23T12:42:32Z, before the window](https://github.com/laweit-lxy/optics-agent-skills/blob/3744248baf6a9fca9a1d5d4c1f55f90fdd728e65/README.md)

[中文](../optical-skills-codex-claude-dual-engine-lens-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
