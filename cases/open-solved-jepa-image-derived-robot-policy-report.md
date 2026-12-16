# open_solved_jepa：从公开线索重建机器人策略，固定文档更正传播数字

分类：算法与功能重建 · 未确认使用 REA
记录日期：2026-12-16
阶段：分析测试

2026年12月16日19:41:09（北京时间），中文帖介绍open_solved_jepa从公开图像线索逆向机器人策略，称1528万参数、0.48ms、10次示范下40任务57.5%、口语调速4.39倍，并承认白桌加入红块即失败。同帖的Roll-JEPA为另一方法对照，候选未说它也逆向原模型，不另建案例。这里收录AI模型行为与架构重建相关研究，不声称使用AI助手，rea记unknown。

补查vanwayplus/open_solved_jepa固定83d3af6bd679f65f5573591074dbd1e550533523 README，提交12月16日16:28:04北京时间、窗口内，仅作项目补证。它明确非Junhan Sun官方版本，基于既有SADL／INTACT-JEPA、ResNet18和SigLIP，以无手写反义模板的居中CKA加物理位移Δz重建。此版列训练1516万、推理1016万、完整类1622万参数；H200孤立eager 1.62ms、CUDA Graph 0.44ms，不是整条机器回路延迟。

固定版20-shot、360次rollout的LIBERO40均值46.7%，长任务23.3%；专门双向3D MuJoCo的800次rollout四对均值75%，单段抽屉演示4.49倍，160次未见副词严格成功率37.5%，杂乱双红块0%。这些不同任务与样本不能混成57.5%的通用能力。README自报数值不是本合集复测，源码及存档JSON存在也不证明原模型已等价恢复。未执行验证脚本、安装仿真、下载权重或测机器人。

候选1赞、73浏览、0转发、2回复；原帖与当前固定文档数字不同，不混算。

## 来源

- [open_solved_jepa与Roll-JEPA对照的中文介绍，2026-12-16 19:41:09北京时间](https://x.com/i/status/2133165530047733933)
- [补充固定README，提交2026-12-16 16:28:04北京时间，非官方重建与分任务自测](https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/README.md)

[English](en/open-solved-jepa-image-derived-robot-policy-report.md) | [返回目录](../README.zh-CN.md)
