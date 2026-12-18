---
title: "利用输入法储存手机/电脑等多端剪辑版内容"
published: 2026-12-17
description: "最近有个很头疼的小痛点：系统剪贴板自带历史条数太少，隔一会儿之前复制的内容就丢了，想找回很麻烦。 市面上很多剪贴板增强工具，手机端要么要装独立 App、要权限，感觉有点重。后来想到一个比较取巧的路线：现在不少输入法支持同一账号多端剪贴板互通，比如豆包输入 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "凌帝。"
sourceLink: "https://www.52pojie.cn/thread-2143100-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143100-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

最近有个很头疼的小痛点：系统剪贴板自带历史条数太少，隔一会儿之前复制的内容就丢了，想找回很麻烦。

市面上很多剪贴板增强工具，手机端要么要装独立 App、要权限，感觉有点重。后来想到一个比较取巧的路线：现在不少输入法支持**同一账号多端剪贴板互通**，比如豆包输入法、部分版本讯飞等，手机复制文字，登录同一个账号，电脑这边就能同步拿到剪贴内容。

核心思路：
手机只使用支持账号同步剪贴板的输入法，手机上不用额外装剪贴板监控软件；手机复制内容 → 输入法云端同步 → 电脑剪贴板拿到内容；电脑本地跑一个 PowerShell 脚本，轮询监控剪贴板变化，自动落盘保存；拓展玩法：有 Windows 服务器的话脚本也可以放服务器上；也可以对接自己网站数据库做备份，甚至基于剪贴内容触发自动化任务。

局限先说清楚：① 依赖输入法官方的跨端剪贴同步能力，输入法同步挂了就断流；② 只能抓到同步到电脑剪贴板里的文本内容，图片、文件这类二进制内容这个脚本不处理；③ 剪贴内容属于隐私，自己私用为主，不要同步敏感密码、证件信息。

下面是优化后的 PowerShell 脚本，相比原版：增加空文本过滤、注释完善、捕获异常更干净，循环 250ms 轮询，开销很低。

[JavaScript] *纯文本查看* *复制代码*
$logFile = "C:\clip_log.txt"
$lastClip = ""

while ($true) {
    try {
        $current = Get-Clipboard -Raw -ErrorAction Stop
        if ($current -ne $lastClip) {
            $lastClip = $current
            $time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
            $line = "[$time] $current"
            Add-Content -Path $logFile -Value $line
            Write-Host $line
        }
    }
    catch {
        # 剪贴板为空、格式不是文本时静默跳过
    }
    Start-Sleep -Milliseconds 250
}

---

[查看原文](https://www.52pojie.cn/thread-2143100-1-1.html)
