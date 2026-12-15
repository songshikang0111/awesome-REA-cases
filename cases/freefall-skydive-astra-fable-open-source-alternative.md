# Freefall：Walid以Skydive研究自身，Astra与Fable做语音控屏替代版

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月15日13:26:34的yishan（@tspy）与15:46:09的傅盛（@FuSheng_0306）候选转述Skydive开源替代版。补取引用定位Walid（@WalidBou07）同日08:39:22的Freefall原帖：称用Skydive逆向自身，30分钟后有替代版，构建归因Astra6.3与Fable5.2。原帖是窗口前定位补证，不是新增候选；REA只见于转述评论，未确认作者调用。

补读dc2e9f454c8125ddbcc7c9828c68d53159d7dcc0完整README，提交同日10:43:48北京时间、窗口前。项目是macOS14+ Swift菜单栏应用与Python brain：变化屏幕捕获、语音部分转写、规划器分行命令、快速模型判断，每行经安全门执行，不是恢复Skydive私有模型。CLI默认dry-run，应用有Dry-run／Background／Drive；后台依赖Accessibility及目标应用，不保证全应用无干扰。

文档自报FixtureApp后台搜索、回读结果且前台不变的端到端测试。Live约1fps仍预览，OpenAI Realtime未对真实API运行，Qwen实时路径实验且未测；任意模型宣传不保证所有组合。五项判断736ms对Responses首字2619ms是单次，不是通用基准。双Esc急停、发送／删除／购买确认是设计，未做安全验证；屏幕语音可能送选定模型，开源不等于离线。该版本Windows／Linux未支持，签名公证下载在路线图。30分钟不代表后续版本、文档和全部测试总工时。只读帖子文档，未构建、授权桌面或运行模型。

两候选快照1赞／154浏览、4赞／677浏览；12月15日较晚补取原帖4718赞、491265浏览、387转发、301回复，不替换候选或证明功能。

## 来源

- [yishan转述，2026-12-15 13:26:34北京时间](https://x.com/i/status/2132708876751630537)
- [傅盛重复30分钟说法，2026-12-15 15:46:09北京时间](https://x.com/i/status/2132744002000838733)
- [补充Walid原帖，2026-12-15 08:39:22北京时间，窗口前](https://x.com/WalidBou07/status/2132636600739778992)
- [补充固定README，提交2026-12-15 10:43:48北京时间，窗口前](https://github.com/walidboulanouar/freefall/blob/dc2e9f454c8125ddbcc7c9828c68d53159d7dcc0/README.md)

[English](en/freefall-skydive-astra-fable-open-source-alternative.md) | [返回目录](../README.zh-CN.md)
