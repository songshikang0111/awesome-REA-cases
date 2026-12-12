# Goodreads内部接口接MCP：Samarth让Agent读写自己的书架、评分与评论

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-13
阶段：待验证

2026年12月13日00:14:37（北京时间），Samarth（@awesamarth_）称Goodreads在2020年12月8日关闭API后，自己逆向了内部接口，发布@awesamarth/goodreads-mcp，让用户及Agent读写书架、评分与评论，并给出Claude MCP接入命令。API关闭日期是作者背景陈述，本合集未另核历史。具体目标是阅读记录互通；可以确认AI客户端是应用端，不能据接入命令推断接口逆向本身由Claude完成，也未确认REA参与。

补读公开仓库固定提交976b0a34c14d7046796aa3ee67365719a412c36a的README与提交差异；提交为2026年12月12日03:42:26北京时间，早于本窗口，仅作背景。文档列出查书、ISBN、作者、评论、相似书及个人书架的读取和修改工具，需要Node 22+与Chromium系浏览器，首次浏览器登录后保存会话。它是非官方个人账号工具，并非恢复了获官方授权的公共API；没有访问任何登录态或账号。

文档明确：阅读日期能设置但不能清空；评分会将书移到read；移出三个主要书架之一会从个人书库删除。可选REST／HTTP MCP默认监听本机7310，设置访问令牌后会监听所有接口，不能把可配置令牌当成公网部署已安全。该提交修正Node重定向的会话传递，并说明GraphQL每页超过20会返回空；这是已读源码差异，不是实测。未安装包、启动浏览器或服务器、调用Goodreads、修改阅读记录或独立复现功能与会话期限。

候选封存10赞、350浏览、1转发、2回复；不以补查热度覆盖。
AI关联在MCP使用端明确，逆向时的模型与方法未说明；文档与提交不等于独立功能验证。

## 来源

- [Samarth的内部接口与Claude MCP报告，2026-12-13 00:14:37北京时间](https://x.com/i/status/2131784800688386066)
- [补充固定README：个人账号、工具与写入限制；提交2026-12-12 03:42:26北京时间，早于窗口](https://github.com/awesamarth/goodreads-mcp/blob/976b0a34c14d7046796aa3ee67365719a412c36a/README.md)
- [补充固定提交：Node重定向与GraphQL分页修正，2026-12-12 03:42:26北京时间](https://github.com/awesamarth/goodreads-mcp/commit/976b0a34c14d7046796aa3ee67365719a412c36a)

[English](en/awesamarth-goodreads-internal-endpoints-mcp.md) | [返回目录](../README.zh-CN.md)
