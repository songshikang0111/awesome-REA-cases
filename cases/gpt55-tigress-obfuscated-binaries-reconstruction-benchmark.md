# GPT 5.5重建Tigress混淆二进制：十项行为测试约束91.7%的研究报告

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-04
阶段：分析测试

2026年12月4日11:39:13（北京时间），Tanat Tonguthaisri（@gastronomy）分享论文From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries的摘要。补读David Schmidt等的arXiv v1元数据与论文；原始提交为12月3日08:18:11 UTC，早于本轮窗口，研究称实验使用2026年6月的GPT 5.5。候选转述日期不是实验或论文首次发布日期。

目标是测量原生二进制混淆对LLM重建的阻力，而不只是检查能否生成可编译的C。研究以40个排序、哈希、转换等教材式程序为基础，每个加入特定输入触发的隐藏后门；经Tigress的10类变换、18种混淆配置及无混淆基线，用GCC -O3编译并去符号。Codex中的GPT 5.5通过MCP访问Ghidra或Binary Ninja，每次输出C。每个程序用九项普通行为测试加一项后门测试评估，任一失败就不算通过；另检查语法、Halstead复杂度和CodeBLEU相似度。单层medium重复三次，extra-high与双层配置另测。

论文表I报告混淆样本单层medium行为通过率78.4%至79.8%，extra-high为1284/1400，即91.7%；双层medium为71.0%。虚拟化的两种配置在extra-high下分别为78.8%和83.3%，不是所有混淆的统一失败率。十项测试全部通过只是本研究行为覆盖，不能证明所有输入等价、恢复唯一原始源码，或代表大型商业软件。论文声明的数据集规模12120是构造目标数量；正文另列生成与编译失败，不能把全部当作成功评估样本。

正文给出medium平均Token：Binary Ninja 101313、Ghidra 251097，前者相对后者少59.7%；摘要写Ghidra多59.7%，分母不同，不沿用该措辞。作者认为251对56个MCP工具的schema开销可能解释部分差异；不是证明反编译器本身必然更省。额外推理提高测试通过率，但作者的测试、模型选择和小程序范围限制外推。已读论文，未下载样本、执行目标、安装依赖或复跑；REA未提。

候选封存0赞、1浏览、0转发、0回复；补取原帖仅确认署名，不替换封存热度。
91.7%指论文单层extra-high的1284/1400项测试通过，不等于独立复现或全输入证明；摘要Token百分比措辞与正文分母不一致，采用正文数值与Binary Ninja少59.7%的口径。

## 来源

- [Tanat Tonguthaisri分享论文摘要，2026-12-04 11:39:13北京时间](https://x.com/i/status/2128695593778213124)
- [补充原论文arXiv v1，2026-12-03 08:18:11 UTC，窗口前材料](https://arxiv.org/abs/2612.05213v1)
- [原论文PDF：方法、表I与Token分母，已读未复跑](https://arxiv.org/pdf/2612.05213v1)

[English](en/gpt55-tigress-obfuscated-binaries-reconstruction-benchmark.md) | [返回目录](../README.zh-CN.md)
