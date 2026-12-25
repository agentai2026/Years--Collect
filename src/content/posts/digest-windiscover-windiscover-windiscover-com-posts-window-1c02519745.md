---
title: "微软为 Windows 11 27H2 引入原生 NVMe 支持及多项 SSD 优化功能"
published: 2026-12-24
description: "微软正在推进 Windows 11 27H2 的存储功能升级，计划引入原生 NVMe 驱动支持及相关优化特性。这些改进预计将显著提升 SSD 性能并降低功耗，相关技术已出现在 Fu"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软正在推进 Windows 11 27H2 的存储功能升级，计划引入原生 NVMe 驱动支持及相关优化特性。这些改进预计将显著提升 SSD 性能并降低功耗，相关技术已出现在 **Future Platforms Experimental Insider** 预览构建中。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798102131_windows_11_ssd_neowin_1_full.webp)

### **原生 NVMe 驱动架构革新**

Windows 11 27H2 将采用全新的 NVMe Disk 驱动栈，取代原有的基于 SCSI 的旧架构。新设计允许系统通过 NVMe 协议直接通信，原生支持多队列管理，并将各队列分配至独立 CPU 内核。

微软表示该改进可降低 CPU 开销与锁竞争，使 SSD 更接近硬件底层性能上限。服务器端此前测试显示性能增益可达 **80%**，客户端版本同样受益于相同代码实现。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798102131_windows_11_ssd_neowin_1_story.webp)

### **动态链接速率管理机制**

动态链接速率管理（Dynamic Link Rate Management）将通过驱动层监控存储负载，自动调整 PCIe 链路速度。在高强度读写时保持全速运行，轻负载场景则降低链接速度以节能，且不影响性能表现。

### **缓存优化与 QLC 防护**

针对 QLC SSD 普及趋势，微软正研究利用 SLC NAND 作为缓存提升耐用性。NVM Express 联盟确认原生支持将随 **Build 29500+** 推送至 Windows 11 27H2 实验分支。

### **其他存储增强特性**

新特性还包括运行时 D3 电源管理（Thunderbolt 设备可省 **1-2W** 功耗）、NVMe 引导分区 IOCTL 接口、SD Express 卡识别支持及 NVMe-oF 网络传输协议开发。第三方驱动开发者需适配新的 StoreMQ 接口并验证盘片过滤器兼容性。

via [Neowin](https://www.neowin.net/news/windows-11-27h2-getting-native-nvme-and-more-ssd-features-bringing-big-performance-benefits/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html) | [添加评论](https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html#comments)

[微软为 Windows 11 27H2 引入原生 NVMe 支持及多项 SSD 优化功能](https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-27h2-native-nvme-ssd-features.html)
