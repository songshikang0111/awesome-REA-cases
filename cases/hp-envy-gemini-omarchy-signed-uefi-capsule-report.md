# HP Envy在Omarchy更新BIOS：Gemini找到签名capsule与固件行为差异

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-10
阶段：待验证

2026年12月10日22:21:36（北京时间），Optional Rule（@optionalrule）报告：八月把家用系统迁到Omarchy后，HP Envy笔记本的BIOS更新器只支持Windows。Claude、ChatGPT以及Gemini Neon最初给的方法都失败；作者称Neon继续查资料才找到能用的路线，并猜测差异可能来自搜索资源，不是已证明的模型能力排名。

路线是通过机器的System Firmware ESRT GUID，在Microsoft Update Catalog匹配HP固件CAB，提取InsydeSystemFirmware.bin，由fwupd暂存签名UEFI capsule。作者报告HP宣称支持Capsule-on-Disk但重启时不处理，改走NVRAM／BootNext；另一个可选fwupd-ux-capsule与EFI变量也会导致拒绝，处理后正常重启完成BIOS、Intel ME和TPM更新。这里研究的是既有更新机制和厂商行为差异，不是恢复BIOS源码、破解签名或改写安全控制。

作者列前提为可见ESRT GUID、交流供电、关闭Secure Boot以运行更新器，TPM自动解锁用户需备好LUKS口令。这些是原帖所述风险条件，不是本合集建议普遍关闭保护或开放免密sudo；原帖还提临时免密sudo，这里不作为必要步骤推荐。没有具体Envy型号、前后版本、日志或其他机器对照。只读全文并核对作者，未取固件、改系统或刷机；结果为单一作者自述，REA未提及。

封存0赞、33浏览、0转发、0回复；未独立核验更新成功或其他HP机型适用性。

## 来源

- [Optional Rule的HP Envy／Omarchy更新与失败路径报告，2026-12-10 22:21:36北京时间](https://x.com/i/status/2131031582085435476)

[English](en/hp-envy-gemini-omarchy-signed-uefi-capsule-report.md) | [返回目录](../README.zh-CN.md)
