---
title: "c语言基础知识总结"
published: 2026-12-13
description: "[md]# C语言知识 # C 语言知识总结 > **内容导航** > > 1. [大小、长度](#1-大小长度与边界) > 2. [C 语言常用整数类型](#2-c-语言常用整数类型) > 3. [常见遍历写法](#3-常见遍历写法) > 4. [标准库函数 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "lrj2025kernel"
sourceLink: "https://www.52pojie.cn/thread-2142460-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142460-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

## C语言知识

## C 语言知识总结

1

![](https://attach.52pojie.cn/forum/202612/13/164247bhjhh6j4m1im6yyc.png)

>
**内容导航**

- [大小、长度](#1-大小长度与边界)

- [C 语言常用整数类型](#2-c-语言常用整数类型)

- [常见遍历写法](#3-常见遍历写法)

- [标准库函数中带 n 与不带 n 的区别](#4-标准库函数中带-n-与不带-n-的区别)

- [常用 C 标准库函数](#5-常用-c-标准库函数)

[字符串操作函数](#51-字符串操作函数)

- [内存操作函数](#52-内存操作函数)

- [动态内存管理函数](#53-动态内存管理函数)

### 1. 大小、长度

`//size:大小统计的是字节个数
//length:长度统计的是字符数量
char str[] = "hello";
size_t size = sizeof(str);  // 6，包括 '\0'
size_t len  = strlen(str);  // 5，不包括 '\0'`

#### 1.1 数组最大下标：​`size - 1`

`char buffer[8] = {'1','2','3','4','5','6','7','\0'};
const size_t size = sizeof(buffer);
assert(buffer[size - 1] == '\0'); //返回true`

#### 1.2 左闭右开原则：​`[start, start + len)`

` char buffer[8] = {'1','2','3','4','5','6','7','\0'};
 const size_t  len    = strlen(buffer);
 const char*   start  = buffer;
 const char*   end    = start + len;

 for(;const char* p = start; p

#### 1.3 使用指针求差计算长度

` char buffer[8] = {'1','2','3','4','5','6','7','\0'};
 const char*   start  = buffer;
 const size_t  len    = strlen(buffer);
 const char*   end    = start + len;
//指针求差
 len = end - start;`

#### 1.4 下标与指针索引的等效关系

`char buffer[8] = {'1','2','3','4','5','6','7','\0'};
const char* start = buffer;
assert(buffer[6] == *(start+6))`
1.5字符位置

`char buffer[8] = {'1','2','3','4','5','6','7','\0'};
const char* start = buffer;
assert(buffer[6] == *(start+6))`

### 2. C 语言常用整数类型

#### 2.1 为什么 C 语言既提供 ​`int`​、​`long`​ 等基本类型，又提供 ​`uint32_t`​、​`size_t`​、​`ptrdiff_t` 等类型？

C 标准规定了基本整数类型的最小范围和类型关系，但不要求它们在所有平台上都具有相同大小。

类型
C 标准规定的最低位数

`char`

---

[查看原文](https://www.52pojie.cn/thread-2142460-1-1.html)
