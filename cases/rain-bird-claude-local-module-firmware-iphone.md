# Lawnbreak替换Rain Bird云模块：Nicholas Page与Claude抓线缆协议，保留控制器

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-07
阶段：进行中

2026年12月7日12:14:16（北京时间），Nicholas Page（@andbobyouruncle）报告用Claude研究Rain Bird喷灌控制器，三周前未焊接过，如今由自有模块、固件和iPhone应用控制。补读作者12月6日文章，项目名Lawnbreak，目标是ESP-Me3控制器的LNK2 Wi-Fi附件：保留原控制器和排程，只替换云端模块，不是将阀门重接到通用继电器。作者有17年后端经验，不能写成完全不懂编程的初学者。

作者发现sjwright的ESP-TM2 ESPHome先行工作，后来adidooo公开ESP-Me3握手，Claude据此写Pi抓包工具。作者制作隔离的Y形tap HAT与可断电继电器，观察原LNK2启动和开阀通信；报告11月24日到板后抓到握手，次日先以自有编码器回放57条消息、57条一致，再拔掉原模块，亲眼见zone 11喷水约10秒。加密在Wi-Fi／云侧，线缆为握手后命令字节；不是Claude独立破解全部协议或加密。

后续以ESP32-S3与两颗PC817缩小模块，作者报告12月5日面包板可通信，套件PCB仍在运输、LNK2尺寸的v1仍是计划。失败同样重要：Claude把桥式整流器引脚排错导致保险丝动作，作者最终用四颗分立二极管修复，还遇到镜像芯片图、Pi供电假设与抓包工具自身错误。不要据此提供未经核验的接线建议。

作者称C++核心支持Pi、ESP32和模拟器，模块本地服务网页、MQTT／Home Assistant和天气跳过，Apple端有iPhone/iPad/Mac/Watch界面；排程留控制器，本地控制不依赖Lawnbreak云。共享、通知与可选远程访问仍涉及iCloud或自有Cloudflare，不能写成所有功能完全离线。App初审要求实机视频，文章时仍在App Store审核；演示模式用模拟控制器。硬件仅作者自己的ESP-Me3测试，未证明其他型号兼容。本合集读文章与固定README、未运行代码或接设备；三周、57/57和开阀均为作者报告，REA未提。

候选封存0赞、7浏览、0转发、0回复；三周不是测量工时，57/57是抓到的消息编码检查，不是全协议证明。
另读固定README：只列ESP-Me3可用，其他控制器未测或需固件工作；文章说LNK2适配六款，README列表不同，不采纳为已验证兼容总数。Lawnbreak本身为source-available，免费读、构建与家用／非商业修改；销售套件或付费服务需商业许可，不能因先行研究MIT就称本项目MIT。仅静态读文档，未审实现或跑测试。

## 来源

- [Nicholas Page报告Claude辅助替换Rain Bird云模块，2026-12-07 12:14:16北京时间](https://x.com/i/status/2129791578286014933)
- [补充作者文章：Lawnbreak硬件、先行研究、失败与单型号边界，2026-12-06，窗口前](https://blog.nickpage.tech/post/2026-12-06-replaced-my-sprinkler-controllers-cloud-dongle-with-claude)
- [补充固定项目README：兼容边界、代码结构与非商业许可，提交2026-12-07T03:58:12Z，窗口前](https://github.com/AndBobsYourUncle/lawnbreak/blob/438100db9ad6e6af4328f8ebff4082b7c69fe65a/README.md)

[English](en/rain-bird-claude-local-module-firmware-iphone.md) | [返回目录](../README.zh-CN.md)
