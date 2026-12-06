---
title: "基于 Rust 语言的开源 Nvidia Windows 驱动项目接近完成"
published: 2026-12-06
description: "Rust 语言在驱动开发中的优势 近年来微软持续推动 Rust 语言进入 Windows 内核，旨在解决传统 C/C++ 系统在内存安全方面的长期问题。驱动程序运行于底层直接与硬件"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

一名开发者正在基于 Rust 编程语言为 Windows 系统设计完整的 Nvidia GPU 驱动解决方案。该项目名为 nvdriver-windows，目前已处于早期架构规划阶段，预计将很快进入可测试状态。

![](https://cdn.neowin.com/news/images/uploaded/2022/06/1654068974_windows_and_nvidia_full.jpg)

### **Rust 语言在驱动开发中的优势**

近年来微软持续推动 Rust 语言进入 Windows 内核，旨在解决传统 C/C++ 系统在内存安全方面的长期问题。驱动程序运行于底层直接与硬件通信，安全性至关重要。Rust 提供内存安全、严格类型检查和并发安全保障，相比传统开发方式能有效降低风险。

### **nvdriver-windows 项目规格**

该开源项目采用 100% Rust 编写完整驱动，涵盖 CUDA、桌面显示输出和游戏场景。支持 Direct3D 11/12、Vulkan 和 OpenGL 等技术标准。Windows 显示驱动模型（WDDM）内核模式 miniport 将通过微软官方的 windows-drivers-rs bindings 实现。目前项目尚未可安装，暂不支持日常桌面、游戏或 CUDA 计算负载。

![](https://cdn.neowin.com/news/images/uploaded/2022/06/1654068974_windows_and_nvidia.jpg)

### **前身项目 Linux 性能表现**

本次 Windows 项目基于 nvdriver 开源项目，后者是针对 Linux 的内核驱动方案。根据 GitHub 页面数据，Linux 版本在多个工作负载中超越 Nvidia 专有驱动。Tesla V100 GPU 基准测试显示，内存带宽最高提升 **26.8%**，FP16 Tensor Core 性能提升 **9.7%**，llama.cpp 中提示处理速度快 **12.3%**。不过这些结果开启中度 GPU 内存超频且未经独立验证。

### **Nvidia 对 Rust 的支持**

Nvidia 今年 9 月已推出 CUDA Rust，通过两种编程方法支持基于 Rust 的 GPU 内核开发。此前 Discord 团队也已宣布其新版 Windows 客户端 Phoenix 将完全使用 Rust 重写，预计可将常驻内存从超过 **1GB** 降至约 **290MB**。

开发者已通过 X 账号表示项目即将发布具体进展。开源驱动若最终成功将对 Windows 图形生态产生一定影响。

via [Neowin](https://www.neowin.net/news/open-source-windows-nvidia-driver-near-ready--its-made-on-microsofts-favorite-language/)

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html) | [添加评论](https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html#comments)

[基于 Rust 语言的开源 Nvidia Windows 驱动项目接近完成](https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/open-source-windows-nvidia-driver-rust.html)
