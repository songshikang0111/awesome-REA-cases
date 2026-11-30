# An 18-year EDK II flaw: MAIC relays internal Claude firmware research and patching

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 00:29:04 Beijing time on December 1, 2026, MAIC (@malexc_ai) relays research attributed to Anthropic's Frontier Red Team. An unnamed internal Claude model reportedly found a vulnerability dating to April 2008 in EDK II, an open-source firmware foundation, involving remote code execution before the operating system loads. This entry records an AI-assisted firmware-security research account, not complete decompilation of proprietary firmware.

The post lists CVE-2026-97631, severity 9.5/10 and a parallel independent discovery by Google's AI. It credits Claude with a patch, unit tests, backports and detection rules, claiming an October 15 merge while vendor deployment could take months. Another candidate at 03:33:27 in this window locates the issue in EDK II network-boot code. These are first retained as post claims, then compared separately with official material.

Supplementary reading of the CVE Program's CVE-2026-97631 record, published October 23, 2026 at 00:32:27 Beijing time, confirms the identifier, CVSS 4.0 score of 9.5 and affected NetworkPkg versions through edk2-stable202608. TianoCore's advisory, published October 22 at 22:34:29 Beijing time, describes unchecked copying into a fixed 504-byte field when unauthenticated ICMP error messages reach a machine during IPv4 or IPv6 PXE network boot. An attacker knowing the firmware build may execute code in the DXE phase. This does not establish exposure for all boot methods or all servers. The advisory credits Alex Matrosov of Anthropic and Dan Holmes-Mitra of Google, without establishing their models' respective roles. Official PR #13302 merged on October 15 at 08:09:15 Beijing time, describing bounds checks and corrected offsets and reporting unit tests failing before and passing after the change. Those are project test reports, not reruns here.

The advisory, CVE and PR are pre-window supplementary context, not new candidates. The alleged Anthropic article was not obtained. The 18-year history, Claude's authorship of all fixes/backports/detection rules and model autonomy remain relayed claims; a merge does not establish vendor deployment. Only public text was checked: no firmware was obtained or executed and no vulnerability or device test was reproduced. AI-research attribution remains unverified; REA is unmentioned.

Main sealed candidate: 1 like, 345 views, 0 reposts, 0 replies. Official registration supports CVE-2026-97631 and CVSS 4.0 9.5; a documented flaw and merged fix do not verify every Claude contribution or completed vendor deployment.

## Sources

- [MAIC relays a Claude/EDK II flaw, December 1, 2026 at 00:29:04 Beijing time](https://x.com/i/status/2127439779700871592)
- [Same-window retelling adds the network-boot location, December 1, 2026 at 03:33:27 Beijing time; not primary technical validation](https://x.com/i/status/2127486182905057584)
- [Supplementary CVE Program registration, published October 23, 2026 Beijing time; pre-window identifier, severity and scope](https://cveawg.mitre.org/api/cve/CVE-2026-97631)
- [Supplementary TianoCore advisory, October 22, 2026 Beijing time; PXE prerequisites and researcher credits](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)
- [Supplementary official fix PR #13302, merged October 15, 2026 at 08:09:15 Beijing time; project-reported tests](https://github.com/tianocore/edk2/pull/13302)

[中文](../claude-edk2-18year-firmware-flaw-secondary-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
