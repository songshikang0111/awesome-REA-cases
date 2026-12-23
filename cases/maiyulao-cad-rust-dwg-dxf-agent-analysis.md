# 卖鱼佬看图王：从CAD实体查图到MCP绘图、算量与差异审查的转述

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-17
阶段：相关项目

2026年12月10日09:05:00（北京时间），David Alex（@DavidAlexlvw）介绍开源项目卖鱼佬看图王（maiyulao-cad）。背景是视觉模型仅凭CAD截图计算工程量容易出错；帖子称用纯Rust CAD解析内核直接读DWG/DXF底层实体，核心二进制约19MB，不要求安装AutoCAD或ODA。

列出的七种MCP工具为inspect、query、measure、render、audit、diff、annotate，让Agent检查图层、测量尺寸及审查图纸。按文件结构分析与Agent取证相关工具项目收录，不声称作者用AI逆向了DWG编码、重建AutoCAD或完成某个真实工程的算量。未给具体模型、示例图纸、格式版本、几何精度、单位处理或误差率。

补取原帖确认署名，未访问项目短链、读取实现或许可证、解析图纸或运行MCP。免ODA与19MB均为转述，不能推定所有DWG/DXF变体都支持。原帖明确早期项目只作辅助、最终需人工复核；工程审查与算量责任不能因结构化读取转交模型。REA未提及。

12月17日14:00:02，Larry 🍀 Orbi（@xqliu）补充介绍：可从空白图创建、做红线差异对比、输出BOM或按块／长度算量、检查假尺寸，导出矢量PDF与GIS瓦片，写回HATCH填充并提取24位真彩色。另称内建MCP可接Claude Code、Cursor、Codex、Gemini、Windsurf，单文件零依赖离线，支持Windows／macOS／Linux／Android。补取确认这些是介绍者的功能声明，不是本合集实测或一套具名图纸的验收；模型调用也不能因解析器离线就推定离线。没有版本、样例文件或误差记录，不将写回能力升级为无损兼容、法定工程审图或安全算量保证。216星为帖内快照；未取得源码、安装软件或测试图纸。

2026-12-10封存5赞、296浏览、1转发、6回复；约19MB与免ODA为介绍帖声明，未测量。
12月17日候选封存6赞、338浏览、0转发、2回复；216星为Larry帖内快照，非本合集补查。

## 来源

- [David Alex介绍maiyulao-cad及七种MCP工具，2026-12-10 09:05:00北京时间](https://x.com/i/status/2130831111471190103)
- [Larry补充绘图、算量、导出与HATCH写回，2026-12-17 14:00:02北京时间](https://x.com/i/status/2133442073999085877)

[English](en/maiyulao-cad-rust-dwg-dxf-agent-analysis.md) | [返回目录](../README.zh-CN.md)
