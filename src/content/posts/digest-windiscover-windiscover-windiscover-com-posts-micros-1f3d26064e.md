---
title: "微软 IIS 漏洞 NemesIIS 遭大规模利用攻击"
published: 2026-12-11
description: "微软 IIS 服务器面临名为 NemesIIS 的安全漏洞威胁，已被观察到超过 62.5 万次攻击尝试。该漏洞（CVE-2026-142748）可导致未授权代码执行，目前已引发广泛"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软 IIS 服务器面临名为 NemesIIS 的安全漏洞威胁，已被观察到超过 62.5 万次攻击尝试。该漏洞（CVE-2026-142748）可导致未授权代码执行，目前已引发广泛关注。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796982699_iis_full.webp)

### **漏洞利用机制与影响**

 攻击者可通过单一构造的 HTTP 请求，结合路径处理缺陷与动态编译管道的代码注入实现攻击。微软已发布补丁 KB5137299 和 KB5137282 修复此问题，并为相关漏洞 CVE-2026-105519 提供紧急更新。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796982699_iis_story.webp)

### **全球攻击数据统计**

 Check Point Research 在 30 小时内监测到 625,000 次攻击尝试，影响全球 11% 的组织。其中美国占比达 26.7%，中国台湾地区、英国、德国和比利时为次要目标区域。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796982371_nemesiis-graph1-768x422.webp)

### **Payload 攻击行为分析**

 攻击载荷包括系统信息收集、临时文件检测、ASPX Web Shell 部署等操作。针对亚太政府网站的攻击中发现了 Base64 解码后的 ASPX 文件写入行为。

### **应急响应建议**

 安全团队应优先安装官方补丁并监控异常网络请求。攻击者利用 AI 技术加速攻击流程，需保持系统更新时效性。

via [Neowin](https://www.neowin.net/news/microsoft-iis-flaw-nemesiis-draws-widespread-exploitation-attempts/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html) | [添加评论](https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html#comments)

[微软 IIS 漏洞 NemesIIS 遭大规模利用攻击](https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-iis-flaw-nemesiis-exploitation-attempts.html)
