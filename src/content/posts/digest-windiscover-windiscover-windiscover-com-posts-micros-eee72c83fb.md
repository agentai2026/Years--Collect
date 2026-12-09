---
title: "微软警告针对加密货币用户的ClickFix网络攻击"
published: 2026-12-09
description: "微软威胁情报团队披露针对加密货币用户的ClickFix网络攻击新手法，攻击者结合虚假验证码与AI代理工具窃取敏感数据。 攻击手法与技术细节 攻击者通过虚假验证码界面诱导用户将 Po"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软威胁情报团队披露针对加密货币用户的ClickFix网络攻击新手法，攻击者结合虚假验证码与AI代理工具窃取敏感数据。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796806756_captcha_full.webp)

### **攻击手法与技术细节**

攻击者通过虚假验证码界面诱导用户将 **PowerShell** 命令粘贴至运行对话框，下载恶意程序后安装伪装成PDF查看器的浏览器扩展。该扩展会启动脚本向 **OpenCode AI 代理** 注入指令，最终执行本地驱动器操作窃取数据。

### **防御策略要点**

- 拒绝任何验证码要求的运行对话框或终端命令输入

- 管理员需通过 **App Control for Windows** 或 **AppLocker** 限制未授权脚本执行

- 集中管理浏览器扩展，仅允许经过审批的扩展

- 将AI代理视为可执行程序进行管理，启用 **Microsoft Defender** SmartScreen功能

- 强化邮件端点防护，必要时禁用Win+R组合键运行对话框

### **系统清理建议**

彻底清除访问权限需删除恶意扩展、AI任务运行器及计划任务，同时评估浏览器会话或凭证是否已泄露。
via [Neowin](https://www.neowin.net/news/microsoft-warns-of-clickfix-campaign-targeting-cryptocurrency-users/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html) | [添加评论](https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html#comments)

[微软警告针对加密货币用户的ClickFix网络攻击](https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-warns-of-clickfix-campaign-targeting-crypto-users.html)
