# Will的逆向Agent原语库：SQLite/FTS5检索340配方，再按实际成效重排

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-03
阶段：进行中

2026年12月3日18:32:15（北京时间），Will Archer（@willtherancher）公开描述自己的逆向Agent栈：每个Agent先查本地SQLite加FTS5原语库，一个CLI共用340条可复用研究动作，而不是给每个Agent单独复制语料。目标是让过去找到的方法能被其他Agent按阶段和前置条件重新发现，减少重复研究。例子包括寻找Go moduledata、熵窗口识别XOR密钥等；不据此称已破解具体恶意样本。

每条含slug、标题、标签、前置条件、标准配方和阶段；BM25检索后再按wins/verified/attempts账本重排。作者列静态141、配置提取64、wire47、triage38、beacon解密17、unpack17、动态7、检测6，不把目录数当成功目标数。作者称Haiku worker研究新的DGA（域名生成算法）后会铸成带来源标记的配方，340条里92条来自类似补挖；尝试记录great-success、partial、no-weakness-found或not-finished，再将验证成功经验写回检索库。

这些是作者的架构与运行自述，没有公开仓库、SQLite库、恶意样本哈希、账本、成功率或独立验证。verified和great-success是其内部标签，不是本合集的验证认证。补取原帖确认署名与完整正文，不运行配方、下载样本或提供攻击步骤；REA未提。

封存1赞、27浏览、0转发、0回复；340为配方数量、92为作者称补挖来源数，不是验证成功样本数。

## 来源

- [Will Archer的re-primitives共享库与成效账本，2026-12-03 18:32:15北京时间](https://x.com/i/status/2128437149913776417)

[English](en/will-re-primitives-shared-agent-outcome-library.md) | [返回目录](../README.zh-CN.md)
