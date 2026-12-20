---
title: "微软确认 Windows 11 27H2 将改进驱动程序认证机制"
published: 2026-12-19
description: "微软宣布将对 Windows 驱动程序认证体系实施重大变更，限制零售设备使用 attestation signing 签名方式。该政策调整要求自 2027 年下半年起，所有面向零售"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软宣布将对 Windows 驱动程序认证体系实施重大变更，限制零售设备使用 attestation signing 签名方式。该政策调整要求自 2027 年下半年起，所有面向零售渠道发布的驱动程序必须通过 HLK 测试并获得 WHCP 认证。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796199762_windows-fy27-cons-c2-wallpaper-coreessential_full.webp)

### **认证策略调整背景**

此次政策调整源于近期发现的安全隐患。上月曾有报道称微软通过 Windows Update 分发过包含 WinRing0 组件的旧版英特尔驱动程序，该组件存在已知安全漏洞。尽管此驱动包拥有有效的 WHCP 签名，仍未能满足完整性校验要求。

此举与微软正在推行的 Driver Quality Initiative 计划形成呼应。该计划旨在提升 Windows 驱动程序的安全性、可靠性及整体质量，此前已推出更严格的签名要求和恢复机制优化。

### **新认证规则核心要点**

自 2027 年下半日起，所有零售 Windows 设备所需驱动程序必须完成 HLK 测试并获得 WHCP 认证。attestation signing 仅用于开发者测试阶段，允许通过 Windows Insider Program 等官方渠道进行大规模验证。

非即插即用驱动程序（包括杀毒软件、存储过滤器等）将在 2028 年上半年前完成认证迁移。现有已安装驱动不受影响，变更仅适用于新提交的认证申请。

### **实施时间表与过渡方案**

OEM 厂商需在 2027 年前识别设备镜像中的 attestation signed 驱动，并与软硬件合作伙伴协作完成合规改造。微软表示尚未确定零售端具体实施策略，但承诺在正式变更前公布详细说明。

Windows 11 27H2 可能成为首批应用部分新规的版本，不过最终部署方式仍待明确。当前所有变更均通过功能更新逐步推进，而非强制升级。

via [Neowin](https://www.neowin.net/news/microsoft-confirms-windows-11-27h2-could-bring-a-much-needed-improvement-to-drivers/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html) | [添加评论](https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html#comments)

[微软确认 Windows 11 27H2 将改进驱动程序认证机制](https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-27h2-driver-certification-improvement.html)
