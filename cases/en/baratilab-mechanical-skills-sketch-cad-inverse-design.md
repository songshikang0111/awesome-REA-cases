# BaratiLab engineering skills: reconstruct CAD from sketches and photos, then check it with specialist tools

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-09
Stage: Related project

A Chinese candidate at 11:15:00 Beijing time on December 9, 2026 introduces Carnegie Mellon University's Barati Farimani Lab mechanical-engineering-skills library: Claude Code or Codex interprets requirements, invokes specialist scripts and checks results through hand calculations or re-simulation. Direct reconstruction uses include hand-sketch-to-CAD and metamaterial lattice inverse design; ordinary new-part design is not all labeled reverse engineering. The post reports 33 skills, 19 from papers, outputs including STEP, STL and G-code, and token costs from multi-turn tasks.

Supplementary reading examined the public README pinned at 119b1a946e2ea43784f5d045057b59757a1a7dd1, committed November 3, 2026 at 14:12:27 UTC, before the candidate window. It is background, not a new release in this window. Documentation confirms 33 skills, 19 packaging peer-reviewed or preprint work, and multiple clients reading the Agent Skills format. sketch-to-cad explicitly maps sketches, photos or video frames to dimensioned CAD; mechanical-teardown lists costed BOM, design-for-assembly index, repairability and FMEA reports; lattice-inverse-design maps target stiffness to a printable lattice and full stiffness matrix. These are modules in one library, not three independently demonstrated projects.

The README assigns orchestration to the agent and computation to scripts, claiming a check accompanies every result. This collection has not rerun all 33 skills. Documentation also requires on-demand Python dependencies and external software such as OpenFOAM and FreeCAD. thermal-porosity and lpbf-superres ship synthetic rehearsal data because paper datasets are not public; real conclusions require the user's own build data. Synthetic rehearsals are not real-part acceptance, and photographs do not establish uniquely recovered original CAD. MIT is the documented license. Not all scripts were read; no dependencies were installed, simulations run or printer operated. Included as a related project for AI-assisted geometry reconstruction and engineering analysis, with REA unspecified.

December 9, 2026 sealed candidate: 0 likes, 16 views, 0 reposts, 1 reply. 33 skills do not mean 33 independently accepted results.
Public commit and README were inspected read-only. No documented installation, test or manufacturing commands were executed.

## Sources

- [Chinese engineering-skills introduction, December 9, 2026 at 11:15:00 Beijing time](https://x.com/i/status/2130501439286120764)
- [Supplementary pinned README: geometry reconstruction, teardown and data limitations, committed November 3, 2026 at 14:12:27 UTC, before the window](https://github.com/BaratiLab/mechanical-engineering-skills/blob/119b1a946e2ea43784f5d045057b59757a1a7dd1/README.md)

[中文](../baratilab-mechanical-skills-sketch-cad-inverse-design.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
