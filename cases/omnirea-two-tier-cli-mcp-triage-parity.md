# OmniREA两级逆向：先CLI初筛，再按需接REA与差分检查

分类：应用与客户端 · REA
记录日期：2026-12-10
阶段：分析测试

2026年12月10日19:33:49（北京时间），YASH（@yashh2313）报告OmniREA：连接一个213工具的逆向MCP服务器，仅tools/list就发送3.39MB JSON，因此改成零MCP的CLI初筛，复杂问题才升级到隔离的--permission VM与REA MCP。目标是避免尚未检查目标字节就消耗大量上下文，同时不把简单字符串检索当完整行为恢复。

补读yashh1323/omnirea固定提交930ea9f17c8e23c846aad57f9b73a874184a60ad的完整README；提交时间为12月10日19:21:15北京时间，早于该候选帖、处在同一窗口，属于补充项目材料，不是另一候选或独立实验。第一层描述格式头、熵和分块窗口检索，返回文件、字节偏移与上下文；第二层按需连接rea-agents 6.7.0的213工具或7.0.0的274工具，并提供ReAgent风格检查、Unicorn工作流与16份REAP领域playbook。文档归功REA、ReAgent、REA-Prompts和leanrea上游，不将框架全算原创。

项目称在Windows11、Ryzen7 7435HS、Node22.23.2上比较REA6.7.0和本地CLI：tools/list为3550285字节，另有仅输入schema的856979字节；所谓约887571／214245 token是统一按字节除4估算，不是真实分词或模型用量。JS sample-app的REA冷启动加AST分析为15633.3ms、暖RPC5296.4ms，OmniREA初筛70.2ms、输出3228字节，对方AST图940831字节。它们返回信息和任务范围不同，不能当等质量反编译快222.7倍。PE cmd.exe对照里暖REA RPC为30.2ms，反而小于OmniREA冷初筛66.5ms。文档还分别给三次新MCP会话、五次冷进程均值及另一组微基准，不混为一次实验。

verify描述十项静态启发式和有--reference时的200向量node:vm差分，对比两侧计400次VM检查；缺参考或原生二进制应标SKIPPED。帖子提权限隔离VM，文档称zero-permission，但node:vm与有限测试不等于已证明安全沙箱、全输入语义等价或形式化证明。已读README，未审实现和权限边界、运行基准、安装setup或修改客户端配置；70ms、400检查和载荷减少均为作者／项目报告。

封存0赞、8浏览、0转发、1回复；初始化线传输、输入schema、估算token与分析输出是不同口径，未重跑。

## 来源

- [YASH报告OmniREA两层架构与初始化开销，2026-12-10 19:33:49北京时间](https://x.com/i/status/2130989358421623177)
- [补充固定README，提交2026-12-10 19:21:15北京时间：基准口径与功能边界](https://github.com/yashh1323/omnirea/blob/930ea9f17c8e23c846aad57f9b73a874184a60ad/README.md)

[English](en/omnirea-two-tier-cli-mcp-triage-parity.md) | [返回目录](../README.zh-CN.md)
