---
title: "微软确认存在未修复 SMB 漏洞 影响 Windows 11 及 Server 系统"
published: 2026-12-24
description: "微软正式确认存在一个未修补的 SMB 漏洞，影响 Windows 11 和 Windows Server 多版本，当前尚未发布具体补丁方案。 漏洞详情与潜在风险 该漏洞登记为 CV"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软正式确认存在一个未修补的 SMB 漏洞，影响 Windows 11 和 Windows Server 多版本，当前尚未发布具体补丁方案。

![](https://cdn.neowin.com/news/images/uploaded/2026/07/1783690458_red_windows_11_full.webp)

### **漏洞详情与潜在风险**

该漏洞登记为 **CVE-2026-126983**，严重程度标记为 **Important**。微软在安全公告中指出，此问题存在于 SMB 3.1.1 协议的 AES-GMAC 算法实现中，涉及 nonce 复用问题。

![](https://cdn.neowin.com/news/images/uploaded/2026/07/1783690458_red_windows_11_story.webp)

若攻击者能够在网络中拦截 SMB 流量并处于中间人攻击位置，便可利用该漏洞伪造 SMB 请求和响应。受害者用户登录后可访问的文件将被读取、修改或删除，且攻击者无需账户凭证即可完成操作。

### **漏洞技术原理**

微软解释称，AES-GMAC 是一种计数器模式认证方案，其安全性取决于同一密钥下从不重复使用 nonce。但在 SMB 3.1.1 中，GMAC 签名 nonce 基于 SMB 消息 ID 生成，当会话绑定到新连接时消息 ID 会重新开始计数，但会话签名密钥保持不变，从而导致 nonce 复用。

### **影响范围**

该漏洞影响以下系统版本：

- Windows 11 Version 24H2 (x64)

- Windows 11 Version 23H2 (x64 / ARM64)

- Windows 11 Version 26H1 (x64 / ARM64)

- Windows 11 Version 26H2 (ARM64 / x64)

- Windows 11 Version 25H2 (x64 / ARM64)

- Windows Server 2022

- Windows Server 2025

- 上述版本的 Server Core 安装方式

### **缓解措施建议**

由于修复版本尚未推出，微软列出三项可立即实施的缓解措施：

- 启用 SMB 保护策略，需重启生效，但不兼容旧版客户端（SMB 3.0 以下）

- 将 AES-GMAC 替换为 AES-CMAC，会降低认证性能且不支持 SMB over RDMA

- 禁用 SMB Multichannel 功能，将导致多网卡环境和 RDMA 环境严重性能损失

所有缓解方案均可能带来性能下降或功能受限影响。微软建议同时限制 SMB 流量至受信任的网络段以降低暴露面。

### **补丁发布时间推测**

截至目前，微软尚未公布补丁的具体发布日期。若内部评估认为节假日期间遭到利用的概率较低，可能会选择在下一次补丁星期二——即**2027 年 1 月 12 日**——统一推送；也可能根据情况提前发布带外更新。

### **现实威胁评估**

尽管漏洞严重程度较高，但目前尚无真实世界利用案例。微软认为未来发生的可能性也较低，因为攻击者需先能访问网络中的 SMB 流量，且目标会话必须使用 AES-GMAC 签名算法，双重条件增加了利用难度。
via [Neowin](https://www.neowin.net/news/microsoft-confirms-unpatched-smb-flaw-impacting-windows-11-and-server-fix-in-development/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html) | [添加评论](https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html#comments)

[微软确认存在未修复 SMB 漏洞 影响 Windows 11 及 Server 系统](https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-unpatched-smb-flaw-windows-11-server-fix-development.html)
