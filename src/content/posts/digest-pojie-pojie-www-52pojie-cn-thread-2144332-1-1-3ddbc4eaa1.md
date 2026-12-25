---
title: "微信语音提取转MP3工具"
published: 2026-12-24
description: "[mw_shl_code=python,true]原理： 微信 4.x（Weixin.exe）播放语音时不会把语音文件写到磁盘（cache 下的 VoiceTemp 目录会被清空）， 但解码用的 SILK v3 原始语音流会留在 Weixin.exe 进程内存中（以 \\\\x02#!S ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2144332-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144332-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[Python] *纯文本查看* *复制代码*
原理：
    微信 4.x（Weixin.exe）播放语音时不会把语音文件写到磁盘（cache 下的 VoiceTemp 目录会被清空），
    但解码用的 SILK v3 原始语音流会留在 Weixin.exe 进程内存中（以 \x02#!SILK_V3 开头，后跟
    [uint16 负载长度][负载]... 的帧序列）。
    本工具扫描 Weixin.exe 进程内存，解析出完整的 SILK 语音流，用 pilk 解码为 PCM/WAV，
    再调用 ffmpeg 转成 MP3。
def _ensure_tcl_env():
    """修正 TCL_LIBRARY / TK_LIBRARY。

    若当前环境里的 TCL_LIBRARY 指向已失效的临时目录（例如残留的 PyInstaller _MEI 目录），
    tkinter 会报 "Can't find a usable init.tcl"。这里在创建 Tk 之前自动定位本机 Python
    自带的 tcl/tk 数据目录。
    """
    base = os.path.dirname(os.path.abspath(sys.executable))
    candidates = [
        (os.path.join(base, "tcl", "tcl8.6"), "TCL_LIBRARY", "init.tcl"),
        (os.path.join(base, "tcl", "tk8.6"), "TK_LIBRARY", "tk.tcl"),
        (os.path.join(sys.base_prefix, "tcl", "tcl8.6"), "TCL_LIBRARY", "init.tcl"),
        (os.path.join(sys.base_prefix, "tcl", "tk8.6"), "TK_LIBRARY", "tk.tcl"),
    ]
    for path, env_name, marker in candidates:
        cur = os.environ.get(env_name, "")
        if cur and os.path.isfile(os.path.join(cur, marker)):
            continue
        if os.path.isfile(os.path.join(path, marker)):
            os.environ[env_name] = path

---

[查看原文](https://www.52pojie.cn/thread-2144332-1-1.html)
