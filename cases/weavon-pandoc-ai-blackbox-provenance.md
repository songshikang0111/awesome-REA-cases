# Weavon重建Pandoc：作者澄清黑盒测试、宽松许可复用与非严格净室边界

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-14
阶段：进行中

2026年12月14日19:50:09（北京时间），Weavon作者deyvium（@deyvium）回应把项目比作改写他人作品的评论，称从未向模型输入或翻译Pandoc的GPL Haskell源码，而是依据Pandoc手册、公开文档格式规范与已编译程序的黑盒输出，重建文档转换行为。用途是用Rust单二进制替代Pandoc，另提供不依赖TeX的内嵌PDF引擎；没有指明所用模型或工时，REA未说明。

作者并不声称所有基础都从零产生：称已署名移植John MacFarlane以BSD/MIT许可发布的基础项目，刻意排除GPL参考Office文档、epub.css、译文、shell补全和texmath，使用自有样式与数据。补读12月14日19:53:40提交3dfaadd0的THIRD_PARTY_NOTICES，看到pandoc-types、doclayout、citeproc、doctemplates及Lua相关材料的逐项来源和许可表，也看到另有可宽松复用的Pandoc默认模板；这不同于把整个Pandoc项目的许可一概套给所有文件。只确认清单存在，未逐文件审计来源或作法律结论。

同一固定README称v0.3.1于12月12日发布，面向Pandoc 3.14的67041个基线测试单元均匹配，其中66908字节一致、0回归；原生模式56种输入／83种输出，兼容模式52／77。它另报macOS ARM64 GitHub Actions上11种工作负载几何均值53倍、范围28—125倍与10.19MB二进制。这些是项目定义的样本和跑分，不能推广到任意文档、等语义性能或完整Pandoc兼容，本合集未核测试原始工件或运行转换器。作者提醒此前流传图表来自v0.2.0，不宜沿用旧版比较。

作者明确不称严格clean-room：前沿LLM可能训练过公开代码，不能承诺教科书式双室隔离；企业是否接受AI辅助黑盒重实现须自行审查仓库溯源。已读作者回复、固定README的版本／测试说明及完整第三方清单，未执行目标代码、安装依赖或独立复现；保留进行中状态，不把许可声明当合规裁决。

2026-12-14候选快照1赞、14浏览、0转发、0回复；作者澄清与项目文档不构成独立复现或法律意见。

## 来源

- [deyvium澄清AI黑盒重实现与GPL边界，2026-12-14 19:50:09北京时间](https://x.com/i/status/2132443021987680599)
- [固定README：v0.3.1与项目测试口径，提交2026-12-14 19:53:40北京时间](https://github.com/weavon/weavon/blob/3dfaadd0d20f5aebbce91e99b0db1fc6ecd80447/README.md)
- [同提交第三方材料来源与许可清单](https://github.com/weavon/weavon/blob/3dfaadd0d20f5aebbce91e99b0db1fc6ecd80447/THIRD_PARTY_NOTICES.md)

[English](en/weavon-pandoc-ai-blackbox-provenance.md) | [返回目录](../README.zh-CN.md)
