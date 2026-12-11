---
title: "ExamSoft 因微软 .NET 安全漏洞导致服务中断"
published: 2026-12-11
description: "教育数字化考试平台 ExamSoft 于 12 月 9 日遭遇重大服务中断，受影响的包括企业门户与旧版门户，用户无法正常访问网站及下载考试文件。此事件系微软宣布.NET 框架存在广"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

教育数字化考试平台 ExamSoft 于 12 月 9 日遭遇重大服务中断，受影响的包括企业门户与旧版门户，用户无法正常访问网站及下载考试文件。此事件系微软宣布.NET 框架存在广泛性漏洞所致。

![](https://cdn.neowin.com/news/images/uploaded/2025/09/1758082776_microsoft_logo_neowin_1_full.webp)

### **服务中断范围**

ExamSoft 官方状态页面显示，自 12 月 9 日凌晨起，其 Enterprise 与 Legacy 门户均无法访问。受影响的包括 Examplify 文件的下载与上传功能，学生无法导入答题文件，管理员亦无法登录后台系统。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796937831_examsoft_outage_dec_26.webp)

### **中断原因与关联漏洞**

该公司确认系统在微软公布安全漏洞公告后主动下线进行安全维护。该漏洞为 [NemesIIS](https://www.neowin.net/news/microsoft-outs-kb5137299-kb5137282-to-patch-cve-2026-142748-aspnet-remote-code-flaw/)（关联 CVE-2026-142748），此前正被攻击利用。微软已推出紧急修复补丁 KB5137299 与 KB5137282，并针对 IIS 漏洞 CVE-2026-105519 发布 Windows 11 更新说明。

### **考生受影响情况**

已完成下载的考生仍可离线参加部分考试，但依赖 ExamID、ExamMonitor、Ping-and-Release 等功能的服务可能无法使用。纽约州律师资格考试委员会表示，已注册 2026 年 12 月考试的候选人将在服务恢复后收到更新的截止日期通知。

### **当前进展与恢复时间**

截至发稿，ExamSoft 工程团队仍在进行服务恢复工作，暂未公布具体上线时间表。公司表示正协同外部网络安全专家调查未经授权的活动，并将适时提供后续信息。

via [Neowin](https://www.neowin.net/news/examsoft-cites-microsoft-net-flaw-for-outage-making-it-impossible-for-students-to-download/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html) | [添加评论](https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html#comments)

[ExamSoft 因微软 .NET 安全漏洞导致服务中断](https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/examsoft-microsoft-net-vulnerability-outage.html)
