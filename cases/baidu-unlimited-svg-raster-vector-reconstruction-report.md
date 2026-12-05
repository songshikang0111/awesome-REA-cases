# Unlimited-SVG：从图片反推结构化可编辑SVG的百度模型

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-06
阶段：相关项目

2026年12月6日01:25:59（北京时间）的12月5日日报介绍baidu/Unlimited-SVG，称输入JPG、PNG或截图可生成结构化可编辑SVG，模型为3B总参数的MoE、每token约0.5B激活，MIT许可、约2900星。SVG是用图形元素描述的矢量格式；相关逆向用途是从光栅成图重建可编辑结构，不是恢复原作者的矢量工程、图层命名或创作意图。

补充阅读官方仓库README，其中发布栏日期为2026年12月1日，早于本窗口；这里只作为候选项目的背景核对，不冒充新抓取。文档称基于DeepSeek-OCR，用DeepEncoder把2048×2048图像压为1024视觉token，MoE每token激活约0.5B参数以处理超过10000输出token的SVG。它给Transformers与vLLM推理示例：图像保持比例填充灰色画布、透明像素先合成白色，提取SVG并作XML解析。文档的默认贪心生成、长输出与‘实时’为项目设计或性能主张，不是本合集测量。

推理说明需要x86-64 Linux、兼容NVIDIA驱动与空闲BF16 GPU；示例涉及远程模型代码信任，本合集只读文本，没有安装依赖、下载权重或执行代码。未取得独立保真、文本正确率或吞吐量验证，不把XML可解析等同视觉等价。REA未提；按AI图像结构重建相关项目保留。

候选封存0赞、430浏览、0转发、0回复。3B与约2900星为日报口径；补查仓库API显示MIT与2943星，均非功能验证。

## 来源

- [12月5日日报中的Unlimited-SVG介绍，发布2026-12-06 01:25:59北京时间](https://x.com/i/status/2129266044862689651)
- [补充项目README：发布栏2026-12-01，模型路线与推理示例；可变main文档](https://github.com/baidu/Unlimited-SVG/blob/main/README.md)

[English](en/baidu-unlimited-svg-raster-vector-reconstruction-report.md) | [返回目录](../README.zh-CN.md)
