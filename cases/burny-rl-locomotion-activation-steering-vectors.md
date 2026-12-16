# 从运动经验反推控制方向：Burny介绍RL隐藏激活steering vectors

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-17
阶段：分析测试

2026年12月17日02:48:55（北京时间），Burny - Effective Curiosity（@burny_tech）介绍强化学习运动策略的机制可解释性逆向：仅用Agent自身运动经验，收集未干预rollout，提取对比隐藏激活均值，再加steering vectors改变侧向速度等行为。xreach确认署名与文本；这是具体内部分析与干预方案，不是恢复训练源码。

帖子称不需人类数据，但没有策略名、环境、层、样本、向量细节、基线、速度幅度或稳定性结果。未读短链或父帖，不确认作者原创、哪种真机或所有动作可控。按分析实验介绍收录，不把机制解释当因果验证或运动安全证明。未运行模型、仿真或硬件，REA未说明。

## 来源

- [Burny介绍RL运动策略激活steering vectors，2026-12-17 02:48:55北京时间](https://x.com/i/status/2133273183646003589)

[English](en/burny-rl-locomotion-activation-steering-vectors.md) | [返回目录](../README.zh-CN.md)
