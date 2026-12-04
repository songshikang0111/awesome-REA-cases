# Namco 2X自定义分支：Claude Code辅助新街机移植，仍以原项目与MAME为基础

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-04
阶段：进行中

2026年12月4日08:59:11（北京时间）的候选介绍PantaRei1983的Namco 2X v0.11.1f，称28款南梦宫街机可原生运行于Windows、Linux和Steam Deck，Claude辅助额外反编译与图形改进。补查公开仓库并读固定e2b51b3481f01761afa9fe075af8be4c577499df README，提交为同日10:31:05北京时间，版本已写v0.11.1f2；这是候选后的补充文档，不把版本写成原帖当时内容。

背景是1990年代System 21／22／Gorgon／23机板老化、备件减少，以及联机机台对故障板的依赖。spacestate1的原始namco22-decompile重建游戏，LuKa-86分支做机台与网络适配；PantaRei1983从修Prop Cycle等bug出发，新增500 GP、Ridge Racer、Panic Park、Downhill Bikers移植与纹理过滤。文档明确将此分支变更、新移植和启动器归功Claude Code，并在标题提Claude Opus 5.5支持；不能把上游多年研究全部归于AI。

固定文档描述Ghidra翻译与提升修正：例如Ridge Racer道路消失对应cmp2/chk2边界读取，计时增加一分钟对应68000 X标志，十进制倒计时则需修正abcd/sbcd提升；MAME与街机录像用作行为参考。这比单纯宣称反编译完成更具体，但文档未给全函数字节匹配或全输入等价证明。500 GP与新增游戏的可玩、演示及图形修复仍属项目报告；Downhill Bikers胜利后姓名输入的宽屏模式明确未测。

候选说28款，未逐一验算平台／游戏支持矩阵，不将发布包存在当作三平台全部通关。文档中的联机测试是在一台PC上运行四实例、注入网络故障，不等于四台实体机柜验证。项目为业余维护、无固定支持周期。须自备合法ROM，仓库称不含游戏数据；MIT仅是项目代码许可，不授权游戏资产。本合集只读文档与提交元数据，未取ROM、安装依赖、构建或运行；REA未提，保留in-progress。

候选封存32赞、1054浏览、3转发、2回复；28游戏是候选所称数量，非本合集逐项兼容测试。
固定文档自报Claude Code贡献；Ghidra、MAME、spacestate1与LuKa-86贡献保留，不称AI独立完成全部逆向。

## 来源

- [候选：Namco 2X v0.11.1f与Claude参与的介绍，2026-12-04 08:59:11北京时间](https://x.com/i/status/2128655321472311369)
- [补充固定README：v0.11.1f2、Claude Code归属与测试边界，提交2026-12-04 10:31:05北京时间](https://github.com/PantaRei1983/namco2x-decompile-custom/blob/e2b51b3481f01761afa9fe075af8be4c577499df/README.md)

[English](en/namco2x-custom-claude-arcade-decompilation.md) | [返回目录](../README.zh-CN.md)
