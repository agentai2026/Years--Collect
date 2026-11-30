---
title: "WSA-Next工具亮相 Windows 11 26H2可安装Android 15子系统"
published: 2026-11-29
description: "第三方开发者推出的WSA-Next工具正在为Windows 11 26H2用户提供非官方Android应用支持方案。该工具基于Android 15 AOSP构建，通过简化安装流程实"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/wsa-next-windows-11-android-support.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/wsa-next-windows-11-android-support.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

第三方开发者推出的WSA-Next工具正在为Windows 11 26H2用户提供非官方Android应用支持方案。该工具基于Android 15 AOSP构建，通过简化安装流程实现系统级集成。

![](https://cdn.neowin.com/news/images/uploaded/2023/06/1685822789_windows_11_android_full.jpg)

### **技术架构特性**

WSA-Next采用Hyper-V虚拟化技术并替换原生Android组件，搭载Linux **6.18.64.1 LTS**内核。新增Google Play服务支持、蓝牙低功耗设备通信协议，以及通过PC调制解调器实现的SIM卡功能（预览版）。

![](https://cdn.neowin.com/news/images/uploaded/2026/11/1795952904_wsa-next.webp)

### **核心功能突破**

通过Ndk Translation层实现ARM64应用向x86环境的二进制转换，首次支持仅ARM架构的应用运行。Windows Hello生物识别认证集成使验证流程更便捷，无需依赖Magisk即可获取Root权限。

### **安装机制革新**

采用MSI安装包或便携ZIP模式，用户点击一次即可完成组件下载与子系统配置。项目主页提供下载通道，GitHub仓库持续接收测试版本更新。

### **生态兼容性说明**

不同于长期存在的WSABuilds预打包方案，WSA-Next专注于底层系统现代化升级。需注意Windows 11 2025年6月后版本存在已知崩溃问题，建议优先在虚拟机环境测试。

via [Neowin](https://www.neowin.net/news/unofficial-android-support-comes-to-windows-11-26h2-with-a-new-one-click-install-tool/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/wsa-next-windows-11-android-support.html) | [添加评论](https://windiscover.com/posts/wsa-next-windows-11-android-support.html#comments)

[WSA-Next工具亮相 Windows 11 26H2可安装Android 15子系统](https://windiscover.com/posts/wsa-next-windows-11-android-support.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/wsa-next-windows-11-android-support.html)
