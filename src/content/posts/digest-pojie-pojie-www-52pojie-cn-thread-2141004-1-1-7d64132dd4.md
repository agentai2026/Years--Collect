---
title: "刷题助手 v7.0.8"
published: 2026-12-03
description: "[md][md] #"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "WasteRoadJ"
sourceLink: "https://www.52pojie.cn/thread-2141004-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141004-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

[md]

## 刷题助手 v7.0.8 —— 一个 HTML 刷题工具，单文件免安装，支持错题强化 / AI 解析 / P2P 跨设备同步

## 做这个工具的初衷是自己经常各种考试，试过不少刷题软件，都不如意。后来发现 AI 能帮忙写代码，自己纯小白就一点点磨，目前迭代了一百零几个版本，现在分享一下。

### 引言

大家好！之前逛论坛时发现了一款非常实用的刷题小工具（原帖：[题库刷题 v5.0](https://www.52pojie.cn/thread-2021709-1-1.html)），用起来感觉不错，但功能上还有很多可以扩展的空间。联系原作者并获得许可后，我对这款工具进行了大量的二次开发和功能增强。

新版本名为 **刷题助手**，在保留原版简洁易用的基础上，新增了 **本地 IndexedDB 题库缓存、错题强化、P2P 设备直连同步、学习数据趋势分析** 等大量特性。依旧是纯前端、无后端、无需安装，仅仅一个 HTML 文件即可本地离线运行，所有刷题数据保存在浏览器本地，不上传任何第三方服务器。分享给大家。

### 软件截图

![](

![](https://static.52pojie.cn/static/image/common/none.gif)

**Screenshot_2026-11-13-12-31-57-277_mark.via.jpg** *(207.47 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMDU5MnxjZjU4ZGNkM3wxNzk2NDM5NzAxfDB8MjE0MTAwNA%3D%3D&nothumb=yes)

2026-12-3 22:07 上传

" alt="" target="_blank" rel="noopener noreferrer nofollow" />

### 🎯 软件特点

✅ **免安装单文件**：双击用 Chrome / Edge / Via 浏览器打开即用，Windows / 安卓 / iOS 通吃。

✅ **纯本地存储**：数据仅存浏览器（localStorage + IndexedDB），支持加密题库导出，绝不上传服务器。

✅ **海量题型与导入**：支持单选、多选、判断、填空、主观题五种题型，一键导入 Excel（.xlsx/.csv）/ 加密 .enc / URL 题库，自动识别题型与图片。

✅ **多种刷题模式**：顺序/随机练习、刷题/背题切换、自定义范围（未答/错题/收藏/答对自由组合）、全文搜索。

✅ **错题强化**：错题自动收集，可设置连续答对 N 次才移出错题库，彻底消灭薄弱点。

✅ **模拟考试**：自定义抽题范围、各题型数量与分值、限时；打乱选项，交卷后自动判分与回顾。

✅ **AI 智能解析**：兼容 OpenAI 格式与 GET 接口，支持重新解析、新旧解析对比预览；答案不一致时可弹窗同步。

✅ **题库缓存与编辑**：自动缓存最近 10 套题库（LRU 淘汰），在页面内直接编辑题干/选项/答案/解析并自动迁移进度。

✅ **学习分析**：统计总体/按题型/按分类正确率，弱项自动排前；绘制最近 10 次模考成绩趋势折线。

✅ **P2P 跨设备同步**：局域网或公网通过 6 位配对码直连（WebRTC），支持仅进度 / 仅题库 / 一起传，数据不经过任何中转服务器。

✅ **其他实用功能**：深色模式、字体大小/页面宽度调节、答题区固定高度、考试历史记录、练习时自动记忆上次题号与范围。

### 使用说明

#### 快速开始

- 打开 `刷题助手.html`；

- 点击左侧菜单「📥 导入」→「📂 导入本地题库」，选择 Excel / CSV 题库文件；

- 也可以点击「🧪 载入示例题库」体验全部功能；

- 开始刷题！左侧菜单可切换错题库、收藏夹、模拟测试、同步等模式。

#### 题库格式

表头（兼容容错）：`题目内容`、`答案`、`选项1~8`、`题型分类`、`解析`、`题目类型`（可留空自动识别）。可通过软件导出功能获取标准模板。

#### ⚠️ 重要注意事项

- 进度存在浏览器本地。**清理浏览器缓存、无痕模式会导致数据丢失**，重要进度务必定期导出 xlsx 备份。

- 题库内容（含图片）存 IndexedDB，状态存 localStorage。换浏览器、换设备需要用「题库同步」或导出文件迁移。

- AI 解析需自行填写 API-Key，程序本身不提供大模型服务。

- 跨网同步（电脑 WiFi + 手机流量）若失败，需在同步高级设置里填写自建 TURN 中继服务器。

### 🛠️ 核心代码原理解析

挑几段核心实现和大家交流。整个项目全部写在一个 HTML 的 `` 里（IIFE 包裹）。

#### 1. 题库指纹隔离算法（SHA-256 截取）

为了区分不同题库并隔离进度，采用题数 + 前 5 题题干 + 后 5 题题干生成指纹（兼容旧版只含前 5 题的迁移）：

`function computeBankFingerprint(questions){
  if (!questions || !questions.length) return '';
  const count = questions.length;
  const head = questions
    .slice(0, Math.min(5, count))
    .map(q => String(q.题目内容 || '').trim())
    .join('\n');
  const tail = questions
    .slice(Math.max(5, count - 5))
    .map(q => String(q.题目内容 || '').trim())
    .join('\n');
  const seed = count + '::' + head + '::' + tail;
  try {
    return CryptoJS.SHA256(seed).toString().substring(0, 16);
  } catch(e){
    // 兜底：CryptoJS 未加载时用 djb2 简易哈希
    let h = 5381;
    for (let i = 0; i >> 0).toString(16);
  }
}`

#### 2. IndexedDB 题库整条缓存（Promise 封装）

IDB 以 `fingerprint` 为主键，一条 record 存一整套题库内容，超过 10 套按 `lastUsedAt` 淘汰：

`const IDB_NAME = 'PracticeMaster_BankCache';
const IDB_VERSION = 1;
const IDB_STORE = 'banks';
const IDB_MAX = 10;
let _idbPromise = null, _idbUnavailable = false;

/* 打开连接只做一次，后续复用同一个 Promise */
function openDB(){
  if (_idbPromise) return _idbPromise;
  _idbPromise = new Promise((resolve, reject) => {
    let req;
    try {
      if (!window.indexedDB) { _idbUnavailable = true; reject(new Error('IDB_UNAVAILABLE')); return; }
      req = indexedDB.open(IDB_NAME, IDB_VERSION);
    } catch(e){ _idbUnavailable = true; reject(e); return; }
    req.onupgradeneeded = () => {
      try {
        const db = req.result;
        if (!db.objectStoreNames.contains(IDB_STORE)){
          const store = db.createObjectStore(IDB_STORE, { keyPath: 'fingerprint' });
          store.createIndex('lastUsedAt', 'lastUsedAt');
        }
      } catch(e){ console.warn('[IDB] 建库失败：', e); }
    };
    req.onsuccess = () => {
      const db = req.result;
      db.onversionchange = () => { try { db.close(); } catch(e){} _idbPromise = null; };
      resolve(db);
    };
    req.onerror = () => reject(req.error || new Error('IDB_OPEN_FAILED'));
    req.onblocked = () => { /* 其他标签页占用，等待即可 */ };
  }).catch(err => {
    _idbPromise = null;
    console.warn('[IDB] 打开失败，题库缓存功能降级：', err && err.message);
    throw err;
  });
  return _idbPromise;
}

function putBank(record){
  return openDB().then(db => new Promise((resolve, reject) => {
    let tx;
    try { tx = db.transaction(IDB_STORE, 'readwrite'); }
    catch(e){ reject(e); return; }
    tx.objectStore(IDB_STORE).put(record);
    tx.oncomplete = () => resolve(true);
    tx.onerror = () => reject(tx.error || new Error('IDB_PUT_FAILED'));
    tx.onabort = () => reject(tx.error || new Error('IDB_PUT_ABORT'));
  }));
}`

#### 3. 错题强化计数（答错后连续答对 N 次才移出错题库）

刷题助手用的是「错题强化计数」，不是艾宾浩斯 SRS。答错后写入计数，之后每次答对递减，减到 0 才从强化列表移除：

`const correct = checkAnswer(q, ua);
if (state.activeFilter === 'wrong' && state.reinforceCount > 0) {
  if (correct) {
    if (state.wrongReinforce[q._id] === undefined) state.wrongReinforce[q._id] = state.reinforceCount;
    state.wrongReinforce[q._id]--;
    if (state.wrongReinforce[q._id] = state.filteredQuestions.length) state.currentIndex = Math.max(0, state.filteredQuestions.length - 1);
      showToast("已掌握！从强化列表移除。");
    } else {
      showToast(`还需连续答对 ${state.wrongReinforce[q._id]} 次`);
      if (state.currentIndex
状态持久化时按题号存（`_id` 每次导入都会变）：

`function saveBankStateNow(){
  if (!state.currentBankFingerprint) return;
  if (!state.questions.length) return;

  /* 状态用题号存储（_id 每次导入都会变） */
  const status = {};
  state.questions.forEach((q, i) => {
    const st = state.questionStatus[q._id];
    if (st){
      status[String(i + 1)] = {
        correct: !!st.correct,
        timestamp: st.timestamp || Date.now(),
        userAnswer: st.userAnswer || []
      };
    }
  });
  const collected = [];
  state.questions.forEach((q, i) => {
    if (collections.has(q._id)) collected.push(i + 1);
  });
  /* 错题强化计数按题号持久化（_id 每次导入会变） */
  const wrongReinforce = {};
  state.questions.forEach((q, i) => {
    const cnt = state.wrongReinforce[q._id];
    if (cnt !== undefined) wrongReinforce[String(i + 1)] = cnt;
  });

  const all = loadAllBanks();
  all[state.currentBankFingerprint] = {
    fileName: state.currentFileName,
    questionCount: state.questions.length,
    updatedAt: Date.now(),
    status,
    collected,
    wrongReinforce
  };
  pruneBanks(all);
  saveAllBanks(all);
}`

#### 4. P2P 同步：发送端带背压的分片传输

用 PeerJS 建 DataChannel，16KB 一片，利用 `bufferedAmount` 做背压防止爆缓冲：

`async function sendSyncPayload(conn){
  try {
    const fp = state.currentBankFingerprint;
    if (!fp){ setSyncStatus('share', '当前没有题库可共享'); return; }
    const typeEl = document.querySelector('input[name="sync-payload-type"]:checked');
    const payloadType = typeEl ? typeEl.value : 'both';
    let rec = null;
    try { rec = await getBank(fp); } catch(e){ rec = null; }
    const bs = getBankState(fp);
    const fileName = state.currentFileName || (rec && rec.fileName) || '导入的题库';

    const payload = { fingerprint: fp, fileName: fileName, payloadType: payloadType };
    if (payloadType === 'bank' || payloadType === 'both'){
      if (!rec || !rec.questions){ setSyncStatus('share', '本地题库缓存不存在，请先导入题库'); return; }
      payload.questions = rec.questions;
    }
    if (payloadType === 'progress' || payloadType === 'both'){
      payload.status = (bs && bs.status) || {};
      payload.collected = (bs && bs.collected) || [];
      /* ★ 位置随进度走：仅 progress/both 带，bank 不带（分享题库不带私人位置） */
      const pos = getReadingPosition(fp);
      if (pos) payload.position = { lastIndex: pos.lastIndex, lastFilter: pos.lastFilter, updatedAt: pos.updatedAt };
    }

    const b64 = b64EncodeUtf8(JSON.stringify(payload));
    const totalChunks = Math.ceil(b64.length / SYNC_CHUNK_SIZE);
    const qCount = (rec && rec.questionCount) || (payload.questions ? payload.questions.length : 0);
    conn.send({ type: 'meta', fingerprint: fp, fileName: fileName, payloadType: payloadType, questionCount: qCount, totalChunks: totalChunks, totalBytes: b64.length });

    for (let i = 0; i  1024 * 1024){ await new Promise(r => setTimeout(r, 200)); waited += 200;
        if (waited >= 5000){ conn.send({ type: 'ping' }); waited = 0; }
      }
      conn.send({ type: 'chunk', index: i, data: b64.slice(i * SYNC_CHUNK_SIZE, (i + 1) * SYNC_CHUNK_SIZE) });
      const pct = Math.round((i + 1) / totalChunks * 100);
      updateSyncProgress(pct, false);
      setSyncStatus('share', '已连接，正在传输 ' + pct + '%…');
    }
    conn.send({ type: 'done' });
    setSyncStatus('share', '传输完成，等待对方确认…');
  } catch(e){
    console.warn('[SYNC] 发送失败：', e);
    setSyncStatus('share', '发送失败：' + (e && e.message ? e.message : '未知'));
  }
}`

#### 5. 学习分析：正确率升序 + 测试成绩趋势折线

按题型/分类算当前状态正确率，从低到高排序，弱项排头：

`function renderAnBar(label, s){
  const rate = s.answered > 0 ? Math.round(s.correct / s.answered * 100) : 0;
  const w = s.answered > 0 ? Math.max(rate, 3) : 0;   /* 最小 3% 让 0 以外的可见 */
  const color = s.answered === 0
    ? '#9ca3af'
    : (rate >= 80 ? '#10b981' : rate >= 60 ? '#f59e0b' : '#ef4444');
  const fillText = s.answered > 0 ? rate + '%' : '';
  return `
    ${escapeHtml(label)}

      ${fillText}

    ${s.correct}/${s.answered}

`;
}

function buildTestTrendHtml(){
  let arr = [];
  try {
    const fp = state.currentBankFingerprint || '__no_fingerprint__';
    const all = loadAllTestHistory();
    arr = Array.isArray(all[fp]) ? all[fp] : [];
  } catch(e){ return ''; }
  if (!arr.length) return '';

  const recent = arr.slice(0, 10).slice().reverse();  /* 最近10次，按时间旧→新 */
  const rates = recent.map(r => {
    if (r.totalScore > 0) return Math.max(0, Math.min(100, Math.round(r.earned / r.totalScore * 100)));
    if (r.questionCount > 0) return Math.max(0, Math.min(100, Math.round(r.correct / r.questionCount * 100)));
    return 0;
  });

  const W = 300, H = 90, PX = 8, PY = 8;
  const pts = rates.map((v, i) => ({
    x: PX + (W - 2*PX) * (recent.length === 1 ? 0.5 : i / (recent.length - 1)),
    y: H - PY - (H - 2*PY) * (v / 100),
    v: v
  }));
  const poly = pts.map(p => p.x.toFixed(1) + ',' + p.y.toFixed(1)).join(' ');
  const dots = pts.map(p => ``).join('');
  const latest = rates[rates.length - 1];
  const best = Math.max.apply(null, rates), worst = Math.min.apply(null, rates);

  return `测试成绩趋势

    最近 ${recent.length} 次测试 · 最新 **${latest}%** · 最高 ${best}% · 最低 ${worst}%

      ${dots}

`;
}`

### 与原版对比

功能
原版（v5.0）
现版（PracticeMaster v7.0.8）

存储架构

---

[查看原文](https://www.52pojie.cn/thread-2141004-1-1.html)
