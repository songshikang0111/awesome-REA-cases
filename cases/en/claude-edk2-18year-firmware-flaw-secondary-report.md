# An 18-year EDK II flaw: relayed Claude research and further explanation of PXE copy errors

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Needs verification

At 00:29:04 Beijing time on December 1, 2026, MAIC (@malexc_ai) relays Anthropic Frontier Red Team research: an unnamed internal Claude model reportedly found a flaw dating to April 2008 in the open-source EDK II firmware foundation, involving remote code execution before OS loading. This is firmware-security research, not complete proprietary-firmware decompilation. The post lists CVE-2026-97631, severity 9.5/10 and a parallel Google AI discovery, crediting Claude with a patch, unit tests, backports and detection rules, an October 15 merge and potentially months of vendor rollout. Another older candidate at 03:33:27 identifies network-boot code.

Earlier supplementary reading of the CVE Program record, published October 23 at 00:32:27 Beijing time, confirms the identifier, CVSS 4.0 score of 9.5 and affected NetworkPkg through edk2-stable202608. TianoCore's October 22 advisory at 22:34:29 describes unauthenticated ICMP errors reaching a machine during IPv4 or IPv6 PXE boot and overflowing a fixed 504-byte field. An attacker knowing the firmware build may execute code in DXE; not all boot methods or servers face the same attack. The advisory credits Anthropic's Alex Matrosov and Google's Dan Holmes-Mitra without establishing model roles. Official PR #13302 merged October 15 at 08:09:15, describing bounds checks and corrected offsets, with tests reportedly failing before and passing after. Project tests were not rerun. These official materials predate this window and are not new candidates.

This window's Japanese retelling at 13:42:14 explains two independent errors in the Mode.IcmpError copy loop: using the overflow amount rather than remaining capacity as the copy length, and advancing the output position by cumulative rather than current-copy length. It also describes this path as preceding Secure Boot checks and excluding machines that only boot from local disk, attributing the 2008 origin, four revisions and model investigation without known attack patterns to Anthropic. This is new secondary explanation, not proof of universal Secure Boot failure, every model contribution or the full history. The copy errors are not an arbitrary-device remote vulnerability.

The cited Anthropic original remains unobtained. Eighteen-year history, model autonomy and authorship of all fixes/backports/detection rules remain relayed claims. A merge does not establish vendor deployment. No firmware was obtained or executed and no vulnerability or device was tested here. REA is unmentioned; AI attribution remains unverified.

Older main sealed candidate: 1 like, 345 views, 0 reposts, 0 replies. Official registration supports the CVE and CVSS 4.0 9.5, not every Claude contribution or completed vendor deployment.
This window's Japanese candidate: 1 like, 169 views, 0 reposts, 1 reply. Loop explanation is secondary evidence, not a rerun.

## Sources

- [MAIC relays a Claude/EDK II flaw, December 1, 2026 at 00:29:04 Beijing time](https://x.com/i/status/2127439779700871592)
- [Same-window retelling adds the network-boot location, December 1, 2026 at 03:33:27 Beijing time; not primary technical validation](https://x.com/i/status/2127486182905057584)
- [Supplementary CVE Program registration, published October 23, 2026 Beijing time; pre-window identifier, severity and scope](https://cveawg.mitre.org/api/cve/CVE-2026-97631)
- [Supplementary TianoCore advisory, October 22, 2026 Beijing time; PXE prerequisites and researcher credits](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)
- [Supplementary official fix PR #13302, merged October 15, 2026 at 08:09:15 Beijing time; project-reported tests](https://github.com/tianocore/edk2/pull/13302)
- [This window's Japanese retelling: two copy-loop errors and PXE limits, December 1, 2026 at 13:42:14 Beijing time](https://x.com/i/status/2127639387479703801)

[中文](../claude-edk2-18year-firmware-flaw-secondary-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
