# F-Office：重建Word分页，让Agent改DOCX后渲染检查的Rust／Wasm引擎

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-05
阶段：相关项目

2026年12月5日19:21:31（北京时间），Goge（@niandwo）介绍f-office，称以Rust黑盒重建Word分页、浮动图片与嵌套表格，用compatifont对齐字体度量，并给AI Agent提供修改与渲染检查接口。目标是DOCX在离开Windows后保持断行分页，而非单纯提取文字；像素级复刻、一行微软代码未用和每字宽度1:1均是帖子说法，不是本合集净室或等价性认证。

补读osolmaz/f-office固定9777c1f687a7d51fc073e33b2a068fc79b56e1a9 README，提交2026年12月5日05:27:38 UTC，早于窗口。文档将它定义为早期0.x Rust布局、渲染与编辑引擎，目标word-win DOCX；可按稳定段落／表格地址读内容、原子应用编辑、查看受影响页面、渲染PNG／PDF与裁剪差异，提供CLI、MCP、技能及JavaScript／Wasm路径。CLI捆绑度量兼容开源字体，库本身要调用者提供字体；不把两者混同。

固定路线图将图表、批注与修订、东亚文字排版列为未完成，XLSX与PPTX为未来计划；不能写成已兼容完整Office或所有中文文档。文档提供与Word比较的Fidelity Check，上载须先经用户批准；本合集未上传文档、安装、运行、测试或审读比对语料。README支持Agent工作流设计，但没有证明AI如何参与黑盒逆向；故rea=unknown、status=related-project，不借AI接口推成AI独立完成。

旧匿名Word／Rust课程条目没有团队或项目身份依据，不能据相同产品目标合并；这里保留具名项目与固定文档，测试覆盖和排版保真仍待实测。

2026-12-05候选封存3赞、149浏览、0转发、6回复。随后补取为69赞、7633浏览、10转发、20回复，是窗口后观察，不冒充窗口内热度。

## 来源

- [Goge的f-office与Word布局重建介绍，2026-12-05 19:21:31北京时间](https://x.com/i/status/2129174321851412983)
- [窗口前固定README：Agent接口、字体、0.x状态与未完成项，提交2026-12-05 05:27:38 UTC](https://github.com/osolmaz/f-office/blob/9777c1f687a7d51fc073e33b2a068fc79b56e1a9/README.md)

[English](en/f-office-word-pagination-agent-docx-rendering.md) | [返回目录](../README.zh-CN.md)
