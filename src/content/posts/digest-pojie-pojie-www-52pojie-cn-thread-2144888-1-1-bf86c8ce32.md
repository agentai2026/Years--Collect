---
title: "视频人物选帧拼图"
published: 2026-12-28
description: "[mw_shl_code=python,true]视频人物帧清单工具（左右分栏） 左：从 mp4 按采样间隔提取\\\"最完整、最清晰、站在正中\\\"的人物帧，生成可勾选的卡片清单 右：按勾选实时拼出网格大图预览（铺满·不变形·左上角编号），并可 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2144888-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144888-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

[Python] *纯文本查看* *复制代码*
视频人物帧清单工具（左右分栏）
左：从 mp4 按采样间隔提取"最完整、最清晰、站在正中"的人物帧，生成可勾选的卡片清单
右：按勾选实时拼出网格大图预览（铺满·不变形·左上角编号），并可保存
"""
import os
import time
import threading
import tkinter as tk
from tkinter import ttk, filedialog, messagebox

import numpy as np
import cv2
from PIL import Image, ImageTk

THUMB_W, THUMB_H = 110, 150          # 左栏卡片缩略图
CELL_W, CELL_H = 400, 560           # 保存时的网格格子
PV_CELL_W, PV_CELL_H = 200, 280     # 右栏预览的网格格子

# ================= 核心提取逻辑 =================

def load_cascades():
    return (cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml"),
            cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_profileface.xml"))

def _as_boxes(res):
    a = np.array(res, dtype=int) if len(res) else np.empty((0, 4), int)
    return a.reshape(-1, 4)

def faces_in_frame(frame, frontal, profile):
    H, W = frame.shape[:2]
    g = cv2.equalizeHist(cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY))
    b = _as_boxes(frontal.detectMultiScale(g, 1.1, 5, minSize=(64, 64)))
    pf = _as_boxes(profile.detectMultiScale(cv2.flip(g, 1), 1.1, 5, minSize=(64, 64)))
    if len(pf):
        ex = np.array([(W - x - w, y, w, h) for (x, y, w, h) in pf], dtype=int)
        b = ex if len(b) == 0 else np.vstack([b, ex])
    if len(b) == 0:
        return []
    nms = cv2.dnn.NMSBoxes(b.tolist(), [1.0] * len(b), 0.4, 0.55)
    nms = np.asarray(nms).reshape(-1) if len(nms) else np.array([], int)
    out = []
    for j in nms:
        x, y, w, h = [int(v) for v in b[j]]
        x, y = max(0, x), max(0, y)
        w, h = min(w, W - x), min(h, H - y)
        if w

---

[查看原文](https://www.52pojie.cn/thread-2144888-1-1.html)
