# Forma：为Agent重建无头Blender建模工作流，95.5%是多次尝试口径

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-03
阶段：分析测试

2026年12月3日08:31:00与10:18:23（北京时间）的候选介绍纯Rust建模引擎Forma：目标是让AI Agent不用加载Blender桌面栈和编写脆弱bpy脚本，以Forma-Pipe声明式语言、语义边面选择器、布尔建模与本地预览生成3D资产。早帖称1.2MB，后帖称1.7MB；补查wrong-nebula/forma固定提交2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c，提交于同日08:56:37北京时间，README列原生约1.7至1.8MB、WASM约0.8MB，对照953MB桌面安装栈。它是部分工作流的功能重建，不是Blender插件、动画、材质或全部格式的等价替身，也没有证明由AI独立写出整个引擎。

README列12个模型、10家实验室、六类几何任务；67次成对试验的聚合首次通过率为bpy 55.2%对Forma 67.2%，三次内通过率为79.1%对95.5%。294661对84551是completion token总量，报告3.49倍减少，不能叫每次调用或所有Token统一下降；其中Mistral只完成一个成对任务后上游HTTP400。后续四模型重测与12任务套件是不同组，不能把100%与95.5%混成普遍一次成功率。冷启动加GLB导出1306.8ms对16.9ms也是特定工作负载，不代表复杂场景或生成模型本身快77倍。

同固定提交的验证文档用trimesh／scipy、几何距离、体积IoU及16层截面，另报12/12规范网格通过和Blender导入检查；其旧口径为1.1MB、18.83ms、50倍，与README版本和测法不同，不强行统一。文档所称independent指独立于引擎内部断言的项目检查，不是外部机构或本合集复测；未安装Prusa／Orca切片器，因此截面检查不等于真实打印成功。.blend输出还需可选Blender桥接，STEP是平面面片实体而非NURBS。只读文档，不运行依赖、基准或模型。

两候选分别封存5赞／510浏览和0赞／38浏览；GitHub公开API补查在12月3日12:04北京时间返回1355星，是时间点快照，不验证模型通过率。

## 来源

- [无头Blender替代品最早候选转述，2026-12-03 08:31:00北京时间](https://x.com/i/status/2128285838916104480)
- [具名Forma、1.7MB和评测数字转述，2026-12-03 10:18:23北京时间](https://x.com/i/status/2128312864037572706)
- [补充固定Forma README，提交2026-12-03 08:56:37北京时间；项目自报方法与限制](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/README.md)
- [同固定提交验证文档，旧尺寸与时延口径；非外部独立复现](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/docs/VERIFICATION_REPORT.md)

[English](en/forma-rust-headless-blender-agent-modeling.md) | [返回目录](../README.zh-CN.md)
