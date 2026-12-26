# Reverse API Engineer：浏览器流量交给模型生成有类型API客户端

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日05:41:19（北京时间），Laban（@lunkertw）介绍kalil0321/reverse-api-engineer，称Python工具能把网站逆向成带类型API客户端，供Claude Code、Codex、Cursor与OpenCode使用，当日增加256星。这是报道中的传播数字，不是本合集读取GitHub历史计数。目标是从网站实际网络交互提取接口，减少手写抓包与客户端封装。

补读固定提交3a4443a404ac90fe197e6cfadc04840a462d7c4c的README，提交时间2026年12月25日05:03:43（北京时间），明确是窗口后的补充文档，不能倒写成12月21日已具备全部功能。文档描述手动浏览或Agent驱动浏览器，再由配置模型生成多语言客户端；HAR路径可以重新生成，但默认chrome-mcp路径不保存HAR，不能用engineer重做该次抓包。文档还用Airbnb搜索返回18条纽约住宿的桌面演示说明用途，本次只读文字，未看视频或调用网站。

权限与隐私不能省略：文档说明手动录制会保存所访窗口的cookies和tokens；普通Agent路径可能使用现有登录状态，Codex后端默认没有其沙箱和确认。可选sandbox有SDK和平台限制，生成客户端以后由用户运行时也不受该捕获沙箱保护。可选isolated生成仅发删去具体值的结构到本地模型，不执行产物，但目前拒绝捕获和续跑；URL路径或JSON键里的姓名仍可能作为结构保留。这些都是文档设计说明，未做安全审计。

文档标MIT与Python3.11+，不代表有权复制任意站点数据或绕过访问限制，也不是恢复服务器源码。没有安装依赖、打开捕获浏览器、接触凭据、运行生成客户端或复测演示。REA未提及，保留进行中项目及上述限制。

同帖候选封存2赞、235浏览、0转发、2回复；256星增长仅为介绍者当日转述。
固定文档晚于候选窗口；18条住宿是项目演示说明，不是本合集实测或普遍接口兼容性保证。
2026-12-21 10:51:27北京时间的新介绍称6466星、MIT、10种语言，列manual／agent／engineer、chrome-mcp／auto／agent-browser、RAE Desktop以及Hermes等客户端。均为该日介绍者口径，12月25日固定README不能倒证所有功能已在21日上线，也不证明任何网站均可用。候选封存0赞、44浏览、0转发、0回复。

## 来源

- [Laban介绍reverse-api-engineer与256星增长转述，2026-12-21 05:41:19北京时间](https://x.com/i/status/2134766117893873757)
- [窗口后固定README：捕获路径、生成模式、凭据与隔离限制，2026-12-25 05:03:43北京时间提交](https://github.com/kalil0321/reverse-api-engineer/blob/3a4443a404ac90fe197e6cfadc04840a462d7c4c/README.md)
- [新候选：Reverse API Engineer模式、语言与6466星转述，2026-12-21 10:51:27北京时间](https://x.com/i/status/2134844165498278316)

[English](en/reverse-api-engineer-browser-traffic-typed-client.md) | [返回目录](../README.zh-CN.md)
