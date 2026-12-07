# redec：让Claude先用Rust反编译器定位，再交IDA或Ghidra深入分析

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-07
阶段：相关项目

2026年12月7日08:32:34（北京时间），کدنامه（@CodNameh）用波斯语介绍redec：Rust编写的多线程x86/x64反编译器，把二进制转伪C，经MCP连接Claude，配合IDA与Ghidra。补查公开仓库Componentopierce/redec，固定a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04提交，原日期2026-12-06T17:10:07Z，即12月7日01:10:07北京时间，早于本窗口；用于确认项目及方法，不算新增候选。该文档更新提交署名Claude Opus 5.5，仅证明该次文档协作，不证明反编译器全部由AI开发。

README把它定位为Windows PE的无头快速初筛：Claude经MCP查字符串、交叉引用、调用者和伪C，找到地址后交IDA或Ghidra做深入反编译、类型与重命名；导出是可选步骤，普通查询不改二者数据库。项目与Dimitri Fourny的fast-decomp不同，文档明确称其为比较对象，不混同两者。

项目在16核release构建报告halo3.dll的23805函数1.1秒；11月22日Edge 368MB报告1661840函数51秒，12月4日另一Edge版本158.0.4370.45却是907859函数152秒，文档称差异未解释。计数、输入与分析范围不同，不据此给出普遍加速倍数。UE5.3+反射从可执行文件内的静态表读取类、属性偏移和原生函数，不启动游戏；12月5日Hunger样本报告6078类、6035结构、42448属性、0.32秒，12月6日修正命名后的原生函数数为12412。4856个类因无自身bool属性而无尺寸；Blueprint类位于pak，不在这个结果中。

伪C不等于可重编译原始源码；类型推断较轻量、参数个数为启发式，当前仅x86/x64和UE5.3+表布局。已读固定README和提交信息，未下载目标二进制、构建、运行演示或重跑基准；所有性能、覆盖和反射计数保持项目归因，REA未提。

候选封存0赞、31浏览、0转发、1回复；性能来自项目文档，不是本合集测试。

## 来源

- [کدنامه的redec/Claude MCP工具介绍，2026-12-07 08:32:34北京时间](https://x.com/i/status/2129735786996306342)
- [补充固定README：初筛、反射、性能差异与限制；提交2026-12-06T17:10:07Z，窗口前](https://github.com/Componentopierce/redec/blob/a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04/README.md)
- [补充Claude署名的演示README更新提交，2026-12-06T17:10:07Z，非全项目AI作者证明](https://github.com/Componentopierce/redec/commit/a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04)

[English](en/redec-rust-x86-mcp-claude-secondary-report.md) | [返回目录](../README.zh-CN.md)
