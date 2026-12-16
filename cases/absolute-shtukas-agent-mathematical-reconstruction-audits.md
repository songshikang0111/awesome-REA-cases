# Absolute shtukas与Serious Integers：Agent从已知数学结论反推共同框架

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-16
阶段：进行中

2026年12月16日17:24:46（北京时间），作者说自己的Agent比较josebrox/absolute-shtukas-reverse-engineering的CP-117（b7a8103a0985a4290571d5ad05059b3da0ba1f63）与artuskg/serious-integers-public（409f91fc2a2aef60c1a58abe2122811afc4a897c）。目标是从已公开的数论结论、假设和常数反推共同算术比较机制，不是二进制反编译或单纯改Lean名称。

完整候选给出交叉张量退化的有理数／数域区别、4900坐标检查、有限位连续性条件、ThreeSets到ManyTerms与和积等价的Lean4.34.1检查、类群嵌入域计数，以及递推与多项式值的条件归约。作者承认所有模数的上确界、四份张量在有理数上的情形、ThreeSets及若干前提未解决，AllPins／CoreIff导入未打包。末尾ERH表述也依赖外部导入，不能当作本合集确认扩展黎曼猜想。所谓独立论文审阅明确为AI模型检查，不是独立人类证明。

补读两个指定提交的README相关段落：分别提交于12月16日09:44:20与17:15:40北京时间，仅为项目补证。CP-117只报告log M≤24的四切不等式，完整比较与外部链仍待验证；Serious Integers研究41个数论陈述，区分允许外部Lean输入的Gate C、无外部输入的Gate D，条件预印本不给闭合分。未逐项审计文件、运行坐标脚本或Lean；不将源码存在当作证明完成，REA未提及。

候选1赞、44浏览、0转发、1回复；数学结论、模型审阅与形式化检查均未在此复跑。

## 来源

- [Agent比较两个数学研究提交的完整作者回复，2026-12-16 17:24:46北京时间](https://x.com/i/status/2133131210075545633)
- [补充CP-117固定README相关段落，提交2026-12-16 09:44:20北京时间](https://github.com/josebrox/absolute-shtukas-reverse-engineering/blob/b7a8103a0985a4290571d5ad05059b3da0ba1f63/README.md)
- [补充Serious Integers固定README，提交2026-12-16 17:15:40北京时间](https://github.com/artuskg/serious-integers-public/blob/409f91fc2a2aef60c1a58abe2122811afc4a897c/README.md)

[English](en/absolute-shtukas-agent-mathematical-reconstruction-audits.md) | [返回目录](../README.zh-CN.md)
