# SCAR17的RTX3080解除限制：作者建议把Linux诊断记录交Neon复做

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-14
阶段：待验证

2026年12月14日02:00:17（北京时间），作者针对2021年ASUS ROG Strix SCAR17 G733QSA（BIOS331、5900HX、16GB GA104M RTX3080 Laptop、240W原装电源）发布Linux诊断记录，明确建议把帖子交Google Neon或其他Agent在自己的硬件复做。AI方向是具体设备研究的复做idea，原有工作是否由AI完成没有说明。系统自报Mint22.3、7.0.0-30-generic、595.84 open驱动、CUDA13.2与PyTorch2.7.1，未核版本真实性或兼容性。

作者称识别RTD3休眠会清掉内存修改、modprobe覆盖顺序、udev／TLP与持久模式、缺失的nvidia-powerd服务等问题；使用Zagitta/gpu-unlock v2.0.0在早启动处理GPU限制，再以NVML调频，在130W内运行而不刷VBIOS。他报冷启动4096×4096 GEMM：BF16／FP32累加41.30→69.74 TFLOPS（68.9%），FP16／FP32为40.73→66.67（63.7%），TF32为20.10→33.18（65.1%），FP16／FP16为37.59→67.32（79.1%）。标题79%对应最后一路径，不能代所有训练或推理。

另报Gemma4-12B Q4_K_M的pp512为1800.60 tok/s、tg128为49.00，负载129.5—129.9W、61—64°C、无电池混合放电，三轮FP16／BF16矩阵结果max_abs_diff为0。以上都是作者在一台设备的报告，无原始日志、代码提交或可比重复试验；3轮检查不证明长时可靠或所有算子正确。功耗、固件与启动修改有失联、数据和硬件风险，不作为通用照抄指南。未下载包、运行代码、改系统或复测，REA未说明。

## 来源

- [SCAR17／RTX3080 Linux诊断、冷启动数值与交Neon复做建议，2026-12-14 02:00:17北京时间](https://x.com/i/status/2132173780986273967)

[English](en/scar17-rtx3080-neon-gpu-unlock-reproduction-idea.md) | [返回目录](../README.zh-CN.md)
