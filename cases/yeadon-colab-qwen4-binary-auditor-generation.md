# Colab T4上的binary_auditor.py：Yeadon称Qwen4生成ELF／Mach-O静态审计脚本

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-07
阶段：待验证

2026年12月7日15:32:24（北京时间），Yeadon（@Yeadon1214）在Google Colab算力使用文章中报告一项具体逆向工具生成测试。作者称在T4使用SC117社区Qwen4-35B-A3B精简版UD-IQ2_XS，把12GB核心放GPU、10GB辅助表放内存，修复运行库路径等问题后测得30.83 tk/s。部署和速度是作者说法，不是本合集测试，也不与音频、口型项目合并为逆向成果。

实际提示要求写合法安全审计用Python脚本，静态扫描ELF／Mach-O的高熵段、可疑动态库导入、ptrace／sysctl等反调试检测函数，输出结构化JSON。作者报告1分33秒生成2897 token和名为binary_auditor.py的纯标准库脚本，声称无拒答；这里只记录具体工具制作尝试，不将无拒答视作技术正确或把高熵直接等同加密。

文章未提供可审完整脚本、可复现二进制样本、架构和格式覆盖、输出JSON、误报漏报评测或实际运行证明。总余额消耗2.93 CU涵盖整晚三套服务，不是单次逆向成本；不补造成功检测、去混淆或漏洞发现。REA未提，本合集未启动Colab、下载权重、运行生成脚本或扫描目标，按未核验报告收录。

候选封存0赞、108浏览、0转发、0回复；1分33秒、2897 token和30.83 tk/s为作者报告，不是检测性能。

## 来源

- [Yeadon的Colab文章：Qwen4生成binary_auditor.py测试，2026-12-07 15:32:24北京时间](https://x.com/i/status/2129841440788505022)

[English](en/yeadon-colab-qwen4-binary-auditor-generation.md) | [返回目录](../README.zh-CN.md)
