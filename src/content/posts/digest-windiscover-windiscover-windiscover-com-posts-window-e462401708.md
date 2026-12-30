---
title: "微软推动UEFI强制 新工具尝试挽救Legacy BIOS兼容性"
published: 2026-12-30
description: "微软计划在下一代Windows 11 27H2版本中强制要求UEFI启动模式，传统Legacy BIOS系统将面临不支持风险。与此同时，开源社区开发了ReBIOS工具尝试解决兼容性"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软计划在下一代Windows 11 27H2版本中强制要求UEFI启动模式，传统Legacy BIOS系统将面临不支持风险。与此同时，开源社区开发了ReBIOS工具尝试解决兼容性问题。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1797305071_windows-11-legacy-bios-uefi_full.webp)

### **系统安全策略升级**

微软将把UEFI列为新版Windows 11安装必需条件，并同步更新Secure Boot证书要求。此举旨在提升系统整体安全防护能力，终结对老旧Legacy BIOS架构的支持。

### **开源替代方案亮相**

独立开发者推出ReBIOS开源工具，通过最小化hypervisor结合Intel VT-x或AMD-V虚拟化技术实现兼容性支持。当前版本已更新至**0.16.0**，新增PCI内存分配优化与S3休眠模拟功能。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1797305071_windows-11-legacy-bios-uefi_story.webp)

### **技术实现细节**

ReBIOS基于SeaBIOS开源实现构建ACPI表，支持VGA显卡仿真及老式操作系统引导。相比既有CSMWrap方案，其在图形处理和资源冲突方面表现更优。

### **适用场景说明**

该工具主要为运行Windows 98等旧版操作系统的用户提供替代启动方案，无法直接绕过Win11安装检测。项目代码已发布于GitHub仓库，持续迭代改进中。

via [Neowin](https://www.neowin.net/news/new-project-brings-legacy-bios-support-as-microsoft-moves-on-with-windows-11-27h2/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html) | [添加评论](https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html#comments)

[微软推动UEFI强制 新工具尝试挽救Legacy BIOS兼容性](https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-27h2-uefi-legacy-bios-support-project.html)
