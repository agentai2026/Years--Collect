---
title: "清理C盘的AppData"
published: 2026-12-07
description: "[mw_shl_code=python,true]def scan_appdata(root, stop_event, progress_cb=None): \\\"\\\"\\\"扫描 AppData 两级目录（Local/LocalLow/Roaming → 各软件目录），返回汇总结果 dict\\\"\\\"\\\" t0 = time"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2141438-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141438-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[Python] *纯文本查看* *复制代码*
def scan_appdata(root, stop_event, progress_cb=None):
    """扫描 AppData 两级目录（Local/LocalLow/Roaming → 各软件目录），返回汇总结果 dict"""
    t0 = time.time()
    tops = []
    try:
        with os.scandir(root) as it:
            for e in it:
                if stop_event.is_set():
                    raise ScanStopped()
                try:
                    st = e.stat(follow_symlinks=False)
                except OSError:
                    continue
                if stat.S_ISDIR(st.st_mode) and not (st.st_file_attributes & 0x400):
                    tops.append(e)
    except OSError as ex:
        raise RuntimeError("无法访问目录：%s\n%s" % (root, ex))

    total = 0
    safe = 0
    files = 0
    errors = 0
    roots = []

---

[查看原文](https://www.52pojie.cn/thread-2141438-1-1.html)
