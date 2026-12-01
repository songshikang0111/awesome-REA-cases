# vphone-cli：iOS 27研究虚拟机与Claude/Codex配置Skill的转述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-01
阶段：相关项目

2026年12月1日23:06:34（北京时间），OLDPAN（@OLDPANN）在介绍vphone-aio后另推荐vphone-cli，称后者约1.71万星、支持iOS27，利用苹果Virtualization.framework与PCC研究虚拟机技术，而非仅模拟手机界面。文中说开发者提供Agent Skill，可让Claude Code和Codex辅助配置；目标是减少iOS安全研究、逆向与调试依赖实体手机的环境准备成本。

这是具体AI可接入的研究环境，不证明AI已经逆向某款App或独立完成虚拟化层。底层源码、skill实现、版本矩阵与启动记录未审；1.71万星只是转述快照。vphone-aio的iOS26.1预越狱描述不自动作为此项目能力。

作者提出未来把虚拟机、视觉模型和自动控制接起来，记录轨迹、验证任务再训练，这是尚待开发的训练评测idea，不是已可用闭环。保留部分配置会降低macOS安全保护、不宜主力机的警告；未下载系统、改变安全设置、安装skill或运行虚拟机。REA未提，配置助手不等于已验证逆向成果。

共同候选封存3赞、109浏览、0转发、8回复；与vphone-aio分别归档，非两次AI逆向成功，版本与星数未直核。
12月2日补读Lakr233/vphone-cli README，确认Apple Silicon Mac、Virtualization.framework/PCC研究VM及Claude Code/Codex安装提示；原更新日期未核，不冒充本窗口候选。提示要求Agent先读vphone-guest-control skill、匹配Launchpad与VPhone.bundle，遇管理员密码或Recovery步骤停下问人，不自行更改SIP/boot-args，创建机器前确认固件与剩余空间。只读README，未审skill具体实现或执行；这与aio的直接降低保护要求不同，不能合并为同一安装流程。

## 来源

- [OLDPAN的vphone-cli、Agent skill与训练展望，2026-12-01 23:06:34北京时间](https://x.com/i/status/2127781408513155276)
- [补充Lakr233/vphone-cli README，12月2日只读，原更新日期未核](https://github.com/Lakr233/vphone-cli/blob/main/README.md)

[English](en/vphone-cli-ios27-agent-skill-research-environment.md) | [返回目录](../README.zh-CN.md)
