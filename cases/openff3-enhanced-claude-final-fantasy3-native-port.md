# OpenFF3 Enhanced v1.0.0：Claude辅助在既有FF3反编译上改战斗、界面与存档

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-11-30
阶段：待验证

2026年11月30日10:01:05（北京时间）的候选介绍ausnick2001发布OpenFF3 Enhanced v1.0.0，目标是《Final Fantasy III》3D重制版的原生PC增强体验。补读公开仓库固定提交fa0177376bfc0bef81ee9bbaaf7d786f7b984d68（11月30日10:04:51北京时间）README，作者明确基础反编译由Zerratar的OpenFF完成，自己最初想把整队下指令的回合改成逐人行动，后来扩展为小地图、画质及便利功能；不能把上游全部反编译归功Claude。

README明确作者全程与Claude合作，由其编写、调试大量代码并协助纹理修复。纹理另用Upscayl的标准／Digital Art模型、Fooocus局部重绘，人工合成修整，约100张难处理纹理获Panda Venom授权借用部分素材；还有Python脚本修脸及问题贴图，并用Crystal编辑器检查。AI编程与AI放大是两个不同环节，不是所有资产都从零生成。

补读v1.0.0发布记录，发布时间为11月30日08:08:47北京时间，早于候选介绍。列血条的关闭、短条、整行、长条四显示选择及六配色，弱点／抵抗颜色和弹跳提示，修正多动Boss行动条、60fps插帧闪烁与迷宫地图等。候选所列FFX式逐人战斗、战斗UI调整、59首OGG/WAV自定义音乐及Steam存档导入不全是1.0.0新加；此前发布记录分别载音乐于0.9.13、存档于0.9.12。存档转换可能有字段不符；发布说明请求出错反馈，不保证无损。

须自备已安装的Steam或GOG游戏，GOG仍未测试；Windows要求10/11 64位。v1.0.0发布记录还提供实验性Steam Deck／Linux构建，明确Deck测试很少；候选Android只是未来计划，不能写成现有支持。固定README也说明仓内FF4代码并不代表此版能玩FF4。作者几小时个人游玩判断平衡未明显受损，不是完整通关或等价性测试。本合集仅静态读文档和发布说明，没有下载游戏、纹理或发行包、构建或运行；保留unverified。固定提交晚于候选，仅作补充资料，不是新增窗口候选，REA未提。

2026-11-30候选封存20赞、897浏览、2转发、0回复；发布存在由GitHub记录支持，游戏可玩性未在本合集验证。

## 来源

- [OpenFF3 Enhanced v1.0.0功能与Claude披露的介绍，2026-11-30 10:01:05北京时间](https://x.com/i/status/2127221345029374343)
- [补充项目README：Claude分工、上游归属与使用边界，固定2026-11-30 10:04:51北京时间提交](https://github.com/ausnick2001/OpenFF3-Enhanced/blob/fa0177376bfc0bef81ee9bbaaf7d786f7b984d68/README.md)
- [补充v1.0.0发布记录，2026-11-30 08:08:47北京时间；Linux实验性、GOG未测](https://github.com/ausnick2001/OpenFF3-Enhanced/releases/tag/v1.0.0)
- [补充0.9.12发布记录：Steam存档转换及可能不一致，2026-11-26](https://github.com/ausnick2001/OpenFF3-Enhanced/releases/tag/v0.9.12)
- [补充0.9.13发布记录：59首音乐自定义，2026-11-26](https://github.com/ausnick2001/OpenFF3-Enhanced/releases/tag/v0.9.13)

[English](en/openff3-enhanced-claude-final-fantasy3-native-port.md) | [返回目录](../README.zh-CN.md)
