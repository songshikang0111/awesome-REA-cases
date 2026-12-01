# Dragon Quest IX Modern：Claude辅助DS重编译，单屏界面与Windows启动修复

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-01
阶段：进行中

2026年12月1日09:34:36（北京时间），The Gaming Emporium（@TheEmporium83）介绍Dragon Quest IX Modern：recompsmith与TitanFr199在sackchief的dqix-enhanced基础上，将2009年Nintendo DS角色扮演游戏改为Windows、Linux与Steam Deck体验，并明确披露Claude辅助。目标包括把双屏探索、战斗、购物和建角改为单屏，加入16:9／21:9、地图标记、五语言及最多12倍分辨率渲染；这些是项目功能，不是本合集测量。

补读固定aad40b5e2f2e553975a7f5c43b01d6bbb0628cb0的README，提交2026年11月30日07:39:47北京时间，早于候选。文档明确将自有欧版或美版ROM的ARM代码重编译为C，链接SDL3／OpenGL及重建DS硬件行为的运行时，不能因有硬件运行时就写成普通仿真器，也不能称已恢复全部原始源码。它将现阶段称draft／试验基础，完整反编译和独立Godot重制尚进行中。文档确认Claude归因；Linux／Steam Deck列为可运行，但自动更新与HD包当时仅Windows支持。

v4.7发布于11月30日07:39:53北京时间，release明确修复v4.5／v4.6更新后缺libiconv-2.dll而不能启动的问题，称现在一起带上SDL3所需文件，并从构建工具外启动游戏作检查。不能由宣传帖倒推所有增强都在v4.7新增；同一README版本段仍写v3.2，故版本认定以release为准。

须自备合法持有卡带的ROM，不能分享ROM或含游戏数据的构建目录。本合集仅阅读原帖、固定文档与release，未构建、下载ROM或测试剧情、性能、多人及各平台，未确认AI负责每个具体组件；保持进行中。

候选封存41赞、1093浏览、1转发、0回复；不是独立游戏测试。

## 来源

- [The Gaming Emporium介绍DQIX Modern与Claude归因，2026-12-01 09:34:36北京时间](https://x.com/i/status/2127577068128891062)
- [补充固定README，提交2026-11-30 07:39:47北京时间，早于候选](https://github.com/recompsmith/Dragon-Quest-IX-Modern/blob/aad40b5e2f2e553975a7f5c43b01d6bbb0628cb0/README.md)
- [补充v4.7发布：缺DLL修复，2026-11-30 07:39:53北京时间](https://github.com/recompsmith/Dragon-Quest-IX-Modern/releases/tag/v4.7)

[English](en/dqix-modern-claude-native-recompilation.md) | [返回目录](../README.zh-CN.md)
