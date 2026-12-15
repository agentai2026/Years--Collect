---
title: "从0构造PE文件不依赖IDE"
published: 2026-12-15
description: "[md]# 1"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "lrj2025kernel"
sourceLink: "https://www.52pojie.cn/thread-2142729-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142729-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

## 1 从0构造PE文件不依赖IDE

### 1.1 准备实验源文件

#### 1.1.1 dll.c 文件

`
#include

// 全局变量
int g_global = 100;

// 静态全局变量
static int g_static = 200;

// 导出函数
__declspec(dllexport)
int DemoAdd(int a, int b)
{
    return a + b + g_global;
}

__declspec(dllexport)
int DemoSub(int a, int b)
{
    return a - b + g_static;
}

// 函数指针：用于观察基址重定位
int (* volatile g_callback)(int, int) = DemoAdd;

// DLL 入口函数
BOOL WINAPI DllMain(
    HINSTANCE hinstDLL,
    DWORD fdwReason,
    LPVOID lpvReserved
)
{
    switch (fdwReason)
    {
    case DLL_PROCESS_ATTACH:
        break;

    case DLL_THREAD_ATTACH:
        break;

    case DLL_THREAD_DETACH:
        break;

    case DLL_PROCESS_DETACH:
        break;
    }

    return TRUE;
}`

#### 1.1.2 main.c 文件

`
#include
#include

// 导入 DLL 函数
__declspec(dllimport)
int DemoAdd(int a, int b);

__declspec(dllimport)
int DemoSub(int a, int b);

// 全局变量
int g_global = 50;

//静态变量
static int g_static = 25;

// 普通函数
int LocalCalc(int value)
{
    return value * 2;
}

// 函数指针：用于观察基址重定位
int (* volatile g_callback)(int) = LocalCalc;

int main(void)
{
    printf("========== PE Learn ==========\n");

    printf("DemoAdd   : %d\n", DemoAdd(10, 20));
    printf("DemoSub   : %d\n", DemoSub(30, 10));
    printf("LocalCalc : %d\n", g_callback(10));

    printf("GlobalData  : %d\n", g_global);
    printf("StaticData  : %d\n", g_static);

    printf("PID       : %lu\n", GetCurrentProcessId());
    MessageBoxA(
        NULL,
        "PE Learning Demo",
        "PE_Learn",
        MB_OK | MB_ICONINFORMATION
    );

    return 0;
}`

#### 1.1.3 resource.rc

`#include

1 VERSIONINFO
FILEVERSION 1,0,0,0
PRODUCTVERSION 1,0,0,0
FILETYPE VFT_APP
BEGIN
    BLOCK "StringFileInfo"
    BEGIN
        BLOCK "080404B0"
        BEGIN
            VALUE "CompanyName", "PE Learn\0"
            VALUE "FileDescription", "PE Demo\0"
            VALUE "FileVersion", "1.0.0.0\0"
            VALUE "ProductName", "PE Learn\0"
        END
    END
END`
‍

### 2 编译链接

本文使用 Visual Studio 2017 Developer Command Prompt v15.9.82。

#### 2.1 编译资源

`rc /c 65001 /fo obj\PE.res resource.rc`

参数
含义
作用

`rc`

---

[查看原文](https://www.52pojie.cn/thread-2142729-1-1.html)
