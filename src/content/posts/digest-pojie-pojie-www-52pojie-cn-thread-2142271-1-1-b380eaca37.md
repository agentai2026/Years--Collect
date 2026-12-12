---
title: "热键坐标点击"
published: 2026-12-12
description: "按快捷键，鼠标坐标点击。 [mw_shl_code=asm,true]#Requires AutoHotkey v2.0 #SingleInstance Force ;==================================================================== ;"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "zhengzhenhui945"
sourceLink: "https://www.52pojie.cn/thread-2142271-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142271-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

按快捷键，鼠标坐标点击。

![](https://static.52pojie.cn/static/image/common/none.gif)

**ScreenShot_2026-12-12_015506_659.png** *(41.21 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMjY2OHxlZTg5Y2Q2OXwxNzk3MDg1MjQzfDB8MjE0MjI3MQ%3D%3D&nothumb=yes)

2026-12-12 01:55 上传

[Asm] *纯文本查看* *复制代码*
#Requires AutoHotkey v2.0
#SingleInstance Force
;====================================================================
;  热键坐标点击 · AHK v2
;  · 面板里可保存多个坐标点位，每个点位绑定自己的热键
;  · 按热键 → 鼠标移到该点位，左键单击（次数可设，默认 1 次）
;  · 列表第一列勾选框 = 是否启用，直接点就能开关
;  · 热键支持“点录制 → 按一下组合键”自动填入，也支持手写
;  · 配置自动保存到脚本同目录的「热键坐标点击.ini」，下次启动自动载入
;  · F12 = 暂停 / 恢复全部点位热键（面板保留键，不能分配给点位）
;  · 关闭窗口只是收进托盘，热键继续生效；点面板「退出」或托盘右键才真正退出
;====================================================================

CoordMode "Mouse", "Screen"
CoordMode "ToolTip", "Screen"

;---------------------- 基础设置 -----------------------
CFG_FILE    := A_ScriptDir "\热键坐标点击.ini"
CFG_OLD     := A_ScriptDir "\坐标面板.ini"   ; 旧版配置，首次启动时自动兼容读取
;-------------------------------------------------------

;---------------------- 运行数据 -----------------------
gItems      := []         ; 点位列表，每项：{name, x, y, clicks, hk, enabled}
gReg        := Map()      ; 已注册热键：热键字符串 → 回调函数
gClickDelay := 30
gRestore    := false
gPaused     := false
gCapGui     := ""        ; 录制窗口对象，未录制时为 ""
gCapturing  := false     ; 是否正在录制热键
gHKTrusted   := false     ; 编辑框里的热键是否由“录制”写入（录制的直接信任，不再做写法校验）
gSuppressCheck := false   ; 重建列表时抑制勾选事件，避免自我触发
;-------------------------------------------------------

A_IconTip := "热键坐标点击 · F12 暂停/恢复"

BuildGui()
LoadConfig()
RefreshList()
ApplyHotkeys()
BuildTrayMenu()
UpdateStatus("已载入 " gItems.Length " 个点位；勾选框控制启用；F12 暂停/恢复；关窗口不会退出脚本")

OnExit ExitRecord

#SuspendExempt
F12:: TogglePause()
#SuspendExempt false

;====================================================================
;                          面板构建
;====================================================================
BuildGui() {
    global gGui, gLV, gEdName, gEdX, gEdY, gEdClicks, gEdHK
    global gEdDelay, gChkRestore, gStatus

    gGui := Gui("+MinimizeBox", "热键坐标点击  ·  多坐标 / 自定义热键 / 单击次数")
    gGui.SetFont("s9", "Microsoft YaHei UI")

    ; ---- 列表：第一列带勾选框，勾上 = 启用 ----
    gLV := gGui.AddListView("x12 y12 w676 h236 Grid Checked", ["#", "名称", "X", "Y", "次数", "热键"])
    gLV.ModifyCol(1, 56)
    gLV.ModifyCol(2, 180)
    gLV.ModifyCol(3, 80)
    gLV.ModifyCol(4, 80)
    gLV.ModifyCol(5, 60)
    gLV.ModifyCol(6, 214)
    gLV.OnEvent("DoubleClick", (*) => LoadSelected())
    gLV.OnEvent("ItemCheck", (*) => OnItemCheck())

    gGui.AddText("x14 y253 w674", "勾选左侧方框 = 启用该点位；按住 Ctrl / Shift 可多选，删除支持批量；双击一行载入编辑区。")

    ; ---- 点位设置 ----
    gGui.AddGroupBox("x12 y276 w676 h140", "点位设置")

    gGui.AddText("x26 y301 w44", "名称")
    gEdName := gGui.AddEdit("x76 y296 w150", "")

    gGui.AddText("x240 y301 w16", "X")
    gEdX := gGui.AddEdit("x262 y296 w72")

    gGui.AddText("x348 y301 w16", "Y")
    gEdY := gGui.AddEdit("x370 y296 w72")

    gGui.AddText("x456 y301 w30", "次数")
    gEdClicks := gGui.AddEdit("x490 y296 w48 Number", "1")

    gGui.AddButton("x552 y295 w120 h28", "取当前坐标").OnEvent("Click", (*) => GrabPos())

    gGui.AddText("x26 y339 w44", "热键")
    gEdHK := gGui.AddEdit("x76 y334 w110")
    gEdHK.OnEvent("Change", (*) => MarkManualHotkey())
    gGui.AddButton("x194 y333 w58 h26", "录制").OnEvent("Click", (*) => RecordHotkey())
    gGui.AddText("x262 y339 w406", "点“录制”按键自动填入；也可手写 F6 / ^!1 / #z / Ctrl+Alt+D")

    gGui.AddButton("x26 y372 w110 h30", "添加到列表").OnEvent("Click", (*) => AddPoint())
    gGui.AddButton("x144 y372 w110 h30", "更新选中项").OnEvent("Click", (*) => UpdatePoint())
    gGui.AddButton("x262 y372 w110 h30", "删除选中项").OnEvent("Click", (*) => DeletePoint())
    gGui.AddButton("x380 y372 w100 h30", "测试点击").OnEvent("Click", (*) => TestClick())

    ; ---- 选项 ----
    gGui.AddGroupBox("x12 y424 w676 h72", "选项")

    gChkRestore := gGui.AddCheckbox("x26 y452 w150", "点击后鼠标回原位")
    gGui.AddText("x186 y455 w60", "点击延时")
    gEdDelay := gGui.AddEdit("x250 y449 w52 Number")
    gGui.AddText("x308 y455 w36", "毫秒")

    gGui.AddButton("x360 y448 w52 h28", "全选").OnEvent("Click", (*) => CheckAll(true))
    gGui.AddButton("x418 y448 w56 h28", "全不选").OnEvent("Click", (*) => CheckAll(false))
    gGui.AddButton("x482 y448 w88 h28", "暂停 (F12)").OnEvent("Click", (*) => TogglePause())
    gGui.AddButton("x584 y448 w82 h28", "退出").OnEvent("Click", (*) => ExitApp())

    gStatus := gGui.AddStatusBar("", "就绪")

    gGui.OnEvent("Close", (*) => HideGui())
    gGui.OnEvent("Escape", (*) => HideGui())
    gGui.Show("AutoSize Center")
}

; 关窗口 / 按 Esc → 只隐藏，脚本和热键继续工作
HideGui() {
    global gGui
    gGui.Hide()
    return 1
}

;====================================================================
;                          界面操作
;====================================================================

; 读表单，返回点位对象；不合法返回空字符串
ReadForm(editRow := 0) {
    global gItems, gEdName, gEdX, gEdY, gEdClicks, gEdHK, gHKTrusted

    name := Trim(gEdName.Value)
    xs   := Trim(gEdX.Value)
    ys   := Trim(gEdY.Value)
    hk   := ParseHotkey(gEdHK.Value)
    cs   := Trim(gEdClicks.Value)

    if (name = "") {
        name := "点位" (gItems.Length + 1)
    }

    if (xs = "" || ys = "") {
        MsgBox("请先填写 X、Y 坐标，也可以点“取当前坐标”自动抓取。", "缺少坐标", "Icon!")
        return ""
    }
    if (!IsInteger(xs) || !IsInteger(ys)) {
        MsgBox("X、Y 必须是整数像素坐标。", "坐标格式错误", "Icon!")
        return ""
    }

    if (cs = "") {
        cs := "1"                     ; 不填就按 1 次
    }
    if (!IsInteger(cs) || Integer(cs)  1) {
        MsgBox("“更新选中项”一次只能改一行，请只选中一行（按 Ctrl 点掉多余的）。", "提示", "Icon!")
        return
    }
    row := rows[1]
    p := ReadForm(row)
    if (!IsObject(p)) {
        return
    }
    p.enabled := gItems[row].enabled      ; 启用状态由列表勾选控制，这里原样保留
    gItems[row] := p
    CommitChanges(row)
    WarnIfNotRegistered(p)
    UpdateStatus("已更新第 " row " 行：" p.name)
}

; 删除选中的点位
DeletePoint() {
    global gItems
    rows := SelRows()
    if (rows.Length = 0) {
        MsgBox("请先在列表里选中要删除的行。`n按住 Ctrl 或 Shift 可以多选。", "提示", "Icon!")
        return
    }
    if (rows.Length = 1) {
        tip := "确定删除「" gItems[rows[1]].name "」吗？"
    } else {
        tip := "确定删除选中的 " rows.Length " 个点位吗？`n`n" ListNames(rows)
    }
    if (MsgBox(tip, "删除确认", "YesNo Icon?") != "Yes") {
        return
    }
    i := rows.Length
    while (i >= 1) {
        gItems.RemoveAt(rows[i])      ; 从后往前删，行号才不会错位
        i -= 1
    }
    CommitChanges()
    UpdateStatus("已删除 " rows.Length " 个点位")
}

; 把若干行的名称拼成一行提示（最多 8 个）
ListNames(rows) {
    global gItems
    s := ""
    n := 0
    for idx in rows {
        if (n >= 8) {
            s .= " …"
            break
        }
        s .= (n = 0 ? "" : "、") gItems[idx].name
        n += 1
    }
    return s
}

; 取坐标：面板隐藏 → 鼠标移到目标位置 → 按 Ctrl 确认（Esc 取消）
GrabPos() {
    global gGui, gEdX, gEdY, gPaused

    if (!gPaused) {
        Suspend(1)                    ; 取坐标期间先停用点位热键，免得误触发点击
    }
    gGui.Hide()
    KeyWait "Control", "T2"           ; 先确保 Ctrl 是松开的，避免刚点过按钮就误判

    lastX := -1
    lastY := -1

    while !GetKeyState("Control", "P") {
        if GetKeyState("Escape", "P") {
            EndPick()
            gGui.Show()
            UpdateStatus("已取消取坐标")
            return
        }
        MouseGetPos &mx, &my
        if (mx != lastX || my != lastY) {
            ToolTip("X=" mx "    Y=" my "`n移到目标位置后按下 Ctrl 确认，Esc 取消", A_ScreenWidth // 2 - 140, 70, 1)
            lastX := mx
            lastY := my
        }
        Sleep 20
    }

    MouseGetPos &fx, &fy
    EndPick()
    gGui.Show()
    gEdX.Value := String(fx)
    gEdY.Value := String(fy)
    UpdateStatus("已取到坐标：" fx ", " fy)
}

; 结束取坐标时的收尾
EndPick() {
    global gPaused
    ToolTip()
    if (!gPaused) {
        Suspend(0)
    }
}

; 测试：优先表单坐标，其次列表选中行
TestClick() {
    global gItems, gEdX, gEdY, gEdClicks
    xs := Trim(gEdX.Value)
    ys := Trim(gEdY.Value)
    cs := Trim(gEdClicks.Value)
    n  := (IsInteger(cs) && Integer(cs) >= 1) ? Integer(cs) : 1
    if (IsInteger(xs) && IsInteger(ys)) {
        SyncOptions()
        DoClickAt(Integer(xs), Integer(ys), n)
        UpdateStatus("测试点击 → " xs ", " ys " ×" n)
        return
    }
    row := SelRow()
    if (row = 0) {
        MsgBox("表单里没有坐标，列表里也没选中行。", "提示", "Icon!")
        return
    }
    SyncOptions()
    DoClickAt(gItems[row].x, gItems[row].y, gItems[row].clicks)
    UpdateStatus("测试点击「" gItems[row].name "」→ " gItems[row].x ", " gItems[row].y " ×" gItems[row].clicks)
}

LoadSelected() {
    global gItems, gEdName, gEdX, gEdY, gEdClicks, gEdHK, gHKTrusted
    row := SelRow()
    if (row = 0) {
        return
    }
    it := gItems[row]
    gEdName.Value := it.name
    gEdX.Value := String(it.x)
    gEdY.Value := String(it.y)
    gEdClicks.Value := String(it.clicks)
    gEdHK.Value := it.hk
    gHKTrusted := false               ; 载入进来的热键按“手写”对待
    UpdateStatus("已载入第 " row " 行到编辑区")
}

; 取当前焦点行（单选场景用）：先看焦点行，没有就取第一个选中行
SelRow() {
    r := LVFocusedRow()
    if (r != 0) {
        return r
    }
    return LVNextSelected(0)
}

; 取全部选中行，返回行号数组
SelRows() {
    rows := []
    r := 0
    loop 500 {                        ; 上限保护，绝不会死循环
        n := LVNextSelected(r)
        if (n = 0 or n > 12) = 2)
}

;====================================================================
;                          热键与点击
;====================================================================

; 点位回调：item 由 Bind 绑定，后面的参数是热键名（用不上）
ClickItem(item, hkName := "") {
    SyncOptions()
    DoClickAt(item.x, item.y, item.clicks)
    UpdateStatus("已点击「" item.name "」→ " item.x ", " item.y " ×" item.clicks)
}

; 实际执行：移动 → 延时 → 左键连点 clicks 次（可选回原位）
DoClickAt(x, y, clicks := 1) {
    global gClickDelay, gRestore
    if (clicks  0) {
        Sleep gClickDelay
    }
    MouseClick "Left", x, y, clicks, 0
    if (gRestore) {
        MouseMove ox, oy, 0
    }
}

; 重建全部热键（列表变化后调用）
ApplyHotkeys() {
    global gReg, gItems
    for hk, fn in gReg {
        try {
            Hotkey(hk, "Off")
        } catch {
        }
    }
    gReg := Map()

    for item in gItems {
        if (!item.enabled || item.hk = "") {
            continue
        }
        if (gReg.Has(item.hk)) {
            continue
        }
        try {
            fn := ClickItem.Bind(item)
            Hotkey(item.hk, fn, "On")
            gReg[item.hk] := fn
        } catch {
            UpdateStatus("热键注册失败：" item.hk)
        }
    }
}

; F12：暂停 / 恢复全部点位热键
TogglePause() {
    global gPaused
    gPaused := !gPaused
    Suspend(gPaused ? 1 : 0)
    UpdateStatus(gPaused ? "已暂停全部点位热键，再按 F12 恢复" : "已恢复全部点位热键")
}

;====================================================================
;                          列表与配置
;====================================================================

RefreshList(sel := 0) {
    global gLV, gItems, gSuppressCheck
    gSuppressCheck := true
    gLV.Delete()
    for i, it in gItems {
        gLV.Add("", String(i), it.name, String(it.x), String(it.y), String(it.clicks), (it.hk = "" ? "—" : it.hk))
        if (it.enabled) {
            gLV.Modify(i, "Check")
        }
    }
    if (sel >= 1 && sel  1) ? SubStr(line, 2, e - 2) : ""
            if (SubStr(sec, 1, 5) = "Point") {
                if (IsObject(cur)) {
                    PushPoint(cur)
                }
                cur := {name: "", x: "", y: "", clicks: "1", hk: "", enabled: "1"}
            } else {
                cur := 0
            }
            continue
        }
        eq := InStr(line, "=")
        if (!eq) {
            continue
        }
        k := Trim(SubStr(line, 1, eq - 1), " `t")
        v := SubStr(line, eq + 1)
        if (sec = "Options") {
            if (k = "ClickDelay") {
                vv := Trim(v, " `t")
                if (IsInteger(vv)) {
                    gClickDelay := Max(0, Integer(vv))
                }
            } else if (k = "RestoreCursor") {
                gRestore := (Trim(v, " `t") = "1")
            }
        } else if (IsObject(cur)) {
            if (k = "Name") {
                cur.name := v
            } else if (k = "X") {
                cur.x := Trim(v, " `t")
            } else if (k = "Y") {
                cur.y := Trim(v, " `t")
            } else if (k = "Clicks") {
                cur.clicks := Trim(v, " `t")
            } else if (k = "Hotkey") {
                cur.hk := Trim(v, " `t")
            } else if (k = "Enabled") {
                cur.enabled := Trim(v, " `t")
            }
        }
    }
    if (IsObject(cur)) {
        PushPoint(cur)
    }
    SyncOptionsToGui()
}

; 把读到的字段整理成正式点位（坐标不合法就丢掉，不打断启动）
PushPoint(o) {
    global gItems
    if (!IsInteger(o.x) || !IsInteger(o.y)) {
        return
    }
    n := 1
    if (IsInteger(o.clicks) && Integer(o.clicks) >= 1) {
        n := Integer(o.clicks)
    }
    nm := o.name
    if (Trim(nm) = "") {
        nm := "点位" (gItems.Length + 1)
    }
    gItems.Push({name: nm, x: Integer(o.x), y: Integer(o.y), clicks: n, hk: o.hk, enabled: (o.enabled = "1")})
}

SaveConfig() {
    global gItems, gClickDelay, gRestore, CFG_FILE
    txt := "; 热键坐标点击 配置，脚本自动生成，可手工修改`r`n`r`n[Options]`r`n"
    txt .= "ClickDelay=" gClickDelay "`r`n"
    txt .= "RestoreCursor=" (gRestore ? 1 : 0) "`r`n"

    for i, it in gItems {
        txt .= "`r`n[Point" i "]`r`n"
        txt .= "Name=" it.name "`r`n"
        txt .= "X=" it.x "`r`n"
        txt .= "Y=" it.y "`r`n"
        txt .= "Clicks=" it.clicks "`r`n"
        txt .= "Hotkey=" it.hk "`r`n"
        txt .= "Enabled=" (it.enabled ? 1 : 0) "`r`n"
    }

    try {
        f := FileOpen(CFG_FILE, "w", "UTF-8-RAW")
        if IsObject(f) {
            f.Write(Chr(0xFEFF) . txt)     ; 自己写 BOM，保证任何环境都按 UTF-8 认
            f.Close()
        }
    } catch {
    }
}

ExitRecord(reason := "", code := 0) {
    global gCapturing
    if (gCapturing) {
        try {
            StopCapture()      ; 退出前把临时录制热键注销掉
        } catch {
        }
    }
    try {
        SaveConfig()
    } catch {
    }
    return 0
}

;====================================================================
;                          热键录制
;  机制：录制时临时挂上一批 “~*键” 通配热键（~ 表示不拦截按键，
;        * 表示忽略修饰键），谁被按下就读当时的 Ctrl/Alt/Shift/Win
;        状态拼成 ^!d 这种写法，录完立刻全部注销。
;  这样不依赖窗口焦点，也不依赖消息钩子，稳。
;====================================================================

RecordHotkey() {
    global gCapGui, gCapturing, gPaused

    if (gCapturing) {
        return
    }
    if (gPaused) {
        MsgBox("当前处于暂停状态（热键已被 F12 挂起），先按 F12 恢复再录制。", "提示", "Icon!")
        return
    }

    ParkPoints()                       ; 先停用已有点位热键，免得按到已占用的键触发点击

    gCapturing := true
    gCapGui := Gui("+AlwaysOnTop", "按下热键")
    gCapGui.SetFont("s10", "Microsoft YaHei UI")
    gCapGui.AddText("x24 y22 w320 Center", "请按下要绑定的组合键…")
    gCapGui.AddText("x24 y52 w320 Center", "Esc 取消；可带 Ctrl / Alt / Shift / Win")
    gCapGui.OnEvent("Close", (*) => CapClose())
    gCapGui.Show("w368 h110 Center")
    WinActivate("ahk_id " gCapGui.Hwnd)

    RegisterCaptureKeys()
    SetTimer CaptureTimeout, -20000     ; 20 秒没按就自动取消，防止忘了关
    UpdateStatus("正在录制热键：按下组合键，Esc 取消")
}

; 收尾：注销临时热键 → 关窗口 → 恢复点位热键
StopCapture() {
    global gCapGui, gCapturing

    if (!gCapturing && !IsObject(gCapGui)) {
        return
    }
    gCapturing := false
    SetTimer CaptureTimeout, 0
    UnregisterCaptureKeys()
    if IsObject(gCapGui) {
        gCapGui.Destroy()
        gCapGui := ""
    }
    RestorePoints()
}

CapClose() {
    StopCapture()
    return 1
}

CaptureTimeout() {
    global gCapturing
    if (gCapturing) {
        StopCapture()
        UpdateStatus("录制超时，已自动取消")
    }
}

; 某个键被按下：拼修饰键 + 键名
CaptKey(keyName, hkName := "") {
    global gCapturing
    if (!gCapturing) {
        return
    }
    mods := ""
    if GetKeyState("Control", "P") {
        mods .= "^"
    }
    if GetKeyState("Alt", "P") {
        mods .= "!"
    }
    if GetKeyState("Shift", "P") {
        mods .= "+"
    }
    if (GetKeyState("LWin", "P") || GetKeyState("RWin", "P")) {
        mods .= "#"
    }
    FinishCapture(mods, keyName)
}

FinishCapture(mods, key) {
    global gEdHK, gHKTrusted

    StopCapture()

    if (key = "Escape") {
        UpdateStatus("已取消录制")
        return
    }

    hk := mods . key

    ; 没有修饰键的普通键会独占这个键（以后打不了字 / 用不了方向键），先问一句
    if (mods = "" && !RegExMatch(key, "i)^F\d+$")) {
        r := MsgBox("没有加修饰键，单键「" key "」会被全局独占，以后这个键就不能当普通按键用了。`n`n仍然使用吗？", "注意", "YesNo Icon?")
        if (r != "Yes") {
            UpdateStatus("已取消录制")
            return
        }
    }

    gEdHK.Value := hk
    gHKTrusted := true
    UpdateStatus("已录制热键：" hk "（再点“添加到列表”或“更新选中项”生效）")
}

; 挂上临时通配热键
RegisterCaptureKeys() {
    for k in CaptureKeyList() {
        try {
            Hotkey("~*" . k, CaptKey.Bind(k), "On")
        } catch {
        }
    }
}

; 全部注销
UnregisterCaptureKeys() {
    for k in CaptureKeyList() {
        try {
            Hotkey("~*" . k, "Off")
        } catch {
        }
    }
}

; 参与录制的键（不含 F12，它是面板保留的暂停键）
CaptureKeyList() {
    static list := 0, ready := false
    if (!ready) {
        list := []
        Loop 26 {
            list.Push(Chr(96 + A_Index))
        }
        Loop 10 {
            list.Push(String(A_Index - 1))
        }
        Loop 24 {
            if (A_Index != 12) {
                list.Push("F" A_Index)
            }
        }
        for k in ["Space", "Tab", "Enter", "Escape", "Backspace", "Delete", "Insert", "Home", "End", "PgUp", "PgDn", "Up", "Down", "Left", "Right", "AppsKey"] {
            list.Push(k)
        }
        Loop 10 {
            list.Push("Numpad" (A_Index - 1))
        }
        for k in ["NumpadDot", "NumpadAdd", "NumpadSub", "NumpadMult", "NumpadDiv", "NumpadEnter"] {
            list.Push(k)
        }
        for k in ["-", "=", "[", "]", "\", ";", "'", ",", ".", "/", "``"] {
            list.Push(k)
        }
        ready := true
    }
    return list
}

; 录制期间把点位热键摘下来
ParkPoints() {
    global gReg
    for hk, fn in gReg {
        try {
            Hotkey(hk, "Off")
        } catch {
        }
    }
}

; 录完挂回去
RestorePoints() {
    ApplyHotkeys()
}

;====================================================================
;                          小工具
;====================================================================

; "Ctrl+Alt+D" 之类 → AHK 写法 "^!d"
ParseHotkey(s) {
    s := Trim(s)
    if (s = "") {
        return ""
    }
    s := RegExReplace(s, "i)ctrl\s*\+\s*", "^")
    s := RegExReplace(s, "i)alt\s*\+\s*", "!")
    s := RegExReplace(s, "i)shift\s*\+\s*", "+")
    s := RegExReplace(s, "i)win\s*\+\s*", "#")
    return s
}

; 编辑框被人工修改 → 不再当作“录制值”
MarkManualHotkey() {
    global gHKTrusted
    gHKTrusted := false
}

; 轻量写法检查：剥掉修饰符前缀后，键名只允许字母数字
IsSaneHotkey(hk) {
    s := hk
    while (s != "" && InStr("~*$<>^!+#", SubStr(s, 1, 1))) {
        s := SubStr(s, 2)
    }
    if (s = "") {
        return false
    }
    return RegExMatch(s, "^[A-Za-z0-9]+$") ? true : false
}

; 热键没注册上就说清楚，别让用户以为已经生效
WarnIfNotRegistered(p) {
    global gReg
    if (p.hk = "") {
        return
    }
    if (gReg.Has(p.hk)) {
        return
    }
    MsgBox("热键「" p.hk "」没能注册成功。`n`n可能原因：这个键名系统不支持，或已被其他程序占用。`n点位已经保存，换一个热键（如 F6、^!1）后点“更新选中项”即可。", "热键未生效", "Icon!")
}

UpdateStatus(msg) {
    global gStatus
    try {
        gStatus.SetText("  " msg)
    } catch {
    }
}

; 托盘菜单
BuildTrayMenu() {
    global gGui
    A_TrayMenu.Delete()
    A_TrayMenu.Add("显示面板", (*) => gGui.Show())
    A_TrayMenu.Add("暂停 / 恢复 (F12)", (*) => TogglePause())
    A_TrayMenu.Add()
    A_TrayMenu.Add("退出", (*) => ExitApp())
}

---

[查看原文](https://www.52pojie.cn/thread-2142271-1-1.html)
