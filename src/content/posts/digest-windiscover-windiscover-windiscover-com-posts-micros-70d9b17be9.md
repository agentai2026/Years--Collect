---
title: "微软修复 Windows Terminal 高 CPU 使用率与内存泄漏问题"
published: 2026-12-22
description: "微软在周末发布了两款 Windows Terminal 新版本，分别修复了高 CPU 使用率与过度内存消耗等问题。稳定版升级至 1.25.3521.0，预览版则为 1.26.352"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软在周末发布了两款 Windows Terminal 新版本，分别修复了高 CPU 使用率与过度内存消耗等问题。稳定版升级至 **1.25.3521.0**，预览版则为 **1.26.3522.0**。

![](https://cdn.neowin.com/news/images/uploaded/2026/10/1791010837_windows_terminal_logo_full.webp)

### **CPU 使用率问题修复**

当 Windows Terminal 配置为 Windows 默认终端应用时，会出现异常高 CPU 使用率的问题。该问题源于键盘输入处理过程中调用了错误的 Windows 函数。此次更新修复了此故障，受影响的开发者可使用新版本解决问题。

![](https://cdn.neowin.com/news/images/uploaded/2026/10/1791010837_windows_terminal_logo_story.webp)

### **内存泄漏修复进展**

新版还修复了另一处内存泄漏问题。GitHub 上的错误报告指出，Windows Terminal 未能释放新选项卡下拉菜单中的配置文件图标及其他元素所占用的内存。值得注意的是，过去几个月内微软已多次修复 Windows Terminal 的内存泄漏问题，包括今年十月的另一项修复。

### **更新内容与安全改进**

两款版本均包含多项修复：低完整性应用无法读取输出或写入输入、Win32 输入模式在大写锁定状态下不再产生错误报告、菜单项生成器泄漏修复、Sixel 与 VT 相关的多项安全漏洞修补等。预览版额外新增空格键设置界面可用、禁止进程获取前台优先级、塞尔维亚语西里尔文翻译更新等功能。

微软表示这预计将是 **2026 年** 最后一次 Windows Terminal 维护性更新。如需手动下载，可从 GitHub 获取对应版本。

via [Neowin](https://www.neowin.net/news/microsoft-fixes-high-cpu-usage-and-another-memory-leak-in-windows-terminal/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html) | [添加评论](https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html#comments)

[微软修复 Windows Terminal 高 CPU 使用率与内存泄漏问题](https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-fixes-windows-terminal-high-cpu-memory-leak.html)
