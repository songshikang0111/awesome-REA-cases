# Integuru：从HAR请求依赖生成内部接口Python调用的Agent介绍

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-11-30
阶段：相关项目

2026年11月30日19:48:28（北京时间），候选七库清单提出从没有公开API的网站研究请求、截取流量、生成OpenAPI、手工测试与生成客户端的路线；其中Integuru被明确描述为读取浏览器HAR网络请求与cookies，构造请求依赖图，再生成调用平台内部端点的Python Agent。目标是把已观察的Web交互转成程序接口，不是宣称七个仓库全都由AI逆向或属于同一新项目。

清单另列Chrome DevTools MCP、mitmproxy、HTTP Toolkit、mitmproxy2swagger、Bruno和OpenAPI Generator作为辅助层；它们的存在不是本帖新的逆向成果。补取只确认原帖全文，没有取得Integuru链接的具体仓库、版本、目标服务、生成代码或成功日志。165k以上星数是七库合计宣传，不作本项目热度；REA／Claude组队文章只是另一个建议，不能确认实际调用REA。保留related-project，不读取HAR、cookies或任何凭据，不执行生成调用。

候选封存3赞、115浏览、0转发、1回复；无目标服务实测，不将七库合计star归给Integuru。

## 来源

- [七库API逆向清单中的Integuru请求依赖与Python描述，2026-11-30 19:48:28北京时间](https://x.com/i/status/2127369166025887852)

[English](en/integuru-har-request-dependency-python-integration-report.md) | [返回目录](../README.zh-CN.md)
