# VRS视频逆向工作室：Fukuiz把rea-video拆镜、导演交付与Playwright预览接成技能

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-06
阶段：进行中

2026年12月6日06:18:46（北京时间），Fukuiz（@Fukuizzz）介绍Video Reverse Studio（VRS），给Claude Code、Codex、Cursor或Antigravity分析参考视频的Agent Skill。目标是从广告、实拍、动效或2D／3D短片提炼镜头、光照、调色与剪辑节奏，再交付AI视频提示包、拍摄蓝图、代码规格或原创故事的风格公式。它不是恢复原始工程，也不等于REA二进制工具本身。

补读06:40:06的作者回复与固定提交a8812975f787f67c688eb0210c1c80899a4b00de的README，提交时间为06:01:30北京时间，同在本窗口但作为补充文档而非另一个候选。四阶段为：yt-dlp只下载一次或接受本地文件，去重关键帧合成survey_sheet.jpg并在survey.json保留时间；把本地片交给rea-video decompose，阅读VIDEO.md、look.md和rhythm.md后补视觉审阅；按prompt／shoot／code／clone模式写导演交付；用Playwright抓预览，支持横版与9:16。code是Remotion／Three.js／HyperFrames规格，不保证一键完成所有成片；clone要求新角色、对话、标识和音乐，不复制受保护资产。

README标Python 3.12、ffmpeg／ffprobe，并给yt-dlp、rea-video、Playwright与Chromium的可选安装路径；注明整合rea-video、watch、cinematic-skills及Anthropic webapp-testing，作者声明Apache-2.0。这是独立编排技能，不把复用组件当全新底层分析器。‘100%本地、无需API key’是作者对技能的描述，不能推出所选编码Agent不依赖云模型或没有订阅费用；‘零Token浪费’也无测量支持。这里只读文档，未安装、取片、审阅展示图片、运行技能或QA，未验证识别准确率、Token节省或预览与参考的视觉等价。

候选封存3赞、149浏览、1转发、1回复；未重跑技能、预览QA或量化Token节省。

## 来源

- [Fukuiz的VRS介绍，2026-12-06 06:18:46北京时间](https://x.com/i/status/2129339726222213606)
- [补充作者回复：联系表与Agent内运行方式，2026-12-06 06:40:06北京时间](https://x.com/i/status/2129345095162118383)
- [补充固定README：2026-12-06 06:01:30北京时间提交，四阶段、模式与上游署名](https://github.com/Fukuiz/video-reverse-studio/blob/a8812975f787f67c688eb0210c1c80899a4b00de/README.md)

[English](en/fukuiz-video-reverse-studio-agent-skill.md) | [返回目录](../README.zh-CN.md)
