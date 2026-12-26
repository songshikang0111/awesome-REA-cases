# Batman & Robin原生重建：Claude Code、1343个C函数与分层行为对照

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-22
阶段：分析测试

2026年12月22日03:36:30（北京时间），介绍帖归功crabsmack以Claude Code和segagenesisrecomp重建1995 Mega Drive／Genesis版The Adventures of Batman & Robin，报告v1.7.2的Windows/Linux原生移植、插值至1000FPS但保留60Hz逻辑、回滚联机与成就。v1.7.2修Linux执行权限、启动器集成和升级保留设置为帖子报告。

补读2026年12月24日09:42:27北京时间提交8af379f7ef23f8dd4e3d0b5be3d16c4940f927de的README；这是窗口后补充，不冒充v1.7.2当天内容。文档列1343个已命名反汇编函数及对应C实现，先反汇编重建ROM字节一致，再以参考模拟器逐帧检查重编译，最后在209段TAS、分支fuzz与12个boss录制中对照C原生状态，共1270万同步点。完整TAS的130772帧是另一层检查，不能与同步点合并成独立样本总数。

固定文档另列Android支持，但不倒填为候选当天已发布。原生运行不仿真68000 CPU，仍依赖用户自备美国版ROM的数据。默认宽屏gameplay模式会让更宽区域敌人激活，自动检查是原4:3；因此通过原版检查不证明增强模式行为完全等价。1000FPS是插值设置上限，不是千次每秒游戏逻辑。

联机测试为同机真实进程、模拟单向120ms/10%丢包及Windows/Linux构建对连，不能当真实互联网广泛测试。MIT原创代码不授游戏权利，底层引擎PolyForm Noncommercial使构建不可商用。已读文档但未获取ROM、重建、播放音频或重跑比较；所有测试为项目自报，REA未提及。

候选封存108赞、2891浏览、21转发、2回复；文档补读不是独立复现。

## 来源

- [crabsmack／Claude Code的Batman & Robin v1.7.2介绍，2026-12-22 03:36:30北京时间](https://x.com/i/status/2135097095107563959)
- [窗口后补充固定README：分层对照、Android与行为边界，2026-12-24 09:42:27北京时间](https://github.com/crabsmack/batmanrobin-pc/blob/8af379f7ef23f8dd4e3d0b5be3d16c4940f927de/README.md)

[English](en/batman-robin-crabsmack-claude-native-rebuild.md) | [返回目录](../README.zh-CN.md)
