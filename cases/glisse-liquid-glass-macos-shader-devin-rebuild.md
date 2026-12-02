# Glisse：据报反编译macOS着色器，以Devin辅助重建网页液态玻璃

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

2026年12月2日09:10:54（北京时间），Dank（@Dankie）的开发者日报转述铁锤人对Glisse 1.0的介绍：将苹果Liquid Glass外观带到React，含23组件及供Agent改页面的Skill，作者据称反编译macOS着色器、以GLSL重写，并在Devin云端虚拟机中对照SwiftUI迭代。目的是在网页端重建可见的玻璃折射与界面效果，而不是运行macOS应用。逆向过程与Devin参与均是二手归因。

补读0kzh/glisse固定提交91ea5e93786588b57c952ba28add1a4192caecc0的README；提交原日期2026-12-01T22:09:31Z，即北京时间12月2日06:09:31，早于候选，仅作项目追溯。文档将项目称为网页Liquid Glass实现，给出Button／Switch组件、随组件样式及skills/glisse入口，标MIT许可。它支持项目身份与组件使用方式，但没有在该README解释反编译过程、Devin运行记录或23组件清点。

未读取着色器分析、逐帧/像素误差或Devin日志，也未运行演示或安装包。忠实实现是项目自称，不是视觉等价、苹果认可或法律审定；工作流许可不授予苹果资产权利。REA未提。

日报整帖封存1赞、447浏览、0转发、3回复，不是Glisse单项目热度；23组件是转述数字。

## 来源

- [Dank日报对铁锤人Glisse／Devin方法的转述，2026-12-02 09:10:54北京时间](https://x.com/i/status/2127933493644521783)
- [补充固定README：组件与Agent Skill；提交2026-12-01T22:09:31Z，窗口前](https://github.com/0kzh/glisse/blob/91ea5e93786588b57c952ba28add1a4192caecc0/README.md)

[English](en/glisse-liquid-glass-macos-shader-devin-rebuild.md) | [返回目录](../README.zh-CN.md)
