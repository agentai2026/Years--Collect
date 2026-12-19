---
title: "Python自动获取可用IP并设置"
published: 2026-12-18
description: "给公司写的，识别哪个IP可以使用并且设置 [mw_shl_code=python,true]#!/usr/bin/env python3 # -*- coding: utf-8 -*- \\\"\\\"\\\"auto_static_ip.py — 自动为本机网卡设置一个可用的静态 IPv4 地址（单文件） 纯标准 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "smallchen"
sourceLink: "https://www.52pojie.cn/thread-2143237-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143237-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

给公司写的，识别哪个IP可以使用并且设置

![](https://static.52pojie.cn/static/image/common/none.gif)

**QQ浏览器截图20261218115114.png** *(100.67 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNDM2NHw1Nzc3MTlmZXwxNzk3NjQwMTgzfDB8MjE0MzIzNw%3D%3D&nothumb=yes)

2026-12-18 11:51 上传

[Python] *纯文本查看* *复制代码*
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""auto_static_ip.py — 自动为本机网卡设置一个可用的静态 IPv4 地址（单文件）

纯标准库，无额外依赖，不需要 scapy / Npcap / nmap。

ARP 探测方案：
  1. 先读一遍系统 ARP 表
  2. 向网段内每个 IP 发送 UDP 包，触发操作系统 ARP 解析
  3. 等待后再次读 ARP 表
  4. 两轮结果合并，有 ARP 条目的 IP 即视为占用

流程：
  枚举网卡 -> 选择网卡 -> 读配置 -> 备份 -> ARP 扫网段
  -> 列出空闲 IP -> 用户挑选（编号 / 完整 IP / 回车取第一个）
  -> 二次确认 -> 下发静态 -> 验证 -> 失败回滚

交互：
  - 多个可用网卡时选择网卡
  - 多个空闲 IP 时选择 IP（回车用第一个，q 退出）
  - 完全自动化时：设置环境变量 AUTO_IP_CHOICE=first 或 AUTO_IP_CHOICE=192.168.0.88
"""

import ctypes
import ipaddress
import json
import os
import platform
import re
import socket
import subprocess
import sys
import time

# ----------------------------- 配置 -----------------------------
ASK_BEFORE_APPLY = False     # True 则改网卡前多一次确认
PROBE_START_OFFSET = 100     # 候选起点偏移（列表排序仍按从小到大）
ARP_WAIT = 0.8               # 触发 ARP 后等待时间（秒）
ARP_BATCH = 32               # 每批发多少个 UDP 包
ARP_BATCH_DELAY = 0.03       # 每批之间间隔（秒）
MAX_SHOW = 128               # 列表最多显示多少个，超过则提示可手输

# ----------------------------- 日志 -----------------------------
def log(msg):
    print(f"[auto-ip] {msg}", flush=True)

def die(msg, code=1):
    print(f"[auto-ip][错误] {msg}", file=sys.stderr, flush=True)
    sys.exit(code)

# ----------------------------- 通用 -----------------------------
def run(cmd, timeout=60):
    return subprocess.run(cmd, capture_output=True, text=True,
                          encoding="utf-8", errors="replace", timeout=timeout)

def run_ps(script, timeout=60):
    full = "[Console]::OutputEncoding=[System.Text.Encoding]::UTF8\n" + script
    return subprocess.run(
        ["powershell", "-NoProfile", "-NonInteractive", "-Command", full],
        capture_output=True, text=True, encoding="utf-8", errors="replace",
        timeout=timeout,
    )

def is_admin():
    if platform.system() == "Windows":
        try:
            return ctypes.windll.shell32.IsUserAnAdmin() != 0
        except Exception:
            return False
    return hasattr(os, "geteuid") and os.geteuid() == 0

# ----------------------------- Windows 网卡读写 -----------------------------
def list_interfaces_windows():
    ps = r"""
$ErrorActionPreference='Stop'
$out = @()
Get-NetIPConfiguration | Where-Object { $_.IPv4Address -and $_.IPv4DefaultGateway } | ForEach-Object {
  $v4 = $_.IPv4Address | Select-Object -First 1
  $gw = $_.IPv4DefaultGateway | Select-Object -First 1
  $dhcp = $false
  $ni = Get-NetIPInterface -InterfaceAlias $_.InterfaceAlias -AddressFamily IPv4 -ErrorAction SilentlyContinue
  if ($ni) { $dhcp = ($ni.Dhcp -eq 'Enabled') }
  $out += [PSCustomObject]@{
    Alias   = $_.InterfaceAlias
    IP      = $v4.IPAddress
    Prefix  = [int]$v4.PrefixLength
    Gateway = $gw.NextHop
    Dhcp    = [bool]$dhcp
  }
}
if ($out.Count -eq 0) { '[]' } else { $out | ConvertTo-Json -Depth 4 }
"""
    r = run_ps(ps)
    if r.returncode != 0:
        die(f"读取网卡失败：{r.stderr.strip() or r.stdout.strip()}")
    data = json.loads(r.stdout.strip() or "[]")
    if isinstance(data, dict):
        data = [data]
    return data

def read_config_windows(alias):
    a = alias.replace("'", "''")
    ps = r"""
$ErrorActionPreference='Stop'
$alias = '__ALIAS__'
$c = Get-NetIPConfiguration -InterfaceAlias $alias
$v4 = $c.IPv4Address | Select-Object -First 1
$gw = $c.IPv4DefaultGateway | Select-Object -First 1
$ni = Get-NetIPInterface -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue
$dhcp = $false
if ($ni) { $dhcp = ($ni.Dhcp -eq 'Enabled') }
[PSCustomObject]@{
  Alias   = $alias
  IP      = $v4.IPAddress
  Prefix  = [int]$v4.PrefixLength
  Gateway = $gw.NextHop
  Dhcp    = [bool]$dhcp
} | ConvertTo-Json -Compress
""".replace("__ALIAS__", a)
    r = run_ps(ps)
    if r.returncode != 0:
        raise RuntimeError(f"读取 {alias} 配置失败：{r.stderr.strip() or r.stdout.strip()}")
    return json.loads(r.stdout.strip())

def set_static_windows(alias, ip, prefix, gateway):
    mask = str(ipaddress.IPv4Network(f"0.0.0.0/{prefix}").netmask)
    log(f"netsh: 设置 {alias} -> {ip}/{prefix} 网关 {gateway}")
    r = run(["netsh", "interface", "ipv4", "set", "address",
             f"name={alias}", "static", ip, mask, gateway])
    if r.returncode != 0:
        raise RuntimeError(f"netsh 设置失败(rc={r.returncode})：{r.stdout.strip()} {r.stderr.strip()}")

def rollback_windows(alias, backup):
    log(f"回滚 {alias} 原配置：{backup}")
    if backup.get("dhcp"):
        r = run(["netsh", "interface", "ipv4", "set", "address",
                 f"name={alias}", "source=dhcp"])
    else:
        mask = str(ipaddress.IPv4Network(f"0.0.0.0/{backup['prefix']}").netmask)
        r = run(["netsh", "interface", "ipv4", "set", "address",
                 f"name={alias}", "static", backup["ip"], mask, backup["gateway"]])
    if r.returncode != 0:
        log(f"回滚命令返回非 0：{r.stdout.strip()} {r.stderr.strip()}")
    else:
        log("回滚完成")

def verify_windows(alias, expect_ip, expect_gateway):
    a = alias.replace("'", "''")
    ps = r"""
[Console]::OutputEncoding=[System.Text.Encoding]::UTF8
$alias = '__ALIAS__'
$ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
$gws = @(Get-NetRoute -InterfaceAlias $alias -DestinationPrefix '0.0.0.0/0' -ErrorAction SilentlyContinue | ForEach-Object { $_.NextHop })
[PSCustomObject]@{ IPs = ($ips -join ','); Gateways = ($gws -join ',') } | ConvertTo-Json -Compress
""".replace("__ALIAS__", a)
    r = run_ps(ps)
    if r.returncode != 0:
        return False, f"读取验证信息失败：{r.stderr.strip()}"
    info = json.loads(r.stdout.strip())
    ips = [x for x in (info.get("IPs") or "").split(",") if x]
    gws = [x for x in (info.get("Gateways") or "").split(",") if x]
    if expect_ip not in ips:
        return False, f"网卡上未出现新 IP {expect_ip}（当前 {ips}）"
    if expect_gateway not in gws:
        return False, f"默认路由未指向 {expect_gateway}（当前 {gws}）"
    return True, "IP 与默认路由均已生效"

# ----------------------------- Linux（nmcli） -----------------------------
def list_interfaces_linux():
    r = run(["nmcli", "-t", "-f", "DEVICE,TYPE,STATE", "device", "status"])
    if r.returncode != 0:
        die("未找到 nmcli，Linux 下请先安装 NetworkManager")
    out = []
    for line in r.stdout.splitlines():
        parts = line.split(":")
        if len(parts)  {ip}/{prefix} 网关 {gateway}")
    r = run(["nmcli", "connection", "modify", alias,
             "ipv4.method", "manual", "ipv4.addresses", f"{ip}/{prefix}",
             "ipv4.gateway", gateway])
    if r.returncode != 0:
        raise RuntimeError(f"nmcli modify 失败：{r.stderr.strip()}")
    r = run(["nmcli", "connection", "up", alias])
    if r.returncode != 0:
        raise RuntimeError(f"nmcli up 失败：{r.stderr.strip()}")

def rollback_linux(alias, backup):
    if backup.get("dhcp"):
        run(["nmcli", "connection", "modify", alias, "ipv4.method", "auto"])
    else:
        run(["nmcli", "connection", "modify", alias,
             "ipv4.method", "manual",
             "ipv4.addresses", f"{backup['ip']}/{backup['prefix']}",
             "ipv4.gateway", backup["gateway"]])
    run(["nmcli", "connection", "up", alias])

def verify_linux(alias, expect_ip, expect_gateway):
    r = run(["nmcli", "-t", "-f", "IP4.ADDRESS,IP4.GATEWAY", "device", "show", alias])
    text = r.stdout
    if expect_ip not in text:
        return False, f"网卡上未出现新 IP {expect_ip}"
    if expect_gateway not in text:
        return False, f"默认路由未指向 {expect_gateway}"
    return True, "IP 与默认路由均已生效"

# ----------------------------- 纯标准库 ARP 探测 -----------------------------
def get_arp_table():
    """读取系统 ARP 表，返回 {ip: mac}，只保留单播条目"""
    result = {}
    system = platform.system()
    if system == "Windows":
        try:
            r = subprocess.run(["arp", "-a"], capture_output=True, timeout=10)
            text = r.stdout.decode("gbk", errors="replace")
            for line in text.splitlines():
                m = re.search(r'(\d+\.\d+\.\d+\.\d+)\s+([0-9a-fA-F-]{17})', line)
                if not m:
                    continue
                ip = m.group(1)
                mac = m.group(2).replace("-", ":").lower()
                if mac in ("ff:ff:ff:ff:ff:ff", "00:00:00:00:00:00"):
                    continue
                if mac.startswith("01:00:5e"):
                    continue
                result[ip] = mac
        except Exception as e:
            log(f"读取 ARP 表失败：{e}")
    else:
        try:
            with open("/proc/net/arp", encoding="utf-8") as f:
                for line in f.readlines()[1:]:
                    parts = line.split()
                    if len(parts) >= 4:
                        mac = parts[3].lower()
                        if mac != "00:00:00:00:00:00" and not mac.startswith("01:00:5e"):
                            result[parts[0]] = mac
        except FileNotFoundError:
            pass
    return result

def trigger_arp(ips, iface_ip=None):
    """向目标 IP 发送 UDP 包，触发操作系统 ARP 解析"""
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    if iface_ip:
        try:
            sock.bind((iface_ip, 0))
        except OSError:
            pass
    sock.settimeout(0.02)
    try:
        for i, ip in enumerate(ips):
            try:
                sock.sendto(b"\x00", (str(ip), 9))
            except Exception:
                pass
            if (i + 1) % ARP_BATCH == 0:
                time.sleep(ARP_BATCH_DELAY)
    finally:
        sock.close()

def scan_occupied(net, iface_ip=None):
    """扫描网段，返回被占用的 IP 集合"""
    occupied = set()
    for ip in get_arp_table():
        try:
            if ipaddress.IPv4Address(ip) in net:
                occupied.add(ip)
        except Exception:
            pass

    hosts = [str(h) for h in net.hosts()]
    log(f"触发 ARP 解析（{len(hosts)} 个地址）...")
    trigger_arp(hosts, iface_ip)

    time.sleep(ARP_WAIT)

    for ip in get_arp_table():
        try:
            if ipaddress.IPv4Address(ip) in net:
                occupied.add(ip)
        except Exception:
            pass

    return occupied

def confirm_free(ip, iface_ip=None):
    trigger_arp([ip], iface_ip)
    time.sleep(0.4)
    return ip not in get_arp_table()

# ----------------------------- 选择 IP -----------------------------
def _make_free_list(net, occupied, gateway, exclude_ips):
    gw_int = int(ipaddress.IPv4Address(str(gateway)))
    excluded = {gw_int}
    for x in exclude_ips:
        try:
            excluded.add(int(ipaddress.IPv4Address(str(x))))
        except Exception:
            pass
    hosts = sorted(net.hosts(), key=int)
    if not hosts:
        raise RuntimeError(f"网段 {net} 没有主机地址")
    return [str(h) for h in hosts
            if int(h) not in excluded and str(h) not in occupied]

def _format_ip_grid(free):
    """按每行 8 个打印，带 [编号] 前缀"""
    lines = []
    for i in range(0, len(free), 8):
        chunk = free[i:i + 8]
        cells = [f"[{i + j + 1:>3}] {ip: MAX_SHOW:
        print(f"  ... 还有 {len(free) - MAX_SHOW} 个未显示，可直接输入任意空闲 IP")
    print("  输入编号选列表中的，或直接输入完整 IP（如 192.168.0.88），回车用第一个，q 退出")

    while True:
        try:
            raw = input("请选择: ").strip()
        except (EOFError, KeyboardInterrupt):
            print()
            die("已取消")
        if raw.lower() in ("q", "quit", "exit"):
            die("已取消")
        if not raw:
            return free[0]

        # 编号
        if raw.isdigit():
            idx = int(raw)
            if 1  {new_ip}/{cur_prefix}，网关 {cur_gw}")
    if ASK_BEFORE_APPLY:
        try:
            ans = input("确认执行？[y/N]: ").strip().lower()
        except (EOFError, KeyboardInterrupt):
            print(); die("已取消")
        if ans != "y":
            die("已取消")

    applied = False
    try:
        ops["set_static"](alias, new_ip, cur_prefix, cur_gw)
        applied = True
        log("已下发静态配置，等待生效 ...")
        time.sleep(2.5)
        ok, msg = ops["verify"](alias, new_ip, cur_gw)
        if not ok:
            raise RuntimeError(f"验证失败：{msg}")
        log(f"验证通过：{msg}")
        log(f"完成：{alias} 现在是 {new_ip}/{cur_prefix}，网关 {cur_gw}")
    except Exception as e:
        log(f"下发失败：{e}")
        if applied:
            try:
                ops["rollback"](alias, backup)
            except Exception as e2:
                log(f"回滚也失败：{e2}，请手动检查网卡配置！")
        sys.exit(1)

if __name__ == "__main__":
    main()

---

[查看原文](https://www.52pojie.cn/thread-2143237-1-1.html)
