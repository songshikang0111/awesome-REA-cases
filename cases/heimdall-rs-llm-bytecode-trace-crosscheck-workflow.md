# heimdall-rs接Agent：从未验证合约字节码到伪代码，再用执行轨迹互查

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-17
阶段：相关项目

2026年12月17日18:16:15（北京时间），候选介绍四种Web3安全工具，其中具体提出用Rust项目heimdall-rs研究没有验证源码的EVM智能合约：先反编译字节码、解码交易和读取trace，再交Claude Code或Codex研判，并称反编译支持可选LLM后处理。目标是理解部署后合约的程序行为，不是研究区块链密码算法。其余Medusa、DeFiHackLabs与LiteSVM在帖中分别是通用模糊测试、历史事件复现库和状态沙箱；未报告它们开展独立AI逆向项目，不各建案例。

补读Jonathan Becker维护的Jon-Becker/heimdall-rs固定README，提交9de15de029ac1128c7c7566672d472f104a9747a为10月10日04:24:14北京时间，早于窗口，用于确认目标与六类工具能力：反汇编、控制流图、反编译、存储读取、calldata与交易trace解码。该README没有展示候选所称LLM后处理方法或评测，因此AI接入和限制仍归因介绍者，不据文档验证准确率。

帖子提醒重度Yul内联汇编、控制流混淆或L2定制预编译可使伪代码无法重编译，要求用原始trace互查，不能把启发式名称当原源码。这是具体工作流建议，不是某份合约分析成功或漏洞确认。未给目标地址、输入输出、模型版本、延迟或准确率，未安装工具、访问RPC、运行PoC或执行链上交易；REA未提及。

候选封存0赞、55浏览、0转发、0回复；其他工具的星数和925起事件不是本工具的逆向效果。

## 来源

- [四工具介绍中的heimdall-rs／LLM／trace互查工作流，2026-12-17 18:16:15北京时间](https://x.com/i/status/2133506552057221226)
- [补充固定README，提交2026-10-10 04:24:14北京时间，窗口前；确认项目和工具范围](https://github.com/Jon-Becker/heimdall-rs/blob/9de15de029ac1128c7c7566672d472f104a9747a/README.md)

[English](en/heimdall-rs-llm-bytecode-trace-crosscheck-workflow.md) | [返回目录](../README.zh-CN.md)
