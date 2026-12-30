---
title: "非官方 WinDroid 项目可在 Android 设备上运行 Windows 10 Mobile"
published: 2026-12-30
description: "第三方开发者推出 WinDroid 项目，成功在 Android 设备上原生运行未修改版 Windows 10 Mobile ARM64 版本。该应用深度利用修改版 PocketN"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

第三方开发者推出 WinDroid 项目，成功在 Android 设备上原生运行未修改版 Windows 10 Mobile ARM64 版本。该应用深度利用修改版 PocketNT 用户模式 NT 内核，已集成桌面瓦片系统、触摸键盘及预装应用等功能。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798571282_2fc2e272-0b5e-4345-8b7e-7144bf17e78d_full.webp)

### **技术架构与实现原理**

WinDroid 的核心在于替换操作系统内核。由于 Windows 10 Mobile 与 Android 均共享 ARM64 架构，主要工作量集中在内核层的移植。每个 Windows 进程对应应用沙盒内的 Linux 进程，两者共享的内核状态存储于共享内存中。Windows 代码中的 svc 系统调用会触发信号，由同一进程内的内核响应，调用编号从 Windows 自身 DLL 读取。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1798570991_windows_10_mobile_live_tiles_story.webp)

### **启动界面与功能特性**

首次发布于 GitHub 的项目已具备相当程度的功能完整性。包括可运行的桌面瓦片系统、触摸键盘界面、预装应用以及图形支持。用户在文件管理器中能够运行自己的.appx 应用程序，前提是先启用开发者模式。状态栏、导航栏和开始菜单由 dwm.exe 负责渲染，按原样运行。

### **已知限制与用途说明**

多个关键功能存在缺失或不可用。无法通过 Microsoft 服务登录账户、下载新应用或同步至 OneDrive，相关服务已退役。开发者明确表示，电话、短信、蓝牙和 NFC 服务的实现并非该项目目标。这属于供学习研究使用的实验性项目，不太可能成为主流驾驶设备。

### **运行要求与安装流程**

Android 手机需运行至少 **Android 12** 系统，拥有 **4 至 5 GB** 可用存储空间，并在开发者模式下禁用子进程限制。用户从 GitHub 下载 APK 后按引导指令操作，将自动下载 Windows 10 Mobile 镜像完成安装。

### **安全与风险提示**

Windows 10 Mobile 停止支持已数年，不建议将该项目用于任何敏感活动或授予访问个人机密数据的权限。由于这是不涉及 Google 或 Microsoft 的第三方实现，安装与使用风险需自行承担。

via [Windows Central](https://www.windowscentral.com/hardware/windows-phone/windows-phone-is-back-from-the-dead-and-you-can-now-run-it-directly-on-your-android-phone)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html) | [添加评论](https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html#comments)

[非官方 WinDroid 项目可在 Android 设备上运行 Windows 10 Mobile](https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/win-droid-windows-10-mobile-android-port-project.html)
