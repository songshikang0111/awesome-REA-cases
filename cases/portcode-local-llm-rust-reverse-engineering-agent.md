# PortCode：本地模型研究原程序再移植Rust，演示是脚本回放而非模型能力证明

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-22
阶段：相关项目

2026年12月22日03:25:36（北京时间），候选介绍LakoMoor/portcode：本地或自托管模型驱动的终端逆向与Rust移植Agent，标语是Port anything to Rust, with proof。补读2026年11月21日02:00:32北京时间提交3782da30a809baf33b7afc397532a8edccc60f84的README，仅作候选项目的较早文档补证，不作新候选。

文档描述固定原程序指纹、以observation/inference/unknown记追加式证据账本，逐片移植，与原程序golden输出比较；parity含数值容差、PNG差异及差分fuzz，构建与行为检查分别过关后才允许停止，修改会重开门控。提供外部观察的clean-room与可读反汇编/仿真的deep模式，列Ollama、LM Studio、llama.cpp、vLLM及Kuna等引擎。工具列举不是兼容每个模型或目标的证明，clean-room模式名也不是法律认证。

尤其文档明说UI与wordstat例子的模型是脚本回放，端到端测试基于脚本服务器；尚未对具体DeepSeek/Qwen发布做基准，软件为alpha。with proof在此是工件与对照流程，不是通用形式等价证明。未安装依赖、执行工具或重跑测试，REA未提及，按相关项目收录。

## 来源

- [PortCode本地模型逆向与Rust移植介绍，2026-12-22 03:25:36北京时间](https://x.com/i/status/2135094352586383485)
- [补充较早固定README：脚本演示、证据门控与alpha限制，2026-11-21 02:00:32北京时间](https://github.com/LakoMoor/portcode/blob/3782da30a809baf33b7afc397532a8edccc60f84/README.md)

[English](en/portcode-local-llm-rust-reverse-engineering-agent.md) | [返回目录](../README.zh-CN.md)
