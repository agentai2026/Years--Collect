---
title: "ZeroHook 新开源 PowerShell 工具声称可显著降低 Windows 11 功耗与内存占用"
published: 2026-12-07
description: "一款名为 ZeroHook 的新免费 PowerShell 实用工具声称可在游戏场景下显著降低 Windows 系统的 CPU 和 RAM 资源占用。该工具旨在防止不必要的后台应用"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

一款名为 ZeroHook 的新免费 PowerShell 实用工具声称可在游戏场景下显著降低 Windows 系统的 CPU 和 RAM 资源占用。该工具旨在防止不必要的后台应用、覆盖层组件、遥测数据和厂商软件消耗系统资源。

![](https://cdn.neowin.com/news/images/uploaded/2023/03/1679491971_windows_10_windows_11_full.jpg)

### **阻止第三方覆盖层注入**

ZeroHook 的核心功能之一是能够阻止第三方覆盖层 DLL 和 Vulkan 层注入游戏中运行。这包括与 Steam、Discord、Nvidia、AMD、Epic Games、OBS 等多个平台相关联的组件。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796573346_zerohook_preview.webp)

### **禁用后台服务与进程**

该工具可以从超过 40 个软件供应商中禁用不必要的后台服务、启动应用、计划任务和其他进程。它还能禁用 Xbox Game Bar 的游戏录制功能、Windows 小组件与新闻流、Phone Link 与跨设备恢复、Windows 搜索的网络云结果、Delivery Optimization 的对等共享以及遥测诊断数据。

### **AI 功能控制**

ZeroHook 能够阻止 Microsoft Copilot 及其他 Windows AI 功能运行或下载内容，包括 Recall、Click to Do 以及设置、Paint 和 Notepad 中的 AI 集成模块。

### **宣称的性能收益**

开发者表示，在配备 16GB 至 64GB 内存的系统上，这些更改可释放 1GB 至 5GB 的 RAM。根据自行测试数据，一台搭载 Ryzen 7 9800X3D 和 64GB 内存并运行 Windows 11 的系统，内存使用量降低了 **6.2GB**，降幅达 **55.9%**，后台进程减少了 **112 个**。另一台 16GB 笔记本电脑报告内存使用量减少了 **2.4GB**。游戏基准测试显示，平均帧率最高可提升 **8.3%**，1% 最低值提升 **8.2%**，0.1% 最低值提升 **15.6%**。

### **使用说明与注意事项**

可通过项目 GitHub Releases 页面下载便携版可执行文件或使用的 PowerShell 脚本进行操作，需要管理员权限应用更改。工具提供单独恢复已阻止组件的功能，以及通过 Restore Everything 选项撤销所有更改。最新版本 **1.2.6** 增加了对 Medal.tv 覆盖层的阻挡支持，并扩展了 Discord、Asus Aura、AOC G-Menu 等的自动阻挡重应用。

作为此类工具，禁用某些后台应用可能会影响依赖的功能。浏览器或应用更新器被禁用后可能需要手动安装更新。另外该应用目前被多种杀毒软件标记为恶意程序，极可能是误报，Malwarebytes 已将其白名单化。

via [Neowin](https://www.neowin.net/news/this-new-windows-11-powershell-app-claims-serious-cpu--ram-savings-especially-when-gaming/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html) | [添加评论](https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html#comments)

[ZeroHook 新开源 PowerShell 工具声称可显著降低 Windows 11 功耗与内存占用](https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/zerohook-powershell-tool-windows-11-cpu-ram-savings.html)
