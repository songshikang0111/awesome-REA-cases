# NemesIIS: Codex analyzes Exchange and SharePoint binaries, distinguishes access requirements and tests temporary protections

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-09
Stage: Analysis test

A candidate at 06:37:22 Beijing time on December 9, 2026 relays Adam Kues's Codex/Daybreak-assisted NemesIIS discovery and OpenAI's binary analysis of Exchange and SharePoint, tracing a logic-flaw chain in shared .NET software. A 07:45:15 candidate adds CVE-2026-142748, joint reporting on December 2, a December 8 patch and the IIS/ASP.NET Framework scope. These two posts are window candidates. Supplementary OpenAI and Searchlight articles both carry December 8, 2026 dates, not new window candidates or experiments by this collection.

OpenAI explains that products use the shared component differently, so exposure in one does not establish exposure in the other. The team used Codex to analyze both products' binaries and independently verified its findings in controlled research environments on systems it owned. The tested Exchange server allowed unauthenticated remote code execution; the tested SharePoint server required an account permitted to add or edit site content. This is the team's internal experimental verification of model analysis, not reproduction by this collection or an outside party, and cannot be generalized across every version/configuration. The team says it jointly reported findings with Searchlight to Microsoft and notified CISA. While Microsoft prepared a patch, Codex also helped design and test temporary protections in the lab.

Searchlight credits Adam Kues's month-long, Daybreak-assisted IIS review and reports confirming the issue on a fresh Windows installation with IIS and ASP.NET enabled and the default website unchanged: logic-based, without memory corruption, existing access or a custom application, triggerable by one HTTP request. Its advisory identifies affected IIS/ASP.NET Framework deployments on Windows Server 2012–2025, a December 2 report and CVE-2026-142748, while withholding the detailed technical write-up initially. OpenAI notes that Microsoft's update extends scope beyond Exchange/SharePoint and directs organizations to official .NET Framework deployment guidance. The candidate's ASP.NET Core exclusion and complete version matrix were not separately checked here; a summary is not an administrator's safety determination.

The original accounts support a specific AI-assisted binary-analysis, cross-product exposure and protection-testing case, but do not publish sufficient payloads, per-version environments or Codex operation records for replay. Model contribution, discovery labor and comprehensive protection success rates are not quantified. December 2–8 describes coordinated disclosure, not AI reversing duration. This collection read public articles only: no exploit code obtained or run, servers contacted, vulnerability verified or patches tested. Status remains analysis-test with author attribution, not independently proven universal exploitability or complete remediation.

December 9, 2026 sealed candidates respectively: 2 likes/300 views/0 reposts/2 replies and 0/23/0/0. Engagement does not establish impact or model accuracy.
Both original articles are dated December 8, 2026. Model analysis and controlled experiments are team reports; this collection reproduced nothing and checked no complete patch matrix.

## Sources

- [Candidate: Codex/Daybreak, binary analysis and temporary protections, December 9, 2026 at 06:37:22 Beijing time](https://x.com/i/status/2130431569353662488)
- [Supplementary candidate: CVE, December 2–8 timeline and affected scope, December 9, 2026 at 07:45:15 Beijing time](https://x.com/i/status/2130448652753645929)
- [OpenAI original: cross-product binary analysis, controlled verification and protection tests, December 8, 2026](https://openai.com/index/vulnerability-response-with-ai/)
- [Searchlight/Adam Kues original advisory: NemesIIS discovery, scope and disclosure limits, December 8, 2026](https://www.slcyber.io/research/nemesiis)

[中文](../nemesiis-codex-daybreak-exchange-sharepoint-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
