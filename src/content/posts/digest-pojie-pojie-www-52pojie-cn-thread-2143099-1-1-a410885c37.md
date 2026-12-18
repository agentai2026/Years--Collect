---
title: "Web to Doc - 网页导出助手：快速将网页导出为Word文档"
published: 2026-12-17
description: "[md]# Web to Doc 网页导出助手：快速将网页导出为 Word 文档 鉴于原帖已无法编辑，这段时间以来，陆续收到好几位朋友的私信和反馈，发现仍有不少朋友需要这个功能，所以重新开帖，方便大家查阅和交流。 [查看原帖](https://www.52pojie.cn/forum.php?mod=viewthr ."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "fy5623121"
sourceLink: "https://www.52pojie.cn/thread-2143099-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143099-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

## Web to Doc 网页导出助手：快速将网页导出为 Word 文档

鉴于原帖已无法编辑，这段时间以来，陆续收到好几位朋友的私信和反馈，发现仍有不少朋友需要这个功能，所以重新开帖，方便大家查阅和交流。

[查看原帖](https://www.52pojie.cn/forum.php?mod=viewthread&tid=2110607)

Web to Doc 支持将网页内容快速导出为 Word 文档，自动适配格式，也支持批量处理。平时整理网页资料时，可以减少复制后格式错乱、反复手动排版和多篇文档归档的麻烦。

### 一、使用方法和演示

#### （一）使用方法

选中网页文本，点击 **导出** 按钮，即可生成 Word 文档。

![](https://ps.ssl.qhimg.com/t0200b2dd03c8b54d73.jpg)

#### （二）使用演示

![](https://i.postimg.cc/y8hKK2yt/cao-zuo-xiao-guo-yan-shi.gif)

### 二、主要功能

#### （一）极简操作，轻松上手

工具栏集成了 **格式设置**、**内容管理** 和 **文档导出** 三个按钮。

![](https://ps.ssl.qhimg.com/t028766c8a12b7e3329.jpg)

#### （二）标准版式，智能适配

- **字体字号**：标题默认使用方正小标宋简体、二号，正文默认使用仿宋_GB2312、三号，均可自定义调整。

- **页面与段落**：可设置首行缩进、行距、段间距、页边距和页码位置。

- **表格**：自动识别网页表格，在 Word 中重建表格并尽量保留原有样式。

- **图片**：批量提取网页正文中的图片，并适配页面尺寸。

- **超链接**：识别带链接的文字，可按需选择是否保留超链接。

- **目录**：支持自动生成文档目录，并可单独设置目录的字体样式。

- **文件命名**：支持自动组合日期、标题等标签，也可添加部门、文件类别等自定义标识。

![](https://ps.ssl.qhimg.com/t021afb2561d9578319.jpg)

#### （三）批量处理，提升效能

可以将多篇网页内容暂存到一起，拖拽调整文章顺序，再按统一格式批量导出 Word 文档。

![](https://i.postimg.cc/sxjFXPNm/pi-liang-cao-zuo.gif)

#### （四）自主设置，效率加倍

可自定义网站禁用名单，按需配置自动暂存、操作快捷键等选项。

![](https://ps.ssl.qhimg.com/t029789d2021aa7e139.jpg)

### 三、核心代码解读

#### （一）获取网页选区

鼠标松开时，`content.js` 会保存选区范围。点击“导出”后，优先用这份范围复制网页节点，这样连图片和表格的结构也能一起取到。

`const selection = window.getSelection();
const range = options.capturedRange ||
    (selection && selection.rangeCount ? selection.getRangeAt(0) : null);
if (range) {
    const tempContainer = document.createElement('div');
    tempContainer.appendChild(range.cloneContents());
    const rich = getTextWithRichContent(tempContainer, {
        saveImages: saveImages, saveTables: saveTables
    });
    // rich 中保存正文和链接，图片与表格另行提取
}`

#### （二）整理内容，交给导出模块

`prepareContentForStorage` 按设置处理选区内容。单篇文章也放进数组，这样直接导出和多篇合并就能共用 `runMergedWordExport`。

`const storageSettings = await loadStorageSettings();
const prepared = await prepareContentForStorage(
    selectedText, selectedImages, storageSettings, capturedRange
);

const exportItem = {
    text: prepared.text,
    images: prepared.images,
    tables: prepared.tables,
    timestamp: Date.now()
};
// 有超链接时另存到 exportItem.links
runMergedWordExport([exportItem]);`

#### （三）将文字排成 Word 段落

`export.js` 收到 `EXPORT_DOCUMENT` 消息后，调用 `createAndDownloadDocx`。下面是其中的文字排版代码，`Paragraph` 负责段落间距、行距和标题级别。

`const sectionChildren = createTextChildren(
    section, settings, sectionRunStyle, sectionLinks
);

const paragraph = new docx.Paragraph({
    children: sectionChildren,
    spacing: {
        before: settings.paragraphSpacingBefore * 20,
        after: settings.paragraphSpacingAfter * 20,
        line: lineSpacingValue.line,
        lineRule: lineSpacingValue.lineRule
    },
    // 省略首行缩进等设置
    heading: isArticleFirstSection
        ? docx.HeadingLevel.HEADING_1 : undefined
});
paragraphs.push(paragraph);`
Word 用 1/20 磅记录段间距，所以段后 6 磅要写成 120。遇到独占一行的 `[image00]` 或 `[table00]` 时，程序会按编号把相应的图片或表格放回正文。

#### （四）生成 DOCX 文件并下载

`docx.Document` 按数组顺序组装正文，并把页脚应用到这一节。

`const doc = new docx.Document({
    // 省略默认样式、纸张和页边距配置
    sections: [{
        footers: footer ? { default: footer } : undefined,
        children: paragraphs
    }]
});`
最后用 `Packer.toBlob` 打包文档，生成临时链接下载。这里合并了两个函数的关键语句，`baseName` 为自定义文件名。

`docx.Packer.toBlob(doc).then(function (blob) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = baseName + '.docx';
    a.click();
    URL.revokeObjectURL(url);
});`
以上代码为节选做了适当简化，省略了部分配置及异常处理逻辑。

完整源码地址：[https://github.com/FunYoung-code/web-to-doc](https://github.com/FunYoung-code/web-to-doc)。

### 四、安装方法

- 从 [蓝奏网盘](https://funyoung.lanzn.com/idIqu4k1kjza) 下载扩展安装包并解压，提取码为 `52pj`。

- 打开浏览器的 **扩展程序** 页面，开启 **开发者模式**。

- 将解压后的扩展文件夹拖入扩展程序页面，完成安装。

>
**安装提示**：如果拖拽 ZIP 文件无效，请先解压，再拖入包含 `manifest.json` 的文件夹。也可以点击 **加载已解压的扩展程序**，选择该文件夹。

![](https://i.postimg.cc/KYz0pqM2/an-zhuang-shi-yi-tu.gif)

---

[查看原文](https://www.52pojie.cn/thread-2143099-1-1.html)
