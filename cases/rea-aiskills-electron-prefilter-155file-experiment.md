# REA前加aiskills预筛：155文件Electron应用的分析开销实验

分类：应用与客户端 · REA
记录日期：2026-12-14
阶段：分析测试

2026年12月14日18:49:51（北京时间）的候选中，AbdullahBilal（@Abdullahbilal56）称让REA研究整款Electron应用时，120KB压缩bundle导致11.21秒和约1578万token的AST图开销。这里token是作者对图规模的说法，未说明是API计费或模型真实上下文，不替其换成费用结论。

补读18:49:50—56作者串，目标为155文件、未具名Electron应用。作者称在REA前放aiskills re map作约65ms预筛，扫描IPC、sandbox、updater、process和endpoints等线索，生成约1800-token地图，未变文件缓存约30ms。再只将package.json、main.js、preload.js及标记文件交REA的source-path，跳过vendor.min.js，同时宣称保留IPC与边界恢复。

串报REA耗时11.21至2.21秒，约5.1倍；Evidence体积约缩13.1倍，峰值RSS433.9至267.7MB、约低38%，aiskills单独87MB。没有固定应用样本、工具版本、重复次数、机器配置、原始日志或恢复正确率。缩小输入与完整分析做的工作不同，不能认定同等语义加速、无漏报或对所有Electron应用有效。

已读候选与作者串，未展开工具短链、审源码、运行分析或复核图片，数值均为单一作者实验口径。串仅补证，不另算候选；保留analysis-test。

## 来源

- [候选：120KB bundle与REA AST开销，2026-12-14 18:49:51北京时间](https://x.com/i/status/2132427846966763788)
- [补充作者串起点：155文件与耗时／Evidence比较，18:49:50](https://x.com/i/status/2132427842705060298)
- [补充串：aiskills线索扫描与缓存，18:49:52](https://x.com/i/status/2132427850682605753)
- [补充串：缩小REA输入并跳vendor，18:49:53](https://x.com/i/status/2132427855036576072)
- [补充串：峰值RSS比较，18:49:54](https://x.com/i/status/2132427858614133209)

[English](en/rea-aiskills-electron-prefilter-155file-experiment.md) | [返回目录](../README.zh-CN.md)
