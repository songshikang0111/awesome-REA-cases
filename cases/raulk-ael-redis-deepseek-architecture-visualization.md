# Redis源码变可查询架构：raulk称DeepSeek生成AEL，文档区分锚点检查与测试运行

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-11
阶段：分析测试

2026年12月11日06:02:15（北京时间），raulk（@raulvk）发布Agentic Engineering Language（AEL），并以DeepSeek Flash v4.1逆向Redis生成的AEL可视化作具体示例。Redis是C编写的数据存储系统；这里的逆向是从公开源码恢复意图、架构、行为与理由的可查询说明，不是反编译闭源Redis或重写数据库。作者说Rust、TypeScript和C已支持，Go、Python等尚待加入。

补读同日作者串，他将AEL解释为意图、架构与行为的中间表示，并说评估仍在检查和打磨。补查公开示例仓库固定提交0a42875fcb005b493c416cb77d7953a23bfdcc34（2026年12月11日04:26:15北京时间，早于候选发布），阅读总README、Redis README并抽查system.k；这些是补充文档，不是额外候选或本合集运行结果。

Redis示例固定上游e88f6acb94c77c9a5b81f0b2a8bd132b2a5c3d3c，文档报告469个实体、26个内部组件加7个外部库、5006/5006公共符号覆盖及306/306验证锚点可解析。它把AOF追加日志、RDB快照、复制和I/O线程等边界绑定到源码，供Agent修改前读取契约。零错误、零警告与零深度提醒是项目列出的预期检查结果，不是本合集重跑所得。

文档明确ael check只检查锚点解析和锁文件，不执行Redis的Tcl测试；deps下的第三方依赖被忽略，server.h伞形头也限制内部禁止依赖规则的表达。因此符号覆盖不等于行为描述全对、所有上游测试通过、形式化正确性或重建等价。DeepSeek归因来自作者帖，仓库规格本身不证明每一项由该模型独立产出。未安装AEL、拉取或执行Redis、运行检查或观看交互工作台；REA未提及，保留分析测试状态。

2026-12-11候选封存60赞、2106浏览、6转发、9回复；补取互动已变化，保留封存值。
469实体、33组件、5006/5006符号与306/306锚点均为固定文档自报；未重跑，也不是306项运行测试通过。

## 来源

- [raulk报告AEL发布与DeepSeek研究Redis，2026-12-11 06:02:15北京时间](https://x.com/i/status/2131147509338632587)
- [补充作者串：评估仍在打磨，2026-12-11 06:07:00北京时间](https://x.com/i/status/2131148704874746168)
- [固定示例仓库总README，提交2026-12-11 04:26:15北京时间](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/README.md)
- [固定Redis README：源码绑定、覆盖数字与检查不执行测试的限制，同一提交](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/redis/README.md)
- [抽查Redis system.k：需求、边界与验证锚点，同一提交](https://github.com/0xff-ai/ael-examples/blob/0a42875fcb005b493c416cb77d7953a23bfdcc34/redis/.ael/system.k)

[English](en/raulk-ael-redis-deepseek-architecture-visualization.md) | [返回目录](../README.zh-CN.md)
