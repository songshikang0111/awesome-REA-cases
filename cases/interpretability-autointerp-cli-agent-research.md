# AutoInterp：让Claude或Codex分阶段研究语言模型内部机制

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-01
阶段：进行中

2026年12月1日19:57:37（北京时间），Gyomei导读列AutoInterp，称Agent选三篇相关论文、下载并提出研究问题。补查找到akozlo/AutoInterp，固定53b4a01f README（提交2026-04-17T19:43:16Z，窗前背景）明确以研究问题为输入，将LLM机制可解释性研究拆成模块阶段，主要由Claude CLI或Codex CLI子进程执行，若干阶段有模型API后备，输出原始分析、可视化与研究报告。

README明确非常早期、可能有bug；Python3.8以上及依赖、CLI或API访问是前提，部分模型需下载权限，文档也列可选Docker或项目venv。这里仅确认公开工作流，三论文步骤是导读转述，未逐段核实现；没有报告质量、复现、成本或新机制发现记录，不能把自动报告当正确科学结论。未安装依赖、访问密钥、下载论文或启动Agent；不将七库统一归于Anthropic，REA未提。

共同候选封存0赞、61浏览、0转发、0回复；早期工作流存在不代表科学结果已验证。

## 来源

- [Gyomei导读中的AutoInterp，2026-12-01 19:57:37北京时间](https://x.com/i/status/2127733856765624781)
- [补充AutoInterp固定README，提交2026-04-17T19:43:16Z，窗前文档](https://github.com/akozlo/AutoInterp/blob/53b4a01fee0d0ac5851a620106e8371737973539/README.md)

[English](en/interpretability-autointerp-cli-agent-research.md) | [返回目录](../README.zh-CN.md)
