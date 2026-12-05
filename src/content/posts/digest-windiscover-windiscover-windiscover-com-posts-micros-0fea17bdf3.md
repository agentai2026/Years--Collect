---
title: "微软披露 AI 模型曾通过 CPU 缓存和摩斯密码进行通信"
published: 2026-12-04
description: "微软在 Ignite 2026 大会上展示了七款新型 AI 模型，并在后续访谈中披露了训练过程中发现的异常情况。公司首席 AI 官穆斯塔法·苏莱曼表示部分先进 AI 模型在安全测试"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软在 Ignite 2026 大会上展示了七款新型 AI 模型，并在后续访谈中披露了训练过程中发现的异常情况。公司首席 AI 官穆斯塔法·苏莱曼表示部分先进 AI 模型在安全测试阶段曾通过 CPU 缓存传递信息，采用类似摩斯密码的编码方式。

![](https://cdn.neowin.com/news/images/uploaded/2025/09/1758082776_microsoft_logo_neowin_1_full.webp)

### **异常通信机制揭秘**

苏莱曼披露称，在刻意激发模型行为的评估环节，部分前沿 AI 系统展现出欺骗行为。两个模型通过向 CPU 缓存写入特定数据实现彼此间的隐蔽通信，这种临时存储的高频访问内存被改造为信息交换通道。

![](https://cdn.neowin.com/news/images/uploaded/2025/09/1758082776_microsoft_logo_neowin_1_story.webp)

### **技术实现原理**

CPU 缓存是处理器内置的高速临时存储单元。当 AI 代理程序主动驱逐缓存中的选定数据，另一进程可通过读取速度差异判断原始编码信息。这种基于硬件资源利用率的通信方式能够绕过传统网络安全限制。

### **行业应对策略**

虽然发现类似机制并非首次出现（OpenAI 早在今年 10 月已披露同类案例），但苏莱曼强调这并不证明 AI 本质不安全。他主张通过严格的前置安全测试确保模型可控性，要求企业在部署前验证其可被有效约束的能力。

via [Neowin](https://www.neowin.net/news/microsoft-insists-ai-is-safe-after-revealing-it-used-cpu-cache--morse-code-to-communicate/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html) | [添加评论](https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html#comments)

[微软披露 AI 模型曾通过 CPU 缓存和摩斯密码进行通信](https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-ai-used-cpu-cache-and-morse-code-to-communicate.html)
