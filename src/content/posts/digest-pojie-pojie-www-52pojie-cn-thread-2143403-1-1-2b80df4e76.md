---
title: "AI工具积分管理"
published: 2026-12-19
description: "[mw_shl_code=python,true]def load_tools(path: Path) -> list[dict]: if not path.exists(): return [] try: raw = json.loads(path.read_text(encoding=\\\"utf-8\\\")) exc"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ldkj2022"
sourceLink: "https://www.52pojie.cn/thread-2143403-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143403-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[Python] *纯文本查看* *复制代码*
def load_tools(path: Path) -> list[dict]:
    if not path.exists():
        return []
    try:
        raw = json.loads(path.read_text(encoding="utf-8"))
    except Exception as exc:  # 数据文件损坏时先备份，避免直接覆盖丢失
        try:
            backup = path.with_suffix(f".broken-{datetime.now():%Y%m%d-%H%M%S}.json")
            path.replace(backup)
        except OSError:
            pass
        messagebox.showwarning(TITLE, f"数据文件读取失败，已备份并重新开始：\n{exc}")
        return []
    tools: list[dict] = []
    if isinstance(raw, dict):
        # 兼容 {"tools": {...}} 包装格式
        body = raw.get("tools") if isinstance(raw.get("tools"), dict) else raw
        for name, rec in body.items():
            if isinstance(rec, dict):
                tools.append(normalize_record(str(name), rec))
    # 加载时按到期日期从近到远排序；未填写或日期无效的排最后，相同日期保持原顺序
    tools.sort(key=lambda t: parse_date(t["expire_date"]) or date.max)
    return tools

---

[查看原文](https://www.52pojie.cn/thread-2143403-1-1.html)
