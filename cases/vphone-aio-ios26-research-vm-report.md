# vphone-aio：Mac上iOS 26.1越狱研究虚拟机的转述

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-01
阶段：相关项目

2026年12月1日23:06:34（北京时间），OLDPAN（@OLDPANN）介绍两个不同项目，其中vphone-aio被描述为在Mac上运行预装越狱环境的iOS26.1虚拟机，无需额外实体iPhone。用途是提供iOS安全研究、逆向与调试环境；本条收录相关基础设施，不是某个应用已被AI逆向完成的报告。

同帖重点推荐的vphone-cli另立条目。文章后半的苹果Virtualization.framework、PCC研究虚拟机、iOS27和Agent配置skill按其对vphone-cli的描述归档，不替vphone-aio证明全部具备。vphone-aio约8400星是帖子快照，未直核GitHub。补取原帖确认署名与正文，没有审源码、版本兼容表、许可证或实际启动；部分配置可能降低macOS安全保护的风险按整帖保留，不给操作步骤。完整手机Agent训练、轨迹采集和评测是作者未来设想，不是已交付系统；未下载系统镜像或运行虚拟机，REA及逆向时AI参与未知。

共同候选封存3赞、109浏览、0转发、8回复；两个项目共用一帖，不是两次独立验证，星数为转述。
12月2日补读README定位34306/vphone-aio，作者确实建议改用Lakr233/vphone-cli获取更新，确认自身为iOS26.1预越狱整包；文档要求降低SIP/AMFI保护并预留大量磁盘空间。没有下载整包或改变设置。原文档更新日期未核，这是补证而非候选或新增启动实测；底层源码与许可未审。

## 来源

- [OLDPAN介绍vphone-aio与另一个vphone-cli项目，2026-12-01 23:06:34北京时间](https://x.com/i/status/2127781408513155276)
- [补充34306/vphone-aio README，12月2日只读，原更新日期未核](https://github.com/34306/vphone-aio/blob/main/README.md)

[English](en/vphone-aio-ios26-research-vm-report.md) | [返回目录](../README.zh-CN.md)
