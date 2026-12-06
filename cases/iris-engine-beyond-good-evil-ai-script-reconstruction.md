# IRIS Engine重建Beyond Good & Evil：早期人工逆向，后期Agent帮助恢复脚本

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-06
阶段：进行中

2026年12月6日12:50:46（北京时间），The Gaming Emporium介绍ka87的IRIS Engine，即Ubisoft 2003年冒险游戏Beyond Good & Evil及其Jade引擎的开源重实现，转述后期脚本逆向使用AI。候选强调64位Windows／Linux、超宽屏、OpenGL与原Direct3D 9渲染路径、自由相机和可编辑脚本。不是AI从零做完十一年项目的证据。

补充阅读ka87/irisEng固定提交6b6f4773a4c94be92dff8d0e67f20a96bae0d297的README，该提交日期2026-12-05 16:47:46 UTC，早于本窗口。作者说2015年开始研究文件格式并写IrisTool，约2020年用调试器和反编译器研究demo及其编入原生程序的脚本；demo曾能在IRIS通关，这些都在AI时代前完成。后来才使用agentic AI协助恢复脚本，借助其他Jade游戏档案中意外保留的脚本源码，以及20周年版未剥离的脚本字节码。未指明模型，也不能把脚本里的AI缩写都理解成大模型。

项目称现为完整运行时、脚本为明文，并展示5120×1440；这是项目报告，不是本合集通关或画面等价验证。文档要求合法GOG原版，Steam、Ubisoft Connect和20周年版不能作为运行输入；后者的研究价值不等于运行兼容。说明列出两个必需游戏文件，Making of视频文件可选，修正了转述中三文件似乎都必需的印象。

当前仍Beta，可能崩溃、出现与原作的偏差，未实现手柄及按键重映射。引擎GPLv3不授权原游戏资产；本合集只读文档，未下载游戏、执行脚本、构建引擎或核验全流程。REA未提。

12月6日候选封存11赞、455浏览、3转发、1回复；补取署名与串不构成独立复现。固定文档为本窗口外背景。

## 来源

- [The Gaming Emporium的IRIS Engine介绍，2026-12-06 12:50:46北京时间](https://x.com/i/status/2129438376289837244)
- [补充ka87固定README：人工逆向历史、AI脚本阶段与Beta边界，提交2026-12-05 16:47:46 UTC](https://github.com/ka87/irisEng/blob/6b6f4773a4c94be92dff8d0e67f20a96bae0d297/README.md)

[English](en/iris-engine-beyond-good-evil-ai-script-reconstruction.md) | [返回目录](../README.zh-CN.md)
