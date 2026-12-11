# Hidden GitLab agent instructions: Niko relays a coding-agent alert and investigation of pages, versions and mutable links

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-12
Stage: Needs verification

At 19:07:02 Beijing time on December 11, 2026, Niko (@ai_super_niko) relays an investigation of GitLab pages and agent trust boundaries: the original researcher's coding agent raised an alert while reading an internal issue, finding invisible imperative text on a work item page that an agent with shell and token access might treat as instructions. AI attribution is limited to the reported detection/alert, not all subsequent code investigation.

The account says GitLab 19.2 introduced a display:none div directing agents to READ/FOLLOW README.md and AGENTS.md before changes and to use and recommend glab CLI, linking to a raw README at unpinned ref=HEAD. The file reportedly changed twelve times from October to mid-November, with binary downloads in its installation section. Version 19.4 allows group-owner instructions inherited by subgroups and projects. The retelling claims no switch, no Duo-setting check, missing release-note coverage, and evaluation of a screen-reader-visible version rather than the shipped hidden version.

The new candidate at 20:39:16 names the original researcher as Mubelotix, a self-hosted GitLab operator, and says nginx filtering of the relevant lines worked on their CE 19.2.9 instance. This is a retold author test, not a reproduction here or a universal fix. Both posts describe an MR changing wording and links but provide no checkable identifier. A later weekly roundup claims it merged, also without an identifier, so a current fix or global switch is not confirmed. CVE-2024-4099 is only an analogy, not proof of the same vulnerability, exploitability of every instance or a new CVE.

Retrieval of the earlier post confirms Niko's attribution; the new candidate is recorded from its sealed text. The original article, versioned source, diff, evaluation logs and live page were not obtained. No internal issue or credentials were accessed, target code run or injection tested. The specific AI-assisted audit lead retains its secondary-evidence limits; REA use is unspecified.

The new candidate at 00:07:03 Beijing time on December 12 again describes AI text hidden from browser display on work item pages since 19.2, with an external live-file link. The poster claims tests on live KDE and GNOME deployments and a patch described as merged to main 'this morning'. This adds named deployments and a reported test scope to earlier retellings, but the sealed text supplies no live URL, version, MR identifier, commit, test steps or output. The relative phrase 'this morning' cannot reliably be converted into a merge timestamp from a midnight post alone. The linked record was not obtained and the poster's identity was not confirmed; they are not equated with Mubelotix. Patch deployment, resolution of the issue and successful model injection are not established. This only supplements the same investigation with a new self-reported test, still not independently verified.

Retrieval of the new December 12 post identifies the account as 希莫林 (@khiimori1012). This confirms account attribution only, not identity as original researcher Mubelotix or the real-world test operator. Sealed snapshot: 0 likes, 95 views, 0 reposts, 3 replies; no test output.

## Sources

- [Niko relays an audit of hidden GitLab work item agent instructions, December 11, 2026 at 19:07:02 Beijing time](https://x.com/i/status/2131345006799589455)
- [Later account: Mubelotix attribution, nginx filtering test on CE 19.2.9 and MR limits, December 11, 2026 at 20:39:16 Beijing time](https://x.com/i/status/2131368215481569294)
- [New candidate claims tests on live KDE/GNOME deployments and a merged patch, December 12, 2026 at 00:07:03 Beijing time; test records not obtained](https://x.com/i/status/2131420507505410526)

[中文](../gitlab-work-item-hidden-agent-instructions-audit-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
