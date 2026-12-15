---
title: "[REA] vs [Craft Anything] 实测练手 - 开源项目给 AI 逆向工具出考卷"
published: 2026-12-15
description: "一、前置 AI 逆向工具最近很热，但论坛里全是\\\"实测效果一般\\\"的主观感受，未见到逐项判分、说清\\\"对了几项、错了几项、编了几项\\\"的这种小实验。 恰好自己有个小开源项目（oci-free-catcher），源码公开 = 有标准答案。用 REA 和 Craft Anything [CA] 这两个当下最火的 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "synkarta"
sourceLink: "https://www.52pojie.cn/thread-2142733-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142733-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

**一、前置**

AI 逆向工具最近很热，但论坛里全是"实测效果一般"的主观感受，未见到逐项判分、说清"对了几项、错了几项、编了几项"的这种小实验。

恰好自己有个小开源项目（oci-free-catcher），源码公开 = 有标准答案。用 **REA **和** Craft Anything [CA] **这两个当下最火的工具，给他们出一张考卷，逐项对答案、打分、看谁在编造。

核心设定：源码既然公开，"逆向"在语义上是错位的。本文不是假装不知道答案，而是公开的方法论对照实验——"我知道答案，我就要看这两个工具能猜到几分"。

实验使用的模型也**基本都是免费的资源** - Nvidia NIM的GLM5.3Flash，Nemotron3Ultra，Deepseek4.1Flash + Opencode的Deepseek4.1Flash，以及SenseNova平台的GLM5.3.

**省时建议主要阅读 第六部分**

**二、结论、方法论前置**

2.1 两工具的本质差异

维度
REA
Craft Anything

架构

---

[查看原文](https://www.52pojie.cn/thread-2142733-1-1.html)
