---
title: "微软应用商店发现伪装2FA与AI应用的恶意软件"
published: 2026-12-02
description: "微软应用商店近期被发现上架多个伪装成双因素认证工具和AI图像处理器的恶意应用。这些应用在2023年9月至11月间被下载次数达数百次，最终由Palo Alto Networks的Un"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软应用商店近期被发现上架多个伪装成双因素认证工具和AI图像处理器的恶意应用。这些应用在2023年9月至11月间被下载次数达数百次，最终由Palo Alto Networks的Unit 42团队识别并报告删除。

![](https://cdn.neowin.com/news/images/uploaded/2023/07/1690274856_microsoft_store_full.jpg)

### **恶意应用特征列表**

研究人员共确认四个恶意应用程序：

- **2FA Code Engine** – 伪造的双因素认证工具

- **Ascalora** – 本地AI图像增强器

- **Velora Auth** – 伪装认证应用

- **Vespera Auth** – 同类型假冒认证程序

![](https://cdn.neowin.com/news/images/uploaded/2023/07/1690274856_microsoft_store_story.jpg)

### **传播机制与规避技术**

攻击者通过SEO毒化和恶意广告投放提升应用搜索排名。所有恶意安装包均通过数字签名验证以绕过基础安全防护。Win32架构的首批应用在遭下架后，后续版本改用Electron框架配合`runFullTrust`技术执行恶意代码。

### **恶意行为分析**

植入的应用可采集设备指纹信息，当检测到用户触发验证码时即连接攻击者命令控制服务器。系统若启用Windows Defender则强制获取管理员权限排除C盘扫描，第三方杀毒软件存在时会立即终止运行。PowerShell脚本支持从GitHub或C2服务器加载附加载荷。

### **安全防护建议**

已安装涉事应用的用户应立即修改关联账户密码，优先选用Google Authenticator或微软官方Authenticator替代。常规用户应建立应用安装前的审核习惯：查看发布者资质、阅读用户评价、审查异常权限申请。

via [Neowin](https://www.neowin.net/news/fake-two-factor-authentication-ai-apps-on-microsoft-store-hid-malware/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html) | [添加评论](https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html#comments)

[微软应用商店发现伪装2FA与AI应用的恶意软件](https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/microsoft-store-fake-2fa-ai-apps-malware.html)
