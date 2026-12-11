# Canvi：把Claude artifacts式协作画布带到自己的tailnet与任意Agent

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-12
阶段：进行中

2026年12月12日00:30:01（北京时间）的工具周报称，0xSero逆向Claude artifacts，使这种Agent生成页面、读者编辑反馈的工作方式可用于任意Agent。目标是把交互产物与会话反馈带到自己的Tailscale私有网络，而不是恢复Claude模型权重或服务端源码。周报说Agent一条命令发布页面或报告，人打开链接编辑、评论，再把评论送回对应Agent会话。AI关联是Agent产物与反馈工作流；具体逆向使用的模型、工具和方法未说明。

补读sybil-solutions/canvi公开README，固定到2026年12月11日09:14:20北京时间提交d60390e5ec738a1cc60ec40be32b0fd74fb921e4，早于本轮候选，仅作项目背景核对。文档描述单Go二进制、一个数据目录、以Tailscale身份登录，支持HTML页面和design、slides、doc、sheet、whiteboard五类编辑器，发布版本可回看或恢复；CLI和skill接口不绑定模型或harness。服务部署要求开启MagicDNS与HTTPS证书的tailnet，安装流程会写Agent规则并启动服务，本合集没有执行。

文档还自述2026年12月由四个攻击Agent会话发现31项问题、26项修复、5项保留为设计限制，并称60个端到端测试使用真实服务、CLI和Chromium，只替换t3命令为stub。这是项目自述，未查测试执行记录或重跑；也不是Claude artifacts行为一致性测试。沙箱、身份隔离和评论签名是文档设计，不是本合集安全认证。

保留进行中状态：已读固定项目文档，未运行代码、安装依赖、接入tailnet或向Agent发评论；没有取得逆向笔记、原目标对照或支持任意Agent的兼容矩阵。周报其余备份、GDPR和人机协作工具不因同帖出现而都被当逆向项目。REA使用未说明。

2026-12-12候选封存9赞、1273浏览、3转发、2回复；为整条五工具周报，不是Canvi单项热度。

## 来源

- [候选工具周报：转述0xSero逆向Claude artifacts并介绍Canvi，2026-12-12 00:30:01北京时间](https://x.com/i/status/2131426285612052704)
- [窗口前项目README：2026-12-11 09:14:20北京时间固定提交，功能与安全自测说明](https://github.com/sybil-solutions/canvi/blob/d60390e5ec738a1cc60ec40be32b0fd74fb921e4/README.md)

[English](en/canvi-claude-artifacts-tailnet-agent-canvas.md) | [返回目录](../README.zh-CN.md)
