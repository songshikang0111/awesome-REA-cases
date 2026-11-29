# BlackPhoenix：DarkFibre称改DSH编排器，以三模型决策约束逆向Agent

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-11-29
阶段：相关项目

2026年11月29日20:59:09（北京时间），DarkFibre（@Darkfibr3）介绍团队内部的BlackPhoenix。他说取用开源DSH（Deepseek harness），修改Swarm Orchestrator，并整合其Super-Agent／Parallel Orchestration原型。目标是让安全研究的Agent群遵守授权范围，包含取证、策略与Reverse Engineering任务；它是研究工作台，不是已展示某一二进制被恢复的案例。

作者描述三个分别运行不同模型的决策面板，对群Agent快速作go/no-go决定；大主管模型监督活动，另有大型专家Agent。内部低延迟HTTP路由用于约束范围，作者称Agent一越界就立即送入沙箱，但没有给规则、网络隔离机制、威胁模型或越界测试，因此不能认证其能可靠阻止未授权操作。

作者说内部运行两周，优于Artex、cyberstrike等简单harness；这只是主观比较，未提供统一基准、模型名单、目标软件、源码或日志。补取原帖确认署名，按related-project收录具体编排方案，不将安全宣言升级成已核验能力。本合集未部署或运行工作台，REA未提。

2026-11-29候选封存：1赞、23浏览、0转发、1回复；不是工作台基准。

## 来源

- [DarkFibre介绍BlackPhoenix内部编排与两周运行，2026-11-29 20:59:09北京时间](https://x.com/i/status/2127024568120348890)

[English](en/blackphoenix-dsh-swarm-scoped-reversing-workbench.md) | [返回目录](../README.zh-CN.md)
