---
title: "[Windows] DeskLink v1.1.2 — 单文件绿色版网页远程桌面（含源码）"
published: 2026-11-30
description: "【软件名称】DeskLink 【软件版本】v1.1.2 【软件大小】21.9 MB（单文件 exe） 【运行环境】Windows 10 / 11 x64 【界面语言】简体中文 【安装方式】绿色免安装，双击即用 【授权】免费，附带完整源码 一、这东 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "clemmenson"
sourceLink: "https://www.52pojie.cn/thread-2140335-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140335-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

【软件名称】DeskLink

【软件版本】v1.1.2

【软件大小】21.9 MB（单文件 exe）

【运行环境】Windows 10 / 11 x64

【界面语言】简体中文

【安装方式】绿色免安装，双击即用

【授权】免费，附带完整源码

**一、这东西是干什么的**

在被控电脑上运行一个 exe，然后用任意浏览器打开 https://IP:端口，输入配对码和密码，就能看到并操作那台电脑的桌面。

控制端不需要装任何东西，不用注册账号，也不用经过第三方服务器中转。连接是浏览器和被控端直接建立的。

和 ToDesk、向日葵、RDP 相比，它有几个不同：
控制端零安装，只要能开浏览器就行，公司电脑装不了软件的时候比较方便；单文件、绿色，退出后不留东西，默认不写注册表、不开机自启（可选）；不用 3389，不走 RDP 协议，也就没有 RDP 指纹；带设备指纹白名单，只有你在主机上点过"授权"的设备才能进；可以装一个 SYSTEM 服务，装了之后锁屏界面和 UAC 弹窗也能远程操作。

**二、功能清单**
网页端实时画面（MJPEG，帧率、画质、分辨率可调，最高 30fps）鼠标（左/右/中键、滚轮、双击、拖拽）和键盘全量转发组合键可用，Ctrl+C/V/A/Z/S 以及绝大多数 Ctrl/Alt 组合都能送到主机中文输入法可用：主机切到中文后，网页里敲拼音，候选框在远程画面里弹出，空格/数字选词剪贴板文本双向同步：主机 Ctrl+C 自动回到本机，本机 Ctrl+V 的内容自动送进主机多显示器（按虚拟桌面整体映射，等比缩放）触屏手机上支持单指点击/拖动、双指滚轮工具条：全屏、画质、帧率、Ctrl+Alt+Del 替代（任务管理器）、剪贴板面板、断开主机端：设备授权列表（可逐个撤销）、端口可改、随机强密码生成、运行日志可选服务：锁屏画面查看 + 网页一键解锁、UAC 安全桌面操作自动写 Windows 防火墙规则，改端口会同步更新

**三、怎么用**
双击 DeskLink.exe。首次会弹一次 UAC，程序要管理员权限才能写防火墙规则、装可选服务，点"是"。点左上角蓝色大按钮"开启远程访问"，按钮变红、右上角变绿，上方会列出访问地址。浏览器打开那个地址（自签证书会提示不安全，点"高级"→"继续前往"），输入主机上显示的 6 位配对码，再输入访问密码，就能进桌面了。

密码首次运行随机生成，18 位，含大小写数字符号，可以在"设置"里改，也可以点"随机强密码"重新生成。

**公网和动态 IP 怎么连：**&#8203; 程序监听 0.0.0.0，内网直接填内网 IP；公网需要路由器把端口映射到这台机器，UPnP 或手动端口转发都行；动态 IP 就用 DDNS 域名，访问 https://你的域名:端口，端口号自己记住。

**想让锁屏/UAC 也能操作：**&#8203; 切到"锁屏控制"页，点"安装并启动服务"，会再弹一次 UAC，状态变成"运行中 · 安全桌面代理：已连接"。这时填一次 Windows 登录密码保存（DPAPI 加密），之后远程遇到锁屏，网页会自动弹解锁面板，点一下就能进桌面。不想用了点"停止并停用服务"，即时生效。

**四、安全设计**

远程桌面最怕的就是挂在公网上被人扫到，这块的取舍都写在下面：
密码用 PBKDF2-SHA256，26 万次迭代加随机盐，配置文件里看不到明文。设备指纹白名单：网页首次访问要提交设备指纹（UA、屏幕、时区、渲染特征等哈希），主机端人工点"授权"后才入库；之后登录要 device_id 和指纹双匹配，换设备、改指纹都进不去，已授权设备可随时撤销。配对码是 6 位一次性入口码，只在主机界面显示，可一键刷新，防止"知道地址就能试密码"。防爆破：连续失败 8 次锁定 15 分钟；登录会话是随机 sid 加 HttpOnly Cookie，另外校验 Origin 和自定义头，挡掉 CSRF 和顺手脚本扫描。传输用 TLS 1.2+ 自签名证书（含主机名与本机所有 IP 的 SAN），响应头不带 Server 版本信息。服务面最小：可选服务只做"拉代理 + 看门狗"，不监听任何端口，唯一接口是需要预共享密钥的本地命名管道，且校验对端必须是 SYSTEM、exe 路径一致。解锁密码用 Windows DPAPI 加密存储，换机器、换用户都解不开。不做任何隐藏行为：没有开机自启（勾选才写一条 HKCU Run）、没有后台静默、没有远程下发指令的通道，日志全部落在 exe 同目录的 DeskLink.log。

源码都在开发包里（Python 3.12 + PyInstaller，约 3000 行），觉得自己被打包过的 exe 不放心，可以自己用 build.bat 重新编译。

**五、软件截图**主界面：设备授权页，当前配对码、已授权设备列表

![](https://static.52pojie.cn/static/image/common/none.gif)

**01-主界面.png** *(48.08 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTU1NHxjYWE2ODJlYnwxNzk2MDExMjQ4fDB8MjE0MDMzNQ%3D%3D&nothumb=yes)

2026-11-30 10:00 上传

设置页：端口、帧率、画质、剪贴板、开机自启

![](https://static.52pojie.cn/static/image/common/none.gif)

**02-设置页.png** *(55.84 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTU1NXw0ZDk2ZjQxMHwxNzk2MDExMjQ4fDB8MjE0MDMzNQ%3D%3D&nothumb=yes)

2026-11-30 10:00 上传

网页登录页：配对码 + 密码

![](https://static.52pojie.cn/static/image/common/none.gif)

**03-网页登录.png** *(147.22 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTU1Nnw0M2UzODExNHwxNzk2MDExMjQ4fDB8MjE0MDMzNQ%3D%3D&nothumb=yes)

2026-11-30 10:01 上传

锁屏控制页：服务状态"运行中 · 安全桌面代理：已连接"

![](https://static.52pojie.cn/static/image/common/none.gif)

**04-锁屏控制.png** *(68.41 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTU1N3xhMGJjODFhZHwxNzk2MDExMjQ4fDB8MjE0MDMzNQ%3D%3D&nothumb=yes)

2026-11-30 10:01 上传

**六、已知限制**
Ctrl+Alt+Del 模拟不了。这是 Windows 内核限制，任何用户态程序都做不到，商业远控是装驱动或凭证提供程序绕的。需要任务管理器时用工具条上的按钮。浏览器独占的快捷键转发不了：Ctrl+W（关标签）、Ctrl+T（新标签）、Ctrl+N（新窗口），以及被本机系统截获的 Alt+Tab、Win 键。按下去会提示"被浏览器占用"。这是网页方案的天花板，不是 bug。没装服务时，主机锁屏后只能看不能操作。绿色版默认零残留，服务装不装由你决定。单文件 exe 可能被杀软启发式报毒。PyInstaller 打包的程序普遍如此（自解压、释放到 %TEMP%），源码在开发包里，可以自己编译或加白名单。剪贴板只同步文本，不支持图片和文件。自签证书浏览器会提示一次风险，属正常；想彻底消除可以导出证书导入"受信任的根证书颁发机构"。

关键代码片段与说明（远程桌面，Windows，Python）

项目特性：单文件绿色HTTPS远程桌面、设备指纹配对授权、支持锁屏/Winlogon安全桌面采集输入、DPAPI加密保存解锁密码、MJPEG视频流、SendInput底层输入注入。 仅Windows可用，需要mss/PIL/cryptography依赖，可pyinstaller打包为exe。

1. SYSTEM服务与安全桌面核心(agent.py)

[Asm] *纯文本查看* *复制代码*

  # -*- coding: utf-8 -*-
  """agent.py 后台服务层核心，实现Windows服务、安全桌面绑定、DPAPI加密"""
  import ctypes
  from ctypes import wintypes
  IS_WIN = os.name == "nt"
  PIPE_ADDR = r"\\.\pipe\DeskLink.Agent.v11"

  # -------- DPAPI 密码加密，仅当前用户可解密 --------
  class DATA_BLOB(ctypes.Structure):
      _fields_ = [("cbData", wintypes.DWORD),("pbData", ctypes.POINTER(ctypes.c_char))]

  def dpapi_protect(text, machine=False):
      """DPAPI加密字符串，返回base64；SYSTEM账号无法解密普通用户加密内容"""
      if not IS_WIN or not text: return ""
      data = text.encode("utf-16-le")
      buf = ctypes.create_string_buffer(data, len(data))
      bin_ = DATA_BLOB(len(data), ctypes.cast(buf, ctypes.POINTER(ctypes.c_char)))
      bout = DATA_BLOB()
      flags = 0x4 if machine else 0x1
      ok = crypt32.CryptProtectData(ctypes.byref(bin_),None,None,None,None,flags,ctypes.byref(bout))
      if not ok: return ""
      try:
          return base64.b64encode(ctypes.string_at(bout.pbData, bout.cbData)).decode()
      finally:
          k32.LocalFree(bout.pbData)

  def dpapi_unprotect(b64):
      """DPAPI解密base64密文"""
      if not IS_WIN or not b64: return ""
      raw = base64.b64decode(b64)
      buf = ctypes.create_string_buffer(raw, len(raw))
      bin_ = DATA_BLOB(len(raw), ctypes.cast(buf, ctypes.POINTER(ctypes.c_char)))
      bout = DATA_BLOB()
      ok = crypt32.CryptUnprotectData(ctypes.byref(bin_),None,None,None,None,0x1,ctypes.byref(bout))
      if not ok: return ""
      try:
          return ctypes.string_at(bout.pbData, bout.cbData).decode("utf-16-le","ignore")
      finally:
          k32.LocalFree(bout.pbData)

  # -------- 安全桌面绑定 Default / Winlogon（锁屏桌面） --------
  DESKTOP_READOBJECTS = 0x0001
  DESKTOP_WRITEOBJECTS = 0x0080
  DESKTOP_SWITCHDESKTOP = 0x0100
  UOI_NAME = 2

  class DesktopBinder:
      """绑定线程到当前输入桌面；锁屏时自动切换到Winlogon桌面"""
      def __init__(self):
          self.handle = None
          self.name = ""
      def sync(self):
          """同步到当前输入桌面，返回桌面名称；锁屏返回winlogon，普通桌面返回Default"""
          h = user32.OpenInputDesktop(0,False,DESKTOP_READOBJECTS|DESKTOP_WRITEOBJECTS|DESKTOP_SWITCHDESKTOP)
          if not h: return self.name
          name = desktop_name(h)
          if name != self.name:
              user32.SetThreadDesktop(wintypes.HANDLE(h))
              if self.handle: user32.CloseDesktop(self.handle)
              self.handle, self.name = h, name
          else:
              user32.CloseDesktop(h)
          return self.name
      @property
      def locked(self):
          return bool(self.name) and self.name.lower() != "default"

  # -------- SCM Windows服务安装卸载 --------
  def install_service(exe_path):
      """注册并启动SYSTEM Windows服务，看门狗拉起--helper代理进程"""
      scm = advapi.OpenSCManagerW(None,None,SC_MANAGER_ALL_ACCESS)
      hSvc = advapi.CreateServiceW(scm, SVC_NAME, SVC_DISPLAY, ...)
      advapi.StartServiceW(hSvc,0,None)

  def spawn_helper(session_id):
      """CreateProcessAsUser，SYSTEM令牌在交互式会话拉起helper子进程，用于锁屏采集输入"""
      dupToken = DuplicateTokenEx(...)
      SetTokenInformation(dupToken, TokenSessionId, session_id)
      CreateProcessAsUserW(dupToken, None, cmdline, ...)

说明

1.   DesktopBinder：OpenInputDesktop/SetThreadDesktop API，线程切换到锁屏Winlogon安全桌面，普通程序无法访问此桌面，普通进程锁屏后抓不到画面、无法发送按键。

2.   dpapi_protect：Windows DPAPI，保存Windows登录密码用于远程一键解锁；加密绑定当前Windows登录用户，SYSTEM服务无法解密该密文。

3.   Windows服务：SCM API注册为SYSTEM后台服务；服务进程通过CreateProcessAsUser，复制SYSTEM令牌，绑定控制台会话ID，在用户会话中启动--helper子进程，helper才是真正做锁屏画面采集、SendInput注入的主体。

4.   进程间通信：Windows命名管道\\.\pipe\DeskLink.Agent.v11，主GUI进程  SYSTEM helper代理进程。

2. 主程序核心(desklink.py)

[Asm] *纯文本查看* *复制代码*
  # -------- SendInput 底层键鼠注入，绕过UAC/锁屏输入限制 --------
  class INPUT(ctypes.Structure):
      _anonymous_ = ("u",)
      _fields_ = [("type", wintypes.DWORD), ("u", _INPUTUNION)]

  def mouse_move(nx, ny):
      """nx,ny 0~1归一化坐标，SendInput绝对鼠标移动，多显示器兼容"""
      ax = int(round(nx * 65535.0))
      ay = int(round(ny * 65535.0))
      _send(_mk_mouse(MOUSEEVENTF_MOVE|MOUSEEVENTF_ABSOLUTE|MOUSEEVENTF_VIRTUALDESK,ax,ay))

  def key_event(down, code, key, mods):
      """键盘事件；VK扫描码模式处理普通按键，Unicode处理特殊字符"""
      vk = CODE2VK.get(code)
      if vk is not None:
          _send(_mk_key(vk, _vk_scan(vk), flags))
      else:
          _send(_mk_key(0, cp, KEYEVENTF_UNICODE), _mk_key(0,cp,KEYEVENTF_UNICODE|KEYEVENTF_KEYUP))

  # -------- 屏幕采集 mss + PrintWindow 兜底 --------
  def pw_capture(w,h):
      """PrintWindow API，当BitBlt/mss黑屏时兜底抓合成后的桌面画面，兼容硬件加速DWM"""
      hwnd = user32.GetDesktopWindow()
      memDC = CreateCompatibleDC(hdc)
      bmp = CreateCompatibleBitmap(hdc,w,h)
      SelectObject(memDC,bmp)
      user32.PrintWindow(hwnd, memDC, 0x2) # PW_RENDERFULLCONTENT

  # -------- HTTP MJPEG流媒体接口，网页前端拉流 --------
  class Handler(BaseHTTPRequestHandler):
      def _stream(self, q):
          """multipart/x&#8209;mixed&#8209;replace MJPEG流，持续输出JPEG帧给浏览器"""
          self.send_response(200)
          self.send_header("Content&#8209;Type","multipart/x&#8209;mixed&#8209;replace; boundary=frame")
          while CORE.running:
              frame,seq,w,h = CORE.snapshot()
              self.wfile.write(b"--frame\r\nContent&#8209;Type:image/jpeg\r\nContent&#8209;Length:"+len(frame)+b"\r\n\r\n"+frame+b"\r\n")

  # -------- 安全：PBKDF2&#8209;SHA256密码哈希 + 设备指纹白名单 --------
  def hash_password(pw):
      salt = secrets.token_bytes(16)
      dk = hashlib.pbkdf2_hmac("sha256", pw.encode("utf&#8209;8"), salt, 260000)
      return f"pbkdf2_sha256$260000${salt.hex()}${dk.hex()}"

  def verify_password(pw, stored):
      algo,iters,salt_hex,hash_hex = stored.split("$")
      dk = hashlib.pbkdf2_hmac("sha256",pw.encode("utf&#8209;8"),bytes.fromhex(salt_hex),int(iters))
      return hmac.compare_digest(dk.hex(),hash_hex)

说明

1.   输入注入：原生Win32 SendInput，系统级输入；锁屏时，输入事件交给SYSTEM helper命名管道转发，普通GUI进程在锁屏桌面无权限发送输入。

2.   屏幕采集：优先mss高速截屏；DWM硬件加速场景黑屏时，PrintWindow(PW_RENDERFULLCONTENT)做兜底捕获。

3.   Web服务：ThreadingHTTPServer + SSL自签名证书；MJPEG多路复用流，浏览器无需额外插件直接播放远程桌面画面。

4.   鉴权：

○   访问密码PBKDF2&#8209;SHA256加盐哈希，不存明文；

○   浏览器设备指纹，6位配对码授权；未加入白名单设备拒绝登录；

○   密码错误次数限制、IP临时封禁、IP白名单。

3. 网页前端关键(ui_html.py js片段)

[Plain Text] *纯文本查看* *复制代码*

  // 浏览器设备指纹：canvas+UA+屏幕信息sha256哈希，用于设备白名单配对
  async function sha256hex(str){
      const buf = new TextEncoder().encode(str);
      const h = await crypto.subtle.digest('SHA&#8209;256',buf);
      return Array.from(new Uint8Array(h)).map(b=>b.toString(16).padStart(2,'0')).join('');
  }
  function traits(){
      return [navigator.userAgent, screen.width, screen.height, canvasFp()].join("|");
  }

  // MJPEG画面流
  img.src = `/api/stream?sid=${sid}&st=${st}`;

  // 输入转发：鼠标/键盘事件封装成数组，POST /api/input 发送到主机后端
  function push(ev){ buf.push(ev); }
  img.addEventListener("mousemove",e=>{
      const [x,y] = norm(e,img);
      push(['m',x,y]);
  });
  window.addEventListener("keydown",e=>{
      push(['k',1,e.code,e.key,mods]);
  });

关键架构总结

  浏览器HTTPS  DeskLink主GUI进程（普通用户权限）

                        ↓ Windows命名管道

                SYSTEM&#8209;helper子进程（SYSTEM权限，由Windows服务看门狗维持）

                        ↓ Win32 API

              锁屏Winlogon安全桌面：屏幕采集 + SendInput键鼠注入

附件两个包，按需取：
DeskLink-v1.1.2-成品.zip：只有 exe、使用说明和截图，拿来就用（约 22 MB）

https://wwaud.lanzoul.com/ithcO4htzk6h

密码:djkb

DeskLink-v1.1.2-开发包.zip：完整源码、打包脚本、开发说明，自己改自己编（约 66 KB）

![](https://static.52pojie.cn/static/image/filetype/zip.gif)

[DeskLink-v1.1.2-开发包.zip](forum.php?mod=attachment&aid=Mjg5OTU2MXwxNTJiNzUzYnwxNzk2MDExMjQ4fDB8MjE0MDMzNQ%3D%3D)

*(65.68 KB, 下载次数: 3)*

2026-11-30 10:01 上传

点击文件名下载附件

下载积分: 吾爱币 -1 CB

本工具仅用于自己拥有或已获得明确授权的电脑的远程访问，请勿用于任何未授权设备。使用者需自行承担因配置不当（如弱密码、把端口暴露在公网且不限制来源 IP）导致的风险。软件按"现状"提供，不提供任何担保。如有侵权或违规，请联系删除。

---

[查看原文](https://www.52pojie.cn/thread-2140335-1-1.html)
