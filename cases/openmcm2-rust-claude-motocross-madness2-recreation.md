# OpenMCM2：Claude辅助Rust重建Motocross Madness 2与免费替代素材

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-12
阶段：进行中

2026年11月26日07:12:26（北京时间），The Gaming Emporium（@TheEmporium83）介绍crspytopgn的OpenMCM2 v0.8.3：用Rust从头重建Rainbow Studios在2000年的Motocross Madness 2越野摩托游戏，并归功Andrew Boudreau的前置反编译项目与Claude Code辅助开发。帖列多平台、重建物理、最高240FPS、FSR、赛道编辑导出、陀螺仪控制、回放编辑、联网榜单和可驾驶场景载具；这些均是介绍方的功能口径，不是本合集实测。

此前补读公开仓库固定提交b39aae728be0dd71edf634976706da160c9625fe的README，提交时间为11月26日07:32:10，晚于旧候选，是旧窗口的补充文档，不是本轮新候选。README明确是一个粉丝用Claude Code协助开发，并逐次试骑对照原游戏；未给量化等价测试，不能把原版手感的描述当完整物理恢复或240FPS稳定性证明。文档确认macOS Metal、Windows DX12／Vulkan、Linux Vulkan及WebGPU路径，列赛道编辑、回放与跨浏览器／桌面联网，并说明Free Pack有38条新赛道和替代美术。

引擎仓库不含原游戏文件；原画面需自有游戏或单独取得免费demo，替代包可不使用原游戏素材。demo其余赛道重建只保留路线与场景，地面和跳台是项目自己的，并非恢复全部原版赛道。文档里的许可与本地不上传说法未做全资产或网络审计。

2026年12月12日12:45:08，同一介绍者发布v0.9.10进展，新增明确列出1998年Motocross Madness的赛道、车辆、骑手、动画和引擎声音导入、初次设置后的浏览器离线游玩、可选AI辅助纹理增强、移动触控，以及HDR、环境光遮蔽、皮肤编辑、在线榜单与ghost race等功能描述。仍称Claude Code辅助开发并与原作测试，另致谢Daniel修正与增强；38条免费赛道并非本轮新增38条。补取确认全文、署名和视频附件存在，未观看视频或读取v0.9.10源码／release／测试，旧固定README不能证明新版全部特性。初代支持不等于初代全游戏字节或物理等价，AI纹理增强也不代表所有纹理都用AI。未下载游戏、安装依赖、运行引擎或浏览器演示；REA未提。

旧候选封存3赞、149浏览、1转发、0回复；240FPS为旧转述上限，未测性能。
2026-12-12新候选16赞、656浏览、3转发、0回复；新版功能为介绍方报告，未独立运行。

## 来源

- [The Gaming Emporium介绍OpenMCM2 v0.8.3，2026-11-26 07:12:26北京时间](https://x.com/i/status/2125729354743222498)
- [补充固定README：Claude角色、平台、替代素材及原游戏边界，提交2026-11-26 07:32:10北京时间](https://github.com/crspytopgn/openmcm2/blob/b39aae728be0dd71edf634976706da160c9625fe/README.md)
- [The Gaming Emporium介绍v0.9.10与初代素材导入，2026-12-12 12:45:08北京时间](https://x.com/i/status/2131611283619246497)

[English](en/openmcm2-rust-claude-motocross-madness2-recreation.md) | [返回目录](../README.zh-CN.md)
