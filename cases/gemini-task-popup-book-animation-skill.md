# Gemini Task立体绘本动画skill：从实际制作经验反推纸艺、表演与验片流程

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-06
阶段：相关项目

2026年12月6日20:08:41（北京时间），d!l3+ttant3（@N1n3VASthR33H）说整理好了Gemini task制作动画的逆向skill，并在Task中调用它制作说明动画，自称仍很原始。链接指向vvvvvvvvvashhh/popup-book-animation。按从实际动画制作过程提炼可复用流程的相关项目收录，不声称从别人的成片恢复源码或底层Gemini接口。

补读固定395a07c315faa4a72d1770150a4a3f394472c814的README与SKILL，提交于12月6日20:04:22北京时间，早于候选。文档描述1080p／24fps参考流程：生成纸艺素材与角色锚图、绿幕去色，挂到不可见Three.js铰链上随书页角度折叠；角色采用层级或区域遮罩，避免鸟喙与头部跟翅膀一起变形。先做20秒单页试片，检查半开、全开与折回三状态，再做多角色配音、双语字幕、Chromium／FFmpeg渲染，并从最终MP4抽真实帧检查。数值是可调整基线，不是效果验收。

README说技能在Gemini实际故事制作中开发，其他Agent需等效生图、TTS、Python／Node、Chromium与FFmpeg能力，尚未独立测试，原Google语音配置不随库提供；不能把技能宣称可移植写成所有环境已跑通。未观看或量化评估视频，也未执行技能、安装依赖或渲染，成果与AI贡献归作者，REA未提。

候选封存15赞、1091浏览、0转发、3回复；未评估演示视频，技能参数不是实测质量或通用兼容性。

## 来源

- [作者发布Gemini Task动画逆向skill与说明动画，2026-12-06 20:08:41北京时间](https://x.com/i/status/2129548583166968316)
- [补充固定README：Gemini开发与其他运行环境限制，提交2026-12-06 20:04:22北京时间](https://github.com/vvvvvvvvvashhh/popup-book-animation/blob/395a07c315faa4a72d1770150a4a3f394472c814/README.md)
- [补充固定SKILL：折页、角色分区与最终MP4验片流程](https://github.com/vvvvvvvvvashhh/popup-book-animation/blob/395a07c315faa4a72d1770150a4a3f394472c814/skills/popup-book-animation/SKILL.md)

[English](en/gemini-task-popup-book-animation-skill.md) | [返回目录](../README.zh-CN.md)
