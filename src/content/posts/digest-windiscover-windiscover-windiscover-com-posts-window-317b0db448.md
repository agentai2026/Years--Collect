---
title: "微软终止Windows 11旧版BIOS支持，Insiders通道将仅适配UEFI固件"
published: 2026-12-15
description: "微软确认Windows 11 Insider Preview构建序列将于2027年1月起全面淘汰传统Legacy BIOS支持，仅保留统一可扩展固件接口（UEFI）设备的更新资格"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软确认Windows 11 Insider Preview构建序列将于2027年1月起全面淘汰传统Legacy BIOS支持，仅保留统一可扩展固件接口（UEFI）设备的更新资格

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1797305071_windows-11-legacy-bios-uefi_full.webp)

### **适用范围与时间节点**

所有采用Legacy BIOS启动的设备将面临限制，包括使用Hyper-V Generation 1虚拟机环境的用户。从2027年1月开始，新构建版本将不再兼容此类系统环境

### **检测设备状态方法**

可通过运行系统信息工具（msinfo32）查看BIOS Mode字段。显示Legacy标识的设备将受到影响，建议切换至UEFI固件环境或升级为Generation 2虚拟机配置才能持续接收构建推送

### **技术升级动因**

此决策延续微软既定的安全强化策略，UEFI架构提供更强的启动防护能力。此前Windows Server已率先移除Legacy引导支持，Windows 11的TPM 2.0强制要求也普遍推动设备商采用UEFI标准

### **生态兼容性说明**

主流Linux发行版早已完成UEFI适配，双 Boot方案不会受此变更影响。历史遗留系统仍可正常使用现有构建版本，但无法获得后续安全更新

via [Neowin](https://www.neowin.net/news/windows-insiders-on-legacy-bios-will-stop-receiving-new-builds/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html) | [添加评论](https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html#comments)

[微软终止Windows 11旧版BIOS支持，Insiders通道将仅适配UEFI固件](https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-legacy-bios-support-terminated-insiders-channel-uefi-only.html)
