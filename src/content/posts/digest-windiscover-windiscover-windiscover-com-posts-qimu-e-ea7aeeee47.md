---
title: "「憩目」更新 1.5.0：新增「光带提醒」、任务栏图标「今天还欠几次」以及「任务栏右键菜单」"
published: 2026-12-14
description: "憩目（Qimu）是一款常驻托盘的 Windows 护眼提醒工具，做的事情只有一件：按 20-20-20 法则提醒休息——每用眼 20 分钟，看向 20 英尺（约 6 米）外 20"
image: ""
tags: ["采集", "WinDiscover"]
category: "资讯精选"
draft: false
lang: ""
author: "walkingdog"
sourceLink: "https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html"
---

> 转载自 [WinDiscover](https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

憩目（Qimu）是一款常驻托盘的 Windows 护眼提醒工具，做的事情只有一件：按 20-20-20 法则提醒休息——每用眼 20 分钟，看向 20 英尺（约 6 米）外 20 秒。它的特点是**挑时机**：全屏看视频、做演示、打游戏时不弹；检测到麦克风被占用（开会、通话）时不弹；人离开电脑，倒计时自动冻结。无广告、无账号、无遥测，用眼数据不出本机。

继 1.4.4 之后，憩目又发布了 1.4.5 到 1.5.0 共六个版本，Mac 版也已在中国大陆 App Store 上架。以下是这几个版本的具体更新细节：

### 光带提醒：停下手时，屏幕边亮一道光（1.4.9 / 1.5.0）

![](https://storage.windiscover.com/files/qimu-1-5-0-glow.png)

1.4.4 让每一次跳过都在悬浮图标角上留下一个数字，记着今天还欠几次。可数字只是安静地挂在那儿，手头一忙，很容易视而不见。

1.4.9 加了一道光带：跳过憩目之后，等手头停下来——十来秒没碰键盘鼠标，或者刚看完全屏、开完会——悬浮图标那条屏幕边会亮起一道淡淡的光，几秒后自己淡掉，提醒还欠着一次。它不出声、不弹窗、不抢焦点，每跳过一次最多亮一次；刚跳过的几分钟里、离下次憩目只剩几分钟时，以及全屏、开会、免打扰、暂停时，都不会亮。

![](https://storage.windiscover.com/files/qimu-1-5-0-general.png)

1.5.0 把这道光带的开关「停下来时亮光带」改名为「光带提醒」，并且可以调亮度：在「设置 → 通用」里，可以选「关闭」「轻」「标准」「显眼」四档。「轻」只在图标附近亮一小段，「显眼」更长、也更亮；点哪一档，屏幕边就按那一档亮一次，想再看一眼，点旁边的「预览」。原来开着的，升级后是「标准」，和以前一样亮。

### 任务栏图标也挂上「今天还欠几次」（1.4.9 / 1.5.0）

「今天还欠几次」原本只挂在悬浮图标上。1.4.9 起，托盘图标左上角也会挂上这个数字，鼠标停上去能看到「今天还欠 N 次」；悬浮图标上的数字也放大了一些，扫一眼就能看清。

1.5.0 再往前一步：把憩目固定到任务栏，跳过憩目之后，任务栏上的憩目图标也会挂上这个数字。憩目平时只待在托盘里，要固定到任务栏，可以在开始菜单里右键憩目，选择「固定到任务栏」（Windows 10 在「更多」里）。

这几处数字由同一个开关管着：不想看到，在「设置 → 通用」里关掉「显示今天还欠几次」，悬浮图标、托盘和任务栏上的数字会一起收起来。

### 任务栏右键菜单：立即憩目、暂停提醒，右键就能做（1.5.0）

固定到任务栏之后，右键任务栏上的憩目图标，就能直接选「立即憩目」「暂停 1 小时」「今日暂停」或「设置」，不用先打开主窗口，也不用去托盘里找。暂停期间，中间两项会换成「恢复提醒」。这几项和托盘菜单里的同名选项作用一样。

### 悬浮图标：能贴顶边了，右键多了「退出」（1.4.9）

![](https://storage.windiscover.com/files/qimu-1-5-0-floating-top.png)

1.4.3 加入的悬浮图标原本只能贴在屏幕左右两边。1.4.9 起，它可以贴在屏幕顶边、左边或右边（任务栏所在的那条边除外）：直接把图标拖过去，松手就贴在最近的那条边上；也可以在「设置 → 通用」的「悬浮图标位置」里选。

新装的憩目默认贴在顶边；已经在用的，图标留在原来的位置。贴在顶边时，鼠标停一下，抽屉会往右长出离下次憩目的时间；角上的数字也会跟着贴的边换位置，始终朝着屏幕里面。如果之后把任务栏挪到了图标所在的那条边，图标会自动换到默认的边上。

另外，悬浮图标的右键菜单最底下多了一项「退出」，想彻底关掉憩目时，不用再去托盘里找。

### 免打扰时的「音效提醒」，以及其他更新（1.4.5–1.4.8）

![](https://storage.windiscover.com/files/qimu-1-5-0-dnd-sound.png)

全屏看视频、玩游戏或者开会时，憩目一直是完全不打扰的，可一局游戏、一部电影下来，眼睛往往也连着用了很久。1.4.7 把「智能憩目」里全屏、会议 / 通话、指定应用、免打扰时段这四行的开关换成了三档：「关闭」「音效提醒」「完全免打扰」。选了「音效提醒」，免打扰时照旧不弹出「憩屏」，但每用眼一个憩目间隔会轻响一声，提醒该歇一下了；人离开或锁屏时不响。声音有小铃、钟摆、木琴、水滴、颂钵五种，在「免打扰提醒音效」里选，可以试听。1.4.8 又加了「提醒音量」，可选「轻」「标准」「响亮」，默认的「标准」比原来响一些，玩游戏、看视频时也更容易听见。原来的设置升级后不变。

这几个版本还有这些优化和修复：

- 憩屏：以前按 Win+Tab 打开任务视图、点憩屏缩略图上的 ×，或者按 Alt+F4，都能把憩屏关掉，关掉之后憩目还会停止提醒，直到重新启动；现在憩屏关不掉了，要跳过请点「跳过本次憩目」（1.4.5）；

- 解锁 Pro：购买没能完成时，会在按钮下方说明原因并附上错误代码；连不上 Microsoft Store 时，会提示检查网络（1.4.6）；

- 提示音：预告横幅和憩目结束时的提示音，收尾更柔和了（1.4.7）；

- 更新内容：每次更新后，第一次打开憩目主窗口时会直接显示这一版更新了什么，看过一次就不再出现（1.4.8）。

### 下载

- **Microsoft Store**：[https://apps.microsoft.com/detail/9N5V74X94TC3](https://apps.microsoft.com/detail/9N5V74X94TC3)

- **winget 一键安装**：
`winget install --source msstore 9N5V74X94TC3`

- 官网（含在线体验）：[https://qimuapp.pages.dev](https://qimuapp.pages.dev/)

- Mac 版（中国大陆 App Store 已上架）：[https://apps.apple.com/app/qimu-eye-break-reminder/id6795188246](https://apps.apple.com/app/qimu-eye-break-reminder/id6795188246)

已经安装的用户，通过 Microsoft Store 更新即可。

©2026 WinDiscover [WinDiscover](https://windiscover.com) | [阅读原文](https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html) | [添加评论](https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html#comments)

[「憩目」更新 1.5.0：新增「光带提醒」、任务栏图标「今天还欠几次」以及「任务栏右键菜单」](https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html)最先出现在[WinDiscover](https://windiscover.com)。

---

[查看原文](https://windiscover.com/posts/qimu-eyecare-1-5-0-glow-reminder-taskbar-badge-and-jump-list.html)
