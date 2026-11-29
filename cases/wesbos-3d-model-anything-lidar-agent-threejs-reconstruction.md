# 3D Model Anything：LiDAR与照片作证据，Agent重建可编辑Three.js房间

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-11-29
阶段：待验证

2026年11月29日13:50:36（北京时间），@0xzouzou的开源项目清单介绍3D Model Anything：带LiDAR的iPhone扫描房间后，让Agent用Three.js重建可浏览、可继续编辑的场景，对照原照片改形状和材质。目标不是只显示扫描网格，而是从实物测量和影像恢复可编辑的室内模型。候选没有给出自己扫描或精度测试，约2K星也只是其转述快照。

补查公开同名项目wesbos/3d-model-anything，阅读固定提交31b2dc9da3fb541e501f2f0936e55b32afb70ee8的README，提交2026年10月22日13:10:20 UTC，早于本窗口。它是补充项目来源，未直接确认候选短链映射。文档包含iPhone采集应用、Three.js查看器、scan-to-threejs Skill和Wes的办公室示例；应用提供几何和照片，Skill指导Agent测量、建模，并按匹配相机视角比较渲染与照片。

README明确这是迭代重建工作流，不是一键把扫描完美变成模型；目前针对房间与室内。扫描要求带LiDAR的iPhone或iPad，非LiDAR设备可导入查看。源码可读不代表App Store已发布；Skill仍需要同仓库查看器／运行时配合。公开办公室示例带部分纹理，但原始扫描和照片集合不分发，因此示例的Scan与Overlay关闭；用户自己的参考资产才可用这些模式。代码与Skill为MIT，办公室图片纹理另有资产条款。

未取得尺寸误差、照片对齐指标或独立重建结果。候选的视觉效果评价及文档工作流不是本合集验收，也不保证任意物体或房间可自动复原。本合集只读文档，没有安装依赖、采集空间或运行Agent，保持unverified；REA未提。清单中的CleanYourTV已有记录，无新实验，不重复收录。

候选封存2赞、285浏览、0转发、4回复；约2K星是候选对该项目的粗略说法，未独立计数。
原扫描未分发，不能据公开办公室示例独立复跑完整采集到重建流程。

## 来源

- [0xzouzou介绍LiDAR到Three.js场景重建，2026-11-29 13:50:36北京时间](https://x.com/i/status/2126916718354161952)
- [补充同名作者固定README：迭代流程与扫描／发布边界，提交2026-10-22 13:10:20 UTC](https://github.com/wesbos/3d-model-anything/blob/31b2dc9da3fb541e501f2f0936e55b32afb70ee8/README.md)

[English](en/wesbos-3d-model-anything-lidar-agent-threejs-reconstruction.md) | [返回目录](../README.zh-CN.md)
