# 从ComfyUI成图找回制作参数：KenFish与Gemini把PNG节点转成Excel剧本

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-15
阶段：待验证

2026年12月15日21:41:59（北京时间），KenFish SFW（@KenFishSFW00）介绍与Gemini编写的个人漫画自动化工具。为避免几百页反复调整提示，他读取过去满意的一套PNG，提取内嵌ComfyUI节点中的main_prompt动作镜头、分辨率及LoRA开关，按页输出标准Excel动作剧本，再替换角色与服装。这是从自己已有生成产物恢复可复用工作流，不是从像素唯一推回模型或在元数据丢失后恢复原提示。

作者称控制台可据Excel备注划换装区间，如1至16页常服、17页后换装；多故事排队、篇间休息，并经本机API驱动ComfyUI批量生成。后续本地8B视觉模型配YOLO裁手脚与四宫格检查，失败页隔离、换seed重画；YOLO与OpenCV另做批量打码。作者明确承认未另训练的8B模型经常误判，打码也有误判与漏检，不能承诺无人值守质量或隐私保护。

节省时间为主观报告，没有源码、PNG样本、节点映射、Excel文件、误判率或前后计时。这里只记录参数恢复及批处理用途，不重现图片内容；未读取作者作品、安装工具或执行生成，REA未提及。

## 来源

- [KenFish的Gemini／ComfyUI参数提取与误判自述，2026-12-15 21:41:59北京时间](https://x.com/i/status/2132833552240877771)

[English](en/gemini-comfyui-png-workflow-excel-recovery.md) | [返回目录](../README.zh-CN.md)
