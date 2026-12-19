---
title: "微软修复影响旧版 PC 的 Microsoft Defender 崩溃漏洞"
published: 2026-12-18
description: "Microsoft 已修复 Microsoft Defender 引擎中的一个关键错误，该错误导致搭载旧款处理器的 Windows PC 无法正常运行实时病毒保护功能。 问题背景与"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

Microsoft 已修复 Microsoft Defender 引擎中的一个关键错误，该错误导致搭载旧款处理器的 Windows PC 无法正常运行实时病毒保护功能。

![](https://cdn.neowin.com/news/images/uploaded/2025/05/1747512991_windwos_11_widnows_10_red_source_neowin_full.jpg)

### **问题背景与影响范围**

此次更新暴露的系统缺陷影响了多款旧版处理器型号，包括 Intel Core 2 Duo E8400/E8500、Pentium E5700 及 Core 2 Quad/T7300 系列。受影响设备在接收到版本 **1.1.26110.6** 引擎更新后频繁出现服务崩溃，导致威胁防护功能失效。

![](https://cdn.neowin.com/news/images/uploaded/2025/05/1747512991_windwos_11_widnows_10_red_source_neowin.jpg)

### **技术原因分析**

崩溃日志显示 **STATUS_ILLEGAL_INSTRUCTION** 错误表明新引擎调用了旧处理器不支持的 SSE4.2 或 POPCNT 指令集。这与微软此前对 Windows 11 24H2 强制 CPU 指令要求的策略存在潜在冲突。

### **临时解决方案与局限**

部分用户通过将引擎回滚至 **1.1.26100.4** 版本暂时恢复功能，但该操作仅属临时方案。Windows 自动更新机制可能再次下载异常版本，且第三方防病毒方案存在额外安全风险。

### **最终修复进展**

2026 年 12 月 17 日发布的 **1.1.26110.10** 引擎版本解决了兼容性冲突。虽未在发布说明中标注修复细节，但社区反馈显示扫描功能已恢复正常运行。

### **长期保障承诺挑战**

尽管微软曾承诺为 Windows 10 提供持续防护支持至 **2028 年 10 月**，本次事件引发对遗留系统实际保护能力的质疑。底层服务稳定性直接影响安全定义更新的可用性。

via [Neowin](https://www.neowin.net/news/microsoft-quietly-fixes-major-bug-that-left-old-windows-pcs-fully-exposed-to-every-new-virus/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html) | [添加评论](https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html#comments)

[微软修复影响旧版 PC 的 Microsoft Defender 崩溃漏洞](https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-defender-crash-bug-fixed-old-pcs.html)
