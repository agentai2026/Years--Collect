---
title: "MP3文件归档、嵌入封面及歌词"
published: 2026-12-02
description: "MP3文件归档、嵌入封面及歌词"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "superkiller8"
sourceLink: "https://www.52pojie.cn/thread-2140827-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140827-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

1、MP3文件归档，按歌手分类。

2、补全歌曲文件ID3信息。

3、下载歌曲封面及歌词并嵌入文件

编译好的供大家下载：

链接: https://pan.baidu.com/s/12DRKiZRCgvXa1HBz1bwV2Q?pwd=52pj 提取码: 52pj

链接：https://pan.quark.cn/s/e8559480cef7

--------------------------------------------------------------------------------------------

[Python] *纯文本查看* *复制代码*
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
MP3 归档助手（单文件版）
按歌手归类音乐文件，补全标签信息，嵌入封面和歌词
"""

import argparse
import csv
import difflib
import hashlib
import json
import os
import re
import shutil
import struct
import sys
import time
import unicodedata
import urllib.parse
import urllib.request

# 打包成无控制台的 exe 后 sys.stdout/stderr 是 None，print 会抛异常，先兜住
if sys.stdout is None:
    sys.stdout = open(os.devnull, "w", encoding="utf-8", errors="ignore")
if sys.stderr is None:
    sys.stderr = open(os.devnull, "w", encoding="utf-8", errors="ignore")

AUDIO_EXT = {".mp3", ".flac", ".m4a", ".wma", ".ogg", ".oga", ".aac", ".wav", ".ape", ".wv"}
LOG_NAME = "_归档日志.csv"
REPORT_NAME = "归档清单.csv"
CACHE_NAME = ".归档联网缓存.json"
CONFIG_NAME = "归档设置.json"

# ---------------------------------------------------------------- 设置项定义
# type: choice（下拉）/ bool（勾选）/ text（输入框）
SETTINGS_SPEC = [
    {"key": "name_order", "label": "命名方式", "type": "choice", "group": "命名",
     "choices": [("歌手在前：歌手 - 歌名", "artist_first"),
                 ("歌名在前：歌名 - 歌手", "title_first"),
                 ("只要歌名（歌手已在目录名里）", "title_only")],
     "default": "artist_first",
     "help": "决定归档后的文件叫什么名字，目录名始终是歌手。"},
    {"key": "separator", "label": "分隔符", "type": "text", "group": "命名", "nostrip": True,
     "default": " - ", "help": "连接歌手与歌名的符号，例如「 - 」「-」「_」。"},
    {"key": "multi_artist", "label": "合唱歌曲", "type": "choice", "group": "命名",
     "choices": [("只归第一位（领唱）", "first"),
                 ("每位歌手目录各放一份", "all"),
                 ("只归第一位，其他人写进文件名", "append")],
     "default": "first", "help": "如「成龙&李宗盛&周华健」这种多歌手的处理方式。"},
    {"key": "english_group", "label": "英文歌统一归档", "type": "bool", "group": "命名",
     "default": False, "help": "勾选后，歌手名与歌名都是英文的文件统一放进「英文歌」目录，不再按歌手分目录。"},
    {"key": "use_tag", "label": "识别：音频标签", "type": "bool", "group": "识别",
     "default": True, "help": "读取 ID3 / Vorbis 标签，最可靠，建议常开。"},
    {"key": "use_filename", "label": "识别：文件名", "type": "bool", "group": "识别",
     "default": True, "help": "标签缺失时从「歌手-歌名」里拆。"},
    {"key": "use_online", "label": "识别：联网校正", "type": "bool", "group": "识别",
     "default": True, "help": "前两者都判不出时，拿歌名去 iTunes/网易云查，结果本地缓存。"},
    {"key": "merge_existing", "label": "合并相近的已有目录", "type": "bool", "group": "识别",
     "default": True, "help": "开启后「G.E.M.邓紫棋」若已有「邓紫棋」目录会并入，避免同一歌手两个目录。"},
    {"key": "recursive", "label": "包含子目录", "type": "bool", "group": "范围",
     "default": False, "help": "连子文件夹里的音频一起整理；已在正确位置的文件会自动跳过。"},
    {"key": "rebuild_all", "label": "全部重新归档（修正旧错）", "type": "bool", "group": "范围",
     "default": False, "help": "勾选后连同子目录一起扫描，忽略「已在正确目录」的跳过，所有音频按当前设置重算一遍，改名或挪位；已正确的不动。"},
    {"key": "copy_mode", "label": "复制而不是移动", "type": "bool", "group": "范围",
     "default": False, "help": "勾选后保留原文件，适合先试用。"},
    {"key": "skip_duplicate", "label": "内容相同的重复文件跳过", "type": "bool", "group": "范围",
     "default": True, "help": "目标位置已有一模一样的文件时不重复放一份。"},
    {"key": "unknown_dir", "label": "识别不出时放入", "type": "text", "group": "范围",
     "default": "_待确认", "help": "歌手判断失败的文件统一放这个目录，方便事后手工处理。"},
    {"key": "post_enrich", "label": "归档后自动收尾", "type": "bool", "group": "收尾",
     "default": True, "help": "归档跑完自动接着补全下面的项目，一次点击走完两步。"},
    {"key": "post_cover", "label": "嵌入专辑封面", "type": "bool", "group": "收尾",
     "default": True, "help": "缺少封面时下载 800px 图并写入（MP3 存 APIC，FLAC 存图片块）。"},
    {"key": "post_lyric", "label": "嵌入歌词", "type": "bool", "group": "收尾",
     "default": True, "help": "缺少歌词时下载带时间轴的 LRC 并写入（MP3 存 USLT，FLAC 存 lyrics）。"},
]

def default_settings() -> dict:
    return {s["key"]: s["default"] for s in SETTINGS_SPEC}

def load_config(root: str) -> dict:
    s = default_settings()
    p = os.path.join(root, CONFIG_NAME)
    if os.path.exists(p):
        try:
            with open(p, "r", encoding="utf-8") as f:
                saved = json.load(f)
            for k, v in saved.items():
                if k in s:
                    s[k] = v
        except Exception:
            pass
    return s

def save_config(root: str, settings: dict):
    try:
        with open(os.path.join(root, CONFIG_NAME), "w", encoding="utf-8") as f:
            json.dump(settings, f, ensure_ascii=False, indent=1)
    except Exception:
        pass

# ---------------------------------------------------------------- 标签读取

def _decode_id3_text(data: bytes) -> str:
    if not data:
        return ""
    enc = data[0]
    body = data[1:]
    try:
        if enc == 0:
            s = body.decode("latin-1")
        elif enc == 1:
            s = body.decode("utf-16")
        elif enc == 2:
            s = body.decode("utf-16-be")
        else:
            s = body.decode("utf-8")
    except Exception:
        s = body.decode("utf-8", "ignore")
    return s.replace("\x00", "").strip()

def _id3v2_frames(path: str) -> dict:
    """解析 ID3v2.2/2.3/2.4 的主要文本帧"""
    out = {}
    try:
        with open(path, "rb") as f:
            head = f.read(10)
            if head[:3] != b"ID3":
                return out
            ver = head[3]
            flags = head[5]
            size = ((head[6] & 0x7F) = 4:
        ext = struct.unpack(">I", body[:4])[0]
        body = body[4 + ext:]
    elif ver == 4 and flags & 0x40 and len(body) >= 4:
        ext = ((body[0] & 0x7F)  n:
                break
            fid = body[i:i + 3]
            if not re.match(rb"[A-Z0-9]{3}", fid):
                break
            fsize = int.from_bytes(body[i + 3:i + 6], "big")
            i += 6
        else:
            if i + 10 > n:
                break
            fid = body[i:i + 4]
            if not re.match(rb"[A-Z0-9]{4}", fid):
                break
            if ver == 3:
                fsize = struct.unpack(">I", body[i + 4:i + 8])[0]
            else:
                fsize = ((body[i + 4] & 0x7F)  n:
            break
        data = body[i:i + fsize]
        i += fsize
        key = mapping.get(fid.decode("latin-1"))
        if key and key not in out:
            txt = _decode_id3_text(data)
            if txt:
                out[key] = txt
    return out

def _id3v1_tags(path: str) -> dict:
    out = {}
    try:
        size = os.path.getsize(path)
        if size  dict:
    """FLAC 的 VORBIS_COMMENT(block type 4)"""
    out = {}
    try:
        with open(path, "rb") as f:
            if f.read(4) != b"fLaC":
                return out
            while True:
                head = f.read(4)
                if len(head)  dict:
    ext = os.path.splitext(path)[1].lower()
    tags = {}
    if ext == ".flac":
        tags.update(_flac_tags(path))
    else:
        tags.update(_id3v2_frames(path))
        if not tags.get("artist") or not tags.get("title"):
            for k, v in _id3v1_tags(path).items():
                tags.setdefault(k, v)
    if tags.get("artist") and not tags.get("title"):
        tags.update({k: v for k, v in _id3v1_tags(path).items() if k not in tags})
    return tags

# ---------------------------------------------------------------- 名称处理

ILLEGAL = re.compile(r'[<>:"/\\|?*\x00-\x1f]')
ARTIST_SPLIT = re.compile(r"(?:&|、|/|;|；|,|，|\bfeat\.|\bft\.|×)", re.I)
TRACK_PREFIX = re.compile(r"^\s*(?:\d{1,3})\s*[.\-_、）)]+\s*")
BRACKET = re.compile(r"（[^）]*）|\([^)]*\)|【[^】]*】|\[[^\]]*\]")

def sanitize(name: str, maxlen: int = 120) -> str:
    name = ILLEGAL.sub("", name or "")
    name = re.sub(r"\s+", " ", name).strip().strip(".")
    if len(name) > maxlen:
        name = name[:maxlen].rstrip(" .")
    return name or "未命名"

def split_artists(s: str) -> list:
    if not s:
        return []
    return [p.strip(" .·_") for p in ARTIST_SPLIT.split(s) if p.strip(" .·_")]

def norm_key(s: str) -> str:
    s = unicodedata.normalize("NFKC", s or "").lower()
    return re.sub(r"[^\w\u4e00-\u9fff]+", "", s)

def cleanup_artist(name: str) -> str:
    name = BRACKET.sub("", name)
    name = re.sub(r"\bfeat\.?\s.*$", "", name, flags=re.I)
    return name.strip(" -_·")

def strip_dupe(stem: str) -> str:
    return re.sub(r"\s*[（(]\d+[）)]\s*$", "", stem or "").strip()

def parse_filename(stem: str):
    s = TRACK_PREFIX.sub("", stem)
    # 去掉程序自己加的「(1)」「(2)」序号，避免每次重归档都改名
    s = strip_dupe(s)
    sep = None
    for pat in (r"\s+-\s+", r"-", r"_"):
        m = re.search(pat, s)
        if m and m.start() > 0:
            sep = m
            break
    if not sep:
        return None, s
    left, right = s[:sep.start()].strip(), s[sep.end():].strip()
    if not left or not right:
        return None, s
    if len(left) > 28 or re.search(r"(现场|Remix|版|Live|伴奏)", left, re.I):
        return None, s
    if re.search(r"-\d{6,}$", right):
        left, right = right.split("-")[0], left
    return left, right

ENGLISH_DIR = "英文歌"
CJK_RE = re.compile(r"[\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff]")

def is_latin_text(s: str) -> bool:
    """没有任何中日韩字符，且有字母数字——当作英文文本"""
    s = (s or "").strip()
    return bool(s) and not CJK_RE.search(s) and bool(re.search(r"[A-Za-z0-9]", s))

def folder_for(artist: str, title: str, settings: dict) -> str:
    """歌手目录名；开启「英文歌统一归档」时，纯英文的歌手+歌名一起进 ENGLISH_DIR"""
    if settings.get("english_group") and is_latin_text(artist) and is_latin_text(title):
        return ENGLISH_DIR
    return artist

def compose_filename(artist: str, title: str, ext: str, settings: dict, extra=()) -> str:
    order = settings.get("name_order", "artist_first")
    if order == "title_first":
        core = "%s%s%s" % (title, settings.get("separator", " - "), artist)
        if extra and settings.get("multi_artist") == "append":
            core += "（与%s）" % "、".join(extra)
    elif order == "title_only":
        core = title
        if extra and settings.get("multi_artist") == "append":
            core += "（与%s）" % "、".join(extra)
    else:
        core = "%s%s%s" % (artist, settings.get("separator", " - "), title)
        if extra and settings.get("multi_artist") == "append":
            core += "（与%s）" % "、".join(extra)
    return sanitize(core + ext)

# ---------------------------------------------------------------- 联网查询

_UA = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"}

def _http_json(url: str, timeout: float = 6.0, retry: int = 2):
    last = None
    for i in range(retry + 1):
        try:
            req = urllib.request.Request(url, headers=_UA)
            with urllib.request.urlopen(req, timeout=timeout) as r:
                return json.loads(r.read().decode("utf-8", "ignore"))
        except Exception as e:
            last = e
            time.sleep(0.4 * (i + 1))
    raise last

def lookup_itunes(title: str):
    try:
        url = ("https://itunes.apple.com/search?term=%s&entity=song&limit=8&country=cn"
               % urllib.parse.quote(title))
        data = _http_json(url)
        best = None
        for r in data.get("results", []):
            tn, ar = r.get("trackName") or "", r.get("artistName") or ""
            if not ar:
                continue
            sim = difflib.SequenceMatcher(None, norm_key(title), norm_key(tn)).ratio()
            if sim >= 0.72 and (best is None or sim > best[0]):
                best = (sim, ar, tn)
        if best:
            return best[1], best[0], "iTunes"
    except Exception:
        pass
    return None

def lookup_netease(title: str):
    try:
        url = ("https://music.163.com/api/search/get/web?s=%s&type=1&limit=8&offset=0&total=true"
               % urllib.parse.quote(title))
        data = _http_json(url)
        songs = (data.get("result") or {}).get("songs") or []
        best = None
        for s in songs:
            tn = s.get("name") or ""
            artists = s.get("artists") or []
            if not artists:
                continue
            ar = "/".join(a.get("name", "") for a in artists if a.get("name"))
            sim = difflib.SequenceMatcher(None, norm_key(title), norm_key(tn)).ratio()
            if sim >= 0.72 and (best is None or sim > best[0]):
                best = (sim, ar, tn)
        if best:
            return best[1], best[0], "网易云"
    except Exception:
        pass
    return None

class Resolver:
    def __init__(self, existing_dirs, settings=None, cache_path=None):
        self.settings = settings or default_settings()
        self.existing = {d: norm_key(d) for d in existing_dirs}
        self.merge = bool(self.settings.get("merge_existing", True))
        self.online = bool(self.settings.get("use_online", True))
        self.use_tag = bool(self.settings.get("use_tag", True))
        self.use_fn = bool(self.settings.get("use_filename", True))
        self.known = {norm_key(d) for d in existing_dirs}
        self.cache_path = cache_path
        self.cache = {}
        if cache_path and os.path.exists(cache_path):
            try:
                with open(cache_path, "r", encoding="utf-8") as f:
                    self.cache = json.load(f)
            except Exception:
                self.cache = {}

    def save_cache(self):
        if not self.cache_path:
            return
        try:
            with open(self.cache_path, "w", encoding="utf-8") as f:
                json.dump(self.cache, f, ensure_ascii=False, indent=1)
        except Exception:
            pass

    def parse_pair(self, stem: str, artist_hint: str = ""):
        """按命名顺序理解「A - B」：歌手在前还是歌名在前；
        已知标签歌手时，以「哪边是歌手」为准；否则看已知歌手目录；最后才看命名顺序设置"""
        left, right = parse_filename(stem)
        if not left or not right:
            return None, stem
        hint = norm_key(artist_hint) if artist_hint else ""
        if hint:
            lp = [norm_key(x) for x in split_artists(left)]
            rp = [norm_key(x) for x in split_artists(right)]
            if hint in lp and hint not in rp:
                return left, right
            if hint in rp and hint not in lp:
                return right, left
        kl, kr = norm_key(left), norm_key(right)
        if kr in self.known and kl not in self.known:
            return right, left
        if kl in self.known and kr not in self.known:
            return left, right
        if self.settings.get("name_order") == "title_first":
            return right, left
        return left, right

    def canonical(self, artist: str) -> str:
        artist = sanitize(cleanup_artist(artist), 60)
        if not artist or not self.merge:
            return artist
        k = norm_key(artist)
        if not k:
            return artist
        for d, dk in self.existing.items():
            if dk == k:
                return d
        best, score = None, 0.0
        for d, dk in self.existing.items():
            if not dk:
                continue
            if dk in k or k in dk:
                sc = min(len(dk), len(k)) / max(len(dk), len(k)) + 0.25
            else:
                sc = difflib.SequenceMatcher(None, dk, k).ratio()
            if sc > score:
                best, score = d, sc
        return best if best and score >= 0.86 else artist

    def online_artist(self, title: str):
        key = norm_key(title)
        if key in self.cache:
            c = self.cache[key]
            return (c.get("artist"), c.get("score", 0), c.get("from", "")) if c.get("artist") else None
        if not self.online:
            return None
        res = lookup_itunes(title) or lookup_netease(title)
        if res:
            self.cache[key] = {"artist": res[0], "score": round(res[1], 3), "from": res[2]}
            return res
        self.cache[key] = {"artist": None, "score": 0, "from": ""}
        return None

    def resolve(self, path: str):
        tags = read_tags(path) if self.use_tag else {}
        stem = os.path.splitext(os.path.basename(path))[0]
        title = tags.get("title") or ""
        artist = tags.get("artist") or tags.get("album_artist") or ""
        extra, method, conf, title_fixed = [], "", "", False

        if artist:
            artists = split_artists(artist)
            artist, extra = (artists[0] if artists else artist), artists[1:]
            method, conf = "标签", "高"
        else:
            fn_artist, fn_title = self.parse_pair(stem, artist) if self.use_fn else (None, stem)
            if not title:
                title = fn_title
            if fn_artist:
                artists = split_artists(fn_artist)
                artist, extra = (artists[0] if artists else fn_artist), artists[1:]
                method, conf = "文件名", "中"

        title = title or stem

        # 标签把歌手名误当歌名时，改用文件名里的歌名
        if artist and title:
            fn_artist, fn_title = self.parse_pair(stem, artist)
            # 比对时抹掉「(Live)」这类括号尾巴，否则「动力火车 (Live)」不会被认为等于「动力火车」
            sim_ta = difflib.SequenceMatcher(
                None, norm_key(cleanup_artist(title)), norm_key(cleanup_artist(artist))).ratio()
            if sim_ta >= 0.85 and fn_title and norm_key(fn_title) != norm_key(title):
                title, title_fixed = fn_title, True
            elif fn_artist and norm_key(title) == norm_key(fn_artist) and fn_title:
                title, title_fixed = fn_title, True

        if not artist:
            hit = self.online_artist(title)
            if hit and hit[0]:
                artists = split_artists(hit[0])
                artist, extra = (artists[0] if artists else hit[0]), artists[1:]
                method, conf = "联网(%s)" % (hit[2] or "?"), ("高" if hit[1] >= 0.92 else "中")

        if not artist:
            return {"artist": self.settings.get("unknown_dir") or "_待确认",
                    "raw_artist": "", "title": title, "method": "未识别", "conf": "低",
                    "extra": [], "unknown": True, "title_fixed": False}

        return {"artist": self.canonical(artist), "raw_artist": artist, "title": title,
                "method": method, "conf": conf, "extra": extra,
                "unknown": False, "title_fixed": title_fixed}

# ---------------------------------------------------------------- 规划

def iter_audio(root: str, recursive: bool):
    if recursive:
        for dirpath, dirnames, filenames in os.walk(root):
            dirnames[:] = [d for d in dirnames if not d.startswith(".")]
            for fn in filenames:
                if os.path.splitext(fn)[1].lower() in AUDIO_EXT:
                    yield os.path.join(dirpath, fn)
    else:
        for fn in sorted(os.listdir(root)):
            p = os.path.join(root, fn)
            if os.path.isfile(p) and os.path.splitext(fn)[1].lower() in AUDIO_EXT:
                yield p

def file_sig(path: str):
    try:
        st = os.stat(path)
        if st.st_size  %s : %s" % (it["src_name"], it["target"], e))
    return moved, skipped, failed, log_path

def undo(root):
    log_path = os.path.join(root, LOG_NAME)
    if not os.path.exists(log_path):
        return 0, 0, 0
    with open(log_path, encoding="utf-8-sig") as f:
        rows = list(csv.DictReader(f))
    back = skip = fail = 0
    for r in reversed(rows):
        src, dst, act = r["原路径"], r["新路径"], r["操作"]
        try:
            if act == "移动":
                if not os.path.exists(dst) or os.path.exists(src):
                    skip += 1
                    continue
                os.makedirs(os.path.dirname(src), exist_ok=True)
                shutil.move(dst, src)
                back += 1
            else:
                # 复制出来的那份：撤销＝删掉副本，原文件还在原位
                if os.path.exists(dst) and os.path.abspath(dst) != os.path.abspath(src):
                    os.remove(dst)
                    back += 1
                else:
                    skip += 1
                    continue
            d = os.path.dirname(dst)
            try:
                if os.path.isdir(d) and not os.listdir(d):
                    os.rmdir(d)
            except Exception:
                pass
        except Exception:
            fail += 1
    os.remove(log_path)
    return back, skip, fail

# ---------------------------------------------------------------- 标签补全
try:
    import mutagen
    from mutagen.id3 import ID3, TIT2, TPE1, TALB, TDRC, TCON, TRCK, APIC, USLT
    from mutagen.flac import FLAC, Picture
    from mutagen.mp3 import MP3
    from mutagen.mp4 import MP4, MP4Cover
    HAVE_MUTAGEN = True
except Exception:                     # 没装 mutagen 时只读不写
    HAVE_MUTAGEN = False

META_KEYS = ("title", "artist", "album", "year", "genre", "track")
META_LABELS = {"title": "歌名", "artist": "歌手", "album": "专辑",
               "year": "年份", "genre": "流派", "track": "音轨"}

def read_meta(path: str) -> dict:
    """读取现有标签，统一成 6 个字段"""
    ext = os.path.splitext(path)[1].lower()
    out = {k: "" for k in META_KEYS}
    if HAVE_MUTAGEN:
        try:
            if ext == ".mp3":
                tags = MP3(path).tags
                if tags:
                    out["title"] = str(tags.get("TIT2", ""))
                    out["artist"] = str(tags.get("TPE1", ""))
                    out["album"] = str(tags.get("TALB", ""))
                    y = str(tags.get("TDRC") or tags.get("TYER") or "")
                    out["year"] = y[:4]
                    out["genre"] = str(tags.get("TCON", ""))
                    out["track"] = str(tags.get("TRCK", ""))
                    return out
            elif ext == ".flac":
                f = FLAC(path)
                for k in ("title", "artist", "album", "genre"):
                    v = f.get(k)
                    out[k] = v[0] if v else ""
                y = f.get("date") or f.get("year")
                out["year"] = (y[0][:4] if y else "")
                t = f.get("tracknumber")
                out["track"] = t[0] if t else ""
                return out
            elif ext in (".m4a", ".mp4"):
                m = MP4(path)
                out["title"] = (m.get("\xa9nam") or [""])[0]
                out["artist"] = (m.get("\xa9ART") or [""])[0]
                out["album"] = (m.get("\xa9alb") or [""])[0]
                out["year"] = (m.get("\xa9day") or [""])[0][:4]
                out["genre"] = (m.get("\xa9gen") or [""])[0]
                return out
        except Exception:
            pass
    tags = read_tags(path)
    out["title"] = tags.get("title", "")
    out["artist"] = tags.get("artist", "")
    out["album"] = tags.get("album", "")
    return out

def guess_meta(path: str, resolver=None, allow_online: bool = False) -> dict:
    """缺什么补什么：先读标签，再退到文件名，最后（可选）联网补专辑/年份"""
    meta = read_meta(path)
    stem = os.path.splitext(os.path.basename(path))[0]
    if not meta["title"]:
        _, t = parse_filename(stem)
        meta["title"] = t
    if not meta["artist"] and resolver is not None:
        meta["artist"] = resolver.resolve(path)["artist"]
    if not meta["track"]:
        m = re.match(r"^\s*(\d{1,3})\s*[.\-_、]", stem)
        if m:
            meta["track"] = str(int(m.group(1)))

    src = "已读取" if meta["title"] else "文件名"
    if allow_online and meta["title"] and any(not meta[k] for k in ("album", "year", "genre")):
        info = lookup_full(meta["title"], meta["artist"])
        if info:
            hit = ""
            for k in ("album", "year", "genre", "track"):
                if not meta.get(k) and info.get(k):
                    meta[k] = info[k]
                    hit = info.get("from", "联网")
            if hit:
                src = hit
    return meta, src

def lookup_full(title: str, artist: str = "") -> dict:
    """在线查专辑/年份/流派；只有「歌名高度一致且歌手对得上」才采纳，宁缺毋滥"""
    def good(tn: str, ar: str) -> bool:
        sim = difflib.SequenceMatcher(None, norm_key(title), norm_key(tn)).ratio()
        if sim  best[0]:
            best = (score, s)
    return best[1] if best else None

def _img_mime(data: bytes) -> str:
    if data[:8].startswith(b"\x89PNG"):
        return "image/png"
    return "image/jpeg"

def _normalize_cover(data: bytes) -> bytes:
    """统一成 800px 以内的 JPEG，省空间也避免个别播放器不认 PNG 封面"""
    try:
        from PIL import Image
        import io
        im = Image.open(io.BytesIO(data))
        im.load()
        if max(im.size) > 800:
            im.thumbnail((800, 800), Image.LANCZOS)
        if im.mode not in ("RGB", "L"):
            im = im.convert("RGB")
        out = io.BytesIO()
        im.save(out, format="JPEG", quality=88, optimize=True)
        jpg = out.getvalue()
        if len(jpg) > 3000:
            return jpg
    except Exception:
        pass
    return data

def fetch_cover(title: str, artist: str = ""):
    """下载专辑封面，返回 (bytes, 来源)"""
    song = _best_song(title, artist, netease_search((title + " " + artist).strip()))
    if song:
        pic = ((song.get("album") or {}).get("picUrl") or "").replace("http://", "https://")
        if not pic:
            # 搜索接口只给 picId，取歌曲详情/专辑详情换出真实图片地址
            try:
                sid = song.get("id")
                if sid:
                    d = _http_json("https://music.163.com/api/song/detail?ids=[%d]" % int(sid))
                    so = (d.get("songs") or [{}])[0]
                    pic = ((so.get("album") or {}).get("picUrl") or "").replace("http://", "https://")
                if not pic:
                    aid = (song.get("album") or {}).get("id")
                    if aid:
                        a = _http_json("https://music.163.com/api/album/%d" % int(aid))
                        pic = ((a.get("album") or {}).get("picUrl") or "").replace("http://", "https://")
            except Exception:
                pic = ""
        if pic:
            try:
                data = _http_bytes(pic + ("?param=800y800" if "?" not in pic else ""))
                if len(data) > 8000 and (data[:2] == b"\xff\xd8" or data[:8].startswith(b"\x89PNG")):
                    return _normalize_cover(data), "网易云"
            except Exception:
                pass

    # 备用：QQ 音乐（albummid 拼封面地址）
    try:
        q = urllib.parse.quote((title + " " + artist).strip())
        raw = _http_bytes("https://c.y.qq.com/soso/fcgi-bin/client_search_cp?w=%s&format=json&p=1&n=5"
                          % q, referer="https://y.qq.com/")
        data = json.loads(raw.decode("utf-8", "ignore"))
        lst = ((data.get("data") or {}).get("song") or {}).get("list") or []
        for s in lst:
            tn = s.get("songname") or ""
            ar = "/".join(x.get("name", "") for x in (s.get("singer") or []))
            if not _best_song(title, artist, [{"name": tn, "artists": [{"name": ar}]}]):
                continue
            mid = s.get("albummid")
            if not mid:
                continue
            img = _http_bytes("https://y.gtimg.cn/music/photo_new/T002R800x800M000%s.jpg" % mid,
                              referer="https://y.qq.com/")
            if len(img) > 8000 and img[:2] == b"\xff\xd8":
                return img, "QQ音乐"
    except Exception:
        pass
    return None, ""

def fetch_lyrics(title: str, artist: str = ""):
    """下载歌词（优先带时间轴的 LRC），返回 (文本, 来源)"""
    song = _best_song(title, artist, netease_search((title + " " + artist).strip()))
    if song and song.get("id"):
        try:
            data = _http_json("https://music.163.com/api/song/lyric?id=%d&lv=1&kv=1&tv=-1"
                              % int(song["id"]))
            lrc = (data.get("lrc") or {}).get("lyric") or ""
            if lrc.strip():
                return lrc.strip(), "网易云"
        except Exception:
            pass

    try:
        q = urllib.parse.quote((title + " " + artist).strip())
        raw = _http_bytes("https://c.y.qq.com/soso/fcgi-bin/client_search_cp?w=%s&format=json&p=1&n=5"
                          % q, referer="https://y.qq.com/")
        data = json.loads(raw.decode("utf-8", "ignore"))
        lst = ((data.get("data") or {}).get("song") or {}).get("list") or []
        for s in lst:
            tn = s.get("songname") or ""
            ar = "/".join(x.get("name", "") for x in (s.get("singer") or []))
            if not _best_song(title, artist, [{"name": tn, "artists": [{"name": ar}]}]) or not s.get("songmid"):
                continue
            raw2 = _http_bytes("https://c.y.qq.com/lyric/fcgi-bin/fcg_query_lyric_new.fcg"
                               "?songmid=%s&format=json&g_tk=5381" % s["songmid"],
                               referer="https://y.qq.com/portal/player.html")
            j = json.loads(raw2.decode("utf-8", "ignore"))
            if j.get("lyric"):
                import base64
                txt = base64.b64decode(j["lyric"]).decode("utf-8", "ignore")
                if txt.strip():
                    return txt.strip(), "QQ音乐"
    except Exception:
        pass
    return None, ""

def probe_media(path: str):
    """看看文件里有没有封面/歌词，返回 (有封面, 有歌词, 歌词字数)"""
    if not HAVE_MUTAGEN:
        return False, False, 0
    ext = os.path.splitext(path)[1].lower()
    try:
        if ext == ".mp3":
            tags = ID3(path)
            cover = any(k.startswith("APIC") and getattr(tags[k], "data", b"") for k in tags.keys())
            lyr = ""
            for k in tags.keys():
                if k.startswith("USLT"):
                    lyr = str(getattr(tags[k], "text", "") or "")
                    break
            return cover, bool(lyr.strip()), len(lyr)
        if ext == ".flac":
            f = FLAC(path)
            cover = any(p.data for p in f.pictures)
            lyr = "\n".join(f.get("lyrics") or f.get("LYRICS") or [])
            return cover, bool(lyr.strip()), len(lyr)
        if ext in (".m4a", ".mp4"):
            m = MP4(path)
            cover = bool(m.get("covr"))
            lyr = "\n".join(str(x) for x in (m.get("\xa9lyr") or []))
            return cover, bool(lyr.strip()), len(lyr)
        if ext in (".ogg", ".oga"):
            from mutagen.oggvorbis import OggVorbis
            o = OggVorbis(path)
            cover = bool(o.get("metadata_block_picture")) or bool(o.get("coverart"))
            lyr = "\n".join(o.get("lyrics") or [])
            return cover, bool(lyr.strip()), len(lyr)
    except Exception:
        return False, False, 0
    return False, False, 0

def _duration(p: str):
    ext = os.path.splitext(p)[1].lower()
    try:
        if ext == ".mp3":
            return MP3(p).info.length
        if ext == ".flac":
            return FLAC(p).info.length
        if ext in (".m4a", ".mp4"):
            return MP4(p).info.length
    except Exception:
        return None
    return None

def _safe_replace(path: str, writer):
    """在临时副本上写，校验通过后原子替换；任何一步失败原文件一个字节都不动"""
    folder = os.path.dirname(path) or "."
    tmp = os.path.join(folder, ".~%s.writing" % os.path.basename(path))
    size_before = os.path.getsize(path)
    dur_before = _duration(path)
    shutil.copy2(path, tmp)
    try:
        writer(tmp)
        if os.path.getsize(tmp)  0.5:
            raise IOError("写入后时长变化 %.2f 秒" % (dur_after - dur_before))
        os.replace(tmp, path)
    except Exception:
        try:
            os.remove(tmp)
        except Exception:
            pass
        raise

def embed_cover(path: str, data: bytes):
    """把封面写进文件（已有的封面会被替换），原子写入"""
    if not HAVE_MUTAGEN:
        return False, "未安装 mutagen"
    ext = os.path.splitext(path)[1].lower()

    def _write(p):
        if ext == ".mp3":
            try:
                tags = ID3(p)
            except Exception:
                tags = ID3()
            for k in list(tags.keys()):
                if k.startswith("APIC"):
                    tags.delall(k)
            tags.add(APIC(encoding=3, mime=_img_mime(data), type=3, desc="Cover", data=data))
            tags.update_to_v23()
            tags.save(p, v2_version=3)
        elif ext == ".flac":
            f = FLAC(p)
            pic = Picture()
            pic.type = 3
            pic.mime = _img_mime(data)
            pic.desc = "Cover"
            pic.data = data
            f.clear_pictures()
            f.add_picture(pic)
            f.save()
        elif ext in (".m4a", ".mp4"):
            m = MP4(p)
            m["covr"] = [MP4Cover(data, imageformat=MP4Cover.FORMAT_JPEG)]
            m.save()
        else:
            raise ValueError("不支持的格式")

    try:
        _safe_replace(path, _write)
        return True, "ok"
    except Exception as e:
        return False, str(e)

def embed_lyrics(path: str, text: str):
    """把歌词（LRC 纯文本）写进文件，原子写入"""
    if not HAVE_MUTAGEN:
        return False, "未安装 mutagen"
    ext = os.path.splitext(path)[1].lower()
    text = text.strip()

    def _write(p):
        if ext == ".mp3":
            try:
                tags = ID3(p)
            except Exception:
                tags = ID3()
            for k in list(tags.keys()):
                if k.startswith("USLT"):
                    tags.delall(k)
            tags.add(USLT(encoding=3, lang="chi", desc="", text=text))
            tags.update_to_v23()
            tags.save(p, v2_version=3)
        elif ext == ".flac":
            f = FLAC(p)
            f["lyrics"] = [text]
            f.save()
        elif ext in (".m4a", ".mp4"):
            m = MP4(p)
            m["\xa9lyr"] = [text]
            m.save()
        else:
            raise ValueError("不支持的格式")

    try:
        _safe_replace(path, _write)
        return True, "ok"
    except Exception as e:
        return False, str(e)

def enrich_after(root: str, settings: dict = None, progress=None):
    """归档后的收尾：只补空着的标签、封面和歌词，已有内容一律不动"""
    settings = settings or default_settings()
    online = bool(settings.get("use_online"))
    files = list(iter_audio(root, True))
    rep = {"total": len(files), "meta": 0, "cover": 0, "lyric": 0,
           "fail": 0, "notes": []}
    if not HAVE_MUTAGEN:
        rep["notes"].append("未安装 mutagen，无法写入标签")
        return rep

    for i, p in enumerate(files, 1):
        base = os.path.basename(p)
        if progress:
            progress(i, len(files), base)
        try:
            orig = read_meta(p)
            has_cover, has_lyric, _ = probe_media(p)
            do_cover = bool(settings.get("post_cover", True))
            do_lyric = bool(settings.get("post_lyric", True))
            need_meta = online and (not orig.get("album") or not orig.get("year"))
            need_cover = do_cover and not has_cover
            need_lyric = do_lyric and not has_lyric
            if not need_meta and not need_cover and not need_lyric:
                continue
            if not orig.get("title"):
                rep["notes"].append("%s 没有歌名，跳过" % base)
                continue

            if need_meta:
                info = lookup_full(orig["title"], orig.get("artist", ""))
                filled = False
                for k in ("album", "year"):
                    if not orig.get(k) and info.get(k):
                        orig[k] = info[k]
                        filled = True
                if filled:
                    if write_meta(p, orig)[0]:
                        rep["meta"] += 1
                time.sleep(0.2)

            if need_cover:
                data, _src = fetch_cover(orig["title"], orig.get("artist", ""))
                if data and embed_cover(p, data)[0]:
                    rep["cover"] += 1
                else:
                    rep["notes"].append("%s 封面未找到" % base)
                time.sleep(0.2)

            if need_lyric:
                text, _src = fetch_lyrics(orig["title"], orig.get("artist", ""))
                if text and embed_lyrics(p, text)[0]:
                    rep["lyric"] += 1
                else:
                    rep["notes"].append("%s 歌词未找到" % base)
                time.sleep(0.2)
        except Exception as e:
            rep["fail"] += 1
            rep["notes"].append("%s：%s" % (base, e))
    return rep

def write_meta(path: str, meta: dict):
    """把缺失字段写回文件；只写有值的字段，原子写入，不动其他内容"""
    if not HAVE_MUTAGEN:
        return False, "未安装 mutagen，无法写入"
    ext = os.path.splitext(path)[1].lower()

    def _write(p):
        if ext == ".mp3":
            try:
                tags = ID3(p)
            except Exception:
                tags = ID3()
            if meta.get("title"):
                tags.setall("TIT2", [TIT2(encoding=1, text=[meta["title"]])])
            if meta.get("artist"):
                tags.setall("TPE1", [TPE1(encoding=1, text=[meta["artist"]])])
            if meta.get("album"):
                tags.setall("TALB", [TALB(encoding=1, text=[meta["album"]])])
            if meta.get("year"):
                tags.setall("TDRC", [TDRC(encoding=1, text=[str(meta["year"])])])
            if meta.get("genre"):
                tags.setall("TCON", [TCON(encoding=1, text=[meta["genre"]])])
            if meta.get("track"):
                tags.setall("TRCK", [TRCK(encoding=1, text=[str(meta["track"])])])
            tags.update_to_v23()
            tags.save(p, v2_version=3)
        elif ext == ".flac":
            f = FLAC(p)
            for k, tag in (("title", "title"), ("artist", "artist"), ("album", "album"),
                           ("genre", "genre"), ("year", "date"), ("track", "tracknumber")):
                if meta.get(k):
                    f[tag] = [str(meta[k])]
            f.save()
        elif ext in (".m4a", ".mp4"):
            m = MP4(p)
            pairs = (("title", "\xa9nam"), ("artist", "\xa9ART"), ("album", "\xa9alb"),
                     ("year", "\xa9day"), ("genre", "\xa9gen"))
            for k, tag in pairs:
                if meta.get(k):
                    m[tag] = [str(meta[k])]
            m.save()
        else:
            raise ValueError("不支持的格式")

    try:
        _safe_replace(path, _write)
        return True, "ok"
    except Exception as e:
        return False, str(e)

# ---------------------------------------------------------------- 命令行

def _print_plan(plan, root):
    def dw(s):
        return sum(2 if unicodedata.east_asian_width(c) in "WF" else 1 for c in s)

    def pad(s, w):
        s = s if dw(s) ",
                       lambda e: self.canvas.configure(scrollregion=self.canvas.bbox("all")))
        self.win = self.canvas.create_window((0, 0), window=self.body, anchor="nw")
        self.canvas.configure(yscrollcommand=self.vbar.set)
        self.canvas.pack(side="left", fill="both", expand=True)
        self.vbar.pack(side="right", fill="y")
        self.canvas.bind("",
                         lambda e: self.canvas.itemconfigure(self.win, width=e.width))
        self.canvas.bind_all("", self._wheel, add="+")

    def _wheel(self, event):
        if self.winfo_containing(event.x_root, event.y_root) in (self.canvas, self.body):
            self.canvas.yview_scroll(int(-event.delta / 120), "units")

class App:
    def __init__(self, root_dir=None):
        self.win = tk.Tk()
        self.win.title("MP3 归档助手")
        _ico = app_icon_path()
        if _ico:
            try:
                self.win.iconbitmap(default=_ico)
            except Exception:
                try:
                    self.win.iconbitmap(_ico)
                except Exception:
                    pass

        # 统一缩放系数：96dpi 下为 1，高 DPI 屏按倍数放大所有像素尺寸
        self.s = max(1.0, float(self.win.tk.call("tk", "scaling")) / 1.3333)
        global FONT, FONT_S
        FONT = ("Microsoft YaHei UI", -int(15 * self.s))
        FONT_S = ("Microsoft YaHei UI", -int(12 * self.s))
        self.F_TINY = ("Microsoft YaHei UI", -int(11 * self.s))

        sw, sh = self.win.winfo_screenwidth(), self.win.winfo_screenheight()
        w, h = min(int(760 * self.s), sw - 60), min(int(517 * self.s), sh - 120)
        self.win.geometry("%dx%d+%d+%d" % (w, h, max(0, (sw - w) // 2), max(0, (sh - h) // 4)))
        self.win.minsize(int(640 * self.s), int(447 * self.s))

        style = ttk.Style()
        try:
            style.theme_use("vista")
        except Exception:
            pass
        style.configure("Treeview", font=FONT_S, rowheight=int(22 * self.s))
        style.configure("Treeview.Heading", font=("Microsoft YaHei UI", -int(12 * self.s)))
        style.configure("TLabel", font=FONT_S)
        style.configure("TButton", font=FONT_S, padding=(int(8 * self.s), int(2 * self.s)))
        style.configure("TCheckbutton", font=FONT_S)
        style.configure("TCombobox", font=FONT_S)

        self.plan = []
        self.display = []
        self.sort_col, self.sort_desc = None, False
        self.scanning = False
        self.last_apply = (0, 0, 0)
        self.q = queue.Queue()
        self.dir_var = tk.StringVar(value=root_dir or os.getcwd())
        self.filter_var = tk.BooleanVar(value=False)
        self.status_var = tk.StringVar(value="选择目录后点「扫描预览」")

        self._build_top()
        self._build_body()
        self._build_bottom()

        self.settings = core.load_config(self.dir_var.get())
        self._apply_settings_to_widgets(self.settings)

        # 设置项变多时窗口要跟着长高，避免最后一行被底部按钮压住
        self.win.update()
        extra = self.left.body.winfo_reqheight() - self.left.winfo_height()
        if 0 ", self.on_double_click)
        self.tree.bind(">", self.on_select)
        self.tree.bind("", self.on_right_click)

        self.menu = tk.Menu(self.win, tearoff=0, font=FONT_S)
        self.menu.add_command(label="修改歌手…", command=lambda: self.edit_cell("artist"))
        self.menu.add_command(label="修改歌名…", command=lambda: self.edit_cell("title"))
        self.menu.add_separator()
        self.menu.add_command(label="本次忽略该文件", command=self.ignore_selected)
        self.menu.add_command(label="用文件里的歌手名重填", command=self.reset_artist)
        self.menu.add_separator()
        self.menu.add_command(label="打开所在文件夹", command=self.open_folder)

        self.detail = ttk.Label(right, text="", font=self.F_TINY,
                                foreground="#888", anchor="w")
        self.detail.pack(fill="x", pady=(2, 0))

    def _build_settings(self, parent):
        groups = {}
        for sp in core.SETTINGS_SPEC:
            g = groups.get(sp["group"])
            if g is None:
                g = ttk.LabelFrame(parent, text=" " + sp["group"] + " ",
                                   padding=(int(6 * self.s), int(1 * self.s), int(6 * self.s), int(1 * self.s)))
                g.pack(fill="x", pady=(0, int(2 * self.s)), padx=int(1 * self.s))
                groups[sp["group"]] = g

            if sp["type"] == "bool":
                var = tk.BooleanVar(value=sp["default"])
                cb = ttk.Checkbutton(g, text=sp["label"], variable=var)
                cb.pack(anchor="w", pady=0)
                self._tip(cb, sp.get("help", ""))
            else:
                row = ttk.Frame(g)
                row.pack(fill="x", pady=(2, 0))
                ttk.Label(row, text=sp["label"], anchor="w",
                          font=FONT_S).pack(side="left")
                if sp["type"] == "choice":
                    var = tk.StringVar()
                    labels = [c[0] for c in sp["choices"]]
                    self.choice_map[sp["key"]] = {c[0]: c[1] for c in sp["choices"]}
                    w = ttk.Combobox(row, textvariable=var, values=labels,
                                     state="readonly", font=FONT_S, width=12)
                    w.pack(side="left", fill="x", expand=True)
                else:
                    var = tk.StringVar(value=sp["default"])
                    w = ttk.Entry(row, textvariable=var, font=FONT_S, width=8)
                    w.pack(side="left", fill="x", expand=True)
                self._tip(w, sp.get("help", ""))
            self.vars[sp["key"]] = var

        bar = ttk.Frame(parent)
        bar.pack(fill="x", padx=int(2 * self.s), pady=(int(2 * self.s), int(4 * self.s)))
        ttk.Button(bar, text="恢复默认", width=8, command=self.reset_settings).pack(side="left")
        ttk.Label(bar, text="设置自动保存", font=self.F_TINY,
                  foreground="#aaa").pack(side="left", padx=4)

    def _tip(self, widget, text):
        """悬停 0.6 秒弹出说明，避免把界面撑高"""
        if not text:
            return
        state = {"win": None, "job": None}

        def popup():
            if not widget.winfo_exists() or state["win"]:
                return
            tw = tk.Toplevel(widget)
            tw.wm_overrideredirect(True)
            tk.Label(tw, text=text, bg="#ffffe1", fg="#333", justify="left",
                     wraplength=250, padx=6, pady=3,
                     font=("Microsoft YaHei UI", -12),
                     relief="solid", borderwidth=1).pack()
            tw.geometry("+%d+%d" % (widget.winfo_rootx(),
                                    widget.winfo_rooty() + widget.winfo_height() + 2))
            state["win"] = tw

        def show(_e=None):
            if not state["win"]:
                state["job"] = widget.after(600, popup)

        def hide(_e=None):
            if state["job"]:
                widget.after_cancel(state["job"])
                state["job"] = None
            if state["win"]:
                state["win"].destroy()
                state["win"] = None

        widget.bind("", show, add="+")
        widget.bind("", hide, add="+")

    def _build_bottom(self):
        bar = ttk.Frame(self.win, padding=(int(8 * self.s), int(2 * self.s), int(8 * self.s), int(6 * self.s)))
        bar.pack(fill="x")
        self.prog = ttk.Progressbar(bar, mode="determinate", length=int(150 * self.s))
        self.prog.pack(side="left", padx=(0, 8))
        ttk.Button(bar, text="开始归档", width=8, command=self.apply).pack(side="left")
        ttk.Button(bar, text="撤销", width=6, command=self.do_undo).pack(side="left", padx=4)
        ttk.Button(bar, text="导出清单", width=8, command=self.export).pack(side="left")
        ttk.Button(bar, text="补全标签", width=8, command=self.open_tagger).pack(side="left", padx=4)
        ttk.Button(bar, text="打开目录", width=8,
                   command=lambda: self._explore(self.dir_var.get())).pack(side="left", padx=4)
        ttk.Button(bar, text="设置", width=5, command=self.toggle_settings).pack(side="right")

    def open_tagger(self):
        root = self.dir_var.get()
        if not os.path.isdir(root):
            messagebox.showerror("目录无效", "找不到目录：%s" % root)
            return
        TagWindow(self, root, self.collect_settings())

    # ------------------------------------------------------------ 设置读写

    def _apply_settings_to_widgets(self, s):
        for sp in core.SETTINGS_SPEC:
            v = s.get(sp["key"], sp["default"])
            var = self.vars[sp["key"]]
            if sp["type"] == "choice":
                for label, val in self.choice_map[sp["key"]].items():
                    if val == v:
                        var.set(label)
                        break
            else:
                var.set(v)

    def collect_settings(self):
        s = {}
        for sp in core.SETTINGS_SPEC:
            k, t = sp["key"], sp["type"]
            v = self.vars[k].get()
            if t == "choice":
                s[k] = self.choice_map[k].get(v, sp["default"])
            elif t == "bool":
                s[k] = bool(v)
            else:
                s[k] = str(v) if sp.get("nostrip") else (str(v).strip() or sp["default"])
        return s

    def reset_settings(self):
        if messagebox.askyesno("恢复默认", "把所有设置恢复为默认值？"):
            self._apply_settings_to_widgets(core.default_settings())

    def toggle_settings(self):
        if self.left_frame.winfo_manager():
            self.left_frame.pack_forget()
        else:
            self.left_frame.pack(side="left", fill="y", padx=(0, 6),
                                 before=self.right_frame)

    # ------------------------------------------------------------ 动作

    def choose_dir(self):
        d = filedialog.askdirectory(initialdir=self.dir_var.get() or os.getcwd())
        if d:
            self.dir_var.set(d)
            self._apply_settings_to_widgets(core.load_config(d))
            self.plan.clear()
            self.refresh_table()

    def scan(self):
        if self.scanning:
            return
        root = self.dir_var.get()
        if not os.path.isdir(root):
            messagebox.showerror("目录无效", "找不到目录：%s" % root)
            return
        self.settings = self.collect_settings()
        core.save_config(root, self.settings)
        self.scanning = True
        self.prog.configure(value=0, maximum=1)
        self.status_var.set("扫描中…")

        def worker():
            try:
                def prog(i, n, name):
                    self.q.put(("prog", i, n, name))
                plan = core.build_plan(root, self.settings, progress=prog)
                total = len(list(core.iter_audio(root, bool(self.settings.get("recursive")))))
                self.q.put(("plan", plan, total))
            except Exception as e:
                self.q.put(("err", repr(e)))

        threading.Thread(target=worker, daemon=True).start()

    def _pump(self):
        try:
            while True:
                msg = self.q.get_nowait()
                if msg[0] == "prog":
                    _, i, n, name = msg
                    self.prog.configure(maximum=max(n, 1), value=i)
                    self.status_var.set("扫描中 %d/%d  %s" % (i, n, name[:28]))
                elif msg[0] == "plan":
                    self.scanning = False
                    self.plan = msg[1]
                    total = msg[2] if len(msg) > 2 else len(self.plan)
                    self.refresh_table()
                    self.prog.configure(value=0)
                    if not self.plan:
                        self.status_var.set("没有待归档的文件（%d 首已在正确目录里）" % total
                                            if total else "这个目录里没找到音频文件")
                    else:
                        n_art = len({it["artist"] for it in self.plan})
                        unk = sum(1 for it in self.plan if it["unknown"])
                        done = total - len(self.plan)
                        tail = "；%d 首已在位" % done if done > 0 else ""
                        self.status_var.set("共 %d 个文件，%d 位歌手，%d 个待确认%s"
                                            % (len(self.plan), n_art, unk, tail))
                elif msg[0] == "err":
                    self.scanning = False
                    messagebox.showerror("扫描出错", msg[1])
                elif msg[0] == "apply_prog":
                    _, i, n, name = msg
                    self.prog.configure(maximum=max(n, 1), value=i)
                    self.status_var.set("归档中 %d/%d  %s" % (i, n, name[:28]))
                elif msg[0] == "done":
                    _, moved, skipped, failed = msg
                    self.prog.configure(value=0)
                    self.plan.clear()
                    self.refresh_table()
                    self.last_apply = (moved, skipped, failed)
                    if (self.settings.get("post_enrich", True) and moved > 0
                            and (self.settings.get("post_cover", True)
                                 or self.settings.get("post_lyric", True)
                                 or self.settings.get("use_online", True))):
                        self.status_var.set("已归档 %d 个，正在收尾补全…" % moved)
                        self.start_enrich()
                    else:
                        self.status_var.set("完成：归档 %d，跳过 %d，失败 %d"
                                            % (moved, skipped, failed))
                        self.show_apply_result(moved, skipped, failed)
                elif msg[0] == "enrich_prog":
                    _, i, n, name = msg
                    self.prog.configure(maximum=max(n, 1), value=i)
                    self.status_var.set("补全中 %d/%d  %s" % (i, n, name[:26]))
                elif msg[0] == "enrich_done":
                    rep = msg[1]
                    self.prog.configure(value=0)
                    self.status_var.set("全部完成：补标签 %d、补封面 %d、补歌词 %d"
                                        % (rep.get("meta", 0), rep.get("cover", 0),
                                           rep.get("lyric", 0)))
                    self.show_apply_result(*self.last_apply, rep=rep)
                elif msg[0] == "enrich_err":
                    messagebox.showerror("补全出错", msg[1])
        except queue.Empty:
            pass
        self.win.after(120, self._pump)

    def start_enrich(self):
        root = self.dir_var.get()

        def worker():
            try:
                rep = core.enrich_after(root, self.settings,
                                        progress=lambda i, n, nm: self.q.put(
                                            ("enrich_prog", i, n, nm)))
                self.q.put(("enrich_done", rep))
            except Exception as e:
                self.q.put(("enrich_err", repr(e)))

        threading.Thread(target=worker, daemon=True).start()

    def show_apply_result(self, moved, skipped, failed, rep=None):
        note = "成功归档 %d 个\n跳过 %d 个\n失败 %d 个" % (moved, skipped, failed)
        if rep is not None:
            note += ("\n\n收尾：补标签 %d、补封面 %d、补歌词 %d" %
                     (rep.get("meta", 0), rep.get("cover", 0), rep.get("lyric", 0)))
            if rep.get("fail"):
                note += "\n收尾失败 %d 个" % rep["fail"]
            notes = rep.get("notes") or []
            if notes:
                note += "\n\n" + "\n".join(notes[:6])
        note += "\n\n清单：%s\n日志：%s（可用「撤销」还原）" % (core.REPORT_NAME, core.LOG_NAME)
        messagebox.showinfo("归档完成", note)

    def refresh_table(self):
        self.tree.delete(*self.tree.get_children())
        only_bad = self.filter_var.get()
        pool = [it for it in self.plan
                if (not only_bad) or it["unknown"] or it["conf"] == "低"]
        if self.sort_col:
            key_map = {"idx": lambda it: self.plan.index(it) + 1,
                       "conf": lambda it: {"高": 0, "中": 1, "低": 2}.get(it["conf"], 3)}
            pool.sort(key=lambda it: key_map.get(self.sort_col,
                                                 lambda it: it.get(self.sort_col, "")),
                      reverse=self.sort_desc)
        self.display = pool
        for it in pool:
            tags = []
            if it.get("edited"):
                tags.append("edited")
            elif it["unknown"]:
                tags.append("unknown")
            if it["action"].startswith("跳过") or it.get("ignored"):
                tags.append("skip")
            self.tree.insert("", "end", iid=str(id(it)), tags=tags,
                             values=(self.plan.index(it) + 1, it["src_name"], it["artist"],
                                     it["title"], it["method"], it["conf"],
                                     os.path.basename(it["target"]),
                                     "忽略" if it.get("ignored") else it["action"]))

    def sort_by(self, col):
        if self.sort_col == col:
            self.sort_desc = not self.sort_desc
        else:
            self.sort_col, self.sort_desc = col, False
        self.refresh_table()

    def _selected_item(self):
        sel = self.tree.selection()
        if not sel:
            return None
        n = int(sel[0]) if sel[0].isdigit() else None
        for it in self.plan:
            if str(id(it)) == sel[0]:
                return it
        return None

    def on_select(self, _e=None):
        it = self._selected_item()
        if it:
            self.detail.configure(text="%s  →  %s" % (it["src"], it["target"]))
        else:
            self.detail.configure(text="")

    def on_double_click(self, event):
        col = self.tree.identify_column(event.x)
        if col in ("#3", "#4"):
            self.edit_cell("artist" if col == "#3" else "title")

    def edit_cell(self, field):
        it = self._selected_item()
        if not it:
            return
        label = "歌手" if field == "artist" else "歌名"
        dlg = tk.Toplevel(self.win)
        dlg.title("修改%s" % label)
        dlg.transient(self.win)
        dlg.resizable(False, False)
        dlg.grab_set()
        frm = ttk.Frame(dlg, padding=14)
        frm.pack(fill="both", expand=True)
        ttk.Label(frm, text="%s：%s" % (label, it["src_name"]),
                  font=FONT_S, foreground="#666").pack(anchor="w")
        var = tk.StringVar(value=it[field])
        ent = ttk.Entry(frm, textvariable=var, font=FONT, width=44)
        ent.pack(fill="x", pady=8)
        ent.select_range(0, "end")
        ent.focus_set()

        def ok(_e=None):
            val = core.sanitize(var.get(), 60 if field == "artist" else 120)
            if field == "artist" and self.settings.get("merge_existing", True):
                res = core.Resolver([d for d in os.listdir(self.dir_var.get())
                                     if os.path.isdir(os.path.join(self.dir_var.get(), d))],
                                    self.settings)
                val = res.canonical(val)
            it[field] = val
            it["edited"] = True
            it.pop("ignored", None)
            it["base_note"] = "手动修改过"
            core.finalize_item(it, self.dir_var.get(), self.settings)
            dlg.destroy()
            self.refresh_table()

        ttk.Button(frm, text="确定", command=ok).pack(side="right")
        ttk.Button(frm, text="取消", command=dlg.destroy).pack(side="right", padx=6)
        dlg.bind("", ok)
        dlg.bind("", lambda _e: dlg.destroy())
        dlg.update_idletasks()
        dlg.geometry("+%d+%d" % (self.win.winfo_rootx() + 260, self.win.winfo_rooty() + 200))

    def ignore_selected(self):
        it = self._selected_item()
        if it:
            it["ignored"] = True
            self.refresh_table()

    def reset_artist(self):
        it = self._selected_item()
        if not it:
            return
        info = core.Resolver(
            [d for d in os.listdir(self.dir_var.get())
             if os.path.isdir(os.path.join(self.dir_var.get(), d))],
            self.settings).resolve(it["src"])
        it.update(artist=info["artist"], title=info["title"], method=info["method"],
                  conf=info["conf"], extra=info["extra"], unknown=info["unknown"],
                  raw_artist=info.get("raw_artist", ""))
        it["edited"] = False
        it.pop("ignored", None)
        core.finalize_item(it, self.dir_var.get(), self.settings)
        self.refresh_table()

    def on_right_click(self, event):
        row = self.tree.identify_row(event.y)
        if row:
            self.tree.selection_set(row)
            self.menu.tk_popup(event.x_root, event.y_root)

    def open_folder(self):
        it = self._selected_item()
        if it:
            self._explore(os.path.dirname(it["src"]))

    def _explore(self, path):
        try:
            subprocess.Popen(["explorer", os.path.normpath(path)])
        except Exception as e:
            messagebox.showerror("打不开", str(e))

    def apply(self):
        if not self.plan:
            messagebox.showinfo("提示", "请先点「扫描预览」")
            return
        todo = [it for it in self.plan if not it.get("ignored")]
        if not todo:
            messagebox.showinfo("提示", "没有可归档的文件")
            return
        # 用界面上的最新设置重算一次目标名
        self.settings = self.collect_settings()
        seen = {}
        for it in self.plan:
            core.finalize_item(it, self.dir_var.get(), self.settings, seen)
            seen[it["target"]] = True
        self.refresh_table()

        mode = "复制" if self.settings.get("copy_mode") else "移动"
        if not messagebox.askyesno("确认归档",
                                   "将把 %d 个文件%s到对应歌手目录，继续？\n\n"
                                   "（有日志可随时「撤销上次归档」）" % (len(todo), mode)):
            return

        root = self.dir_var.get()

        def worker():
            try:
                def cb(i, n, name):
                    self.q.put(("apply_prog", i, n, name))
                moved, skipped, failed, _ = core.apply_plan(
                    self.plan, root, self.settings, callback=cb)
                try:
                    core.write_report(self.plan, root)
                except PermissionError:
                    pass
                self.q.put(("done", moved, skipped, failed))
            except Exception as e:
                self.q.put(("err", repr(e)))

        threading.Thread(target=worker, daemon=True).start()

    def do_undo(self):
        root = self.dir_var.get()
        if not os.path.exists(os.path.join(root, core.LOG_NAME)):
            messagebox.showinfo("没有日志", "该目录没有归档日志，无法撤销。")
            return
        if not messagebox.askyesno("确认撤销", "把上次归档的文件全部还原到原位置？"):
            return
        b, s, f = core.undo(root)
        messagebox.showinfo("撤销完成", "还原 %d 个，跳过 %d 个，失败 %d 个" % (b, s, f))
        self.scan()

    def export(self):
        if not self.plan:
            messagebox.showinfo("提示", "没有可导出的清单，请先扫描。")
            return
        p = core.write_report(self.plan, self.dir_var.get())
        messagebox.showinfo("已导出", p)
        self._explore(self.dir_var.get())

    def run(self):
        self.win.mainloop()

class TagWindow(tk.Toplevel):
    """补全标签 / 封面 / 歌词的小窗口"""

    def __init__(self, master, root, settings):
        super().__init__(master.win)
        self.app = master
        self.s = master.s
        self.root_dir = root
        self.settings = settings
        self.rows = []
        self.title("补全标签 · 封面 · 歌词")
        self.transient(master.win)
        w, h = int(820 * self.s), int(470 * self.s)
        self.geometry("%dx%d" % (w, h))
        self.minsize(int(660 * self.s), int(380 * self.s))

        top = ttk.Frame(self, padding=(int(10 * self.s), int(8 * self.s)))
        top.pack(fill="x")
        self.online_var = tk.BooleanVar(value=True)
        self.cover_var = tk.BooleanVar(value=True)
        self.lyric_var = tk.BooleanVar(value=True)
        ttk.Checkbutton(top, text="联网补专辑/年份（歌名歌手都对得上才采纳）",
                        variable=self.online_var).pack(anchor="w")
        line2 = ttk.Frame(top)
        line2.pack(anchor="w", pady=(int(2 * self.s), 0))
        ttk.Checkbutton(line2, text="补封面", variable=self.cover_var).pack(side="left")
        ttk.Checkbutton(line2, text="补歌词", variable=self.lyric_var).pack(side="left",
                                                                       padx=(int(14 * self.s), 0))
        ttk.Label(top, text="只补空着的项，已有内容一律不动；写入走原子替换，中途失败不伤原文件；橙色=联网推测。流派中文库多缺，封面歌词取 800px 图与 LRC。",
                  font=self.app.F_TINY, foreground="#888").pack(anchor="w", pady=(int(2 * self.s), 0))

        cols = ("file", "title", "artist", "album", "year", "genre", "cover", "lyric", "state")
        heads = {"file": "文件", "title": "歌名", "artist": "歌手", "album": "专辑",
                 "year": "年份", "genre": "流派", "cover": "封面", "lyric": "歌词", "state": "状态"}
        widths = {"file": 168, "title": 96, "artist": 72, "album": 86, "year": 44,
                  "genre": 44, "cover": 40, "lyric": 40, "state": 104}
        body = ttk.Frame(self, padding=(int(10 * self.s), 0))
        body.pack(fill="both", expand=True)
        self.tree = ttk.Treeview(body, columns=cols, show="headings", selectmode="browse")
        for c in cols:
            self.tree.heading(c, text=heads[c])
            self.tree.column(c, width=int(widths[c] * self.s), anchor="w",
                             stretch=(c in ("file", "album")))
        vs = ttk.Scrollbar(body, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=vs.set)
        vs.pack(side="right", fill="y")
        self.tree.pack(side="left", fill="both", expand=True)
        self.tree.tag_configure("done", foreground="#999999")
        self.tree.tag_configure("online", foreground="#a35a00")

        bar = ttk.Frame(self, padding=(int(10 * self.s), int(6 * self.s)))
        bar.pack(fill="x")
        self.state_var = tk.StringVar(value="点「扫描」检查 %s" % os.path.basename(root))
        ttk.Label(bar, textvariable=self.state_var, font=self.app.F_TINY,
                  foreground="#555").pack(side="left")
        ttk.Button(bar, text="关闭", width=6, command=self.destroy).pack(side="right")
        ttk.Button(bar, text="开始补全", width=8, command=self.write_all).pack(side="right", padx=4)
        ttk.Button(bar, text="扫描", width=6, command=self.scan).pack(side="right")

    def scan(self):
        self.state_var.set("扫描中…")
        self.update_idletasks()
        dirs = [d for d in os.listdir(self.root_dir)
                if os.path.isdir(os.path.join(self.root_dir, d))]
        resolver = core.Resolver(dirs, self.settings)
        files = list(core.iter_audio(self.root_dir, True))
        self.rows = []
        self.tree.delete(*self.tree.get_children())
        for i, p in enumerate(files, 1):
            orig = core.read_meta(p)
            meta, src = core.guess_meta(p, resolver, bool(self.online_var.get()))
            has_cover, has_lyric, _ = core.probe_media(p)
            keys = ("title", "artist", "album", "year", "genre")
            fill = [core.META_LABELS[k] for k in keys if not orig.get(k) and meta.get(k)]
            lack = [core.META_LABELS[k] for k in keys if not orig.get(k) and not meta.get(k)]
            if not fill and not lack:
                state = "完整"
            elif fill and not lack:
                state = "补" + "/".join(fill)
            elif not fill:
                state = "缺" + "/".join(lack)
            else:
                state = "补" + "/".join(fill) + "·缺" + "/".join(lack)
            iid = self.tree.insert(
                "", "end",
                tags=("done",) if state == "完整" and has_cover and has_lyric
                     else (("online",) if src in ("网易云", "iTunes") else ()),
                values=(os.path.basename(p), meta["title"], meta["artist"],
                        meta["album"], meta["year"], meta["genre"],
                        "有" if has_cover else "缺", "有" if has_lyric else "缺", state))
            self.rows.append((p, meta, iid, has_cover, has_lyric))
            if i % 10 == 0:
                self.state_var.set("扫描中 %d/%d" % (i, len(files)))
                self.update()
        need_m = sum(1 for r in self.rows if str(self.tree.set(r[2], "state")).startswith("补"))
        need_c = sum(1 for r in self.rows if not r[3])
        need_l = sum(1 for r in self.rows if not r[4])
        self.state_var.set("共 %d 首：可补标签 %d、缺封面 %d、缺歌词 %d"
                           % (len(self.rows), need_m, need_c, need_l))

    def write_all(self):
        if not self.rows:
            messagebox.showinfo("提示", "请先扫描", parent=self)
            return
        if not core.HAVE_MUTAGEN:
            messagebox.showerror("缺少组件", "需要 mutagen 才能写入标签\n"
                                            "在命令行执行：pip install mutagen", parent=self)
            return
        todo = []
        for p, meta, iid, has_c, has_l in self.rows:
            need_m = str(self.tree.set(iid, "state")).startswith("补")
            need_c = self.cover_var.get() and not has_c
            need_l = self.lyric_var.get() and not has_l
            if need_m or need_c or need_l:
                todo.append((p, meta, need_m, need_c, need_l))
        if not todo:
            messagebox.showinfo("提示", "没有可补的项目。\n"
                                        "缺的元数据本地找不到可靠来源，可勾选「联网补」再扫一次。",
                                parent=self)
            return
        n_m = sum(1 for x in todo if x[2])
        n_c = sum(1 for x in todo if x[3])
        n_l = sum(1 for x in todo if x[4])
        if not messagebox.askyesno("确认补全",
                                   "将处理 %d 个文件：\n补标签 %d 首、补封面 %d 首、补歌词 %d 首。\n"
                                   "只写空着的字段，原有内容不动。继续？" % (len(todo), n_m, n_c, n_l),
                                   parent=self):
            return

        ok = fail = 0
        got_c = got_l = 0
        fails = []
        for i, (p, meta, need_m, need_c, need_l) in enumerate(todo, 1):
            self.state_var.set("处理 %d/%d  %s" % (i, len(todo), os.path.basename(p)[:26]))
            self.update()
            good = True
            if need_m:
                merged = dict(core.read_meta(p))
                merged.update({k: v for k, v in meta.items() if v})
                g, msg = core.write_meta(p, merged)
                if not g:
                    good = False
                    fails.append("%s 标签：%s" % (os.path.basename(p), msg))
            if need_c:
                data, src = core.fetch_cover(meta.get("title", ""), meta.get("artist", ""))
                if data:
                    g, msg = core.embed_cover(p, data)
                    if g:
                        got_c += 1
                    else:
                        good = False
                        fails.append("%s 封面：%s" % (os.path.basename(p), msg))
                else:
                    fails.append("%s 封面未找到" % os.path.basename(p))
                time.sleep(0.25)
            if need_l:
                text, src = core.fetch_lyrics(meta.get("title", ""), meta.get("artist", ""))
                if text:
                    g, msg = core.embed_lyrics(p, text)
                    if g:
                        got_l += 1
                    else:
                        good = False
                        fails.append("%s 歌词：%s" % (os.path.basename(p), msg))
                else:
                    fails.append("%s 歌词未找到" % os.path.basename(p))
                time.sleep(0.25)
            ok += 1 if good else 0
            fail += 0 if good else 1

        self.state_var.set("完成：成功 %d，失败 %d（新封面 %d，新歌词 %d）" % (ok, fail, got_c, got_l))
        note = "成功 %d，失败 %d\n新增封面 %d 首，新增歌词 %d 首" % (ok, fail, got_c, got_l)
        if fails:
            note += "\n\n" + "\n".join(fails[:8])
        messagebox.showinfo("完成", note, parent=self)
        self.scan()

def run_gui(root_dir=None):
    enable_dpi_awareness()
    App(root_dir).run()

if __name__ == "__main__":
    flags = [a for a in sys.argv[1:] if a.startswith("-")]
    if flags and not set(flags)

---

[查看原文](https://www.52pojie.cn/thread-2140827-1-1.html)
