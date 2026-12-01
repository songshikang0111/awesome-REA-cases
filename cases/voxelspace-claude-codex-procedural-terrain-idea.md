# VoxelSpace自制地形：给Claude或Codex的2.5D算法重建idea

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

2026年12月2日00:30:00（北京时间），黑箱之外（@BeyondTheBoxCN）介绍s-macke/VoxelSpace，并给Claude Code或Codex一段具体提示：参考公开渲染算法，做零依赖单文件HTML5地形飞行器，以自制1024×1024高度图与色彩图替代Comanche游戏地图。要求近到远扫描、每列hiddeny遮挡、位掩码环绕、dz每步增加0.005的LOD，并加入小地图、90度视锥、距离雾与统计面板。用途是学习旧式软渲染、制作自有地形沙盒，不是恢复原游戏完整引擎或资产。

帖子另描述17.5秒演示、三套原创地形、60fps、800×500单帧像素写入5694万到25.9万及219倍减少；这些是作者演示口径，没有硬件配置、计数代码或对照记录。原帖未证明演示由上述AI提示实际生成，也未提供AI对话或新实现，因此按具体idea收录，不宣称AI几分钟已完成。

补读公开README，并定位其最近文档提交6ba56cf9ecdb9fbe0b40b02cc0a26e6fc6cd5956（2018-09-16T13:45:38Z），这是窗口前算法背景，不是新候选。文档解释1024×1024周期地图、每位置仅一高度、预烘焙阴影，以及前向扫描配y-buffer和远处减少采样；示意伪代码的dz增量为0.2，不能当候选0.005参数的实测依据。软件为MIT，Comanche逆向地图不在许可内，文档另提示专利问题；不用“原创地图”保证不存在任何权利风险。未运行示例、生成地图、执行Agent提示或测帧率，REA未提。

12月2日候选封存4赞、395浏览、0转发、3回复；帧率与写入计数为作者演示描述，未复测。

## 来源

- [黑箱之外的VoxelSpace讲解与Claude/Codex提示，2026-12-02 00:30:00北京时间](https://x.com/i/status/2127802404192071984)
- [补充VoxelSpace算法与许可README；文档提交2018-09-16T13:45:38Z，早于候选窗口](https://github.com/s-macke/VoxelSpace/blob/6ba56cf9ecdb9fbe0b40b02cc0a26e6fc6cd5956/README.md)

[English](en/voxelspace-claude-codex-procedural-terrain-idea.md) | [返回目录](../README.zh-CN.md)
