# reverse-video与style-short：Kelano从频道风格到132轮动画迭代，声音仍须人听

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-03
阶段：待验证

2026年12月1日22:48:05（北京时间），Baptiste（Kelano，@kelanoo）说把YouTube AI动画的风格与制作流程反向拆成skill，可数分钟创造新风格。此前补读同串22:48:06资源帖、23:12:34开源回复，确认1920×1080附件但未看视频。百万播放指参考类型，不是本工具成果；目标是提炼节奏和方法，不是恢复作者原始提示或源码。

12月3日23:56:41，S1哥编译FreshStack的Baptiste O'Donovan标注12月1日教程，补全reverse-video与style-short两步流程：给同频道三条参考片，建议三至五条，量剪辑、镜头、字幕、语速、音乐和色彩，区分稳定风格与单片内容；再以自己的角色、世界和故事写脚本，确认后用Three.js与Remotion逐帧生成，循环渲染、测量、并排看片、修最大差距并记REVISIONS。转述称八个多小时132轮、最终9/10自评，100美元套餐跨多个用量窗口；这不是新片都可数分钟完成。

补读两仓库固定README：reverse-video为12月1日20:01:24提交0b4e1b3，style-short为20:01:21提交7b091fb，都是本窗口前方法补证，不另计候选。前者用OpenCV、Whisper、OCR及AST/CLAP等测量，输出teardown.md、style.json与图，标签区分measured/heard/seen/inferred；它称自身测量本地运行无需账号/API key，不代表宿主Claude无需订阅或全部制作免费。README列约10分钟设置、初次约3GB模型，并限制溶解/慢擦除检测、低原生帧率跳切、音乐下短弱音效和字体仅目测；影片原素材与转录应留私有。

style-short文档把132轮八小时限定为一条54秒原创《Why flour mills banned lanterns》，另在人听后加一轮声音修正；样例包不含声音，未自配前静音。Claude可量声音但不会听，曾两次朝正确数值改得更机械；候选还称失真时仍自评8.5，故9分不能当外部质量评分。默认风格是绘景3D中的平面卡通，新角色风格需新引擎代码；冷测软3D人物频道约两小时数值接近，外观仍不像、自评4/10。需要GPU，未测无GPU；可自录旁白，ElevenLabs可选且要授权和确认费用，文档约60秒片1500积分。Remotion商用规模有许可限制；学习结构不复制原素材、音乐、角色或台词。

两份README已读，不等于检查完整skill、源码、许可依赖、逐轮日志或复测样片；所有运行时间、轮数、评分和效果为作者/转述报告。本合集未安装、执行、下载模型、观看质量对照或调用配音，REA未提。

12月1日旧候选封存26赞、832浏览、1转发、11回复；资源帖是补证，不另计候选。
12月3日教程候选封存0赞、22浏览、0转发、3回复；132轮、8小时和评分是项目自报，无独立质量核验。

## 来源

- [Kelano的AI动画风格逆推与skill介绍，2026-12-01 22:48:05北京时间](https://x.com/i/status/2127776756841300051)
- [补充作者资源帖，2026-12-01 22:48:06北京时间](https://x.com/i/status/2127776760569942124)
- [补充作者称开源，2026-12-01 23:12:34北京时间](https://x.com/i/status/2127782919536316660)
- [S1哥编译FreshStack教程，2026-12-03 23:56:41北京时间；教程标注12月1日](https://x.com/i/status/2128518795668959687)
- [窗口前reverse-video固定README，2026-12-01 20:01:24北京时间提交；测量与限制](https://github.com/kelano86/reverse-video/blob/0b4e1b329c38e7420aeb6d11488ab4c49ef90e7d/README.md)
- [窗口前style-short固定README，2026-12-01 20:01:21北京时间提交；54秒样例与失败边界](https://github.com/kelano86/style-short/blob/7b091fbd96bcb42f25f0e196eccc8cb6f415882e/README.md)

[English](en/kelano-youtube-ai-animation-style-skill.md) | [返回目录](../README.zh-CN.md)
