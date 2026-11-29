---
title: "自己编写的单机版老魔兽3外挂"
published: 2026-11-28
description: "第一次在论坛发帖，尽力避免违规了，不知道符不符合版规。我在AutoHotkey上写的代码，把下面代码复制到文本文档里，另存为编码为ANSI的.ahk文件，双击就能使用，只是其中有些功能不能完美实现外挂这个名号，发出来请大家帮忙完善。在游戏直接使用的图我也没法截取出来， ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "meiyuefeitian"
sourceLink: "https://www.52pojie.cn/thread-2140106-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140106-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

第一次在论坛发帖，尽力避免违规了，不知道符不符合版规。我在AutoHotkey上写的代码，把下面代码复制到文本文档里，另存为编码为ANSI的.ahk文件，双击就能使用，只是其中有些功能不能完美实现外挂这个名号，发出来请大家帮忙完善。在游戏直接使用的图我也没法截取出来，只能用这个在右下角正常运行的截图来展示了下面是代码：

`#SingleInstance Force
#NoEnv
#InstallKeybdHook
#InstallMouseHook
SendMode Event
SetBatchLines -1
SetKeyDelay, 0, 15
SetMouseDelay, -1
CoordMode, Mouse, Screen

; ========== 可调参数 ==========
CAST_DELAY        := 40
LEVELUP_DELAY     := 100
REPEAT_DELAY      := 60
HOLD_THRESHOLD    := 180

CHECK_INTERVAL    := 2000
EXIT_DELAY        := 5000    ; 【已修改】游戏退出后自动关闭宏的延迟（5秒）
STARTUP_TIMEOUT   := 10000   ; 【新增】宏启动后等待游戏开启的超时时间（10秒）
GAME_PROCESS      := "War3.exe"
ALL_KEYS          := ["q","w","e","r","a","s","d","f","z","x","c","v"]
BUILD_KEYS        := ["b", "h"]
CLICK_LOCK_ENABLE   := true
CLICK_LOCK_DEBOUNCE := 250
CLICK_DEBOUNCE      := 30
LOCK_SIZE           := 4
TRAIN_GAP           := 400
WATCHDOG_INTERVAL   := 1000
HOLD_COOLDOWN       := 300
MAX_INJECT_PER_SEC  := 12

; 命令卡区域（屏幕坐标），1920x1080 示例，请用 Window Spy 按实际分辨率调整
CARD_X1 := 1450
CARD_Y1 := 850
CARD_X2 := 1900
CARD_Y2 := 1060

; ========== 状态变量 ==========
gameRunning      := false
exitTimerActive  := false
activeHoldKey    := ""
holdRepeatCount  := 0
wasHolding       := false
isBuildingMode   := false
lastClickLockTime := 0
lastKeyTime      := 0
pendingTraining  := false
cooldownUntil    := 0
injectTimestamps := ""

; ========== 启动初始化 ==========
gameRunning := ProcessExist(GAME_PROCESS)
SetTimer, CheckWarcraft, %CHECK_INTERVAL%
SetTimer, CleanupWatchdog, %WATCHDOG_INTERVAL%

; 【新增】如果启动时游戏未运行，则开启 10 秒启动超时检测
if (!gameRunning) {
    SetTimer, StartupTimeout, -%STARTUP_TIMEOUT%
}

OnExit, ExitClean

#If WinActive("ahk_exe " . GAME_PROCESS)
for _, k in ALL_KEYS
{
    Hotkey, % "*~" k, KeyDownHandler, On
    Hotkey, % "*~" k " Up", KeyUpHandler, On
}

*~LButton::
    if (isBuildingMode) {
        UnlockBuildingMode()
        return
    }
    if (CLICK_LOCK_ENABLE && IsInCommandCard()
     && !GetKeyState("Shift", "P")
     && !GetKeyState("Ctrl", "P")
     && !GetKeyState("Alt", "P")) {
        now := A_TickCount
        if (now - lastClickLockTime > CLICK_LOCK_DEBOUNCE) {
            lastClickLockTime := now
            LockBuildingMode()
        }
    }
return

*~RButton::
    if (isBuildingMode)
        UnlockBuildingMode()
return

*~Esc::
    if (isBuildingMode)
        UnlockBuildingMode()
return
#If

; ========== 核心逻辑 ==========
KeyDownHandler:
    key := RegExReplace(A_ThisHotkey, "[\*\~]", "")
    if (isBuildingMode)
        UnlockBuildingMode()

    now := A_TickCount
    pendingTraining := (now - lastKeyTime = MAX_HOLD_REPEATS) {
        SetTimer, HoldTrainLoop, Off
        ResetHoldState(activeHoldKey)
        cooldownUntil := A_TickCount + HOLD_COOLDOWN
        return
    }
    if (!CanInject()) {
        return
    }
    SendEvent {%activeHoldKey% down}
    Sleep 10
    SendEvent {%activeHoldKey% up}
    RecordInject()
return

ResetHoldState(key) {
    global activeHoldKey, holdRepeatCount, wasHolding, pendingTraining
    if (key != "")
        SendEvent {%key% up}
    activeHoldKey := ""
    holdRepeatCount := 0
    wasHolding := false
    pendingTraining := false
}

CanInject() {
    global injectTimestamps, MAX_INJECT_PER_SEC
    now := A_TickCount
    newStr := ""
    Loop, Parse, injectTimestamps, `,
    {
        if (A_LoopField != "" && now - A_LoopField = CARD_X1 && mx = CARD_Y1 && my  A_TickCount && activeHoldKey != "") {
        SetTimer, HoldTrainLoop, Off
        ResetHoldState(activeHoldKey)
    }
return

IsMouseClipped() {
    VarSetCapacity(RC, 16, 0)
    DllCall("GetClipCursor", "Ptr", &RC)
    l := NumGet(RC, 0, "Int"), t := NumGet(RC, 4, "Int")
    r := NumGet(RC, 8, "Int"), b := NumGet(RC, 12, "Int")
    SM_W := DllCall("GetSystemMetrics", "Int", 76)
    SM_H := DllCall("GetSystemMetrics", "Int", 77)
    return ((r - l)

附上下载地址 https://wwbbi.lanzouq.com/iC7kF4hmi08f密码:gvkj

---

[查看原文](https://www.52pojie.cn/thread-2140106-1-1.html)
