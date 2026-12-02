# Devin接入Magpie的接口疑问：用户从插件说明读到Windsurf protobuf RPC

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-02
阶段：相关项目

2026年12月2日16:39:06（北京时间），lb7666（@pocoxliu）在Magpie讨论中摘录一个Devin插件说明：聊天经Windsurf API服务器发送，与CLI一样使用POST的protobuf Connect RPC，采用Basic授权，WINDSURF_API_SERVER_URL可改变服务地址。原帖授权值已是占位符，本文不提供或访问任何凭据。补取父帖16:35:33只确认讨论对象为magpie。

作者据说明判断这是纯逆向调API，建议检查Magpie到底如何带出每个模型；对比称Claude是通过原生TUI，主观认为较稳。这是具体客户端互通机制的读文报告，AI是被接入的服务，未说明AI亲自逆向插件或接口，所以保留为相关项目、REA未知，不写成AI已完成协议破解。

未取得插件仓库或版本、完整RPC路径、消息定义、请求响应、认证来源或可用性测试；不能从环境变量与接口描述推断已经在Magpie成功运行Devin，或原生TUI必然更稳定。未调用服务、提取令牌、执行插件或改变配置。与既有Magpie中转注入比较目标不同，此条只记录Devin适配机制与待核边界。

候选封存1赞、16浏览、0转发、1回复；协议和稳定性均为读文者转述。

## 来源

- [lb7666读Devin插件说明并评论Magpie适配，2026-12-02 16:39:06北京时间](https://x.com/i/status/2128046286658019639)
- [补充父帖：Niapya确认magpie语境，2026-12-02 16:35:33北京时间](https://x.com/i/status/2128045393879670824)

[English](en/devin-windsurf-connect-rpc-magpie-adapter-report.md) | [返回目录](../README.zh-CN.md)
