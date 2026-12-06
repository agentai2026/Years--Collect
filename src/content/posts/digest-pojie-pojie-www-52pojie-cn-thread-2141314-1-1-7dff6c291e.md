---
title: "原创wordpress主题适合AI创作者展示自己的作品和提示词"
published: 2026-12-06
description: "第三次发帖，第一次没注意介绍中留了邮箱，第二次是GitHub下载链接也不行 这次希望没事 **这是我结合ai制作 ** **** — 免费版摄影作品集 WordPress 主题 由*****）制作 · 免费使用、自由修改 · 当前版本 3.9.1 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "liupingpl"
sourceLink: "https://www.52pojie.cn/thread-2141314-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141314-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

第三次发帖，第一次没注意介绍中留了邮箱，第二次是GitHub下载链接也不行

这次希望没事

****这是我结合ai制作**  **

**** — 免费版摄影作品集 WordPress 主题

由*****）制作 · 免费使用、自由修改 · 当前版本 3.9.1

**文章弹窗展示**

![](https://static.52pojie.cn/static/image/common/none.gif)

**QQ_2026-12-04_14-25-33.jpg** *(1.3 MB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTA4NnxhODdjYjUzZHwxNzk2NTI2MDY4fDB8MjE0MTMxNA%3D%3D&nothumb=yes)

2026-12-6 09:09 上传

Copyright (C) 2026 ZheYan. Licensed under GPLv2 or later.

GitHub 版本说明

这是发布于 GitHub 的源码版本。其他代码、安全加固与 WordPress 规范修复均与 WordPress.org 版本一致。

一、主题介绍

ZheYan 是一款为摄影师、插画师、AI 视觉创作者打造的极简作品集主题。它以大面积留白、克制排版与深浅双色为基调，把作品本身推到视线中央；从首次进入的封面页，到横向系列书架、拍立得式首屏、可筛选的作品网格与提示词弹窗，每一处都为「看图」这件事服务。

主题内置可视化后台设置（Codestar Framework），文字、图片、链接、配色、板块开关均可在后台修改，不需要写代码。同时保留了清晰的文件分层，方便第三方直接改 CSS / JS 做深度美化。

定位：免费版。 你可以自由使用、修改、再发布，无需付费。许可证遵循 GNU General Public License v2 or later。

主要特性

首访封面页：多图悬浮快速切换、语言胶囊下拉、日夜滚动开关，进入后自动记忆状态。

深浅双色：日间 / 夜间两套配色变量，右上角圆形扩散动画切换，状态本地保存。

首页模块化：拍立得首屏、横向书架、作品网格 / 列表、附加板块、联系板块，均可后台开关与排序。

作品网格：支持分类目录 slug 筛选、提示词摘要悬浮、点击大图弹窗（提示词 / X 原文 / 多图浏览）。

文章元数据：每篇作品可配置图库、生成提示词、系列、跳转链接，后台有专用编辑框。

合作弹窗：首页「想看合作请进」点击后填写方向 / 想法 / 时间 / 预算，一键生成合作简述并可复制。

完整模板体系：首页、作品页、分类、标签、搜索、文章、归档、404、通用页面齐备。

零外链字体：仅内置 Cormorant Garamond 与 Inter 两套西文字体，中文走系统字体栈，加载快。

后台可配置：Logo / Favicon / SEO / 书架 / 网格 / 板块背景色 / 封面 / 社交账号等全部可视化。

二、快速开始

WordPress 后台 → 外观 → 主题 → 添加新主题 → 上传 zheyan-theme.zip → 启用。

进入 外观 → 主题设置，按分组填写网站标题、Logo、社交链接与各板块内容。

启用主题时会自动创建别名为 works 的「全部作品」页面（使用 page-works.php 模板）。

新建作品：填写标题、设置特色图像，并在文章编辑页下方的「作品信息」框中填写提示词、图库与系列。

分类目录用于书架与作品筛选；用分类 slug 指定展示范围（后台填 slug，不填 term ID）。

三、目录结构

zheyan/

├── style.css                     # 主题声明头（名称/作者/版本/许可），不含样式

├── screenshot.png                # 后台主题列表预览图 1200×900

├── functions.php                 # 主题入口：资源队列、CSF 载入、页面创建、SEO、菜单

│

├── header.php                    # 公共头部：Logo、导航、语言胶囊、日夜开关

├── footer.php                    # 公共底部：联系板块、合作弹窗、作品弹窗数据、首访封面 HTML

├── front-page.php                # 首页模板：首屏 / 书架 / 主作品区 / 附加板块

├── page-works.php                # 全部作品页模板（页面模板名：Works）

├── single.php                    # 文章 / 作品详情页

├── page.php                      # 通用页面模板

├── archive.php                   # 通用归档（作者、日期等）

├── category.php                  # 分类归档网格

├── tag.php                       # 标签 / 关键词归档网格

├── search.php                    # 搜索结果网格

├── 404.php                       # 404 页面

├── index.php                     # 兜底模板

│

├── inc/                          # 主题逻辑层

│   ├── options.php               # CSF 后台设置项定义 + 默认值 + 旧设置迁移

│   ├── data.php                  # 数据读取与渲染核心函数（见下方函数表）

│   └── post-meta.php             # 文章「作品信息」metabox 与后台脚本

│

├── assets/

│   ├── css/

│   │   ├── app.css               # ★ 全站主样式与 CSS 变量（改配色/布局主要在这里）

│   │   ├── fonts.css             # @font-face 声明，引入西文字体

│   │   ├── intro.css             # 首访封面页样式

│   │   └── admin.css             # 后台主题设置页与文章元数据框的样式

│   ├── js/

│   │   ├── main.js               # 书架 hover、筛选、弹窗、复制、日夜切换与圆形扩散

│   │   ├── intro.js              # 封面页逻辑：多图切换、进入、语言菜单

│   │   ├── post-metabox.js       # 文章元数据框：图库上传与排序

│   │   └── admin.js              # 后台辅助脚本

│   ├── fonts/                    # 17 个 woff2：Cormorant Garamond + Inter

│   └── images/                   # 内置图片

│       ├── zheyan_poster.png     # 联系板块默认竖版人像（透明背景）

│       ├── zheyan_poster.jpg     # 同图 JPG 版本

│       └── *.jpg                 # 首屏与书架示例图（可替换）

│

└── csf/                          # 内嵌 Codestar Framework 2.3.1（选项框架）

    ├── codestar-framework.php    # 框架入口，由 functions.php 引入

    ├── classes/                  # 框架核心类

    ├── fields/                   # 各类字段控件（text / upload / repeater ...）

    ├── functions/                # 框架工具函数

    ├── views/                    # 框架后台页面视图

    ├── assets/                   # 框架自带的 CSS / JS / 图片

    └── languages/                # 框架多语言文件

四、美化与二次修改指南

按需查表，改完记得清浏览器缓存（或强制刷新）。

想改什么        改哪里

全站配色（背景、文字、描边、强调色）        assets/css/app.css 顶部 :root 与 html[data-theme="light"] 中的 CSS 变量

联系板块背景色        assets/css/app.css 的 --contact-bg 变量（深色在 :root，浅色在 html[data-theme="light"]）

字体族        assets/css/app.css 的 --display / --zh / --sans 变量；新字体文件放 assets/fonts/ 并在 fonts.css 加 @font-face

首页布局与间距        assets/css/app.css 中 .as-hero / .shelf / .works-section / .as-contact 等段落

首访封面外观        assets/css/intro.css；封面文案与图片在后台「主题设置 → 首次访问封面」

首页文案、图片、链接、开关        后台 外观 → 主题设置，无需改代码

网格列数 / 宽度 / 提示词字数        后台「作品与网格」分组

书架条目与分类 slug        后台「基础设置 → 系列书架」；slug 填分类目录的别名

新增文章字段        inc/options.php（后台选项）、inc/post-meta.php（文章框）、inc/data.php（读取函数）

弹窗行为 / 书架 hover / 日夜切换动画        assets/js/main.js

封面交互        assets/js/intro.js

后台设置页字体大小        assets/css/admin.css

模板结构（HTML 输出）        对应的 *.php 模板文件；公共部分在 header.php / footer.php

常用 CSS 变量

--bg          页面背景      --bg-alt       分区背景

--ink         主文字 / 按钮底  --muted        次要文字

--line        描边          --accent       强调色

--paper       浅色块        --paper-ink    浅色块文字

--display     英文标题字体  --zh           中文字体

--sans        正文字体      --contact-bg   联系板块背景

**下载地址**

![](https://static.52pojie.cn/static/image/filetype/zip.gif)

[zheyan-theme-main.7z](forum.php?mod=attachment&aid=MjkwMTEyNHw4MThlYWFlNHwxNzk2NTI2MDY4fDB8MjE0MTMxNA%3D%3D)

*(4.71 MB, 下载次数: 0)*

2026-12-6 11:00 上传

点击文件名下载附件

下载积分: 吾爱币 -1 CB

**这次应该不违规了吧**

---

[查看原文](https://www.52pojie.cn/thread-2141314-1-1.html)
