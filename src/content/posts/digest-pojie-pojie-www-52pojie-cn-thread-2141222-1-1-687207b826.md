---
title: "【篡改猴插件】超星学习通自动删除监测鼠标暂停功能的插件"
published: 2026-12-05
description: "【脚本名称】学习通 · 防暂停 v4 【脚本版本】4.0.0 【适用平台】学习通 【运行环境】Tampermonkey / Violentmonkey 【项目地址】https://github.com/Axxxxxk/chaoxing-anti-pause 【安装地址】https://raw.githubusercon"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "AustinJordan"
sourceLink: "https://www.52pojie.cn/thread-2141222-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141222-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

【脚本名称】**学习通 · 防暂停 v4**

【脚本版本】**4.0.0**

【适用平台】**学习通**

【运行环境】**Tampermonkey / Violentmonkey**

【项目地址】**https://github.com/Axxxxxk/chaoxing-anti-pause**

【安装地址】**https://raw.githubusercontent.com/Axxxxxk/chaoxing-anti-pause/main/chaoxing-anti-pause.user.js**

**一、前言**

  之前在学习通刷网课时经常因为学习通监测鼠标而暂停视频，所有我利用AI写了一个防止学习通监测鼠标移动暂停视频的功能插件；该插件功能仅此而已，无任何其他有关于倍速，刷课等等功能，可搭配OCS网课助手实现后台刷课，其地址在此不过多赘述；

**二、主要功能**

1. 窗口失焦、鼠标移出、切换标签时不暂停

2. 非用户操作触发的 pause 自动恢复播放

3. 兼容 xgplayer、dplayer、aliplayer、videojs、prism 等播放器

4. 自动扫描动态插入的 video，支持同源 iframe

5. 用户主动点击暂停仍然有效

**三、安装方法**

1. 浏览器先安装 Tampermonkey 或 Violentmonkey

2. 打开上面的安装地址，点击安装

3. 刷新学习通视频页面

4. 打开控制台，看到 [防暂停v4] v4 已启动 即表示运行成功

**四、兼容与限制**

1. 跨域 iframe 中的播放器可能无法注入

2. 学习通前端改版后，脚本可能需要跟进适配

3. 固定 visibility 属于侵入式改写，极少数页面功能可能受影响

4. 不保证任何计时、考勤或成绩结果

**五、免责声明**

**本项目仅供学习浏览器事件机制与前端脚本技术使用。请遵守学习通/超星及各院校的平台规则和学术诚信要求，不得用于考试、监考或其他违规场景。使用本脚本产生的一切后果由使用者自行承担。**

**项目完全开源，欢迎在 GitHub 提 Issue 反馈问题。如果对你有帮助，点个 Star 支持一下。**

---

[查看原文](https://www.52pojie.cn/thread-2141222-1-1.html)
