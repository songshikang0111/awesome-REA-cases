# 网页Shader提取方案：让Agent定位Canvas、恢复Uniform依赖再移植GLSL

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-06
阶段：待验证

2026年12月6日13:15:04（北京时间），发帖者介绍给AI一个网址、由提取类Skill处理前端视觉特效的方案。目标是把生产网页里压缩混淆的WebGL／GLSL逻辑重建为本地可调的模块，而非只模仿截图。

四步依次是定位Canvas及关联脚本、抽出顶点与片元着色器及初始化上下文；梳理时间、鼠标、分辨率、RenderTarget／Ping-Pong与纹理依赖；恢复可读变量名、拆表达式并注释；再移植到原生WebGL、Three.js ShaderMaterial／onBeforeCompile、React Three Fiber或独立Canvas，绑定Uniform与缩放。作者提醒核对UV方向、线性／sRGB色彩空间、外部贴图和多pass依赖及移动端帧率开销。

帖子宣称能把抓取到移植串成自动流程，但没有命名Skill、模型、源站、仓库、原始shader、移植产物或视觉／性能测试。作为具体idea和工作流保留，不能写成已经成功移植任意站点，也不沿用半天省时的泛化说法。本合集未抓取目标站或执行着色器；复用代码和素材需另核授权。REA未提。

12月6日候选快照8赞、305浏览、1转发、7回复；未提供成功率、实测工时或像素对照。

## 来源

- [网页Shader提取、反混淆与移植工作流介绍，2026-12-06 13:15:04北京时间](https://x.com/i/status/2129444490633265618)

[English](en/webgl-glsl-agent-skill-extract-deobfuscate-port-idea.md) | [返回目录](../README.zh-CN.md)
