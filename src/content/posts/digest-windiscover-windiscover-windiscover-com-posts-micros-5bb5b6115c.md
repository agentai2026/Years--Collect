---
title: "微软发布补丁修复ASP.NET CVSS 9.8分级远程代码执行漏洞"
published: 2026-12-09
description: "微软通过KB5137299和KB5137282更新补丁修复了ASP.NET框架中的远程代码执行漏洞CVE-2026-142748，该漏洞CVSS评分高达9.8分。 漏洞影响范围 此"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软通过KB5137299和KB5137282更新补丁修复了ASP.NET框架中的远程代码执行漏洞CVE-2026-142748，该漏洞CVSS评分高达**9.8**分。

![](https://cdn.neowin.com/news/images/uploaded/2024/03/1711570117_1605027417_microsoft_net_full.jpg)

### **漏洞影响范围**

此漏洞存在于ASP.NET动态编译管道中，攻击者可通过特制HTTP请求URL注入恶意代码。受影响系统包括运行Classic ASP.NET应用的Windows Server服务器及Windows 11/10设备，其中Windows Server版本**24H2**与Windows 11版本**24H2**、**25H2**均需提供相应更新。

![](https://cdn.neowin.com/news/images/uploaded/2024/03/1711570117_1605027417_microsoft_net.jpg)

### **更新覆盖范围**

KB5137299针对Windows 11版本**26H2**（涵盖.NET Framework **3.5**与**4.8.1**），KB5137282则覆盖Windows 11版本**24H2**、**25H2**及Windows Server版本**24H2**。微软明确说明.NET 5及更高版本、.NET Core不受此漏洞影响。

### **临时缓解方案**

在补丁部署前，建议通过配置Azure WAF规则拦截已知攻击模式。密歇根大学安全团队指出，即使使用默认IIS配置的System.Web应用也可能存在风险，需立即重启受影响服务器。

via [Neowin](https://www.neowin.net/news/microsoft-outs-kb5137299-kb5137282-to-patch-cve-2026-142748-aspnet-remote-code-flaw/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html) | [添加评论](https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html#comments)

[微软发布补丁修复ASP.NET CVSS 9.8分级远程代码执行漏洞](https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-cve-2026-142748-aspnet-rce-patch.html)
