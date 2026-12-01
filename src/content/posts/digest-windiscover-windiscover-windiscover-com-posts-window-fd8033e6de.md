---
title: "Windows 11 自动登录配置指南：无需密码即可进入系统"
published: 2026-12-01
description: "Windows 11 支持通过系统工具实现账户自动登录，绕过登录界面直接启动。该功能可通过 netplwiz 设置工具或注册表修改完成配置。 前置安全设置调整 启用自动登录前需关闭"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/windows-11-auto-login-setup-guide.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/windows-11-auto-login-setup-guide.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

Windows 11 支持通过系统工具实现账户自动登录，绕过登录界面直接启动。该功能可通过 netplwiz 设置工具或注册表修改完成配置。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796083716_hello_terry_full.webp)

### **前置安全设置调整**

启用自动登录前需关闭特定安全限制。打开 设置 > 账户 > 登录选项，在 附加设置 下关闭 “为提高安全性，仅允许 Windows Hello 登录此设备上的 Microsoft 账户” 选项。

### **通过 netplwiz 配置自动登录**

按下 Win + R 键调出运行窗口，输入 **netplwiz** 并回车。选择目标用户账号后取消勾选 “用户必须输入用户名和密码才能使用此计算机” 选项，点击应用后输入账户密码确认即可完成配置。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796084200_netplwiz_story.webp)

### **复选框缺失时的注册表修复方案**

若设置界面未显示相关选项，需通过注册表编辑器恢复。按下 Win + R 键，输入 **regedit**，定位至 HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\PasswordLess\Device 路径，将 DevicePasswordLessBuildVersion DWORD 值改为 **0**。

![](https://cdn.neowin.com/news/images/uploaded/2026/12/1796084248_netplwiz_regedit_story.webp)

### **其他自动化登录工具**

除系统自带功能外，微软官方 Sysinternals 工具包提供专门的 **Autologon** 程序，下载安装后可直接输入凭证启用自动登录。此外，第三方工具 Wintoys 最新版本（**3.0.250.0**）也在 Tweaks > Superuser 选项中集成了类似功能。

### **安全注意事项**

自动登录不会移除账户密码，仅允许系统在启动时自动调用凭证。建议笔记本电脑用户谨慎使用此功能，避免因设备丢失导致账户安全风险。

### **功能管理方式**

后续如需取消自动登录，可再次打开 netplwiz 重新勾选原选项即可。

via [Neowin](https://www.neowin.net/guides/how-to-automatically-sign-in-to-windows-11-without-entering-your-password/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/windows-11-auto-login-setup-guide.html) | [添加评论](https://windiscover.com/posts/windows-11-auto-login-setup-guide.html#comments)

[Windows 11 自动登录配置指南：无需密码即可进入系统](https://windiscover.com/posts/windows-11-auto-login-setup-guide.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/windows-11-auto-login-setup-guide.html)
