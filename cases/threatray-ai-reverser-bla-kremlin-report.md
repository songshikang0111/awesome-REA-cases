# BLA保护的KREMLIN样本：Threatray称签名先分流，AI再解释未知代码

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-02
阶段：分析测试

2026年12月2日00:41:59（北京时间），Threatray（@threatray）介绍自家AI Reverser对BLA保护恶意样本的检查。BLA即Blind LLM Agents，植入提示诱饵和伪构建元数据，试图消耗分析器与模型预算。帖子引用SentinelLABS在两份node.shielded.dll中发现BLA、疑似巴西银行工具包KREMLIN变种的研究；这里新增的是Threatray产品测试，不是又一份BLA工具发布。

Threatray称两份文件仍命中从普通未保护样本建立的代码签名，被归为KREMLIN；其签名以自训练ML模型找复用代码。AI Reverser再解释签名未解决的代码，作者称数分钟得到解释。它把先识别已知代码、再把模型指向有用未知部分作为默认流程，并对照SentinelLABS事先告知Agent有BLA时表现较好的观察。检测分类与模型语义解释是两层结果，不能混成完整源码恢复或通用去混淆成功率。

原帖及串文补取确认官方署名与文字；未取得样本哈希、运行日志、模型版本、提示、token账单、原始解释或独立正确性评分。数分钟没有精确起止，也不是与同一Agent盲测的控制实验。KREMLIN归类与代码解释均为厂商自报，不表示本合集核验样本恶意性、所有BLA版本可绕过或任意Agent不受影响。未下载或执行DLL，未调用产品、运行检测或复测，REA使用未明。

候选封存4赞、444浏览、2转发、1回复；两个文件、数分钟与分类均为厂商报告，不是独立基准。

## 来源

- [Threatray的BLA/KREMLIN检测与AI Reverser测试自述，2026-12-02 00:41:59北京时间](https://x.com/i/status/2127805418642588095)

[English](en/threatray-ai-reverser-bla-kremlin-report.md) | [返回目录](../README.zh-CN.md)
