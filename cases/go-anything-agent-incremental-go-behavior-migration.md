# Go Anything：让Agent逐步改写Go，用原程序录制行为检查迁移

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-06
阶段：进行中

2026年12月6日18:17:32（北京时间），Ram Maheshwari（@rammcodes）介绍Go Anything：分析现有代码、定位热点、让AI逐函数改写Go，再与原实现比较、跑测试与基准并逐步切换。目标是保留既有应用行为的增量迁移，不是闭源二进制反编译。作者称实验性，串内18:17:33给出boracomet/go-anything，并致谢Bora；这些是补充来源，不算另一个候选。

补读main README及固定提交480f29035512c392365a939171adf1f260bcc5cc的STATUS；所查HEAD提交于2026年12月5日13:42:26 UTC，早于本窗口。项目注明是Erkam Yaman的rust-anything的Go移植，接Claude Code、Codex等Agent。record记录原函数返回、抛错与输出，gate再结合行为回放、格式、静态检查、测试及防硬编码检查；错误类型要匹配，但错误消息文本不比较。CLI／HTTP整应用流程可录制退出码、标准输出、文件与响应，逐步减少回退；有限记录不是所有输入等价证明。

README列Prettier的59文件逐字节一致及4.6%回退；STATUS进一步区分：413项回放中19项回退（4.6%），另59文件基准集零回退。还列ESLint的11149次一致但3.4%回退，以及Laravel API的58请求一致、零回退和移除PHP入口。这些为项目自报的不同示例，不是本合集复测或通用成功率。README仍写无语言达到其verified级别，STATUS也保留旧的无生产库移植说法，与后来real-world表不完全同步。最重要的是STATUS明确go一键流程只由脚本代替Agent测试，尚未用真实coding agent跑过；不能把接口支持当自主迁移验收。

语言列表含TS／JS、Python、Rust、Ruby、Java、C、PHP、C#、Kotlin、PowerShell与Swift，但profile、自动启用和桥接覆盖不同；README称自动启用主要为TS／JS与Python，不把多语言列表等同各步全支持。录制会执行真实原程序，默认无沙盒；STATUS前表称Linux bubblewrap路径未运行，后文却补记仅在CI跑过一次拒绝仓库写入与本机连接的测试，按有限CI报告理解，不视为生产隔离保证；安装渠道亦有尚未发布部分。未安装工具、运行原程序、构建示例或重跑测试；REA未提，保持进行中。

12月6日候选封存33赞、1008浏览、4转发、4回复；文档与提交信息阅读不是迁移独立复现。

## 来源

- [Ram Maheshwari介绍Go Anything，2026-12-06 18:17:32北京时间](https://x.com/i/status/2129520608933564474)
- [补充同作者仓库入口回复，2026-12-06 18:17:33北京时间](https://x.com/i/status/2129520612070834604)
- [补充项目README，可变main，12月6日读取](https://github.com/boracomet/go-anything/blob/main/README.md)
- [补充固定STATUS：测试范围、Agent与沙盒限制，HEAD提交2026-12-05 13:42:26 UTC](https://github.com/boracomet/go-anything/blob/480f29035512c392365a939171adf1f260bcc5cc/docs/STATUS.md)

[English](en/go-anything-agent-incremental-go-behavior-migration.md) | [返回目录](../README.zh-CN.md)
