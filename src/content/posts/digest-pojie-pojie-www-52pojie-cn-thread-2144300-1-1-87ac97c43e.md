---
title: "批量任务的中断续跑：状态落盘、退避重试与 CDP 重连"
published: 2026-12-24
description: "[md]## 一、先说清楚问题：不是脚本不干活，是干到一半\\\"人没了\\\" 我这边跑的活基本是一批一批的：几十个页面，每页要截图、要抓 DOM、要下载东西，然后落盘。刚开始就是一个 `for` 循环串着跑，每个任务外面 `try/catch` 一把，失败就 `console.error` 一下继续下一个 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hjl7uqz3mx"
sourceLink: "https://www.52pojie.cn/thread-2144300-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144300-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

### 一、先说清楚问题：不是脚本不干活，是干到一半"人没了"

我这边跑的活基本是一批一批的：几十个页面，每页要截图、要抓 DOM、要下载东西，然后落盘。刚开始就是一个 `for` 循环串着跑，每个任务外面 `try/catch` 一把，失败就 `console.error` 一下继续下一个。

跑了几天就撞上两个很烦的场景。

一个是**跑到一半整体停了**：Chrome 进程被回收、笔记本合盖休眠、网口闪一下，脚本直接死掉。前面已经成功的几十个任务，状态全在内存里，一重启就归零，只能从头再跑一遍。

另一个是**重跑的时候不知道哪些已经做过了**。状态没落盘，只能靠"输出文件在不在"来猜。可有些任务产出的不是文件而是状态（比如某一步只需要执行一次、或者需要拿到一个会话句柄），猜不出来。

所以这帖讲的是我后来怎么把它改成**能中断、能恢复、重跑不重复**的。技术栈就三样：Node.js、一份 JSON 状态文件、裸 CDP（不装 Puppeteer）。没有高深的理论，都是踩出来的。

### 二、最小可用方案：一张任务表 + 一个幂等键

核心就两个东西。

**任务表**用 JSON Lines 存，一行一个任务，追加写：

`{"id":"job_0007","key":"a1f3c9d2e0b4","status":"done","attempts":1,"ts":1735012345.6}
{"id":"job_0008","key":"7c2b8e55a910","status":"failed","attempts":3,"ts":1735012399.1}`
**幂等键**用来判断"这个任务是不是已经做过了"。我一开始用序号当键，后来发现不行——中途往任务列表里插一条，后面所有序号都会漂移，之前跑过的对不上号。

改成用「任务类型 + 关键参数」算哈希：

`const crypto = require('crypto');

function taskKey(kind, params) {
  const canon = Object.keys(params).sort()
    .map(k => k + '=' + String(params[k])).join('&');
  return crypto.createHash('sha1').update(kind + '|' + canon).digest('hex').slice(0, 12);
}`
`sort()` 那步别省。参数顺序不同但内容一样时，不排序就会算出两个不同的键，重跑时同一个任务会被当成两个。

恢复的时候把状态文件读进来，建一个 `key -> status` 的表，只挑 `status !== 'done'` 的任务继续跑。`failed` 的也重跑，但 `attempts` 会累加。

### 三、状态文件必须原子写：先写 .tmp 再 rename

这一步是踩出来的。我原来直接 `fs.writeFileSync(path, line)` 往文件尾部追加，有一次进程正好死在写入中间，文件末尾多出半截 JSON。

结果就是下次启动 `JSON.parse` 直接抛异常，后面所有任务的状态全读不出来——恰好等于这一节要解决的问题被自己制造了一遍。

改成先写临时文件，再 `rename` 覆盖：

`function appendLine(file, obj) {
  const tmp = file + '.tmp';
  const fd = fs.openSync(tmp, 'w');
  try {
    fs.writeSync(fd, JSON.stringify(obj) + '\n');
    fs.fsyncSync(fd);
  } finally {
    fs.closeSync(fd);
  }
  fs.renameSync(tmp, file);
}`
`rename` 在同一个文件系统内是原子的，读者要么看到完整的旧内容，要么看到完整的新内容，不会看到中间的半截。`fsyncSync` 那行可以省，但省了之后断电可能丢最后一次写——我这批任务不涉及断电场景，所以留着。

写完一次 `rename`，整个状态文件就换成新的了。因为是整份重写而不是真追加，文件不会无限增长；一份几百条任务的表也就几十 KB。

### 四、重试不是死循环：指数退避加抖动

失败重试最直觉的写法是 `catch` 里 `setTimeout` 一秒再试。这个在小规模下能跑，但有两个问题。

**问题一**：目标彻底不可用的时候，会变成无意义的死循环。

**问题二（更要命）**：一批任务同时失败时，不做处理的话，它们会整齐地在第 1 秒集体重试、再集体失败、再集体重试——互相踩。

改法是指数退避加随机抖动：

`function backoff(attempt, base = 500, cap = 30000) {
  const raw = Math.min(cap, base * Math.pow(2, attempt));
  return Math.round(raw * (0.7 + Math.random() * 0.6));
}`
`base * 2^attempt` 让第 1、2、3、4 次重试的间隔大致是 0.5s、1s、2s、4s，到 `cap` 封顶 30 秒。后面那坨 `0.7 + Math.random() * 0.6` 是抖动，落在原始值的 70% 到 130% 之间。

抖动的意义是**打散同步**：原本 20 个任务会在同一毫秒醒来，现在它们散开在 1.3 秒的窗口里，先后顺序也随机，不会每次都撞在同一个点上。

另外把 `attempts` 记进状态文件，重启之后能接着用上一次的退避次数，而不是从头开始退避。

### 五、CDP 客户端最容易踩的坑：连接断了怎么接回去

裸 CDP 有一条 WebSocket 连接对应一个标签页。Chrome 被回收、或者标签页被关掉，socket 会直接 close，客户端这边表现为连接断了。

坑在于**断了以后不能拿原来的 targetId 去找**。同一个 URL 重新开出来是一个新的 target，targetId 变了。我一开始缓存了 targetId 当身份，结果重连之后对着一个不存在的 target 发命令，命令直接被丢弃，还以为是自己代码的 bug。

正确的做法是重新拉一次列表，用 URL 和类型去认：

`async function httpJson(url) {
  return new Promise((resolve, reject) => {
    http.get(url, res => {
      let d = '';
      res.on('data', c => d += c);
      res.on('end', () => { try { resolve(JSON.parse(d)); } catch (e) { reject(e); } });
    }).on('error', reject);
  });
}

async function rebind(wantUrlPart) {
  const list = await httpJson('http://127.0.0.1:9222/json/list');
  const hit = list.find(t => t.type === 'page' && String(t.url).includes(wantUrlPart));
  if (!hit) throw new Error('target not found: ' + wantUrlPart);
  return { targetId: hit.id, wsUrl: hit.webSocketDebuggerUrl };
}`
同时在根连接上挂 `Target.setDiscoverTargets`，监听 `Target.detachedFromTarget` 事件，这样标签页被关掉的那一刻就知道该重连，而不是等下一条命令超时才发现。

还有一点：Chrome 整个被回收之后，`http://127.0.0.1:9222/json/list` 这条路本身也会连不上（`ECONNREFUSED`）。这时候要先确认调试端口还活着，再谈重连。我现在的做法是外面套一层循环，探测端口，端口不通就拉起一个新的 Chrome 实例，起来之后再 `rebind`。

### 六、插桩的静默失效：Page.addScriptToEvaluateOnNewDocument 未必注入

这一节是我在这套东西上花时间最多的一次弯路，值得单独写。

我一开始用 `Page.addScriptToEvaluateOnNewDocument` 往每个新页面里塞一段拦截代码，用来统计某个按钮被点了多少次。它调用成功，返回了一个 identifier，看起来一切正常。

但后来去页面里读那个计数器，值一直是 0。查下来发现：接口返回了 identifier，**脚本却根本没注入**。判断依据是页面里预留的标记变量 `window.__PRELOAD_MARK` 是 `null`，而点击事件计数从头到尾没动过。

换成 `Runtime.evaluate` 在当前文档上实时注入，同样的代码就进去了。这条路是可靠的。

但这里有个比这个 bug 本身更值钱的教训：

>
**插桩之后必须先自检它真的装上了**，再拿它当证据。

我因为没做这个自检，连续三轮拿着"事件数 = 0"这个假阴性往下推，先后否定了好几个看起来很合理的解释，最后写出了一份结论完全错的根因分析。真正的问题不在被观测的对象上，在观测手段本身。

现在我的流程固定成这样：装插桩 → 手动触发一次 → 看计数器有没有变化 → 变化了才继续往下查。计数不变就说明插桩没生效，此时任何"没发生"的结论都不成立。

### 七、判定"这页真的好了"要落到可回读的量上

跑批最容易出的另一种错，是**把"没出错"当成"成功了"**。脚本没抛异常，但页面其实是空的、或者只加载了一半。

我最后收敛到三层判定：

**第一层，`document.readyState`**。`Runtime.evaluate` 里读一次，等于 `complete` 才往下走。

这里补一个参数：`Runtime.evaluate` 默认是不等 Promise 的，表达式里写了个 `async` 函数的话，返回的会是那个 Promise 对象本身而不是结果，得再取一次 `.result`。我改成带上 `awaitPromise: true` 和 `returnByValue: true`，这样一次调用就能直接拿到求完的值，省掉一层解包。

**第二层，请求计数不再增长**。先 `Network.enable`，然后在 WebSocket 上收 `Network.loadingFinished` 事件，记一个已完成请求数。等这个数连续两次采样都不变，才认为网络层面静下来了。这个比单纯 sleep 几秒靠谱得多——页面里那些懒加载的资源，固定 sleep 是猜的。

**第三层，业务关键节点存在**。这个跟具体任务有关，比如页面里必须至少有一个符合某个选择器的元素：

`const ready = await evalJson(ws, `(()=>{
  const n = document.querySelectorAll('[id^=pid]').length;
  return JSON.stringify({
    state: document.readyState,
    nodes: n,
    title: document.title
  });
})()`);`
三层里第一层最容易过，第二层能把"半加载"筛掉，第三层才真正确认拿到的是要的东西。

### 八、把重试和续跑拼起来

到这一步，各零件都齐了。调度循环大概是这么拼的（骨架，省略了业务部分）：

`async function runBatch(tasks, handler) {
  const done = loadDoneKeys();          // 从状态文件恢复
  for (const t of tasks) {
    if (done.has(t.key)) continue;      // 已经成功过，跳过
    let attempt = 0;
    for (;;) {
      try {
        const out = await handler(t);
        appendLine(STATE_FILE, {
          id: t.id, key: t.key, status: 'done',
          attempts: attempt + 1, ts: Date.now() / 1000
        });
        break;
      } catch (e) {
        attempt++;
        appendLine(STATE_FILE, {
          id: t.id, key: t.key, status: 'failed',
          attempts: attempt, ts: Date.now() / 1000
        });
        if (attempt >= MAX_ATTEMPTS) break;   // 放弃，交给下一轮
        await sleep(backoff(attempt));
      }
    }
  }
}`
注意 `done` 这个集合是在循环外面读的——每完成一个任务就往里加一个 key，这样同一批任务里出现重复项时，后面那个会被直接跳过，而不是重跑一遍。

### 九、几个看起来像小事、实际上卡过我的细节

**单个任务必须有超时**。否则一个卡死的页面能把整批拖住。我用 `Promise.race` 自己实现一个超时，超时之后不光是放弃这个任务，还得把那个标签页 `Target.closeTarget` 关掉，不然标签页越堆越多，最后几十个标签页互相抢焦点。

**日志要带 runId**。每次跑批生成一个 runId 写进每一行日志，重启之后靠 runId 就能把一次运行的历史和下一次接上。少了这个，跨重启的日志根本读不下去。

**参数别硬编码**。任务列表从命令行读，路径、并发数、重试上限都用 `process.argv` 传。改参数不用改代码，也就不用重新测一遍。

**写日志和写状态分开**。日志是给人看的，可以随便写；状态文件是给机器读的，只写那些恢复时真正需要的字段。我早期把整个任务参数塞进状态行，文件一下子大了几十倍。

### 小结

整套东西的核心其实就一句话：**把"我以为做完的事"落到磁盘上，让下一次运行能读回来。**

脚本跑不动的绝大多数原因，不是代码逻辑不对，而是进程、浏览器、网络这三样里总有一样会中途消失。状态落盘 + 幂等键 + 退避重试 + CDP 重连，这四样凑齐之后，任务就可以随便中断了——中断一次只是多花点时间重跑，已经做过的部分不会白做。

（全文由 AI 辅助整理成文；状态文件原子写、退避抖动、targetId 不能当身份、`Page.addScriptToEvaluateOnNewDocument` 静默失效这几条，都是我在实际跑批和调试时被坑过之后才补上的。）

---

[查看原文](https://www.52pojie.cn/thread-2144300-1-1.html)
