---
title: "AEGIS 加密算法库，极致速度，支持7种变体，无需CGO"
published: 2026-12-15
description: "[md]**[AEGIS](https://github.com/fzxx/AEGIS) 是 RFC 10032《The AEGIS Authenticated Encryption Algorithms》的纯 Go 实现，提供 AEAD 认证加密与消息认证码（AEGISMAC），七个变体共用同一套包级函数。** --"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "风之暇想"
sourceLink: "https://www.52pojie.cn/thread-2142802-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142802-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

**[AEGIS](https://github.com/fzxx/AEGIS) 是 RFC 10032《The AEGIS Authenticated Encryption Algorithms》的纯 Go 实现，提供 AEAD 认证加密与消息认证码（AEGISMAC），七个变体共用同一套包级函数。**

#### 概述

AEGIS 是基于 AES 轮函数设计的认证加密算法族，RFC 10032 定义了六个变体，**本库另加一个 SIV 变体**，共七个；全部为纯 Go 实现，不支持硬件加速时回退纯 Go 标量实现，零第三方依赖。七个变体共享同一套包级函数接口。

#### 特性

- **七个变体**：AEGIS-128L、AEGIS-128X2、AEGIS-128X4、AEGIS-256、AEGIS-256X2、AEGIS-256X4、AEGIS-256-SIV

- **X 系列多缓冲**：X2/X4 一次状态更新并行处理 2/4 份消息块

- **标签长度可选**：16 或 32 字节（RFC 10032 新增的 256 位标签），标签与密文分离

- **一次性与流式统一**：内存源+内存目标且长度不超过 1MB 时整段解密到目标区再验签，失败清零；超过阈值或流式时分 4MB 边解边写

- **AEGISMAC**：一次性与流式共用同一个函数（`msg` 为流即流式）

- **加速路径**：amd64 用 AES-NI（需 AES + SSE4.1）、arm64 用 AESE/AESMC + NEON（有 SHA-3 扩展时再用 VEOR3），内存输出直写零复制

- **后端可观测**：`aegis.Backend()` 返回当前实际生效的实现，`AEGIS_PUREGO=1` 可在运行期强制走标量路径做对拍

- **AEGIS-256-SIV**：AEGISMAC-256 算出的合成标签 + AEGIS-256 密钥流，确定性加密，64 字节密钥、32 字节标签、Nonce 必须为空

#### 硬件加速覆盖

平台
一次性（内存源 + 内存目标）
流式（Read/Write 回调）
32 字节标签
X2 / X4 四个变体
MAC / 附加认证数据

amd64 + AES-NI

---

[查看原文](https://www.52pojie.cn/thread-2142802-1-1.html)
