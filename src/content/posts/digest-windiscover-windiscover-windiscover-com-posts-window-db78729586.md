---
title: "Windows 11 仍隐藏 Windows 10 安装界面 可通过配置恢复"
published: 2026-12-20
description: "研究发现 Windows 11 的实验性预览版本中仍保留着 Windows 10 时代的安装界面组件。用户通过修改特定配置文件即可恢复该旧版安装界面。 隐藏界面的来源与背景 Win"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

研究发现 Windows 11 的实验性预览版本中仍保留着 Windows 10 时代的安装界面组件。用户通过修改特定配置文件即可恢复该旧版安装界面。

![](https://cdn.neowin.com/news/images/uploaded/2026/03/1774625931_rjnqal9wombg1_full.webp)

### **隐藏界面的来源与背景**

Windows 11 实验性预览版（Future Platforms）中保留了早期 Windows 10 版本的安装界面元素。这一界面自 2015 年春天首次亮相以来，长期未被系统更新所修改。

### **启用旧版安装界面的方法**

用户需要在 C:\$WINDOWS.~BT\sources\SetupPlatform.ini 文件中将 ProgressUXType 值设置为 **0**。该配置应在安装的第二阶段开始之前进行修改，即可恢复早期的 Windows 10 风格安装屏幕。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1797771447_old_windows_10_setup_black_bg_in_win_11_exp_builds_xeno_x_story.webp)

### **安装流程与环境变量**

设置过程中涉及的 $WINDOWS.~BT 目录为临时文件夹，用于存储升级或安装阶段的日志文件。安装过程分为多个阶段，包括 Downlevel 阶段、SafeOS 阶段以及 Out of Box Experience 阶段。其中 Panther 文件夹专门用于存储所有安装与设置相关的日志。

### **微软官方态度**

微软尚未正式文档化 ProgressUXType 配置参数的说明，也未表示有意重新引入旧版界面。此发现来自 Windows 爱好者社区的技术挖掘，表明在现代化安装体验的演进过程中，部分旧组件仍隐藏在系统底层。

via [Neowin](https://www.neowin.net/news/windows-11-27h2-might-still-let-you-unlock-a-hidden-windows-10-install-artefact/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html) | [添加评论](https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html#comments)

[Windows 11 仍隐藏 Windows 10 安装界面 可通过配置恢复](https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-hidden-windows-10-setup-ui.html)
