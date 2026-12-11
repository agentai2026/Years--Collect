---
title: "Windows更新暂停工具"
published: 2026-12-10
description: "[mw_shl_code=python,true]# --------------------------------------------------------------------------- # # 注册表读写 # ---------------------------------------------"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2142100-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142100-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[Python] *纯文本查看* *复制代码*
# --------------------------------------------------------------------------- #
# 注册表读写
# --------------------------------------------------------------------------- #
def reg_read(name, path=UX_KEY):
    """读取 HKLM 下的值，返回 (value, type)，不存在返回 None。"""
    try:
        with winreg.OpenKey(winreg.HKEY_LOCAL_MACHINE, path, 0, REG_READ) as key:
            return winreg.QueryValueEx(key, name)
    except OSError:
        return None

def reg_set(name, value, value_type, path=UX_KEY):
    with winreg.CreateKeyEx(winreg.HKEY_LOCAL_MACHINE, path, 0, REG_ALL) as key:
        winreg.SetValueEx(key, name, 0, value_type, value)

def reg_delete(name, path=UX_KEY):
    try:
        with winreg.OpenKey(
            winreg.HKEY_LOCAL_MACHINE,
            path,
            0,
            winreg.KEY_SET_VALUE | winreg.KEY_WOW64_64KEY,
        ) as key:
            winreg.DeleteValue(key, name)
    except OSError:
        pass

def get_service_start(name):
    val = reg_read("Start", SERVICES_KEY + "\\" + name)
    return val[0] if val else None

def set_service_start(name, start):
    with winreg.OpenKey(
        winreg.HKEY_LOCAL_MACHINE,
        SERVICES_KEY + "\\" + name,
        0,
        winreg.KEY_SET_VALUE,
    ) as key:
        winreg.SetValueEx(key, "Start", 0, winreg.REG_DWORD, start)

---

[查看原文](https://www.52pojie.cn/thread-2142100-1-1.html)
