---
title: "微软终于修复了导致 Office 用户频繁被登出的严重 Bug"
published: 2026-12-24
description: "微软官方已确认并修复了长期困扰用户的 Office 应用自动登出问题。该故障源于多组件并发登录时的缓存冲突，目前可通过升级至最新版本彻底解决。 故障现象与影响范围 近期大量用户在重"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-fixes-office-login-bug.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-fixes-office-login-bug.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软官方已确认并修复了长期困扰用户的 Office 应用自动登出问题。该故障源于多组件并发登录时的缓存冲突，目前可通过升级至最新版本彻底解决。

![](https://cdn.neowin.com/news/images/uploaded/2024/09/1725630908_office_logo_full.jpg)

### **故障现象与影响范围**

近期大量用户在重启设备后遭遇强制登出问题。每次启动 Office 应用时均需重新认证账号，严重影响日常工作流程。部分用户反馈甚至出现账户信息异常消失的情况。

### **根因分析与技术细节**

微软调查发现，Office 套件内部组件与 OneDrive、Teams 等产品的登录进程存在同步冲突。当多应用同时保存凭证时，单个应用的变更会覆盖其他组件的有效数据，导致认证状态丢失。

![](https://cdn.neowin.com/news/images/uploaded/2024/09/1725630908_office_logo.jpg)

### **修复方案与版本指引**

最新补丁已集成至以下版本中（手动更新需求明确标注）：

- 2611 (Build **16.0.20625.20254**)

- 2610 (Build **16.0.20527.20296**) – 需手动更新

- 2609 (Build **16.0.20430.20348**) – 需手动更新

- 2608 (Build **16.0.20326.20498**)

- 2602 (Build **16.0.19725.20812**)

- 2508 (Build **16.0.19127.21032**)

- Office Perpetual VL 2024 (Build **16.0.17932.21236**)

安装更新后可能需额外一次手动登录以完成状态恢复，后续将不再重复触发认证要求。

via [Neowin](https://www.neowin.net/news/microsoft-finally-fixes-annoying-office-bug-that-kept-logging-users-out/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-fixes-office-login-bug.html) | [添加评论](https://windiscover.com/posts/microsoft-fixes-office-login-bug.html#comments)

[微软终于修复了导致 Office 用户频繁被登出的严重 Bug](https://windiscover.com/posts/microsoft-fixes-office-login-bug.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-fixes-office-login-bug.html)
