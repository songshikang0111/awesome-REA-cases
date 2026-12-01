# clip2fly：让Claude或Codex把GTA6数秒视频重建为可游览3D扫描

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-01
阶段：待验证

2026年12月1日20:49:38（北京时间），Phosphen（@phosphenq）发布clip2fly仓库与可粘贴给Claude Code或Codex的流程，目标是把GTA6预告片数秒连续航拍镜头变成能自由移动相机的3D扫描。提示依次要求核GPU、校验OOOSplat安装包摘要、准备clip2fly、选2至7秒无切镜素材、扫描并检查角度，最后先跟随原相机半秒再飞出，合成三秒新镜头。这是作者提供的操作方案，不是本合集执行记录。

补读phosphenq/clip2fly README，固定文档提交b514c4a57bc6a2b423519216079648078f88d981，2026-12-01T12:16:29Z，处于本轮窗口但只是补充文档，不另计候选。项目把OOOSplat的COLMAP与Brush用于Gaussian splats重建，Spark渲染路径、ffmpeg拼接；仅以视频为输入，不读取游戏文件或安装mod。文档要求Windows11、NVIDIA RTX及至少8GB显存，自报在RTX5080测试，扫描示例标10至45分钟。

静态建筑、街道和码头及绕行／横移镜头较适合；直向行驶、切镜、标题遮挡和近景水流不适合，移动车人会成鬼影。视角应留在原相机附近，未被拍到区域会破碎，不能称恢复GTA6完整场景或原始几何。没有下载预告片、安装依赖、执行代码或观看输出复测；时间、硬件和质量均归因作者文档，须使用有权使用的素材，REA未提。

候选封存2赞、266浏览、0转发、0回复；未执行Agent提示或场景重建。

## 来源

- [Phosphen的Claude Code/Codex操作提示，2026-12-01 20:49:38北京时间](https://x.com/i/status/2127746947985330631)
- [补充固定clip2fly README，提交2026-12-01T12:16:29Z](https://github.com/phosphenq/clip2fly/blob/b514c4a57bc6a2b423519216079648078f88d981/README.md)

[English](en/phosphen-clip2fly-gta6-footage-gaussian-reconstruction.md) | [返回目录](../README.zh-CN.md)
