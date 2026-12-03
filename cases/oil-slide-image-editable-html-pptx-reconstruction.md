# Oil Slide：把AI整页设计图量测重建为可编辑HTML和原生PPTX

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-03
阶段：分析测试

2026年12月3日10:26:12（北京时间），候选介绍oil-oil的Oil Slide，解决代码排版过于模板化、整页AI图片文字又无法编辑的问题：先画整套母图确定风格，再用脚本量像素坐标、拆素材，重建真实文字和图表的HTML及原生PPTX。作者称本机以16:9冷白插画封面实测，38.7ms量出底色#F4F9FB、主色#2A6EF4、分栏x=1100、估算标题高116px，组装53KB单文件HTML；1.91秒并排校验，差值大于12的像素占11.62%。

作者另称1.23秒输出90KB PPTX，XML检查得到11个原生文本框和1张独立插图，隔离环境95/95单测及五工具MCP握手通过。以上为候选本机自报，不是本合集测试；11.62%像素差不能换成普遍还原准确率或证明所有文字100%正确。候选提11套流派、75图实验、Morph／FLIP及3:4导出，未逐一验证。

补读固定d173d78a93572b46ecec83e201296f3fbe21d2eb的README，提交于12月3日00:01:17北京时间、早于窗口，确认Claude Code／Codex等Skill、配色坐标还原与HTML／PPTX路线。文档区别照片截图裁切与角色物件图生图重绘，不能理解为所有素材原图无损抽取；还原需Python、Pillow、python-pptx、Playwright／Chromium，部分视觉核对另需LibreOffice或Keynote。开源MIT不代表生图免费，官方服务每张4积分、新号100积分，亦可选Agent自带生图。未运行脚本、登录或付费；来源时间与补读时间区分。

12月3日封存3赞、136浏览、0转发、6回复；189星与v0.10.0为候选快照，未把测试自述升级独立复现。

## 来源

- [Oil Slide本机图像到可编辑PPTX实测自述，2026-12-03 10:26:12北京时间](https://x.com/i/status/2128314832781025576)
- [补充固定Oil Slide README，提交2026-12-03 00:01:17北京时间，窗口前](https://github.com/oil-oil/oil-slide/blob/d173d78a93572b46ecec83e201296f3fbe21d2eb/README.md)

[English](en/oil-slide-image-editable-html-pptx-reconstruction.md) | [返回目录](../README.zh-CN.md)
