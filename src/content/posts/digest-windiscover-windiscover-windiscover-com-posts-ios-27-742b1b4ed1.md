---
title: "iOS 27存在漏洞允许网站绕过Microsoft Defender保护"
published: 2026-12-23
description: "Microsoft向客户发出安全通告，指出iOS 27系统的Connectivity Assist功能存在漏洞，可能导致Microsoft Defender for Endpoin"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

Microsoft向客户发出安全通告，指出iOS 27系统的Connectivity Assist功能存在漏洞，可能导致Microsoft Defender for Endpoint的网络保护机制失效。该漏洞允许被限制的网站绕过安全策略进行访问。

![](https://cdn.neowin.com/news/images/uploaded/2025/03/1741006028_m_full.jpg)

### **漏洞原理分析**

Microsoft消息中心发布的安全公告显示，当启用Connectivity Assist功能时，iOS 27会将弱Wi-Fi信号自动切换至蜂窝网络。该特性导致Web Protection能力无法正确拦截受限网站流量，绕过原本的安全策略限制。

### **企业安全风险**

对于依赖Microsoft 365基础架构的组织而言，此漏洞可能造成严重安全隐患。终端用户可利用该机制访问本应被封锁的恶意站点，增加钓鱼攻击与诈骗风险，威胁企业网络安全防护体系的有效性。

### **临时解决方案**

Microsoft建议IT管理员通过以下操作规避风险：进入设备设置页面关闭Wi-Fi选项中的Connectivity Assist开关，并逐个断开网络连接时分别禁用该功能。目前该问题属于Apple端实现缺陷，Microsoft官方暂未提供服务端修复方案。

### **厂商响应状态**

Apple已确认收到漏洞报告并表示正在修复。由于具体补丁发布时间尚未公布，现有安全警告将持续有效。Microsoft强调其365基础设施不存在技术缺陷，后续将配合操作系统厂商推进根本性解决方案。

via [Neowin](https://www.neowin.net/news/microsoft-ios-27-bug-lets-websites-slip-past-defender-blocks/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html) | [添加评论](https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html#comments)

[iOS 27存在漏洞允许网站绕过Microsoft Defender保护](https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/ios-27-bypasses-microsoft-defender-web-protection.html)
