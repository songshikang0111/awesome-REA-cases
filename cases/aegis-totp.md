# Aegis：验证码逻辑对照，以及Muse沙箱拆包的独立报告

分类：算法与功能重建 · REA
记录日期：2026-12-12
阶段：分析测试

Aegis 是 Android 上的开源双因素验证器，会生成随时间变化的登录验证码。原REA贡献记录从APK中追踪验证码显示和复制的调用，提取时间计数、HMAC、截断与补零逻辑，再写出Python和网页WebCrypto对照实现。记录报告三种实现对133组输入给出一致结果，含标准参考向量。目的是还原与验证这个具体功能，不是破解用户密钥或绕过认证；该记录没有运行原APK。保留原来源及历史证据，不把新增拆包工作冒充这次算法对照的复现。

2026年12月12日19:19:56（北京时间），Jegan实验室（@JeganZhao1995）另报告让Muse在bubblewrap沙箱研究Aegis APK，工具断网、样本只读、仅输出目录可写、不进PATH且不常驻。工具清单含Zword、JADX、Apktool、DexRepair、baksmali和APKiD，称Zword配置33项工具白名单；实报输出只明确Apktool拆包15.4秒、JADX反编译76.1秒产生3075个Java文件，并发现没有INTERNET权限。不能据清单说六种工具均完成了分析，也不从文件数推断反编译语义正确。

补取原帖确认作者与文字，未取得APK版本、哈希、命令、沙箱配置、计时环境、文件列表或Manifest。作者提供的验收提示要求写主机失败、断网实测和样本哈希一致，但没有附这些检查的实际日志；工具隔离不证明整个Muse／模型链路离线。没有INTERNET权限的自述也不等于完整隐私或安全审计。作者所谓技能文本零风险不采用：技能仍可能影响Agent动作；同帖Chrome过验证页的17秒与本案APK结果无关，不另算逆向成果。所有新数字为作者报告，本合集未安装工具、下载APK、执行脱壳或重跑TOTP与拆包。REA标签来自原贡献，新增实验明确使用Muse，未确认REA参与。

新候选封存0赞、31浏览、0转发、1回复；15.4秒、76.1秒与3075文件均为作者报告，不是本合集实测。
原REA的133组TOTP输入对照与Muse拆包为不同来源报告的实验；新报告未给版本，不能确认同一APK。

## 来源

- [案例 PR](https://github.com/morluto/rea/pull/1266)
- [证据记录](https://github.com/morluto/rea/blob/main/website/evidence/aegis-login-code.md)
- [新增独立实验：Jegan实验室报告Muse隔离拆Aegis，2026-12-12 19:19:56北京时间](https://x.com/i/status/2131710640972796054)

[English](en/aegis-totp.md) | [返回目录](../README.zh-CN.md)
