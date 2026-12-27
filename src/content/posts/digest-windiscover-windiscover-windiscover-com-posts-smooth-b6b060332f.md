---
title: "Smooth：一款体积仅 3.4 MB 的 Windows 11 替代任务栏获开发者好评"
published: 2026-12-27
description: "第三方开发者推出了一款名为 Smooth 的 Windows 11 替代任务栏应用，采用 Rust 语言编写，以不足 3.4 MB 的体积实现比原生任务栏更轻量流畅的体验。 该应用"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

第三方开发者推出了一款名为 Smooth 的 Windows 11 替代任务栏应用，采用 Rust 语言编写，以不足 3.4 MB 的体积实现比原生任务栏更轻量流畅的体验。

该应用通过浮岛式 UI 设计和透明效果提供了更为现代的外观，已在 GitHub 上获得不少关注。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798305811_smooth_taskbar_dark_full.webp)

### **核心设计理念**

Smooth 采用浮岛式半透明 UI 设计，由多个可自由排列的信息区块组成。项目完全使用 Rust 语言编写，调用 Windows Compositor 进行渲染，不依赖 Web 浏览器引擎或后台服务。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798305811_smooth_taskbar_dark.webp)

### **性能表现数据**

根据开发者测试数据，应用在启动后 **120–150 ms** 内即可显示任务栏界面。在单台 **1080p** 显示器环境下，内存占用约为 **25 MB**，Start 菜单加载完成后上升至约 **36 MB**。空闲状态下单核 CPU 占用维持在 **0.4 至 0.9%**。

在多屏场景下，三显示器连接时内存占用仅为 **37 MB**。用户界面会在事件间隔进入休眠状态，交由系统 Compositor 处理动画帧率，减少持续 CPU 消耗。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798305823_smooth_taskbar_light.webp)

### **功能特性详解**

Smooth 支持实时窗口预览、拖拽切换窗口位置甚至跨显示器移动。中央胶囊形元素可展开为主页面板，显示正在播放的音乐、通知、计时器、日历事件等信息。内置剪贴板管理器通过 **Win+V** 快捷键访问，同时支持截图管理、待办事项和媒体控制功能。

用户可通过拖拽方式重新排列各个信息元素，图标悬停时会放大显示。

### **版本更新记录**

最新版本 Smooth **0.5.0** 新增将通知区域图标固定到任务栏的功能、支持仅显示特定显示器上的活动应用窗口、允许在不移动任务栏图标的情况下打开浮动面板。

此次更新还提升了索引驱动器的文件搜索能力，优化了通知处理和游戏兼容性。修复了固定配置文件、Alt+Tab 切换以及通知区域菜单的相关问题。

感兴趣的用户可使用 **–try** 参数尝试与原生日标任务栏对比，建议先在虚拟机环境中测试。应用可从 GitHub 仓库获取：[fursonek/smooth](https://github.com/fursonek/smooth)。

via [Neowin](https://www.neowin.net/news/smooth-unofficial-taskbar-winning-windows-11-fans-over-at-a-fraction-of-the-size/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html) | [添加评论](https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html#comments)

[Smooth：一款体积仅 3.4 MB 的 Windows 11 替代任务栏获开发者好评](https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/smooth-windows-11-taskbar-alternative.html)
