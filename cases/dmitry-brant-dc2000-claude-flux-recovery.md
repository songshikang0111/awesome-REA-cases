# 读不出的DC2000磁带：Dmitry Brant让Claude研究ROM与陌生磁通格式

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-01
阶段：待验证

2026年12月1日17:51（北京时间），Embedded Systems（@embedsys）转述Dmitry Brant的DC2000小型QIC磁带恢复。补读作者11月28日发布、页面另列11月29日更新的《Reading unreadable tapes》（早于严格窗口，仅为原作者背景），目标是一批所有现有驱动器都拒读、原写入系统未知的旧磁带；格式早于QIC-40标准，不能假定兼容。

Brant称用XGecu T48导出Colorado250 ROM，让Claude反汇编，发现可关闭reference burst检测的诊断命令；诊断模式也能执行代码，但恢复不需要走到这一步。他手工找出U2第22脚磁通输出，用5美元、标称8通道24MHz分析仪与sigrok采集。Claude协助研究不同的分段、CRC和ECC，用每秒一微步的磁头扫描绘出轨道及方向；初次只有少量数据、CRC错误很多，后来每轨相差一微步读两遍并合并。

作者报告每轨约2GB原始采样、全带约40GB对应约40MB数据，最终经ECC修正100%恢复这些磁带。公开页链接ftape编排和ftape-roms-doc分析脚本，但本合集只读文章、未审脚本或原始采样；只测试Colorado250，不能称所有损坏磁带都能恢复。五美元仅分析仪价格，不是设备、编程器与工时总成本。未下载ROM、运行解码或接磁带机，REA未提。

候选封存10赞、431浏览、0转发、0回复；100%是作者对这批磁带的结果，不是普适恢复率。

## 来源

- [Embedded Systems转述DC2000与Claude恢复，2026-12-01 17:51北京时间](https://x.com/i/status/2127701991820276130)
- [补充作者文章：Reading unreadable tapes，2026-11-28发布、页面列11-29更新，早于窗口](https://dmitrybrant.com/2026/11/28/mini-qic-universal-reader)

[English](en/dmitry-brant-dc2000-claude-flux-recovery.md) | [返回目录](../README.zh-CN.md)
