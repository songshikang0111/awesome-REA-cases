# SSX Tricky的GameCube反编译：The Noble Simian报告三天AI自动化与编译器选错的代价

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-12
阶段：进行中

2026年12月12日04:16:51（北京时间），The Noble Simian（@thenoblesimian）报告正在反编译GameCube版滑雪游戏SSX Tricky，已进行三天AI自动化工作。作者说最初猜错CodeWarrior编译器版本，否则进展会更快，并称几乎没有使用permuter matching，即通过排列代码候选寻找编译匹配的过程；这不是零人工参与或已完成全游戏的声明。下一步打算让AI搜集上下文，使恢复代码更便于开发者阅读，尚未称该步骤完成。

补取原帖确认署名与文字；没有披露模型、Agent编排、编译器确切版本、函数数量、匹配比例、源码仓库、构建日志或可玩版本，配图未核读。三天是作者描述的项目进展时段，不是自动化持续运行工时或相较人工的速度倍率。不能由几乎不用permuter推出源码唯一、全字节一致或逻辑等价。

为避免同名项目串证，补读ssxdecomp/ssxtricky的固定README，提交b83311e62d58497d44c94eaa97a932a9a0de38ba于2026年10月27日00:47:16北京时间，早于本窗口。该文档明确是PlayStation 2、SLUS_203.26，而不是GameCube；其中字节匹配构建说明不能证明本帖的进度，也未确认两个项目或维护者有关系。只作排除误归并的背景来源。本条也不同于既有SSX 2012的Project Avalanche重实现。未执行工具、游戏、编译器或下载目标资产；保留进行中与作者自述边界，REA未说明。

2026-12-12候选封存0赞、75浏览、0转发、0回复；保留封存快照，不把补取浏览变化作为新热度。

## 来源

- [The Noble Simian报告SSX Tricky三天AI反编译与SSX 3进展，2026-12-12 04:16:51北京时间](https://x.com/i/status/2131483369955316057)
- [排除同名误归并：窗口前固定README明确是PS2版，不是本帖GameCube项目](https://github.com/ssxdecomp/ssxtricky/blob/b83311e62d58497d44c94eaa97a932a9a0de38ba/README.md)

[English](en/ssx-tricky-gamecube-ai-decompilation-codewarrior.md) | [返回目录](../README.zh-CN.md)
