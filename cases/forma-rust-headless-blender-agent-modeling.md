# Sculta（原Forma）：为Agent重建无头Blender工作流，保留多次尝试评测边界

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：分析测试

2026年12月3日08:31:00与10:18:23（北京时间）的候选介绍纯Rust建模引擎Forma：让AI Agent不用加载Blender桌面栈和编写脆弱bpy脚本，以Forma-Pipe声明式语言、语义边面选择器、布尔建模与本地预览生成3D资产。早帖称1.2MB，后帖称1.7MB；补查wrong-nebula/forma固定提交2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c，提交于同日08:56:37北京时间，README列原生约1.7至1.8MB、WASM约0.8MB，对照953MB桌面安装栈。它是部分工作流的功能重建，不是Blender插件、动画、材质或全部格式的等价替身，也没有证明AI独立写出整个引擎。

旧README列12个模型、10家实验室、六类几何任务；67次成对试验的首次通过率为bpy 55.2%对Forma 67.2%，三次内79.1%对95.5%。294661对84551是completion token总量，报告3.49倍减少，不能叫每次调用或所有Token统一下降；Mistral只完成一个成对任务后上游HTTP400。后续四模型重测与12任务套件是不同组，不能把100%与95.5%混成普遍一次成功率。冷启动加GLB导出1306.8ms对16.9ms是特定负载，不代表复杂场景或模型生成快77倍。

同旧提交验证文档用trimesh／scipy、几何距离、体积IoU及16层截面，报12/12规范网格通过和Blender导入检查；其1.1MB、18.83ms、50倍与旧README口径不同，不强行统一。independent指独立于引擎内部断言的项目检查，不是外部机构或本合集复测；未安装Prusa／Orca切片器，截面检查不等于真实打印。.blend需可选Blender桥接，当时STEP为平面面片实体而非NURBS。

12月10日14:26:17，why tree（@whytree2）以Sculta名称介绍同类项目，称1.2MB、16.9ms及15.8K星。补查公开GitHub API确认旧wrong-nebula/forma现重定向wrong-nebula/sculta，保留原ID和旧来源，不当新项目。补读固定00e82449f6bc806a746f0d839e329c84250fed1c的README，提交于12月10日02:40:23北京时间、早于本轮窗口，仅作补充证据。它将语言改称Sculta-Pipe，仍列原生1.7至1.8MB、WASM0.8至0.99MB，故不把新帖1.2MB与不同构建统一。新文档称STEP支持解析B-rep AP214的平面、圆柱、圆锥、球、环面及LINE/CIRCLE/ELLIPSE/C¹ B_SPLINE_CURVE边，并对变形或导入网格保留面片回退；这更新了旧版本STEP限制，不证明所有NURBS或任意CAD无损互通。

新README仍列67对照的首次67.2%／三次95.5%，但实验室数写9而非旧10；另列四模型12任务144次试验首次81.2%／三次97.9%、100场景跨Native/WASM/trimesh检查100通过、MCP四工具900个o200k token，以及8模型CSG套件五次中位15.25ms。这些是不同套件，不拿新表头15.3ms或3.9ms批处理与旧16.9ms合成统一冷启动速度。新README自报OpenCASCADE8.0验证与GPL-3.0-or-later，未另审许可证历史或底层实现。只读文档/API，不运行依赖、基准、模型或打印机；当前功能与成绩仍是项目报告。

2026年12月15日12:00:17与12:26（北京时间）两候选再介绍同一Sculta，保留原ID。前帖称12月14日v0.4.7补跨平台原生包校验安装与列表网格；后帖称Mac／Linux／Windows包、可选打印18机型配置和9项检查，列460文件、8 crate、Rust70.4%和2.61万星。均为新转述，未另审该版本源码、附件或打印测试。重复的1.7MB、0.8MB、15.3ms与3.49倍不覆盖旧分组、首次通过率或场景限制，不证明全CAD／Blender等价或真实打印安全。

12月3日两候选分别封存5赞／510浏览和0赞／38浏览；当日12:04北京时间GitHub API返回1355星，仅为旧快照，不验证通过率。
12月10日候选封存0赞、56浏览、0转发、2回复；15.8K星为帖子口径。补查GitHub API返回同仓Sculta与16400星，仅为补查时点，不覆盖候选快照。
12月15日两候选依次4赞／267浏览／0转发／7回复、0赞／43浏览／0转发／2回复；2.61万星为帖子说法，不是另查GitHub。

## 来源

- [无头Blender替代品最早候选转述，2026-12-03 08:31:00北京时间](https://x.com/i/status/2128285838916104480)
- [具名Forma、1.7MB和评测数字转述，2026-12-03 10:18:23北京时间](https://x.com/i/status/2128312864037572706)
- [补充固定Forma README，提交2026-12-03 08:56:37北京时间；项目自报方法与限制](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/README.md)
- [同固定提交验证文档，旧尺寸与时延口径；非外部独立复现](https://github.com/wrong-nebula/forma/blob/2d6fa78ad0f27eba6f03ef04ba0444c97ddd0a7c/docs/VERIFICATION_REPORT.md)
- [why tree的Sculta介绍，2026-12-10 14:26:17北京时间](https://x.com/i/status/2130911965195514181)
- [补充Sculta固定README，提交2026-12-10 02:40:23北京时间，窗口前；新STEP能力与分组评测](https://github.com/wrong-nebula/sculta/blob/00e82449f6bc806a746f0d839e329c84250fed1c/README.md)
- [v0.4.7安装与列表网格转述，2026-12-15 12:00:17北京时间](https://x.com/i/status/2132687162936275202)
- [平台包与打印配置转述，2026-12-15 12:26北京时间](https://x.com/i/status/2132693634847838436)

[English](en/forma-rust-headless-blender-agent-modeling.md) | [返回目录](../README.zh-CN.md)
