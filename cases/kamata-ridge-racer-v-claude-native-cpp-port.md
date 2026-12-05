# Kamata重建《山脊赛车V》：转述Claude写C++、私有参考构建作对照

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-05
阶段：待验证

2026年12月4日01:58:00（北京时间），The Gaming Emporium（@TheEmporium83）介绍danisandoval的Kamata v1.0.0：把Namco于2000年在PlayStation 2发行的Ridge Racer V重新实现为原生C++ Windows程序，保留驾驶、对手AI与竞赛机制，并支持现代显示和控制器。帖子将开发归功Anthropic Claude编码Agent，称用私有PS2Recomp参考构建做自动模拟精度对照；没有公开该对照的用例、覆盖率或日志，不能写成全游戏等价。

宣传列90／120／144／240Hz和不封顶渲染、VRR且游戏速度不变；可调分辨率、TAA、NVIDIA DLAA、AMD FSR 2，以及车辆反射与环境阴影光追。光追、DLAA与FSR明确是实验性。模式列Grand Prix、Time Attack、Duel、车库和回放，另称输入延迟降低、加载变快、存档可移植，但未给测量。Steam Deck在Gaming Mode以90Hz测试、震动和自动设置均是报道说法，不是本合集真机验证。

要求用户自备北美PS2版SLUS-20002的CHD，Windows 10／11 64位、DirectX 12与约700MB额外空间；Linux和Deck走Proton 10，不是原生Linux构建。GPL-3.0为报道所称许可证，不授权原游戏资产。补取原帖确认署名与完整正文，但未核仓库、发布包、许可证文件或私有参考，未观看验证演示、获取游戏、构建或运行代码。保留二手报告及未核验状态，REA未提。

2026年12月5日12:44:36的新候选介绍Kamata v1.1.1，仍将开发归功danisandoval和Claude编码Agent及私有原版参考构建。帖子报告新增或改进实验性光追照明（阳光、路灯、隧道、车灯）、反射和阴影，120／144／240Hz与VRR帧节奏，游戏内图形／显示／输入／音频菜单，环境音恢复、Grand Prix回放音乐及低内存流播；另报夜赛DLAA／FSR修正、AMD／Intel光追兼容修正和可选更新检查。仍列D3D12、不封顶渲染、4K／自定义分辨率与原60Hz竞赛模拟，未给新的性能或精度对照。

自备北美SLUS-20002 CHD、Windows 10／11 x64与D3D12硬件要求不变，Linux／Deck仍走Proton 10；光追、DLAA和FSR仍实验性，旧进度／设置可迁移仅据帖子。新帖署名未能补核，没有取得v1.1.1源码、发行页或私有测试日志，不把版本与修正清单写成实测成果。

原候选38赞、918浏览、3转发、1回复；不以补取热度覆盖封存快照。90Hz与忠实机制为二手自报，未独立测量。
v1.1.1候选封存7赞、413浏览、0转发、1回复；更新清单未经独立测试。

## 来源

- [TheEmporium83转述Kamata v1.0.0、Claude与私有PS2Recomp对照，2026-12-04 01:58:00北京时间](https://x.com/i/status/2128549327614226596)
- [Kamata v1.1.1照明、帧节奏与菜单更新转述，2026-12-05 12:44:36北京时间](https://x.com/i/status/2129074437567700999)

[English](en/kamata-ridge-racer-v-claude-native-cpp-port.md) | [返回目录](../README.zh-CN.md)
