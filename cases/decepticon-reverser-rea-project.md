# Decepticon Reverser：把 REA/Ghidra 静态证据接进授权安全调查

分类：应用与客户端 · REA
记录日期：2026-12-08
阶段：相关项目

2026年10月18日01:28（北京时间），@chaitanyamkj介绍Decepticon安全Agent项目，称其Reverser能接REA/Ghidra，编排16种专家，XBOW通过102/104。此前补读BitterSecurity/Decepticon公开README与专门逆向文档，确认这是授权范围内的安全调查系统，而非Adobe重建工具。仓库main当时对应0647e8bd24110960a8c8e3654a8a944647bee3d0，提交于10月17日19:34北京时间；固定仓库材料是历史实现边界，不自动代表12月版本。

该文档指定REA 6.3.0、Ghidra 12.1.4。Reverser对工作区已有二进制先检查状态，再发现该会话工具及schema并调用；网关在向Agent返回前保存原始Evidence与完整性manifest，绑定分析字节。它不替代Ghidra反编译器，不意味着安装其他provider。文档明确静态结果不证明运行时路径执行，也不保留用户编辑的Ghidra工程；不可用时退回本地radare2与分诊工具。README确有XBOW总102/104、困难7/8的成绩表，但这是项目渗透基准，不是任意目标攻破率或REA逆向正确率。本合集未复测。

12月8日20:39:37的新介绍将当时项目描述为正在更换Rust底座的本地工程栈：三平台桌面应用仍在筹备，实际本地入口是Docker Compose启动的CLI，基础服务包含LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph与沙箱，BloodHound CE、Sliver C2及REA/Ghidra专项工作负载按需启动。帖子称终端有红蓝队、计划模式与会话续跑；接Claude Code或Codex前须先运行本地服务，再注册MCP和对应skill。这些是系统集成说明，不是具体二进制已被恢复的证据。

新帖尤其提醒文档某些快捷键和斜杠命令只在main未发布变更中，源码合入不会自动更新已有镜像，因此不能把文档写有、main存在和安装镜像可用混同，也不称桌面端已可双击运行。此轮未重新读取12月仓库、release或镜像验证，上述当前状态仅归因介绍者，不用10月固定文档证明新功能。新旧架构与版本分开保留；本合集没有启动Agent、服务、攻击或目标代码，也未安装依赖。

历史候选2026-10-18 01:28；固定仓库提交2026-10-17 19:34，北京时间。
历史文档REA 6.3.0/Ghidra 12.1.4与Evidence留存；静态结果不证明运行时路径。
XBOW 102/104、困难7/8仅为项目渗透测试成绩；未独立复测，不代表逆向正确率。
2026-12-08新候选快照4赞、246浏览、0转发、6回复；CLI、Rust转型和桌面状态为介绍者报告，未核镜像。

## 来源

- [历史窗口候选：Decepticon与Reverser介绍](https://x.com/i/status/2111509697211806150)
- [公开仓库与项目基准说明](https://github.com/BitterSecurity/Decepticon)
- [历史固定提交：REA逆向集成与静态分析边界](https://github.com/BitterSecurity/Decepticon/blob/0647e8bd24110960a8c8e3654a8a944647bee3d0/docs/features/rea-reversing.md)
- [新介绍：CLI服务栈、按需负载与main／镜像边界，2026-12-08 20:39:37北京时间](https://x.com/i/status/2130281141747982514)

[English](en/decepticon-reverser-rea-project.md) | [返回目录](../README.zh-CN.md)
