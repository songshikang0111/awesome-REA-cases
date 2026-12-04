# TsukiREbuild重建月姬引擎：Claude写多数JS／WebGL2代码，存档互通有范围

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-04
阶段：进行中

2026年12月4日05:42:32（北京时间），The Gaming Emporium（@TheEmporium83）介绍waifwu的TsukiREbuild：把TYPE-MOON的2021年月姬重制版Tsukihime -A piece of blue glass moon-引擎改写为JavaScript和WebGL2，读取原游戏脚本与媒体，而非主机仿真。作者借助Claude、人工定目标与逐项游玩判断，多数代码由AI编写；此归因得到补读固定README确认。

所读8c3fd2661db2bb702864e39b8c229224ea793b8e提交于12月4日01:58:28北京时间，早于候选。文档称Ghidra用于反编译，原生移植起自SuperMarioWonderRecomp框架，离线用过Ryujinx着色器转换器；不是AI凭空恢复全部引擎。项目按原作逐帧对照表现，并列脚本测试和parity audit入口，但本合集未核完整报告或运行测试，不认证全游戏等价。

Chrome／Firefox运行，桌面版是Electron；Windows有包，macOS与Linux须源码构建，Android要求8以上，Safari未支持。候选称葡语与俄语部分完成，但固定README已称12月3日收到完整葡语故事包；俄语只到Arcueid全线及Ciel第14日首分支，其余回退英文，西语仍计划2027年初。更新不会丢进度是项目说法，不是迁移验收。

尤其不能将跨平台存档宣传理解为完整Switch槽位互通：README说savedata000导入导出设置与全局进度，原文件140个存档记录不读写，往返保留原字节；Web端自身的存档、快存与自动存档仍独立。媒体不在源码仓库，但项目网站和应用称分发原作转换资产，非商业与支持正版声明不等于版权许可；本合集只链接研究文档，不取得、分发或运行游戏资产。未构建或观看实际运行，REA未提，按进行中项目记录。

封存5赞、496浏览、0转发、0回复；只读项目README，逐帧对照与更新保护为项目陈述，未独立复测。

## 来源

- [TheEmporium83转述TsukiREbuild的平台、Claude与存档能力，2026-12-04 05:42:32北京时间](https://x.com/i/status/2128605833055379694)
- [候选前01:58:28固定README：AI归因、存档范围、翻译与资产边界](https://github.com/waifwu/TsukiREbuild/blob/8c3fd2661db2bb702864e39b8c229224ea793b8e/README.md)

[English](en/tsukirebuild-tsukihime-claude-js-webgl-engine.md) | [返回目录](../README.zh-CN.md)
