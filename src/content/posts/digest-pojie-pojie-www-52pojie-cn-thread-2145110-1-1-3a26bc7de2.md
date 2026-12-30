---
title: "调色取色小精灵 V1.3"
published: 2026-12-29
description: "资深程序员标配，调色、取色，粘贴代码反查颜色，前景色、背景色对比效果预览。 html格式，因浏览器功能的限制，不能原值取色，特加入了屏幕取色补偿算法代码： [mw_shl_code=javascript,true]// ====== ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hsxxtgl"
sourceLink: "https://www.52pojie.cn/thread-2145110-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2145110-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

资深程序员标配，调色、取色，粘贴代码反查颜色，前景色、背景色对比效果预览。

       html格式，因浏览器功能的限制，不能原值取色，特加入了屏幕取色补偿算法代码：

[JavaScript] *纯文本查看* *复制代码*
// ========== 取色补偿：实测 EyeDropper 返回值为真实值的约 0.8 倍 ==========
// ========== 注意EYE的值是一点一点试验出来的，小数点后每一位都有效 ==========
const EYE = 1.24999999999999988897769753748434595763683319091796875;
function compensateEyedropperColor(r, g, b) {
  return {
    r: Math.min(255, Math.round(r * EYE)),
    g: Math.min(255, Math.round(g * EYE)),
    b: Math.min(255, Math.round(b * EYE))
  };
}

       界面：

![](https://static.52pojie.cn/static/image/common/none.gif)

**1.jpg** *(200.96 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNzc0NXw4YWJjNzVhOHwxNzk4NjA3ODAyfDB8MjE0NTExMA%3D%3D&nothumb=yes)

2026-12-29 22:03 上传

       如显示不正常请更换比较新的浏览器即可。

       下载地址：[https://zbzj.lanzout.com/iE0lF4l5y8ud](https://zbzj.lanzout.com/iE0lF4l5y8ud)

       如果觉得有用请免费评分鼓励一下。

---

[查看原文](https://www.52pojie.cn/thread-2145110-1-1.html)
