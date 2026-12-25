# 概念图先去渲染：John Boland想逐轮看清Agent的线面判断再重建3D

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-20
阶段：待验证

2026年12月20日11:36:14（北京时间），John Boland（@actualjib）回复Simon Nordon，称逆向时经常难判断Agent认为线与面在哪里，想在每轮都使用该方法。为补足this所指，读取Simon于12月19日19:59:40（北京时间）的原帖：他把概念图交给AI，问它在Blender视口中会是什么样，称为De-rendering，并认为拆分场景可能帮助3D重建，但还不知道具体如何使用。该原帖是窗口前补充来源，不计作本轮新候选。

方法试图先去掉概念图的成品渲染外观，让人检查AI对场景结构的理解，再辅助建模；John提出逐轮使用来缓解看不清线面判断的问题。它没有具名物体、准确尺寸、真实网格、相机、材质、生成模型、可执行工程或几何误差测试；生成的视口样式图不是从二维唯一恢复真实3D。

Simon原帖有两张图片附件，本合集未读取图片，也未调用AI、创建Blender工程或验证任何重建。只记录候选回复者的用途idea及原方法的背景，不把John的认可升级成已经每轮实用、Simon的猜想升级成成功重建；REA未提。

候选封存2赞、313浏览、0转发、0回复；无几何精度、重复实验或实际工作流采用结果。

## 来源

- [John Boland提出逐轮用去渲染检查Agent线面判断，2026-12-20 11:36:14北京时间](https://x.com/i/status/2134493050290274521)
- [窗口前补充：Simon Nordon的概念图到Blender视口De-rendering idea，2026-12-19 19:59:40北京时间](https://x.com/i/status/2134257352396406919)

[English](en/actualjib-simon-nordon-ai-derendering-blender-reconstruction-idea.md) | [返回目录](../README.zh-CN.md)
