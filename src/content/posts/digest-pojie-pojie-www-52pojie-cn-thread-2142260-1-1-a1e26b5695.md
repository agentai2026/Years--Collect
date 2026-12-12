---
title: "局域网文件收发系统 V2.3"
published: 2026-12-11
description: "文件收发系统 V2.3是一套专为教室局域网设计的教学辅助工具，用于教师机与学生机之间快速收发文件。它基于 Windows 自带环境开发，无需安装任何软件、无需连接互联网，拷贝到电脑上双击即可运行，特别适合机房、多 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hsxxtgl"
sourceLink: "https://www.52pojie.cn/thread-2142260-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142260-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

       文件收发系统 V2.3是一套专为教室局域网设计的教学辅助工具，用于教师机与学生机之间快速收发文件。它基于 Windows 自带环境开发，无需安装任何软件、无需连接互联网，拷贝到电脑上双击即可运行，特别适合机房、多媒体教室等封闭网络环境。

       系统采用“教师端 + 学生端”的架构：教师机运行 0.teacher.bat 作为服务端，学生机运行 0.student.bat 自动上线，所有文件传输均在局域网内完成，安全可控。

       先说明：学生端因为自动隐藏窗口，调用系统中的vbs脚本，安全软件可能会误报拦截，请放行即可。

       主要功能

收取文件：学生通过浏览器上传作业、作品，教师端实时汇总成列表，支持搜索、分页、序号编号；“移除/清空”只是将文件移入备份目录，确保文件不丢失。教师端主要代码：

[HTML] *纯文本查看* *复制代码*

提交文件

# &#128228; 提交文件

支持任意格式、任意大小、断点续传。

  正在识别本机…

    点选文件，支持拖拽

可 多 选

下发文件：教师可将多个文件一键下发到全体或指定学生机的桌面或指定文件夹，实时显示每台学生机的进度、速度和剩余时间。

断点续传：上传和下发均支持断点续传，学生机中途关机、断网或传输中断，重新连接后自动从断点继续，无需重传。

任务控制：下发任务可随时暂停、继续、中止或删除；暂停后几秒内停止传输并保留断点，点“继续”即可自动续传。

二维码分享：教师端可生成学生上传页二维码，学生扫码即可打开上传页面，手机、平板中的文件轻松上传；

附带赠送：二维码制作器，可支持2332个数字字母或777个汉字，还能自定义文字、表情或图片 Logo。

发消息：教师机可以给学生机发送消息，显示时长可调。

自动发现：学生机启动后自动寻找教师机并上线，无需任何配置；特殊网络环境下也可手动指定教师机 IP。

程序特点

零安装：基于 Windows 自带组件PowerShell等运行，不写注册表、不装驱动。

零配置：学生机自动发现教师机，即开即用。

界面简洁：教师端网页化管理，操作直观，一目了然。

安全可靠：文件只在本机与局域网内传输，不经外网；操作限教师机本机执行。

数据无忧：删除采用“移入备份目录”机制，删除的只是显示的列表不伤数据。

适用场景：

        适用于中小学信息科技课、高校机房、培训机构等需要在教师机与学生机之间收发课件、作业、素材、作品的场景，可显著减少 U 盘拷贝、邮件传输等传统方式的繁琐操作。

下载地址：**https://zbzj.lanzout.com/ivBF54jfr1kh**

        界面：

![](https://static.52pojie.cn/static/image/common/none.gif)

**1.jpg** *(67.83 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjYwN3w3ODE3NTU3ZHwxNzk3MDc4MTU4fDB8MjE0MjI2MA%3D%3D&nothumb=yes)

2026-12-11 22:27 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**2.jpg** *(87.47 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjYwOHxkODc0NjgxOXwxNzk3MDc4MTU4fDB8MjE0MjI2MA%3D%3D&nothumb=yes)

2026-12-11 22:27 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**3.jpg** *(122.43 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjYwOXwyZDAwN2M5OXwxNzk3MDc4MTU4fDB8MjE0MjI2MA%3D%3D&nothumb=yes)

2026-12-11 22:27 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**4.jpg** *(60.28 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjYxMHwyOTMwN2ZiYXwxNzk3MDc4MTU4fDB8MjE0MjI2MA%3D%3D&nothumb=yes)

2026-12-11 22:27 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**5.jpg** *(126.07 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjc1M3w1OWIxNDQ1MXwxNzk3MDc4MTU4fDB8MjE0MjI2MA%3D%3D&nothumb=yes)

2026-12-12 15:02 上传

        请免费评分给点鼓励。

---

[查看原文](https://www.52pojie.cn/thread-2142260-1-1.html)
