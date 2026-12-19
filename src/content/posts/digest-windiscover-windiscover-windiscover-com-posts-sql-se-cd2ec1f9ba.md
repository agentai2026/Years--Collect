---
title: "SQL Server Database Mail 因认证策略变更将于 2027 年 3 月失效"
published: 2026-12-19
description: "微软向数据库管理员发出警告，SQL Server 的 Database Mail 功能将在 2027 年 3 月底面临重大变更，目前尚无正式修复方案。 问题背景与影响范围 Data"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

微软向数据库管理员发出警告，SQL Server 的 Database Mail 功能将在 2027 年 3 月底面临重大变更，目前尚无正式修复方案。

![](https://cdn.neowin.com/news/images/uploaded/2025/09/1758082776_microsoft_logo_neowin_1_full.webp)

### **问题背景与影响范围**

Database Mail 是 SQL Server 和 Azure SQL Managed Instance 中的原生功能，用于配置电子邮件推送服务，通常用于通知 SQL Server Agent 作业失败或将查询结果直接发送至用户邮箱。该功能现正面临失效风险。

### **根本原因：Exchange Online 认证策略调整**

微软计划于 **2027 年 1 月** 禁用 Exchange Online 的 Basic Auth（基本身份验证），鼓励客户迁移至 OAuth。问题是 Database Mail 仅支持 Basic Auth，完全不兼容 OAuth。由于这是重大功能性破坏，微软已敦促受影响的 IT 管理员申请豁免至 **2027 年 3 月 31 日**。

### **官方建议的迁移方案**

微软在官方博客中提供了以下选项供数据库管理员参考：

- 使用支持现代认证的 Secure SMTP 中继服务（通常无需修改代码）

- 使用 sp_invoke_external_rest_endpoint 通过外部服务发送邮件（需修改代码）

- 将通知工作流移至数据库引擎之外，例如使用 Azure Logic Apps 和 Azure Functions（可能需要架构级变更）

### **后续计划的不确定性**

微软表示正在评估多种方案，但目前没有具体的实施时间表。公司承认现有的豁免期仅是临时补救措施，无法从根本上解决问题。对于依赖 Database Mail 的工作流，管理员需要在豁免期内完成验证并制定迁移计划。

via [Neowin](https://www.neowin.net/news/database-mail-in-sql-server-is-about-to-break-and-microsoft-doesnt-have-a-proper-solution/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html) | [添加评论](https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html#comments)

[SQL Server Database Mail 因认证策略变更将于 2027 年 3 月失效](https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/sql-server-database-mail-exchange-auth-deprecation-2027.html)
