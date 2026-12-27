---
title: "磁盘占用与近期变动扫描工具"
published: 2026-12-27
description: "[mw_shl_code=python,true]DiskMonitor —"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2144672-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144672-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[Python] *纯文本查看* *复制代码*
DiskMonitor — 磁盘占用与近期变动扫描工具（tkinter 图形界面，纯标准库，只读）

复刻 C 盘空间排查流程：
  1. 各磁盘容量概览
  2. 内存 / 虚拟内存（提交量、峰值）与系统文件（pagefile.sys / hiberfil.sys / swapfile.sys）
  3. 一级目录占用排行
  4. 指定日期以来新增/修改的文件：按目录汇总 + 最大文件 Top 200
  5. 常见缓存目录占用（只统计，不删除任何内容）

命令行模式（用于验证/批处理）：
  python disk_monitor.py --cli C:\\ 2026-12-26
"""

from __future__ import annotations

import argparse
import ctypes
import datetime as _dt
import os
import queue
import stat as _stat
import subprocess
import sys
import threading
import time
import traceback

APP_NAME = 'DiskMonitor'
APP_DIR = os.path.dirname(os.path.abspath(__file__))

FILE_ATTRIBUTE_REPARSE_POINT = 0x400
SKIP_RECENT_ROOT_FILES = {'pagefile.sys', 'hiberfil.sys', 'swapfile.sys', 'dumpstack.log.tmp'}
SYSTEM_FILE_DESC = {
    'pagefile.sys': '虚拟内存（页面文件）— 系统自动管理，内存吃紧时会被自动扩容，重启后才会回落',
    'hiberfil.sys': '休眠文件 — 约为内存的 40%，关闭休眠（powercfg /h off）后可释放',
    'swapfile.sys': '交换文件（供 Microsoft Store 应用使用）',
    'dumpstack.log.tmp': '系统转储日志临时文件',
}
TOP_N_FILES = 200
TOP_N_GROUPS = 60

---

[查看原文](https://www.52pojie.cn/thread-2144672-1-1.html)
