# WiREBench：用移动应用私有网络加密协议评测Agent的黑箱逆向

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-07
阶段：分析测试

2026年12月7日15:05:24（北京时间）的候选分享WiREBench论文。展开链接并阅读arXiv:2612.06370v1摘要与提交记录：Alexandra Maxwell、Robin Rheem、Mona Wang、Benjamin Mixon-Baca、Tianneng Shi、Jeffrey Knockel、Ali Aldakheel、Basel Alomair、Prateek Mittal与Dawn Song于12月2日21:55:34 UTC提交，页面标NeurIPS 2026 Evaluations & Datasets Track接收。该论文是窗口前补证，不把候选分享日期当实验或论文首发日期。

作者提出从真实流行移动应用抽取的live benchmark，用22个协议、61个子任务检查Agent能否串联二进制分析与动态应用插桩，识别并利用私有网络加密中的历史漏洞。目标不是仅生成可读伪代码，而是端到端黑箱协议与漏洞研究。摘要另称把流程用于628应用采用的228协议，识别并确认63个协议漏洞；这些是论文作者的计数，不是63应用、63已披露CVE或本合集确认。

本轮只读摘要和书目信息，未读完论文、取得任务集、模型分项成绩、协议清单、受影响版本、披露记录或维护者确认，也未审源码或运行插桩。因此不添加模型排行榜、成功率、具体攻击步骤或现在仍可利用的结论。REA使用未说明；保留analysis-test，表示作者研究评测，不表示本合集复现。

候选封存0赞、20浏览、0转发、0回复；22／61与228／628／63均是论文摘要自报，非本轮新测。

## 来源

- [WiREBench论文分享，2026-12-07 15:05:24北京时间](https://x.com/i/status/2129834643826278553)
- [补充论文v1摘要与提交记录，2026-12-02 21:55:34 UTC，窗口前](https://arxiv.org/abs/2612.06370v1)

[English](en/wirebench-real-world-black-box-app-agent-benchmark.md) | [返回目录](../README.zh-CN.md)
