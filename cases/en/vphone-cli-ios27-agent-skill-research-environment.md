# vphone-cli: a reported iOS 27 research VM with Claude/Codex configuration skills

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: Related project

At 23:06:34 Beijing time on December 1, 2026, OLDPAN (@OLDPANN) recommends vphone-cli separately after introducing vphone-aio. It reportedly has roughly 17,100 stars, supports iOS 27 and uses Apple Virtualization.framework and PCC research-VM technology rather than a simulated phone interface. The post says an agent skill lets Claude Code and Codex help configure the environment. The concrete use is reducing physical-phone dependence when preparing iOS security-research, reversing and debugging environments.

This is an AI-accessible research environment, not evidence of AI reversing a particular app or independently building its virtualization layer. Underlying source, skill implementation, version matrix and boot logs were not audited; 17,100 stars is a relayed snapshot. vphone-aio's pre-jailbroken iOS 26.1 description is not automatically a capability of this separate project.

The author proposes connecting the VM to vision models and automation to collect trajectories, verify tasks and train agents. This is a training/evaluation idea requiring further development, not an available end-to-end loop. The warning that some configuration lowers macOS protections and is unsuitable for a primary machine is retained. No OS download, security-setting change, skill installation or VM execution occurred here. REA is unmentioned; a setup assistant is not a validated reversing result.

Shared sealed candidate: 3 likes, 109 views, 0 reposts, 8 replies. Archived separately from vphone-aio, not two successful AI-reversing runs. Versions and stars were not directly checked.
Supplementary December 2 reading of Lakr233/vphone-cli's README confirms Apple Silicon Mac, Virtualization.framework/PCC research VMs and a Claude Code/Codex setup prompt. The original update date is unchecked; this is not another in-window candidate. The prompt requires reading the vphone-guest-control skill, matching Launchpad and VPhone.bundle, asking the user at password or Recovery steps, not autonomously changing SIP/boot-args, and confirming firmware and free space before creating a machine. Only the README was read, not the skill implementation audited or executed. Unlike aio's direct protection-lowering requirements, this must not be treated as the same setup procedure.

## Sources

- [OLDPAN on vphone-cli, agent skills and future training, December 1, 2026 at 23:06:34 Beijing time](https://x.com/i/status/2127781408513155276)
- [Supplementary Lakr233/vphone-cli README, read only on December 2; original update date unchecked](https://github.com/Lakr233/vphone-cli/blob/main/README.md)

[中文](../vphone-cli-ios27-agent-skill-research-environment.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
