---
title: "Hiren’s BootCD PE 2.0.0 发布 全面重构支持无TPM设备运行"
published: 2026-12-12
description: "第三方应急工具 Hiren’s BootCD PE 已更新至 2.0.0 版本，此次重大升级基于新版 Windows 11 PE 构建，支持在未满足硬件要求的设备上运行"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

第三方应急工具 Hiren’s BootCD PE 已更新至 2.0.0 版本，此次重大升级基于新版 Windows 11 PE 构建，支持在未满足硬件要求的设备上运行。新版本实现了界面完全重构，并增强了硬件兼容性。

![](https://cdn.neowin.com/news/images/uploaded/2025/10/1760285009_windows_11_promo_2_full.webp)

### **系统架构与界面革新**

新版本以 Windows 11 23H2 (build **22621.7711**) 为基础重建环境，不再沿用旧版 WinPE 内核。操作界面新增任务栏、传统开始菜单、文件资源管理器与控制面板，模拟原生 Windows 安装体验。系统可自动识别区域设置、键盘布局及显示分辨率参数。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1797018632_hirens_bootcd_pe_boot_menu_story.webp)

### **硬件兼容性与驱动扩展**

驱动程序库得到显著扩充，涵盖 NVMe、RAID 及 Intel RST 存储配置支持。新增 Driver Backup 功能可将现有系统的驱动程序备份至 CustomDrivers 文件夹。虽然基于 64 位架构，但 TPM 2.0、Secure Boot 及处理器认证要求均被绕过，允许在部分非合规设备运行。

### **实用工具箱整合**

集成 Everything 文件搜索、Dism++ 系统维护、CrystalDiskMark 磁盘性能测试、HeavyLoad 压力测试、BlueScreenView 崩溃转储分析及 DriverStore Explorer 驱动管理工具。RustDesk 远程访问、MPC-HC 媒体播放及 ImDisk RAM 盘功能同步加入。

### **Sysinternals 工具组独立化**

Process Explorer、Process Monitor、Autoruns、TCPView 与 RAMMap 等 Sysinternals 工具单独列出。新增 BitLocker 解锁、硬件报告、显示器检测、内存诊断与 Memtest86+ 工具，覆盖从硬件检测到故障排查的全流程需求。

### **历史沿革与技术取舍**

此前最后一次重大更新发布于 2018 年 6 月，期间历经数次渐进式改进。开发者选择维持 Windows 11 23H2 基础版本，因更高版本中 File Explorer 依赖组件在 PE 环境存在缺失问题。后续计划将随 PE 环境兼容性改善逐步升级。

via [Neowin](https://www.neowin.net/news/admin-favorite-windows-11-pe-tool-gets-major-version-upgrade-works-on-unsupported-pcs/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html) | [添加评论](https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html#comments)

[Hiren’s BootCD PE 2.0.0 发布 全面重构支持无TPM设备运行](https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/hirens-bootcd-pe-2-0-release-supports-untpm-pcs.html)
