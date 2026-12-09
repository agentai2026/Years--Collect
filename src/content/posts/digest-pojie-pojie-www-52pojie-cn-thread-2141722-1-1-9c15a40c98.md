---
title: "用 WebSocket 直连 Chrome 调试协议（CDP）：不装 Puppeteer 也做页面自动化"
published: 2026-12-08
description: "[md]写自动化第一反应往往是 Puppeteer 或 Playwright：装依赖、下一份 Chromium，几百 MB 起步。我这边的情况不太一样——Chrome 本来就在跑，里面是一堆开着的登录态和扩展，我只想\\\"另开一个标签页、填点东西、截个图、然后把控制权交回给人\\\"，不想为了这一步再拉一个 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hjl7uqz3mx"
sourceLink: "https://www.52pojie.cn/thread-2141722-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141722-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

写自动化第一反应往往是 Puppeteer 或 Playwright：装依赖、下一份 Chromium，几百 MB 起步。我这边的情况不太一样——Chrome 本来就在跑，里面是一堆开着的登录态和扩展，我只想"另开一个标签页、填点东西、截个图、然后把控制权交回给人"，不想为了这一步再拉一个浏览器实例出来。

所以最后是用 Node 的 `ws` 直接连 CDP 协议，核心逻辑几十行。下面记的都是自己实际踩过的地方。

### 一、先分清两个 WebSocket 地址

Chrome 带 `--remote-debugging-port=9222` 起来之后，调试端口上其实有两套地址：

- `/json/version` → `webSocketDebuggerUrl`：**浏览器级**连接，用来发 `Target.*` 这一类命令

- `/json/list` → 数组，每个标签页各有一条 `webSocketDebuggerUrl`：**页面级**连接，`Runtime.*` / `Page.*` 要连这个

我在这上面卡过最久的一次：拿 `/json/version` 的地址去发 `Runtime.evaluate`，每条命令都回 `Session with given id not found`。连错层级是这一步最常见的错，比语法错误难查得多，因为连接本身是通的。

`# 启动（profile 固定住，别每次换目录，否则渲染结果对不上）
chrome --remote-debugging-port=9222 --user-data-dir="D:\chrome-profile" --no-first-run

# 看浏览器级地址
curl http://127.0.0.1:9222/json/version

# 看所有标签页（type / url / id / webSocketDebuggerUrl）
curl http://127.0.0.1:9222/json/list`

### 二、一个够用的最小客户端

`// cdp.js —— 最小 CDP 客户端
const WebSocket = require('ws');
const http = require('http');
const HOST = '127.0.0.1', PORT = 9222;

function httpJson(path) {
  return new Promise((res, rej) => {
    http.get({ host: HOST, port: PORT, path }, r => {
      let d = '';
      r.on('data', c => (d += c));
      r.on('end', () => { try { res(JSON.parse(d)); } catch (e) { rej(e); } });
    }).on('error', rej);
  });
}

class Session {
  constructor(wsUrl) { this.ws = new WebSocket(wsUrl); this.id = 0; this.pending = new Map(); }
  open() {
    return new Promise((res, rej) => {
      this.ws.on('open', res);
      this.ws.on('error', rej);
      this.ws.on('message', raw => {
        const m = JSON.parse(raw.toString());
        const p = this.pending.get(m.id);
        if (!p) return;
        this.pending.delete(m.id);
        if (m.error) p.rej(new Error(JSON.stringify(m.error)));
        else p.res(m.result);
      });
    });
  }
  send(method, params = {}) {
    const id = ++this.id;
    return new Promise((res, rej) => {
      this.pending.set(id, { res, rej });
      this.ws.send(JSON.stringify({ id, method, params }));
    });
  }
  async evaluate(expression) {
    const r = await this.send('Runtime.evaluate', {
      expression, awaitPromise: true, returnByValue: true
    });
    if (r.exceptionDetails) {
      throw new Error(r.exceptionDetails.text +
        ' | ' + (r.exceptionDetails.exception || {}).description);
    }
    return r.result.value;
  }
  close() { try { this.ws.close(); } catch (e) {} }
}

module.exports = { httpJson, Session };`
`Runtime.evaluate` 有两个参数值得单独说：

- `awaitPromise: true`：页面里写 `await` 的异步表达式能把结果带回来

- `returnByValue: true`：把对象真正序列化回 Node 端；不写的话拿到的只是一个 remote object 引用，我在上面直接取 `r.result.value`

浏览器里读到的 `document.title`、`innerText` 已经是浏览器解码好的字符串；但如果你是自己用 http 拿原始字节，遇到 GBK 页面就得手动解一遍：

`const { TextDecoder } = require('util');
const buf = await rawBody();                    // Buffer
const text = new TextDecoder('gbk').decode(buf); // Node 14+ 自带 full ICU，支持 gbk`

### 三、真花时间的是这几个坑

**1. fetch 拿不到正文。**

有些老站点在返回正文前先跑一段 JS 挑战。直接 `fetch` 拿到的是 `Please enable JavaScript and refresh the page` 的空白页，body 三十多 KB，一个楼层都没有。解法不是去研究挑战算法，而是别用 fetch：让页面自己导航过去，然后轮询等它渲染完。

`await page.send('Page.navigate', { url });
for (let i = 0; i {
      try {
        let len = 0;
        if (document.body) len = document.body.innerText.length;
        return JSON.stringify({ u: location.href, r: document.readyState, len: len });
      } catch(e) { return null; }
    })()`
  );
  if (!st) continue;
  const o = JSON.parse(st);
  if (o.r === 'complete' && o.len > 200) break;   // 长度阈值防空白页
}`
**2. `Page.navigate` 比在页面里写 `location.href` 好用。**

后者也能跳，但导航出问题时返回值不好判断。`Page.navigate` 会返回 `frameId`，真正异常时直接抛 `ProtocolError`，配合上面的轮询更稳。

**3. 填完表单，别再碰那个标签页。**

这条最隐蔽。有些站点用 iframe 套富文本编辑器（UE / kindeditor 这类），编辑器内容是挂在内存里的。我在一次填表时用 `Runtime.evaluate` 往编辑器里写好内容，脚本返回成功、截图确认内容在；接着为了把标签页置前调了一次 `Target.activateTarget`，又 `scrollIntoView` 滚了一下，页面重绘之后编辑器里的内容被清空了，长度从 983 掉回 0——那一步填入命令本身是成功返回的，看不出任何异常。

现在的做法是：填完 → 读回校验 → 截图 → 就停住，激活和滚动都留给使用者。中间任何一步"顺手再看一眼"都可能把东西弄没。

**4. Chrome 进程会被回收。**

用 `child_process.spawn` 起的 Chrome，父进程一退出，浏览器有时也被一起收走，9222 直接 `ECONNREFUSED`。我改成 `spawn(..., { detached: true, stdio: 'ignore' })` 启动，再挂一个 `setInterval` 每 10 秒探一次 `/json/version`，探不到就重新拉起，常驻跑着。顺带一个细节：`detached` 之后父进程结束，Chrome 也可能残留成几个孤儿进程，重启前先确认旧的调试端口确实没人占。

**5. 长任务要分段。**

一个 WebSocket 会话连续跑几十次导航、超过几分钟的时候，连接偶尔会 500。把长流程切成短批次，每批结束就 `close()` 重连，稳定性明显好转。

### 四、拿它做什么

- **批量出图**：本地 HTML 模板固定版式 → `Target.createTarget` 开标签 → `Page.navigate` → 等 `document.fonts.ready` → `Page.captureScreenshot` → 后续拼版导出用 Python + Pillow

- **结构化数据提取**：导航过去后一句 `Runtime.evaluate` 取表格或列表，`returnByValue: true` 直接拿 JSON

- **半自动操作**：脚本负责填表、填验证答案、生成草稿，最后的提交动作留给人点

第三种是我现在最常用的形态：自动化做到"填好待确认"就收手。一是顺手，二是省心——中间不用纠结该不该替人点确认按钮。

`// 开一个标签页，等它出现在 /json/list 里再接页面级连接
const browser = new Session((await httpJson('/json/version')).webSocketDebuggerUrl);
await browser.open();
const { targetId } = await browser.send('Target.createTarget', { url: 'about:blank' });

let tab = null;
for (let i = 0; i  t.id === targetId);
}
const page = new Session(tab.webSocketDebuggerUrl);
await page.open();
await page.send('Page.enable');
await page.send('Runtime.enable');`

### 五、局限

这套东西只对 Chromium 系有效，Firefox 不走 CDP。Chrome 大版本升级如果改了协议字段，也得跟着调。另外稳定性高度依赖 Chrome 进程别被回收，保活那一步不能省。

（代码有 AI 辅助整理和补全；连接层级、GBK 解码、fetch 空白页、填完被清空、进程被回收这几个坑，都是我在实际用的时候一个个试出来的。）

---

[查看原文](https://www.52pojie.cn/thread-2141722-1-1.html)
