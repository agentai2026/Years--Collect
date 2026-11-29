---
title: "【ai作品】零依赖全能歌词解析转换源码：支持 KRC/QRC WRC国内主流平台歌词解密"
published: 2026-11-29
description: "## 一、开发背景与功能介绍 整理本地音乐库或制作双语歌词时，经常会遇到几个比较棘手的问题： 1. 酷狗 `.krc`、QQ 音乐 `.qrc` 本地缓存文件是**二进制加密**的，普通文本工具直接打开乱码； 2. 酷我 `.wrc` 逐字歌词存在两类时间编码（部分 AI 生成或特殊来源的 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "Meter"
sourceLink: "https://www.52pojie.cn/thread-2140205-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140205-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

## 一、开发背景与功能介绍

整理本地音乐库或制作双语歌词时，经常会遇到几个比较棘手的问题：

1. 酷狗 `.krc`、QQ 音乐 `.qrc` 本地缓存文件是**二进制加密**的，普通文本工具直接打开乱码；

2. 酷我 `.wrc` 逐字歌词存在两类时间编码（部分 AI 生成或特殊来源的码值放大了 10 倍，需要 `÷10`），且容易出现“前一句尾字时间超过下一句行首”的**时间倒挂**；

3. KRC、QRC、YRC（网易云）、WRC、增强型 LRC 的字时间戳语义各不相同（有的表示开始偏移，有的表示结束时间，QRC 甚至写在文字后面），如果混用同一套正则解析，会导致整行时间轴整体错位；

4. 英文/日文双语歌词合并时，按顺序容差匹配容易被前一句抢占，造成后半段翻译错位。

为此，我将自己之前写的两份工具（《全能歌词工具》与《WRC 转逐字 LRC 专用工具》）合并重构，同时参考开源项目 `chenmozhijin/LDDC`（GPL-3.0）的本地解密与多格式解析思路，整理成这份**纯 Python 标准库、零第三方依赖**的单文件工具源码，分享出来供大家交流学习。

### 主要功能

- **本地加密歌词直接解密**：内置纯 Python 实现的 KRC（XOR + zlib）与 QRC（QMC1 + TripleDES + zlib）本地解密；打开 `_qm.qrc` 时自动扫描同目录 `_qmts.qrc`（翻译）与 `_qmRoma.qrc`（罗马音），并自动提取 KRC 内嵌的 Base64 多语言轨道。

- **全格式精准解析与多编码识别**：自动识别 UTF-8 / UTF-8-SIG / UTF-16 / GB18030 / Big5 / Shift-JIS，独立路由解析 `KRC / QRC / YRC / WRC / 逐字LRC / 增强型LRC / 多时间戳LRC / SRT / ASS(卡拉OK) / LDDC JSON`。

- **WRC 智能 `÷10` 双检机制**：升级为「全文件投票 + 单行兜底」双检测，解决短句与最后一行漏判问题，支持界面手动强制或禁用。

- **歌词后处理增强**：

  - 自动跳过标题（如 `歌名 - 歌手`）及作词/作曲/编曲/混音等制作信息行（可开关）；

  - 英文/罗马音空格保留且不打时间戳；

  - 句尾超出下一句行首时，触发**整句等比压缩**（带双向严格单调递增保护），防倒挂且保留原语速节奏；

  - 支持批量时间平滑（线性均匀化）与全局时间偏移（ms）。

- **多格式导出 & 双语/三语合并**：

  - 支持导出：标准逐字 LRC（空格无时间戳）、逐字 LRC（含尾标）、增强型 LRC、逐行 LRC、SRT、ASS（含 `{\kf}` 卡拉OK扫色）；

  - 支持精确匹配、**全局最优容差匹配**、全局最近邻匹配、顺序匹配 4 种对齐策略，支持原文 + 翻译 + 可选罗马音合并；

  - 提供 4 分页 Tkinter(`ttk`) 图形界面（含单文件预览与格式诊断）及 CLI 命令行模式。

---

## 二、核心架构与关键代码分析

程序采用统一中间模型 `LyricsWord(start, end, text)` → `LyricsLine(start, end, words)` → `LyricsDoc(tags, tracks)`，将**解密解析**、**清洗缩放**、**多轨对齐**与**格式输出**彻底解耦。下面重点分析 4 处核心实现：

### 1. 本地 KRC / QRC 纯标准库解密

KRC 头部为 4 字节魔数 `krc1`，后续负载与 16 字节固定密钥逐字节异或后用 `zlib` 解压即可；本地 QRC 头部为 11 字节魔数，需先做 `QMC1` 密钥表异或还原，切掉前 11 字节后按 8 字节分块执行 TripleDES 解密，最后 `zlib` 解压得到明文 XML。

相比按 `buf[i:]` 反复切片产生 $O(N^2)$ 内存拷贝，这里优化为固定 8 字节切片 `buf[i:i + 8]`，并用 `lru_cache` 缓存子密钥表，解密开销显著降低：

[code=python]

KRC_MAGIC_PREFIX = b"krc1"

QRC_MAGIC_HEADER = b"\x98%\xb0\xac\xe3\x02\x83h\xe8\xfcl"

_KRC_KEY = b"@Gaw^2tGQ61-\xce\xd2ni"

_QRC_KEY = b"!@#)(*$%123ZXC!@!@#)(NHL"

def krc_decrypt(encrypted_krc: bytes | bytearray) -> str:

    """解密本地酷狗 KRC 歌词"""

    payload = encrypted_krc[4:]

    key_len = len(_KRC_KEY)

    decrypted = bytes(b ^ _KRC_KEY[i % key_len] for i, b in enumerate(payload))

    return zlib.decompress(decrypted).decode("utf-8-sig")

def qrc_decrypt(encrypted_qrc: str | bytes | bytearray, is_local: bool = True) -> str:

    """解密本地或云端 QRC 歌词（QMC1 + 纯Python TripleDES + zlib）"""

    if isinstance(encrypted_qrc, str):

        buf = bytearray.fromhex(encrypted_qrc.strip())

        is_local = False

    else:

        buf = bytearray(encrypted_qrc)

    if is_local:

        qmc1_decrypt(buf)

        buf = buf[11:]

    schedule = _tripledes_schedule(_QRC_KEY, _DES_DECRYPT)

    out = bytearray()

    for i in range(0, len(buf), 8):

        chunk = buf[i:i + 8]

        if len(chunk)  20000` 时，遇到 1~2 秒短句（码值在 `10000~19000`）或最后一行（缺少 `next_start` 参考）容易漏判。

因为同一份 WRC 文件的时间单位是一致的，所以在逐行解析前先做一次**全文件投票统计**：只要出现任意码值 > 20000，或有效行中有 ≥30% 出现尾码超出下一行起止 3 秒以上，即自动对整文件启用 `÷10`，单行再保留兜底判断：

[code=python]

marker_lines = 0

vote_div10 = 0

strong_signal = False

for i, (start, content) in enumerate(raw_lyrics):

    codes = _wrc_extract_raw_codes(content)

    if not codes:

        continue

    marker_lines += 1

    next_start = raw_lyrics[i + 1][0] if i + 1  20000:

        strong_signal = True

        vote_div10 += 1

    elif i + 1  next_start + 3000):

        vote_div10 += 1

if strong_signal or (marker_lines > 0 and vote_div10 / marker_lines >= 0.3):

    file_force_div10 = True

[/code]

### 3. 防时间倒挂：整句等比压缩（带双向单调递增保护）

当本行最后一个字的时间戳超出 `next_start - gap_ms` 时，直接截断尾字会导致结尾僵硬；这里改为按原比例等比压缩整行。同时为了防止高密度短句压缩后出现倒数两字倒挂，采用“正向递增 + 反向拉回”双向保护：

[code=python]

def scale_words_to_fit(words: list[LyricsWord], next_start: int, gap_ms: int = 10) -> list[LyricsWord]:

    timed_indices = [i for i, w in enumerate(words) if w.start is not None and not w.text.isspace()]

    if not timed_indices:

        return words

    end_limit = next_start - gap_ms

    first_i, last_i = timed_indices[0], timed_indices[-1]

    start_t = words[first_i].start

    last_w = words[last_i]

    max_t = last_w.end if (last_w.end is not None and last_w.end >= last_w.start) else last_w.start

    if max_t  0 else start_t + int(round(k * target_dur / max(1, n - 1)))

        for k, idx in enumerate(timed_indices)

    ]

    # 正向保证递增 + 反向回拉，确保所有字严格递增且不超过 end_limit

    if target_dur >= n - 1:

        new_starts[0] = start_t

        for k in range(1, n):

            if new_starts[k]  end_limit:

            new_starts[-1] = end_limit

            for k in range(n - 2, -1, -1):

                if new_starts[k] >= new_starts[k + 1]:

                    new_starts[k] = max(start_t, new_starts[k + 1] - 1)

    ...

[/code]

### 4. 全局最优双语/多语对齐（解决顺序抢占错位）

假设原文第 1 句在 `00:00.100`、第 2 句在 `00:00.350`，翻译只有第 2 句（`00:00.340`）。旧版顺序 300ms 容差遍历会把翻译错配给第 1 句（差 240ms  dict[int, int]:

    pairs: list[tuple[int, int, int]] = []

    for i1, l1 in enumerate(primary):

        if l1.start is None:

            continue

        for i2, l2 in enumerate(secondary):

            if l2.start is None:

                continue

            diff = abs(l1.start - l2.start)

            if mode == 1 and diff > tolerance_ms:

                continue

            pairs.append((diff, i1, i2))

    pairs.sort(key=lambda x: (x[0], x[1], x[2]))

    matched: dict[int, int] = {}

    used_p, used_s = set(), set()

    for _diff, i1, i2 in pairs:

        if i1 not in used_p and i2 not in used_s:

            matched[i1] = i2

            used_p.add(i1)

            used_s.add(i2)

            if len(used_p) == len(primary) or len(used_s) == len(secondary):

                break

    return matched

[/code]

---

## 三、运行环境与用法

- **环境要求**：Python 3.10+，仅使用标准库，无需安装任何第三方依赖。

- **启动图形界面**（无参数直接运行）：

  `python lyric_tool_pro.py`

- **命令行批量调用**：

  [code=bash]

  # 批量转换或解密（输出格式支持 verbatim_lrc / verbatim_lrc_end / enhanced_lrc / line_lrc / srt / ass）

  python lyric_tool_pro.py convert song.krc song.wrc -f verbatim_lrc --langs orig,ts

  # 批量时间均匀化平滑

  python lyric_tool_pro.py smooth song_converted.lrc

  # 双语 / 三语合并（mode: 0精确 1全局容差 2全局最近邻 3顺序）

  python lyric_tool_pro.py merge orig.wrc trans.lrc --mode 1 --tolerance 300

  [/code]

---

## 四、测试与协议说明

- 附件中同时提供 `test_lyric_tool_pro.py` 单元测试脚本，覆盖真实加密 KRC/QRC 解密、WRC `÷10` 投票、防倒挂压缩、YRC/增强型 LRC/GB18030 读取、ASS/SRT 互转、平滑及全局最优合并，可执行 `python -m unittest -v` 验证。

- 解密及部分解析逻辑参考开源项目 `LDDC`（GPL-3.0），本源码遵循 **GPL-3.0-only** 协议分享，仅供学习与技术交流。

---

## 五、源码附件下载（ai初版 简单测试可以正确转换 有bug请留言）

（发帖时直接上传论坛附件压缩包，内含 `lyric_tool_pro.py` 与 `test_lyric_tool_pro.py`；如附带网盘请设为合规网盘并注明解压密码 `52pojie`）

---

[查看原文](https://www.52pojie.cn/thread-2140205-1-1.html)
