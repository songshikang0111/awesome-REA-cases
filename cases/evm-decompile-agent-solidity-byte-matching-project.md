# evm-decompile：让Agent从EVM字节码重建可编译Solidity，保留metadata例外

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-01
阶段：进行中

2026年12月1日01:16:27（北京时间），@aaronjmars宣布开源evm-decompile，目标是从未公开源码的EVM合约恢复可编译Solidity，供审计、集成或恢复自己丢失源码的部署使用。作者宣传任意链、任意Agent及字节完全相同；本合集补读公开README与提交元数据，固定db81a177ac2eee9f8ddbe15c3b0bdf32c748b138，提交时间为北京时间12月1日01:13:29，早于公告，作为补充项目材料。

README描述先获取链上代码与部署交易、从尾部metadata识别编译器，再由Agent恢复函数、存储、常量和事件，搜索编译设置，反复对照差异，约30轮或停滞时结束。文档要求runtime和creation code除metadata hash外一致，再以10000次以上随机调用比较结果、存储与事件，用户同意后才向Sourcify提交并读回match。这里是项目设计与要求，不是本合集跑出的成功合约数或fuzz结果。

文档明确不是作者原始源码，注释、变量名和内部结构为重建；4字节函数selector碰撞不证明名字原样恢复，未知事件或错误的完整hash可能阻止完整匹配。metadata hash因原文不同而不匹配，Sourcify是部分match而非exact_match；proxies未测，zkSync Era等非标准编译链不支持。Claude Code、Codex、OpenCode、Droid和pi标为项目已测，Gemini CLI、Cursor与Copilot尚未实测。所需Foundry、Python3.10以上与RPC，小时/美分成本预期只是项目估计。本合集未安装skill、调用RPC、运行目标或提交Sourcify，未独立核验字节匹配或通用性；REA未提。

候选封存35赞、1210浏览、3转发、3回复；10000次以上调用为文档验证设计，不是本合集实测；metadata例外与部分match不可省略。

## 来源

- [aaronjmars发布evm-decompile，2026-12-01 01:16:27北京时间](https://x.com/i/status/2127451706120159645)
- [补充固定README，提交2026-12-01 01:13:29北京时间；方法与限制](https://github.com/aaronjmars/evm-decompile/blob/db81a177ac2eee9f8ddbe15c3b0bdf32c748b138/README.md)

[English](en/evm-decompile-agent-solidity-byte-matching-project.md) | [返回目录](../README.zh-CN.md)
