# Antigravity关TUN即失联：Codex查日志定位language_server代理差异

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

2026年12月2日12:58:05（北京时间），一位用户报告Windows上Clash TUN使向日葵/ToDesk远控卡顿，关闭TUN又让Antigravity后台失联，于是从手机调用仍可用的Codex检查日志。作者归因为Antigravity前端读系统代理，Go写的language_server后台不读系统代理及ALL_PROXY，而认HTTP_PROXY与HTTPS_PROXY。这里收录的是AI辅助还原应用运行行为的诊断，不是反编译整个程序。

Codex据称先用桌面.cmd临时启动脚本恢复连接，但从任务栏启动仍失败；之后作者让恢复的Antigravity改为永久用户变量，并加入NO_PROXY的本地地址，让模型请求走代理、远控走直连。作者报告解决了卡顿与失联，并附面向AI的自动检查提示。

没有应用版本、日志原件、网络抓包或前后基准。Go后台的变量规则是作者对此环境的结论，不视为所有版本事实；提示中的局域网网段、域名、fake-IP与嗅探配置也不是本合集验证的通用解法。未执行所附提示、改代理或全局配置，REA未提。

候选封存2赞、161浏览、0转发、0回复；未取得日志与性能对照。

## 来源

- [Codex诊断Antigravity代理行为的用户自述，2026-12-02 12:58:05北京时间](https://x.com/i/status/2127990667247063041)

[English](en/antigravity-codex-language-server-proxy-diagnosis.md) | [返回目录](../README.zh-CN.md)
