# OpenSky：REA研究Codex Computer Use接口，再做不抢键盘的Mac控制层

分类：应用与客户端 · REA
记录日期：2026-12-15
阶段：进行中

2026年12月15日01:14:13（北京时间），Ihusan Adam（@ihusanadam00）称先用REA研究Codex Computer Use，再以GPT-6.3 Astra的persistent模式构建OpenSky。他报告Cursor、Codex和T3同时使用自己的Mac时仍能继续打字，并主观认为更好。目标是让不同MCP Agent共用Mac控制能力、减少打断用户，不是开发新的推理模型；更好是作者评价，不是同条件基准。

补查GitHub账号StoicEnso的公开姓名与项目内容相符，读取固定3318dc3f524a0be303ec8a36352f60fb3176b80a的README和研究说明；提交为2026年12月13日18:59:12北京时间，早于本轮候选。研究说明自身标注10月17日，记录REA 6.5.0静态检查ChatGPT.app的ASAR及@oai/sky包，重点是接口、包装层、Mac客户端与native-pipe文件；大量文件未选入，部分完整性矛盾以记录后继续方式处理。没有Hopper、Ghidra或IDA引擎，原生内部实现仍未知，不能称完整反编译。原型起自Antigravity，这份旧记录也不证明12月新帖所述Astra参与的完整过程。

文档描述macOS 14+本地Swift控制层、MCP／CLI／JavaScript接口，读取Accessibility树、截图及本机OCR；Chrome扩展可在后台标签页填表与上传。Auto在闲置两分钟后借用桌面，用户返回时让出共享输入。后台控制依应用支持而异，物理键鼠动作仍串行，多个指针不等于同时安全操作同一键盘。研究说明自报早期6项自动测试、37项打包断言及9项实窗检查；这些是10月里程碑，不是本轮重跑或三客户端并发证明。

README明确不是独立自主Agent、没有驱动层消费上限、不调用OpenAI私有控制服务或保证接口即插即用。macOS授权与主机规则仍适用，构建为ad-hoc签名；本地截图可被连接的Agent交给模型服务商。已读公开文档，未安装、授权、控制桌面或重跑测试；候选演示视频未观看，不声称独立复现或普遍优于Codex。

候选快照3赞、66浏览、0转发、1回复；并发使用与更好均为作者自述，未独立运行。

## 来源

- [Ihusan Adam的REA／Astra与OpenSky自述，2026-12-15 01:14:13北京时间](https://x.com/i/status/2132524574159843488)
- [补充固定README，提交2026-12-13 18:59:12北京时间，早于候选](https://github.com/StoicEnso/opensky-computer-use/blob/3318dc3f524a0be303ec8a36352f60fb3176b80a/README.md)
- [固定研究与验证说明，正文日期2026-10-17，为早期接口研究记录](https://github.com/StoicEnso/opensky-computer-use/blob/3318dc3f524a0be303ec8a36352f60fb3176b80a/artifacts/2026-10-17-opensky-research-and-verification-Codex.txt)

[English](en/opensky-rea-codex-computer-use-mac-mcp.md) | [返回目录](../README.zh-CN.md)
