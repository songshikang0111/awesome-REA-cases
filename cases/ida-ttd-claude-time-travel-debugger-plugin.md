# ida-ttd：Claude辅助编写IDA时间旅行调试插件，回溯值与解包代码

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

2026年12月2日12:24:03（北京时间），吉川孝志（@MalwareBibleJP）介绍HullaBrian的ida-ttd，目标是把程序执行记录带入IDA Pro，前后单步、追踪值来源并定位解包后的代码。补取原帖确认署名。随后静态阅读固定提交700617c376219f407876e66b5570d98a54ccf856的完整README，提交原日期2026-11-30T02:52:23Z，早于本窗口，仅作项目补证。

README开头明确说Claude用于编写项目代码，维护者只按自身用例测试，可能遇到问题。它要求Windows x64与IDA Pro 9.5，读取Microsoft TTD的.run与TTD-Club Sogen派生项目的.sogttd记录，打开记录无需原始二进制；Microsoft记录另需TTD运行时。功能包括前后导航、线程/模块时间线、按模式查询所有函数调用及解码参数返回值、列出地址范围读写执行、寄存器值溯源、系统调用/句柄/内存图、字符串缓冲与自修改代码、间接调用解析及执行覆盖高亮、Python API。

文档给出查缓冲写入者、查CreateFileW调用、用模块外可执行内存颜色找解包代码等具体用法。Sogen记录还可在某时刻改寄存器或内存后分叉重录并比较；不是承诺Microsoft记录也可这样分叉。Linux支持列为未来工作，不能当已实现。许可为Apache-2.0或GPL-2.0-only，Sogen后端仅GPL-2.0-only。

这是AI辅助开发逆向工具的具体项目，不等于Claude已自动完成某恶意样本分析。未安装插件、运行目标或回放记录，功能与测试范围仍为项目说明，不保证所有记录与IDA版本兼容；REA未提。

候选封存1赞、526浏览、1转发、0回复；作者测试不等于独立复现。

## 来源

- [吉川孝志介绍ida-ttd与Claude归因，2026-12-02 12:24:03北京时间](https://x.com/i/status/2127982100016210375)
- [补充固定README：Claude声明、用法与限制；提交2026-11-30T02:52:23Z，窗口前](https://github.com/HullaBrian/ida-ttd/blob/700617c376219f407876e66b5570d98a54ccf856/README.md)

[English](en/ida-ttd-claude-time-travel-debugger-plugin.md) | [返回目录](../README.zh-CN.md)
