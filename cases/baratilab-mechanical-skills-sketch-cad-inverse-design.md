# BaratiLab工程Skills：把草图与照片重建成CAD，并用专业程序校核

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-09
阶段：相关项目

2026年12月9日11:15:00（北京时间），中文候选介绍卡内基梅隆大学Barati Farimani实验室的mechanical-engineering-skills：让Claude Code或Codex理解工程需求，调用专业脚本计算，再以理论计算或重仿真核对。与逆向直接相关的用途是从手绘草图重建CAD及超材料晶格逆向设计，不把普通新零件设计都称成逆向成果。候选称33项Skill、19项出自论文，输出可含STEP、STL、G-code，并提醒多轮任务的token消耗。

补读公开仓库固定119b1a946e2ea43784f5d045057b59757a1a7dd1 README，提交日期2026年11月3日14:12:27 UTC，早于候选窗口；只作项目背景，不是本轮新发布。文档确认33项、其中19项包装同行评审或预印本研究，兼容多种读取Agent Skills格式的客户端。sketch-to-cad明确把草图、照片或视频帧转带尺寸CAD；mechanical-teardown列成本化BOM、装配设计指数、维修性和FMEA报告；lattice-inverse-design从目标刚度求可打印晶格与完整刚度矩阵。它们是同一工具库里的模块，非三个另有独立成果的项目。

README将Agent定位为编排者、脚本负责计算，并宣称每个结果附校核；这不代表本合集复跑过33技能。文档还要求按需Python依赖及OpenFOAM、FreeCAD等外部软件；thermal-porosity与lpbf-superres因论文数据集未公开而附合成演练数据，真实结论需用户自己的构建数据。不能用合成演练当真实零件验收或宣称照片恢复了唯一原始CAD。MIT为文档声明；未核读全部脚本、安装依赖、运行仿真或操作打印机。按AI辅助几何重建及工程分析的相关项目收录，REA未说明。

2026-12-09候选封存0赞、16浏览、0转发、1回复；33技能不等于33个独立验收成果。
公开提交与README只读核对；没有执行文档中的安装、测试或制造命令。

## 来源

- [工程Skills中文介绍，2026-12-09 11:15:00北京时间](https://x.com/i/status/2130501439286120764)
- [补充固定README：几何重建、机械拆解与数据限制，提交2026-11-03 14:12:27 UTC，早于窗口](https://github.com/BaratiLab/mechanical-engineering-skills/blob/119b1a946e2ea43784f5d045057b59757a1a7dd1/README.md)

[English](en/baratilab-mechanical-skills-sketch-cad-inverse-design.md) | [返回目录](../README.zh-CN.md)
