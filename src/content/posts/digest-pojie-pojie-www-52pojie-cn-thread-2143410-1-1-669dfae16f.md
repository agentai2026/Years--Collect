---
title: "网盘分享链接失效巡检助手：定时检测 + PushPlus 微信通知（附源码）"
published: 2026-12-19
description: "【软件名称】PanCheck 网盘巡检助手（PanCheckWatch）【开发语言】Python 3.10（运行期仅标准库 + tkinter，零第三方依赖；打包用 PyInstaller）【运行平台】Windows 10 / 11 x64【项目声明】源码由 AI 辅助生成（按版规 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "梦想挨踢"
sourceLink: "https://www.52pojie.cn/thread-2143410-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143410-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

【软件名称】PanCheck 网盘巡检助手（PanCheckWatch）【开发语言】Python 3.10（运行期仅标准库 + tkinter，零第三方依赖；打包用 PyInstaller）【运行平台】Windows 10 / 11 x64【项目声明】源码由 AI 辅助生成（按版规不使用原创标签）；检测引擎来自开源项目 PanCheck（作者 qianxunbainian，MIT 协议），本人负责定时调度、状态管理、推送与界面整合一、前言------------------------------------------------------------平时收集网盘资源，分享链接经常悄无声息就失效了，等真正要用时才发现打不开。开源项目 PanCheck 已经实现了对夸克、UC、阿里云盘、百度、115、123云盘、天翼、迅雷、光鸭、移动云盘等网盘分享链接的失效检测，但它是 Web 服务形态，用起来需要另开页面手动点，也不带「定时监控 + 消息通知」。所以我写了这个 Windows 桌面小工具 PanCheckWatch：把 PanCheck 的检测引擎原样内嵌进程序，维护一份监控链接列表，按设定间隔自动循环巡检；当链接出现「有效 → 失效」或「失效 → 恢复有效」的状态变化时，通过 PushPlus 推送到微信。程序打包成单文件 exe，双击即用，不需要装 Python，也不需要 Docker。二、功能特点------------------------------------------------------------1. 定时循环巡检：间隔 5 ~ 1440 分钟可设（默认 60 分钟），到点自动跑一轮，   界面实时显示下次检测倒计时，可随时暂停/继续或手动「立即检测」。2. 界面直接管理链接：粘贴带链接的整段文案，自动提取链接和「提取码: xxxx」；   支持导入 txt、统一提取码、右键复制/打开/删除，列表按状态着色排序。3. 状态变化才提醒：首次检测只建立基线，不把旧死链当新失效刷屏；   「有效 → 未知」这类临时网络波动不打扰，只对「有效 &#8596; 失效」的真实   状态迁移推送，附带资源标题、链接、提取码、判定原因。4. 三种通知策略：   · 仅状态变化时推送（推荐）   · 每轮检测后推送汇总报告（含有效/失效/未知清单）   · 仅出现失效时推送5. 三态保守判定：沿用引擎原则——只有网盘官方接口明确返回失效信号才判「失效」，   验证码、限流、超时等一律报「未知」，宁可报未知也不误杀活链接。6. 每轮真实请求：巡检时强制走真实检测，不使用引擎自带的 48 小时结果缓存，   保证每轮读到的都是当下状态。7. 省心细节：配置/列表本地 JSON 持久化、运行日志、开机自启、单实例防多开、   单文件 exe 免安装。三、运行截图------------------------------------------------------------

![](https://static.52pojie.cn/static/image/common/none.gif)

**01-主界面.png** *(67.31 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNDcyMXxiMjljYTQzMXwxNzk3NzM1NzUzfDB8MjE0MzQxMA%3D%3D&nothumb=yes)

2026-12-19 14:38 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**02-设置窗口.png** *(55.32 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNDcyMnxlYTUyMzE0OHwxNzk3NzM1NzUzfDB8MjE0MzQxMA%3D%3D&nothumb=yes)

2026-12-19 14:38 上传

四、实现思路与核心代码------------------------------------------------------------整体分四层：检测引擎（pc）→ 巡检执行器 → 状态机与通知 → 定时调度 + GUI。1. 内嵌检测引擎   pancheck_engine.py 是 PanCheck 的原版 app.py（未作改动），提供：   · pc.extract_links(text)   从整段文案提取链接与提取码   · pc.detect_provider(url)  识别网盘类型   · pc.check_one(item)       单条检测，返回 {status, reason, title, provider...}   · pc.PROV_CAPS             各网盘并发上限（百度/迅雷 10、光鸭 12、夸克/UC 16、其他 20）   · pc.store_key(url)        链接归一化（用于去重）   程序启动时把环境变量 PANCHECK_STORE 指到用户数据目录，避免引擎往只读目录写文件。2. 按网盘分组并发检测（真实请求，不走缓存）   为了不把引擎的单条缓存当巡检结果，没有直接调它的 /api/check，而是按它的并发   策略重写了执行器：同一网盘的链接分到同组、各组独立线程池，慢网盘不堵快网盘，   全部完成后按原顺序返回，并通过回调上报进度给界面。
def check_all_fresh(items, progress=None):

"""对所有条目做一次真实检测（不读缓存），返回与 items 等长的结果列表"""

results = [None] * len(items)

groups = {}

for i, it in enumerate(items):

prov = pc.detect_provider(it['url'])[0]

groups.setdefault(prov, []).append(i)

total, done, lock = len(items), 0, threading.Lock()

`   def run_group(prov, idxs):
       nonlocal done
       with ThreadPoolExecutor(max_workers=pc.PROV_CAPS.get(prov, 20)) as ex:
           futs = {ex.submit(pc.check_one, {'url': items[i]['url'],
                                           'password': items[i].get('password', '')}): i
                   for i in idxs}
           for fut in as_completed(futs):
               i = futs[fut]
               try:
                   r = fut.result()
               except Exception as e:
                   r = {'url': items[i]['url'], 'status': 'unknown',
                        'reason': f'检测异常: {e}', 'title': ''}
               results[i] = r
               if progress:
                   with lock:
                       done += 1
                       progress(done, total, r)

   with ThreadPoolExecutor(max_workers=min(len(groups), 8)) as gex:
       list(gex.map(lambda kv: run_group(kv[0], kv[1]), groups.items()))
   return results`

3. 状态机：只对「有效 &#8596; 失效」的真实迁移报警

   每条记录持久化 status（pending / alive / dead / unknown），每轮结束后逐条对比

   旧状态与新状态：

   · pending → 任何状态：首次检测，只建立基线，不推送；

   · alive &#8596; dead：真实状态变化，进入 changes 列表，触发提醒；

   · alive → unknown / unknown → alive 等：视为波动或恢复，不作为失效报警

     （unknown → dead 会正常报「新失效」）。

   这样既不会把刚添加的老死链当新失效，也不会被一次网络超时刷屏。

## run_round 核心（节选）

results = check_all_fresh(items, progress)

now = time.time()

changes = []

for it, r in zip(items, results):

cur = by_id.get(it['id'])

if cur is None:            # 检测期间被用户删除

continue

old = cur.get('status', 'pending')

new = r.get('status', 'unknown')

cur['status'] = new

cur['reason'] = r.get('reason', '') or ''

if r.get('title'):

cur['title'] = r['title']

cur['checked_at'] = now

if old in ('alive', 'dead', 'unknown') and new != old and new in ('alive', 'dead'):

changes.append({'item': dict(cur), 'old': old, 'new': new})

4. 通知策略分发 + PushPlus 推送

   按设置项 mode 决定是否推、推什么：always 每轮推汇总；change 有 changes 才推；

   dead 只看新失效的 changes。推送走 POST https://www.pushplus.plus/send，

   JSON 提交 token / title / content / template（可选 topic），返回 code=200 视为受理。

PUSHPLUS_URL = '[https://www.pushplus.plus/send](https://www.pushplus.plus/send)'

def pushplus_send(token, title, content, template='markdown', topic='', timeout=20):

payload = {'token': token.strip(), 'title': title[:100],

'content': content, 'template': template or 'markdown'}

if topic and topic.strip():

payload['topic'] = topic.strip()

req = urllib.request.Request(

PUSHPLUS_URL,

data=json.dumps(payload, ensure_ascii=False).encode('utf-8'),

headers={'Content-Type': 'application/json'},

method='POST')

with urllib.request.urlopen(req, timeout=timeout) as resp:

data = json.loads(resp.read().decode('utf-8', 'replace'))

if data.get('code') != 200:          # 如 903=令牌不正确，写进运行日志

raise PushError(f"code={data.get('code')} {data.get('msg', '')}")

return data

  推送正文用 markdown 模板拼装，例如变化提醒：

   ## 网盘链接状态变化

   **检测时间**：2026-12-19 14:32:46

   **本轮汇总**：共 5 条 · &#9989; 有效 2 · &#10060; 失效 2 · &#10067; 未知 1

   ### &#10060; 新失效（1）

   - **[百度] 示例教程合集**

     - 链接：https://pan.baidu.com/s/1AbCdEfGhIjK　提取码：1234

     - 说明：分享已取消

5. 定时调度

   一个后台线程负责等待与触发：手动「立即检测」、到达下次时间、或暂停/设置变更

   都通过 Event 唤醒；每轮结束重新计算 next_run_at = now + 间隔；用非阻塞锁

   防止上一轮未结束时重复触发。界面每 500ms 刷新倒计时文案。

def _scheduler_loop(self):

while not self.stop_evt.is_set():

if self.manual_pending:                 # 手动触发

self.manual_pending = False

self.run_round()

if self.running:

self.next_run_at = time.time() + self.cfg['interval_min'] * 60

continue

if not self.running or self.next_run_at is None:

self.wake_evt.wait(0.5); self.wake_evt.clear(); continue

if time.time() >= self.next_run_at:     # 到点自动检测

self.next_run_at = None

self.run_round()

if self.running:

self.next_run_at = time.time() + self.cfg['interval_min'] * 60

continue

self.wake_evt.wait(min(self.next_run_at - time.time(), 0.5))

self.wake_evt.clear()

6. 界面

   tkinter + ttk，全部 UI 更新走主线程；后台线程只往 queue.Queue 投递

   log / progress / round_done / test_result 事件，主线程每 100ms 取一次，

   避免跨线程操作控件。Treeview 显示 状态/网盘/标题/链接/提取码/判定说明/上次检测，

   按状态用 tag 着色。

五、打包为单文件 exe
py -3.10 -m PyInstaller --noconfirm --clean --onefile --windowed ^

--name PanCheckWatch --icon assets\icon.ico ^

--add-data "assets/icon.png;assets" main.py

产物 dist\PanCheckWatch.exe 约 10 MB，双击运行。

六、使用说明（简版）

------------------------------------------------------------

1. 双击 PanCheckWatch.exe。

2. 点右上角「设置」→ 填 PushPlus Token（pushplus 官网微信扫码后在「一对一消息」

   页复制）→ 点「发送测试消息」，微信收到后保存。

3. 点「添加链接」粘贴带链接的文案（或「导入文本」选 txt）→ 确定，程序立即检测

   一轮并建立基线。

4. 之后保持运行即可，按间隔自动巡检，状态变化推送到微信；可勾选开机自启。

配置与列表保存在当前用户 AppData\Roaming\PanCheckWatch 下（config.json、

state.json），设置窗口底部有「打开目录」按钮。

七、声明

------------------------------------------------------------

1. 检测引擎来自开源项目 PanCheck（作者 qianxunbainian，MIT 协议），版权归原作者，

   本程序仅做桌面化封装与定时通知扩展，附带的 LICENSE-pancheck.txt 为原协议。

2. 本软件仅供学习交流与技术研究，请于下载后 24 小时内删除，不得用于任何商业

   或非法用途。

3. 判定结果来自各网盘公开接口的即时响应，不保证与网盘官方最终处理一致；

   链接是否有效请以网盘官方页面为准。

附件：

![](https://static.52pojie.cn/static/image/filetype/zip.gif)

[PanCheckWatch 源码.zip](forum.php?mod=attachment&aid=MjkwNDcyNHw3NDhiYzRlZHwxNzk3NzM1NzUzfDB8MjE0MzQxMA%3D%3D)

*(1.63 MB, 下载次数: 22)*

2026-12-19 14:43 上传

点击文件名下载附件

下载积分: 吾爱币 -1 CB

（内含 main.py、pancheck_engine.py、assets 图标、

      LICENSE-pancheck.txt）

---

[查看原文](https://www.52pojie.cn/thread-2143410-1-1.html)
