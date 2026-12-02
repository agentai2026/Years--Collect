---
title: "【ai生成】模拟键盘输入工具exe+源码 模拟输入"
published: 2026-12-01
description: "一、工具简介与核心功能平时在测试输入框、演示打字过程，或遇到不支持直接粘贴的长文本录入场景时，常见做法是安装 pyautogui / pynput 等第三方库。但在实际使用中往往会遇到三个痛点： [*]打包后体积臃肿，不同 Python 版本容易出现依赖兼容问题； [*]遇到中英文混 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "Meter"
sourceLink: "https://www.52pojie.cn/thread-2140638-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140638-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

**一、工具简介与核心功能**平时在测试输入框、演示打字过程，或遇到不支持直接粘贴的长文本录入场景时，常见做法是安装 pyautogui / pynput 等第三方库。但在实际使用中往往会遇到三个痛点：
打包后体积臃肿，不同 Python 版本容易出现依赖兼容问题；遇到**中英文混排**（如 乳酸链球菌素（Nisin）、ε-聚赖氨酸、维生素E（生育酚））时，如果系统开着中文输入法，模拟按键极易触发拼音候选框、误触 Shift 切换中英文，导致吞字、粘连甚至字符乱序；缺少可靠的全局紧急停止机制，一旦光标切错窗口容易失控乱打。

本项目完全使用 **Python 标准库（ctypes + tkinter + threading）** 直接调用 Windows 原生 user32.dll / kernel32.dll API，实现了一款**零第三方依赖**的模拟键盘输入工具（PyInstaller 单文件打包仅约 12 MB）。**主要功能**
**中英文/符号/希腊字母/Emoji 稳定混排**：统一通过 Win32 KEYEVENTF_UNICODE 逐字发送，不污染系统剪贴板，且免疫中文输入法与 CapsLock 状态干扰；另提供“中文改用剪贴板粘贴（自动备份与恢复原剪贴板）”和“换行改用 Shift+Enter”兼容选项。**拟人化打字节奏**：支持 1–60 字/秒调节，基于三角分布随机抖动，并在逗号、句号、换行处自动叠加自然停顿与偶发思考微顿。**倒计时准备与循环模式**：可自定义启动前倒计时（默认 3 秒）、循环次数（0 为无限循环）、每轮间隔时长与每轮结束自动回车。**免钩子全局热键**：无需管理员权限（针对普通权限目标窗口），全局支持 F8 开始/暂停继续、ESC / F9 20ms 级瞬间紧急停止。**高分屏适配与配置记忆**：启用 Windows DPI 感知防模糊，参数自动保存至 %APPDATA%\AutoTyper\config.json。

*(发帖时可在此处插入 1 张工具运行界面截图)***二、核心代码与避坑分析**项目按职责拆分为三个模块：win_keyboard.py（Win32 底层封装）、typer_engine.py（节奏与状态机调度）、app.py（GUI 界面）。下面重点拆解三个实现中的关键技术点与踩坑记录。**1. 64 位 Windows 下 SendInput 结构体对齐陷阱**用 ctypes 调用 user32.SendInput 时，最容易踩的坑是 INPUT 结构体里的 union 只写了 KEYBDINPUT。在 64 位 Windows 上，INPUT 的联合体大小由最大的成员 MOUSEINPUT 决定，**整个 INPUT 结构体必须严格为 40 字节**（32 位为 28 字节）；若漏写 MOUSEINPUT 导致结构体偏小，SendInput 会静默返回 0 且没有任何按键生效。关键结构体定义（节选自 win_keyboard.py）：import ctypesfrom ctypes import wintypesULONG_PTR = ctypes.c_uint64 if ctypes.sizeof(ctypes.c_void_p) == 8 else ctypes.c_uint32class MOUSEINPUT(ctypes.Structure):    _fields_ = [        ("dx", wintypes.LONG),        ("dy", wintypes.LONG),        ("mouseData", wintypes.DWORD),        ("dwFlags", wintypes.DWORD),        ("time", wintypes.DWORD),        ("dwExtraInfo", ULONG_PTR),    ]class KEYBDINPUT(ctypes.Structure):    _fields_ = [        ("wVk", wintypes.WORD),        ("wScan", wintypes.WORD),        ("dwFlags", wintypes.DWORD),        ("time", wintypes.DWORD),        ("dwExtraInfo", ULONG_PTR),    ]class HARDWAREINPUT(ctypes.Structure):    _fields_ = [        ("uMsg", wintypes.DWORD),        ("wParamL", wintypes.WORD),        ("wParamH", wintypes.WORD),    ]class _INPUT_UNION(ctypes.Union):    _fields_ = [        ("mi", MOUSEINPUT),        ("ki", KEYBDINPUT),        ("hi", HARDWAREINPUT),    ]class INPUT(ctypes.Structure):    _anonymous_ = ("u",)    _fields_ = [        ("type", wintypes.DWORD),        ("u", _INPUT_UNION),    ]在单元测试中直接校验 assert ctypes.sizeof(INPUT) == 40（64 位），从根源避免静默失效。**2. 中英混排 IME 冲突复盘与 KEYEVENTF_UNICODE 免疫方案**在初版实现中，我曾尝试让 ASCII 字符走 VkKeyScanW + 硬件扫描码、中文走 KEYEVENTF_UNICODE。实测输入包含 乳酸链球菌素（Nisin）、纳他霉素、ε-聚赖氨酸、（BHA）、（BHT） 的长文本时，立刻复现了一个典型 Bug：
当系统处于中文输入法时，硬件键码发出的 N, i, s, i, n 和 B, H, A 会进入**拼音候选框**；大写字母触发的 Shift 键会反复切换中英文状态，- 键会触发候选框翻页；紧接着的汉字走 KEYEVENTF_UNICODE 绕过 IME 直接落屏，结果英文全部粘连成 BHABHTTBHQPGE，被顶乱的汉字甚至倒序挤到文末。

**解决思路**：除了 \n（Enter / Shift+Enter）和 \t（Tab）这类真正的控制键走虚拟键码外，**所有可打印字符（英文、数字、半角符号、中文、希腊字母、Emoji）默认全部统一走 KEYEVENTF_UNICODE**。因为 KEYEVENTF_UNICODE 会直接把 UTF-16 码元投递为字符消息，**完全绕过 IME 候选框、Shift 切换和 CapsLock 状态**。核心发送代码（节选自 win_keyboard.py）：KEYEVENTF_KEYUP = 0x0002KEYEVENTF_UNICODE = 0x0004INPUT_KEYBOARD = 1def _make_unicode_input(code_unit: int, key_up: bool = False) -> INPUT:    flags = KEYEVENTF_UNICODE | (KEYEVENTF_KEYUP if key_up else 0)    return INPUT(        type=INPUT_KEYBOARD,        ki=KEYBDINPUT(wVk=0, wScan=code_unit, dwFlags=flags, time=0, dwExtraInfo=0),    )def send_unicode_char(ch: str) -> None:    """将单个字符编码为 UTF-16LE 码元发送，原生兼容中文与 Emoji 代理对。"""    utf16_bytes = ch.encode("utf-16-le")    code_units = [        int.from_bytes(utf16_bytes[i : i + 2], "little")        for i in range(0, len(utf16_bytes), 2)    ]    events = [_make_unicode_input(u, key_up=False) for u in code_units]    events.extend(_make_unicode_input(u, key_up=True) for u in code_units)    _send_inputs(events)**3. 免钩子全局热键与 20ms 级可中断休眠**相比全局低级键盘钩子（WH_KEYBOARD_LL），使用后台线程以 25ms 周期轮询 user32.GetAsyncKeyState 并做**上升沿防抖**，不需要消息泵，也不会因为钩子超时被 Windows 静默卸载。配合分片休眠 _interruptible_sleep，无论当前是在倒计时、慢速打字还是循环等待间隔中，按下 ESC 都能在 20ms 内瞬间停止。关键调度逻辑（节选自 typer_engine.py）：def _hotkey_loop(self) -> None:    prev_esc = prev_f8 = prev_f9 = False    while self._hotkey_alive:        esc_now = is_key_pressed(VK_ESCAPE)        f8_now = is_key_pressed(VK_F8)        f9_now = is_key_pressed(VK_F9)        if esc_now and not prev_esc and self._esc_enabled and self.is_running():            self.stop("已通过全局热键 ESC 紧急停止")        if f9_now and not prev_f9 and self.is_running():            self.stop("已通过全局热键 F9 停止")        if f8_now and not prev_f8 and self._on_hotkey_f8:            self._on_hotkey_f8()        prev_esc, prev_f8, prev_f9 = esc_now, f8_now, f9_now        time.sleep(0.025)def _interruptible_sleep(self, seconds: float) -> bool:    """支持实时中断与暂停冻结的精确休眠。"""    deadline = time.perf_counter() + seconds    while True:        if self._stop_event.is_set():            return False        if not self._pause_event.is_set():            remaining = max(0.0, deadline - time.perf_counter())            while not self._pause_event.is_set():                if self._stop_event.is_set():                    return False                time.sleep(0.03)            deadline = time.perf_counter() + remaining            continue        now = time.perf_counter()        if now >= deadline:            return True        time.sleep(min(0.02, deadline - now))**4. 拟人化节奏计算**为了避免匀速输入显得过于机械，通过三角分布 triangular 叠加标点分级权重与 3.5% 概率的短暂停顿：def compute_char_delay(ch: str, config: TyperConfig, rng=None) -> float:    base = 1.0 / max(config.chars_per_sec, 0.5)    if not config.humanize:        return base    r = rng or random    jitter = max(0.0, min(config.jitter_ratio, 0.85))    delay = base * r.triangular(max(0.08, 1.0 - jitter), 1.0 + jitter * 1.15, 1.0)    if ch == "\n":        delay += base * r.uniform(1.8, 3.4)    elif ch in set("。！？.!?…"):        delay += base * r.uniform(1.5, 2.8)    elif ch in set("，、,;；:："):        delay += base * r.uniform(0.7, 1.5)    elif ch == " ":        delay += base * r.uniform(0.15, 0.45)    if ch not in ("\n", "\r") and r.random() **三、项目结构与运行/打包方式**auto-typer/├── win_keyboard.py   # Win32 SendInput / 剪贴板 / 按键状态底层封装├── typer_engine.py   # 拟人节奏、循环状态机与全局热键监听├── app.py            # Tkinter 深色高分屏 GUI 与配置持久化└── test_engine.py    # 结构体大小、状态机与 GUI 冒烟测试
**直接运行源码**（Python 3.10+，无需 pip install 任何第三方包）：python app.py**运行单元测试**：python test_engine.py**打包为独立单文件 EXE**（需安装 PyInstaller）：pyinstaller --noconfirm --clean --onefile --windowed --name "AutoTyper" app.py

**四、使用说明与注意事项**
打开程序后，在左侧输入或导入需要录入的文本，按需调整速度、拟人波动、倒计时与循环参数。点击 **开始模拟输入**（或直接按 F8），在倒计时内用鼠标点一下目标窗口输入框即可开始自动输入；随时按 ESC 或 F9 可立刻中断。**权限说明**：根据 Windows UIPI（用户界面特权隔离）机制，若目标软件是以管理员权限运行的，本工具同样需要右键“以管理员身份运行”才能向其发送模拟输入事件。**声明**：本源码仅用于技术交流、表单测试与日常办公辅助，请勿用于任何违反平台协议或法律法规的场景。

**五、源码与附件下载**
**完整源码 + 编译成品**：见本帖下方论坛附件（内有exe和源码）

https://wwbul.lanzouu.com/i7Kio4i11ycb

密码:e74q

https://wwbul.lanzouu.com/i7Kio4i11ycb

密码:e74q

2

2

2

---

[查看原文](https://www.52pojie.cn/thread-2140638-1-1.html)
