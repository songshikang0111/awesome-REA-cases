# Arthas接Agent：Kiro介绍通过MCP研究运行中JVM的类与调用

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-12
阶段：相关项目

2026年12月12日06:16:18（北京时间），Kiro（@0xk7ro）列出七项Java逆向工具，其中Arthas的具体用途是附加到自己的运行中JVM，反编译已加载类、观察调用并追踪慢路径，且称现已提供面向Agent的MCP服务。这里的AI关联是让Agent通过工具接口研究既有Java程序，而不是Arthas本身使用模型恢复原始源码；按相关项目收录。

同帖还列Bytecode Viewer、Vineflower、ProGuard、Recaf、Byte Buddy和REA。传统反编译、混淆、字节码编辑和运行时插桩构成学习背景，不因并列出现就全部成为独立AI逆向成果；尤其Byte Buddy的Java agent指插桩机制，不自动指AI。作者称七仓库合计520k+星，不能当Arthas单项热度或功能证明，未采入项目热度。

补取原帖确认署名与全文，并以公开GitHub元数据确认alibaba/arthas仓库存在；未读取其MCP实现、版本文档或接入记录，未展开推广短链、附加JVM、运行目标、安装依赖或检查性能。不能由路线宣传推出任意jar均可去混淆、恢复准确源码或端到端Agent已成功；MCP功能按发帖者报告保留，未确认使用REA。

2026-12-12候选封存10赞、349浏览、1转发、0回复，属于整条路线介绍，不是Arthas独立传播。

## 来源

- [Kiro的七工具Java逆向路线，含Arthas MCP声明，2026-12-12 06:16:18北京时间](https://x.com/i/status/2131513431459004855)
- [补充公开仓库元数据确认项目存在，不作为MCP实现或运行验证](https://github.com/alibaba/arthas)

[English](en/arthas-jvm-mcp-agent-runtime-analysis-report.md) | [返回目录](../README.zh-CN.md)
