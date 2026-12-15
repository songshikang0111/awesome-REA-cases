# Wave Race: Blue Storm原生重编译：Claude署名开发记录、VR与动感平台遥测

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月15日09:49:29（北京时间）的介绍称，Ethan Nicholas把任天堂2001年GameCube游戏Wave Race: Blue Storm通过gcn-recomp静态重编译带到Windows、Apple Silicon macOS、Meta Quest 3与Apple Vision Pro，并将开发史归因Claude辅助。用途是保留原竞速游戏，增加第一人称、VR和动感平台遥测，不是把它当作全新AI生成游戏。

补读ethannicholas/bluestorm-recomp固定提交3d864805fb781354d59c95a5a9715302b62984ab的README与最近四次提交。该修订原日期为10月28日23:58:07北京时间，早于候选窗口，只补充既有实现背景。README说明PowerPC可执行文件提前翻成C，配虚拟硬件运行层；“无模拟器”不等于不模拟图形、音频和寄存器。gcn-recomp是子模块，游戏特有布局、转译控制表与VR回答在本仓库。所读四个提交均有Claude Opus 5.5共同作者标签，仅证实署名，不证明每项实现或研究均由模型独立完成。

文档只支持北美GWRE01并检查原可执行文件哈希；Windows分x64/ARM64、macOS限Apple Silicon，PCVR使用OpenXR，动感平台通过SimRacingStudio格式UDP遥测。README列可选60fps但保留已知问题提醒，首次着色器编译可能卡顿；未把这些功能列表当作所有关卡、头显和运动平台的已测兼容性。候选称目前须源码构建，无预编译发行包；没有核当前发行页。

项目不分发游戏代码与素材，要求自备合法光盘镜像；MIT只覆盖原创实现。已读固定文档和提交署名，未下载游戏、子模块或构建产物，未安装依赖、运行重编译、VR或遥测测试。按进行中的AI辅助游戏保存项目收录，REA未说明。

候选14赞、764浏览、0转发、1回复；所读提交标签不是自主完成或运行正确性证明。

## 来源

- [Wave Race: Blue Storm原生重编译与Claude开发归因介绍，2026-12-15 09:49:29北京时间](https://x.com/i/status/2132654243437838568)
- [补充固定README：2026-10-28 23:58:07北京时间修订，早于窗口](https://github.com/ethannicholas/bluestorm-recomp/blob/3d864805fb781354d59c95a5a9715302b62984ab/README.md)
- [同修订提交记录的Claude共同作者标签，仅作归因证据](https://github.com/ethannicholas/bluestorm-recomp/commit/3d864805fb781354d59c95a5a9715302b62984ab)

[English](en/wave-race-blue-storm-claude-gcn-static-recompilation.md) | [返回目录](../README.zh-CN.md)
