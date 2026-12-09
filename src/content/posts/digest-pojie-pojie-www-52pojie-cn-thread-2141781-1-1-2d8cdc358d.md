---
title: "十字辅助线_工具箱"
published: 2026-12-08
description: "十字辅助线_工具箱"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "zhengzhenhui945"
sourceLink: "https://www.52pojie.cn/thread-2141781-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141781-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

起初我只是想写个AHKV2的十字辅助线，后面想想还是把经常办公用的脚本都聚合起来，省得再多开其他的。

**1. 十字辅助线（核心）**

- 两条极细的全屏分层窗口分别表示横线和竖线，实时跟随鼠标，刷新间隔 16ms，移动时没有拖影。

- 可调颜色（点色块取色）、线宽 1~12px、实线或虚线、虚线段长与间隔、圆角或直角笔帽、中心留白（0 时可让两线相接）。

- 使用 GDI 离屏画布并配合色键透明，避免 WM_PAINT 擦线闪烁；窗口点击穿透，不抢焦点。

**2. 聚焦遮罩（长条 / 圆形）**

- 长条聚焦阅读：以鼠标为中心的横向亮条，高度 20~300px，其余区域压暗，适合读表格、对账。

- 圆形聚光灯：以鼠标为圆心、半径 30~600px 的亮圈。

- 遮罩暗度 0~255 可调；两者互斥，开一个会自动关另一个。

**3. 悬停激活 + 窗口高亮**

- 悬停超过设定时间（默认 300ms）自动把鼠标下的窗口提到前台，其余区域压暗，并用彩色描边圈出目标窗口。

- 描边颜色、粗细、暗度、延迟均可调；悬停高亮开启时可用 **Alt + 滚轮**微调暗度。

- 自动排除桌面、任务栏、气泡提示、最小化窗口和自己程序的窗口。

**4. 按键映射**

- 支持最多 8 行「源键 → 目标键」转发（如 `^!1` → `F5`），每行可单独勾选启用。

**5. 键盘控鼠**

- 方向键移动鼠标，支持两个方向键同按斜向移动；`=` 加速、`-` 减速（1~30px / 次）。

- 左 Win 按住 = 按住左键，左 Alt 按住 = 按住右键。

- 可选屏蔽方向键原本的滚动 / 翻页行为。

**6. 复制粘贴增强**

- 拖动复制：按住左键拖选超过 3px 自动 `Ctrl+C`。

- 点击粘贴：单击文本处（光标为 I 型）自动 `Ctrl+V`。

- 滚轮复制粘贴：上滚复制、下滚粘贴。

- 成功时可选高 / 低音提示；在设置面板里点击不会误触发。

**7. 文件分类**

- 选中文件按热键弹出目标文件夹菜单：上级两重目录、其它资源管理器窗口、Total Commander 源 / 目标、`常用路径.ini` 里的自定义路径、最近 5 个文件夹。

- 选择后把文件 / 文件夹移动过去；也可「包裹到新文件夹」（文件夹名取复制前的剪贴板文字）。

- 没选中文件时，选目标只是跳转窗口。

**8. 复制路径**

- 按热键后点一下文件（或 Everything 等结果行），把复制到的文件对象（CF_HDROP）转成纯路径文本放进剪贴板，多选一行一个。

**9. 剪贴板记录**

- 复制任何文字都追加一行到指定 txt（默认桌面「剪贴板记录.txt」）；换行压成空格、重复内容跳过、超长按字数截断。

- 支持暂停 / 继续、打开文件、清空记录。

*******************************************

- 托盘单击 = 暂停 / 恢复（暂停时关闭所有覆盖层并挂起全部热键），右键菜单按需勾选显示哪些项。

- 托盘图标即状态：运行中笑脸、暂停时深色哭脸。

- 设置面板共 10 个选项卡：十字线、聚焦遮罩、悬停高亮、按键映射、键盘控鼠、复制粘贴、文件分类、右键菜单、复制路径、剪贴记录。

- 热键框自动落盘，带重复 / 占用检测和「禁用热键」总开关。

![](https://static.52pojie.cn/static/image/common/none.gif)

**ScreenShot_2026-12-08_231057_238.png** *(33.24 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTgzNHw0ZjVkYzk0N3wxNzk2Nzk4NjAyfDB8MjE0MTc4MQ%3D%3D&nothumb=yes)

2026-12-8 23:11 上传

AHKV2↓

[Asm] *纯文本查看* *复制代码*
#Requires AutoHotkey v2.0
#SingleInstance Force

SendMode("Input")              ; 按键映射要跟手，用 Input 模式发键
SetWinDelay(0)
SetControlDelay(0)
CoordMode("Mouse", "Screen")
CoordMode("ToolTip", "Screen")
DetectHiddenWindows(true)      ; 十字线窗口平时是隐藏的，不加这句 WinMove/WinShow 找不到它

; ==================== 配置（可被 ini 覆盖） ====================
CFG_COLOR   := "FF3B30"    ; RRGGBB
CFG_WIDTH   := 2           ; 线宽 1~12
CFG_STYLE   := "solid"     ; solid | dash
CFG_CAP     := "round"     ; round | flat
CFG_GAP     := 10          ; 中心到线头的空白（半径，0 = 两线相接）
CFG_DASH_ON  := 8
CFG_DASH_OFF := 6
CFG_REFRESH := 16          ; 跟随间隔 ms

CFG_BANDH   := 80          ; 长条聚焦：横条高度
CFG_RADIUS  := 150         ; 圆形聚光灯：半径
CFG_DIM     := 180         ; 遮罩暗度 0~255

CFG_HOVCOL  := "119F21"    ; 悬停高亮：窗口描边颜色
CFG_HOVW    := 5           ; 悬停高亮：描边宽度
CFG_HOVDIM  := 160         ; 悬停高亮：遮罩暗度
CFG_HOVDLY  := 300          ; 悬停高亮：悬停多久自动激活（ms）
; ==============================================================

gOn       := false
gPaused   := false          ; 暂停总开关（托盘左键切换）
gSavedOn  := false          ; 暂停前的状态，恢复时还原
gSavedSpot := ""
gIcoOn    := ""             ; 运行时托盘图标
gIcoOff   := ""             ; 暂停时托盘图标
gSavedHov := false

; —— 悬停激活 + 高亮 ——
gHovOn     := false
gHovGui    := "", gHovStrokeGui := ""
gHovMask   := 0,  gHovEdge := 0
gHovWin    := 0,  gHovTick := 0
gHovPos    := [0, 0, 0, 0]
gHovX0     := 0, gHovY0 := 0, gHovW := 0, gHovH := 0
gMyPid     := 0
tabMain    := ""
pgA := 0, pgB := 0, pgC := 0, pgE := 0, pgF := 0, pgG := 0, pgH := 0, pgI := 0, pgJ := 0, pgK := 0
tabBtns := 0
gTab := 1
gHK := ["", "", "", ""]           ; 功能热键：十字线 / 长条聚焦 / 圆形聚光灯 / 悬停高亮（默认全空，在各自选项卡里设）
gKeyHint := ""
; 按键映射：5 行，每行 源键 → 目标键，on=1 才生效
gMap := []
Loop 5
    gMap.Push({src: "", dst: "", on: 0})
gMapReg := []                     ; 当前已注册的源键，换配置时先注销
MAP_MAX := 8                      ; 映射最多几行

; 复制粘贴（拖动复制 / 点击粘贴 / 滚轮）
CFG_CDrag := false
CFG_CClick := false
CFG_CWheel := false
CFG_CSnd := false                ; 成功提示音，默认关
gCHK := ["", "", ""]             ; 三个小功能的热键，默认不占键
gCHKReg := []                    ; 已注册的
gClipSX := 0, gClipSY := 0, gClipDown := false
gClipBusy := false               ; 程序自己触发的点击，别让复制粘贴钩子再动手

; 文件分类（选中文件后弹目标菜单）
CFG_FSOn := false
CFG_FSWins := true               ; 菜单带其它资源管理器窗口
CFG_FSRecent := true             ; 菜单带最近 5 个文件夹
gFSHK := ""                      ; 热键，默认不占键
gFSReg := ""
gFSTargets := []
gFSDir := ""
; 托盘右键菜单：哪些项显示
TRAY_IDS := ["cross", "band", "spot", "hov", "clip", "fs", "panel", "reload", "exit"]
TRAY_LABELS := ["十字辅助线", "长条聚焦阅读", "圆形聚光灯", "悬停激活高亮"
              , "复制粘贴（子菜单）", "文件分类", "设置面板…", "重新加载", "退出"]
gTrayShow := Map()
for id in TRAY_IDS
    gTrayShow[id] := true
cbTrayCtl := []

; 搜图 / 路径 / 数字键
CFG_QPathOn := false             ; 复制鼠标处路径
gQHK := [""]                     ; 复制路径的热键
gQReg := []

gFSOldClip := ""
gFSWin := 0

; 剪贴板记录
CFG_CBOn := false
CFG_CBPath := A_Desktop "\剪贴板记录.txt"
CFG_CBMax := 3000
gCBPaused := false
gCBLast := ""
gCBWarn := false
gCBQuietUntil := 0

; 键盘控鼠
gMouseOn := false
CFG_MSpd := 5                    ; 每帧移动像素
CFG_MInt := 20                   ; 移动刷新间隔 ms
CFG_MBtn := true                 ; 左 Win / 左 Alt = 按住左 / 右键
CFG_MBlk := true                 ; 屏蔽方向键原本的滚动/翻页
gHKQuiet := false                 ; 程序自己在写热键框，别当成用户操作
cbShow := ""                 ; 「开启十字辅助线」勾选框（在十字线页里创建）
cbNoHK := ""
gNoHK := false               ; 禁用热键（F1~F4 与 Alt+滚轮全部失效）
uiWin       := ""
gF1Lbl    := ""

gGuiH := "", gGuiV := ""
gHwH  := 0, gHwV := 0
gIdH  := "", gIdV := ""
gDCScreen := 0

gMemH := 0, gBmpH := 0, gSurfHW := 0, gSurfHH := 0
gMemV := 0, gBmpV := 0, gSurfVW := 0, gSurfVH := 0

gPen := 0, gBrush := 0
gKey := 0x00010101          ; 透明键色（010101，别和线色撞）
gX0 := 0, gY0 := 0, gWv := 0, gHv := 0

; 遮罩（长条 / 圆形）
gSpotGui   := ""
gSpotHwnd  := 0
gSpotOn    := false
gSpotMode  := "band"
gSpotDirty := false
gSpotLX    := -99999, gSpotLY := -99999
gSpotX0 := 0, gSpotY0 := 0, gSpotW := 0, gSpotH := 0

iniPath := A_ScriptDir . "\十字辅助线.ini"
try LoadIni()

A_IconTip := "十字辅助线"

; ==================== 颜色工具 ====================
ColorRef(hex) {                     ; "FF3B30" → COLORREF 0x00303BFF
    r := ("0x" SubStr(hex, 1, 2)) + 0
    g := ("0x" SubStr(hex, 3, 2)) + 0
    b := ("0x" SubStr(hex, 5, 2)) + 0
    return (b  len)
            e := len
        Seg(dc, Round(x1 + ux * pos), Round(y1 + uy * pos), Round(x1 + ux * e), Round(y1 + uy * e))
        pos := e + offLen
    }
}

; 把一条轴切成 1~2 段（中间挖掉 gap）
MakeSegs(c, total, gapPx) {
    segs := []
    if (gapPx  1)
        segs.Push([0, c - gapPx])
    if (c + gapPx  0 && ih > 0) {
        inner := DllCall("CreateRectRgn", "int", ix, "int", iy, "int", ix + iw, "int", iy + ih, "ptr")
        DllCall("CombineRgn", "ptr", res, "ptr", res, "ptr", inner, "int", 4)   ; RGN_DIFF
        DllCall("DeleteObject", "ptr", inner)
    }
    DllCall("SetWindowRgn", "ptr", hwnd, "ptr", res, "int", 1)                  ; 区域交给系统释放
}

; 按目标窗口位置重算挖孔与描边（窗口没动就直接返回）
HovUpdate() {
    global gHovWin, gHovMask, gHovEdge, gHovPos, gHovX0, gHovY0, gHovW, gHovH
    global CFG_HOVW

    if !gHovWin
        return

    try {
        WinGetPos(&X, &Y, &W, &H, "ahk_id " gHovWin)
    } catch {
        return
    }
    if (W  CFG_HOVDLY) {
        if (DllCall("GetForegroundWindow", "ptr") != gHovWin) {
            try
                WinActivate("ahk_id " gHovWin)
        }
    }
}

HovRoot(hw) {
    if !hw || !WinExist("ahk_id " hw)
        return 0
    return DllCall("GetAncestor", "ptr", hw, "uint", 3, "ptr")   ; GA_ROOTOWNER
}

; 只认普通顶层窗口：排除桌面、任务栏、气泡、最小化、无标题、以及本脚本自己的窗口
HovValid(hw) {
    global gMyPid, gHovMask, gHovEdge, gHwH, gHwV, gSpotHwnd, uiWin

    if !hw || !WinExist("ahk_id " hw)
        return false
    if (hw = gHovMask || hw = gHovEdge || hw = gHwH || hw = gHwV || hw = gSpotHwnd)
        return false
    if (IsObject(uiWin) && hw = uiWin.Hwnd)
        return false
    if !DllCall("IsWindowVisible", "ptr", hw, "int")
        return false

    try {
        cls := WinGetClass("ahk_id " hw)
        if (cls = "Progman" || cls = "WorkerW" || cls = "Shell_TrayWnd"
         || cls = "Shell_SecondaryTrayWnd" || cls = "tooltips_class32"
         || cls = "Windows.UI.Core.CoreWindow" || cls = "AutoHotkeyGUI")
            return false
        if (WinGetMinMax("ahk_id " hw) = -1)
            return false
        if (WinGetTitle("ahk_id " hw) = "")
            return false
    } catch {
        return false
    }

    if gMyPid {
        pid := 0
        try pid := WinGetPID("ahk_id " hw)
        if (pid = gMyPid)
            return false
    }
    return true
}

HovStep(delta) {
    global CFG_HOVDIM, gHovOn, gHovMask, slHovDim, txtHovDim

    CFG_HOVDIM := Max(0, Min(255, CFG_HOVDIM + delta))
    if (gHovOn && gHovMask)
        WinSetTransparent(CFG_HOVDIM, "ahk_id " gHovMask)
    if IsObject(slHovDim)
        slHovDim.Value := CFG_HOVDIM
    if IsObject(txtHovDim)
        txtHovDim.Text := CFG_HOVDIM
    Flash("遮罩暗度 " CFG_HOVDIM)
}

SyncHovUI() {
    global cbHov, gHovOn

    if IsObject(cbHov)
        cbHov.Value := gHovOn ? 1 : 0
}

; ==================== 设置界面 ====================
BuildUI() {
    global uiWin, pgA, pgB, pgC, pgE, pgF, pgG, pgH, pgI, pgJ, pgK, tabBtns, gTab
    global cbShow, cbNoHK, edColor, swatch, slWidth, txtWidth
    global rSolid, rDash, slDon, txtDon, slDoff, txtDoff, rRound, rFlat, slGap, txtGap
    global cbBand, slBand, txtBand, cbSpot, slRad, txtRad, slDim, txtDim
    global cbHov, edHov, swHov, slHovW, txtHovW, slHovDim, txtHovDim, slHovDly, txtHovDly
    global hkCross, hkBand, hkSpot, hkHov, gHK, gKeyHint
    global cbCbOn, edCbPath, edCbMax, btnCbPause, CFG_CBOn, CFG_CBPath, CFG_CBMax
    global mapSrcCtl, mapDstCtl, mapOnCtl, mapRowCtl, gMap, MAP_MAX
    global cbMouse, slMSpd, txtMSpd, slMInt, txtMInt, cbMBtn, cbMBlk
    global cbClipDrag, cbClipClick, cbClipWheel, cbClipSnd, hkClipDrag, hkClipClick, hkClipWheel
    global gCHK, CFG_CDrag, CFG_CClick, CFG_CWheel, CFG_CSnd
    global cbFSOn, hkFS, cbFSWins, cbFSRecent, edFSPaths, btnFSSave
    global gFSHK, CFG_FSOn, CFG_FSWins, CFG_FSRecent
    global cbTrayCtl, gTrayShow, TRAY_IDS, TRAY_LABELS
    global cbQPath, hkQPath
    global CFG_QPathOn, gQHK
    global gMouseOn, CFG_MSpd, CFG_MInt, CFG_MBtn, CFG_MBlk
    global CFG_COLOR, CFG_WIDTH, CFG_STYLE, CFG_CAP, CFG_GAP, CFG_DASH_ON, CFG_DASH_OFF
    global CFG_BANDH, CFG_RADIUS, CFG_DIM
    global CFG_HOVCOL, CFG_HOVW, CFG_HOVDIM, CFG_HOVDLY, gHovOn

    uiWin := Gui("", "十字辅助线 · 设置")
    uiWin.BackColor := "FFFFFF"
    uiWin.SetFont("s10", "Microsoft YaHei")
    uiWin.MarginX := 16
    uiWin.MarginY := 10

    pgA := [], pgB := [], pgC := [], pgE := [], pgF := [], pgG := [], pgH := [], pgI := [], pgJ := [], pgK := []
    cbTrayCtl := []
    mapSrcCtl := [], mapDstCtl := [], mapOnCtl := [], mapRowCtl := []

    ; ---------- 顶部选项卡 ----------
    tabNames := ["十字线", "聚焦遮罩", "悬停高亮", "按键映射", "键盘控鼠", "复制粘贴", "文件分类", "右键菜单", "复制路径", "剪贴记录"]
    tabBtns := []
    Loop tabNames.Length {
        i := A_Index
        row := (i - 1) // 5
        col := Mod(i - 1, 5)
        b := uiWin.AddText("x" (16 + col * 80) " y" (12 + row * 32) " w76 h28 Border +0x201 BackgroundF2F3F5", tabNames[i])
        b.SetFont("c5F6368", "Microsoft YaHei")
        b.OnEvent("Click", TabFn(i))
        tabBtns.Push(b)
    }

    uiWin.AddText("x16 y78 w408 h1 BackgroundDDE1E6", "")

    ; ---------- 页 A：十字线 ----------
    cbShow := AddPg(pgA, uiWin.AddCheckBox("x20 y88 w180 h22", "开启十字辅助线"))
    hkCross := AddPg(pgA, uiWin.AddHotkey("x206 y86 w110 h24", gHK[1]))
    AddPg(pgA, Hint(uiWin.AddText("x322 y91 w86", "开 / 关")))

    y := 114
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "颜色"))
    swatch := AddPg(pgA, uiWin.AddText("x96 y" y " w40 h22 Border Background" CFG_COLOR, ""))
    edColor := AddPg(pgA, uiWin.AddEdit("x144 y" (y + 1) " w88", CFG_COLOR))
    AddPg(pgA, Hint(uiWin.AddText("x238 y" (y + 4) " w150", "点色块取色")))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "线条粗细"))
    slWidth := AddPg(pgA, uiWin.AddSlider("x96 y" (y + 2) " w150 Range1-12 TickInterval1", CFG_WIDTH))
    txtWidth := AddPg(pgA, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_WIDTH " px"))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "样式"))
    rSolid := AddPg(pgA, uiWin.AddRadio("x96 y" (y + 4) " w60", "实线"))
    rDash := AddPg(pgA, uiWin.AddRadio("x162 y" (y + 4) " w60", "虚线"))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "虚线段长"))
    slDon := AddPg(pgA, uiWin.AddSlider("x96 y" (y + 2) " w150 Range2-30 TickInterval1", CFG_DASH_ON))
    txtDon := AddPg(pgA, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_DASH_ON " px"))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "虚线间隔"))
    slDoff := AddPg(pgA, uiWin.AddSlider("x96 y" (y + 2) " w150 Range1-30 TickInterval1", CFG_DASH_OFF))
    txtDoff := AddPg(pgA, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_DASH_OFF " px"))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "笔帽"))
    rRound := AddPg(pgA, uiWin.AddRadio("x96 y" (y + 4) " w60", "圆角"))
    rFlat := AddPg(pgA, uiWin.AddRadio("x162 y" (y + 4) " w60", "直角"))

    y += 25
    AddPg(pgA, uiWin.AddText("x20 y" (y + 4) " w76", "中心间距"))
    slGap := AddPg(pgA, uiWin.AddSlider("x96 y" (y + 2) " w150 Range0-120 TickInterval1", CFG_GAP))
    txtGap := AddPg(pgA, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_GAP " px"))

    ; ---------- 页 B：聚焦遮罩 ----------
    y := 92
    cbBand := AddPg(pgB, uiWin.AddCheckBox("x20 y" y " w180 h22", "长条聚焦阅读"))
    hkBand := AddPg(pgB, uiWin.AddHotkey("x206 y" y " w110 h24", gHK[2]))
    AddPg(pgB, Hint(uiWin.AddText("x322 y" (y + 5) " w86", "开 / 关")))

    y += 26
    AddPg(pgB, uiWin.AddText("x20 y" (y + 4) " w76", "横条高度"))
    slBand := AddPg(pgB, uiWin.AddSlider("x96 y" (y + 2) " w150 Range20-300 TickInterval10", CFG_BANDH))
    txtBand := AddPg(pgB, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_BANDH " px"))

    y += 26
    cbSpot := AddPg(pgB, uiWin.AddCheckBox("x20 y" y " w180 h22", "圆形聚光灯"))
    hkSpot := AddPg(pgB, uiWin.AddHotkey("x206 y" y " w110 h24", gHK[3]))
    AddPg(pgB, Hint(uiWin.AddText("x322 y" (y + 5) " w86", "开 / 关")))

    y += 26
    AddPg(pgB, uiWin.AddText("x20 y" (y + 4) " w76", "半径"))
    slRad := AddPg(pgB, uiWin.AddSlider("x96 y" (y + 2) " w150 Range30-600 TickInterval10", CFG_RADIUS))
    txtRad := AddPg(pgB, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_RADIUS " px"))

    y += 26
    AddPg(pgB, uiWin.AddText("x20 y" (y + 4) " w76", "遮罩暗度"))
    slDim := AddPg(pgB, uiWin.AddSlider("x96 y" (y + 2) " w150 Range0-255 TickInterval15", CFG_DIM))
    txtDim := AddPg(pgB, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_DIM))

    y += 30
    AddPg(pgB, Hint(uiWin.AddText("x20 y" y " w380", "只压暗中孔以外的区域；两种遮罩互斥，开一个自动关另一个。")))

    ; ---------- 页 C：悬停高亮 ----------
    y := 92
    cbHov := AddPg(pgC, uiWin.AddCheckBox("x20 y" y " w180 h22", "悬停激活 + 窗口高亮"))
    hkHov := AddPg(pgC, uiWin.AddHotkey("x206 y" y " w110 h24", gHK[4]))
    AddPg(pgC, Hint(uiWin.AddText("x322 y" (y + 5) " w86", "开 / 关")))

    y += 26
    AddPg(pgC, uiWin.AddText("x20 y" (y + 4) " w76", "描边颜色"))
    swHov := AddPg(pgC, uiWin.AddText("x96 y" y " w40 h22 Border Background" CFG_HOVCOL, ""))
    edHov := AddPg(pgC, uiWin.AddEdit("x144 y" (y + 1) " w88", CFG_HOVCOL))
    AddPg(pgC, Hint(uiWin.AddText("x238 y" (y + 4) " w150", "点色块取色")))

    y += 26
    AddPg(pgC, uiWin.AddText("x20 y" (y + 4) " w76", "描边粗细"))
    slHovW := AddPg(pgC, uiWin.AddSlider("x96 y" (y + 2) " w150 Range1-12 TickInterval1", CFG_HOVW))
    txtHovW := AddPg(pgC, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_HOVW " px"))

    y += 26
    AddPg(pgC, uiWin.AddText("x20 y" (y + 4) " w76", "遮罩暗度"))
    slHovDim := AddPg(pgC, uiWin.AddSlider("x96 y" (y + 2) " w150 Range0-255 TickInterval15", CFG_HOVDIM))
    txtHovDim := AddPg(pgC, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_HOVDIM))

    y += 26
    AddPg(pgC, uiWin.AddText("x20 y" (y + 4) " w76", "激活延迟"))
    slHovDly := AddPg(pgC, uiWin.AddSlider("x96 y" (y + 2) " w150 Range0-1500 TickInterval50", CFG_HOVDLY))
    txtHovDly := AddPg(pgC, uiWin.AddText("x300 y" (y + 4) " w88 +0x2 c808A9D", CFG_HOVDLY " ms"))

    y += 30
    AddPg(pgC, Hint(uiWin.AddText("x20 y" y " w380", "悬停超过设定时间自动激活窗口，并用该颜色边框圈出；Alt+滚轮调暗度。")))

    ; ---------- 页 E：按键映射（可增删，最多 8 行） ----------
    AddPg(pgE, Hint(uiWin.AddText("x20 y89 w272", "源键 → 目标键，勾上才生效")))
    btnMapAdd := uiWin.AddButton("x306 y85 w104 h22", "＋ 添加一行")
    AddPg(pgE, btnMapAdd)

    mapRowCtl := []
    Loop MAP_MAX {
        i := A_Index
        yy := 114 + (i - 1) * 28
        has := (i  (ApplyFromUI(true), Flash("已保存")))
    uiWin.OnEvent("Close", UI_Close)

    UI_Tab(1)
}

UI_Close(*) {
    global uiWin, hkCross, mapSrcCtl

    if IsObject(hkCross)
        HK_Commit()
    if IsObject(mapSrcCtl)
        MapCommit()
    uiWin.Hide()
    SyncHotkeys()            ; 关面板时把录键临时挂起的、热键恢复回来
}

UI_NoHK(*) {
    global cbNoHK, gNoHK

    gNoHK := cbNoHK.Value ? true : false
    SyncHotkeys()
    SaveIni()
    Flash(gNoHK ? "热键已禁用（面板仍可用）" : "热键已启用")
}

; ==================== 自定义热键 ====================
; 空字符串表示“不注册”，那样该功能只能从面板/托盘开
TabFn(n) {
    return (*) => UI_Tab(n)
}

HKTag(i) {                       ; 托盘 / 文案里用的（F1）后缀
    global gHK
    return (gHK[i] = "") ? "" : "（" gHK[i] "）"
}

; 设置面板在前台时，这些热键不触发 —— 否则在热键框里按 F1 会被自己的热键抢走
HK_Ctx(*) {
    global uiWin

    if !IsObject(uiWin)
        return true
    return !WinActive("ahk_id " uiWin.Hwnd)
}

; 启动时按 gHK 注册四个热键
HK_RegisterAll() {
    global gHK

    fns := [Toggle, (*) => SpotToggle("band"), (*) => SpotToggle("circle"), HovToggle]
    HotIf(HK_Ctx)
    Loop 4 {
        if (gHK[A_Index] = "")
            continue
        try Hotkey(gHK[A_Index], fns[A_Index], "On")
    }
    HotIf()
}

; 只按了修饰键（Ctrl / Shift 之类）还没按主键，先别提交
HK_Valid(v) {
    if (v = "")
        return true
    k := RegExReplace(v, "^[\^!+#]+")
    if (k = "")
        return false
    if (k = "Ctrl" || k = "Alt" || k = "Shift" || k = "Win" || k = "LWin" || k = "RWin")
        return false
    return true
}

; 校验 + 换绑：成功返回 true
HK_Apply(vals) {
    global gHK

    Loop 4 {
        if !HK_Valid(Trim(vals[A_Index]))
            return false
    }

    ; 先查重（不区分大小写）
    seen := Map()
    Loop 4 {
        v := Trim(vals[A_Index])
        if (v = "")
            continue
        lv := StrLower(v)
        if seen.Has(lv) {
            Flash("热键 " v " 和别的项重复了")
            return false
        }
        seen[lv] := true
    }

    fns := [Toggle, (*) => SpotToggle("band"), (*) => SpotToggle("circle"), HovToggle]
    bad := ""
    HotIf(HK_Ctx)
    Loop 4 {
        nv := Trim(vals[A_Index]), ov := gHK[A_Index]
        if (nv = ov)
            continue

        if (ov != "") {
            try {
                Hotkey(ov, "Off")
            }
        }

        if (nv != "") {
            try {
                Hotkey(nv, fns[A_Index], "On")
            } catch {
                bad := nv
                if (ov != "") {                    ; 注册失败就退回旧的
                    try {
                        Hotkey(ov, fns[A_Index], "On")
                    }
                }
                continue
            }
        }
        gHK[A_Index] := nv
    }

    HotIf()
    if (bad != "") {
        Flash("「" bad "」注册不了，可能被其他程序占用")
        return false
    }
    return true
}

; Hotkey 控件没有 Focus / LoseFocus 事件，改用轻量轮询：
; 光标已經离开热键框、且框里的值变了，就落盘（正在框里录键时不动它）
HK_Poll(*) {
    global hkCross, hkBand, hkSpot, hkHov, uiWin, gHK

    static busy := false
    if busy
        return
    if !IsObject(hkCross)
        return

    f := DllCall("GetFocus", "ptr")
    if (f && (f = hkCross.Hwnd || f = hkBand.Hwnd || f = hkSpot.Hwnd || f = hkHov.Hwnd))
        return                     ; 还在录，别抢

    if (hkCross.Value = gHK[1] && hkBand.Value = gHK[2] && hkSpot.Value = gHK[3] && hkHov.Value = gHK[4])
        return

    busy := true
    HK_Commit()
    busy := false
}

HK_Commit(*) {
    global hkCross, hkBand, hkSpot, hkHov, gHK, gHKQuiet
    static busy := false

    if busy
        return
    busy := true

    ok := HK_Apply([hkCross.Value, hkBand.Value, hkSpot.Value, hkHov.Value])

    ; 无论成败，都把四个框对齐到真实状态（写框时闭嘴，避免再触发一次提交）
    gHKQuiet := true
    hkCross.Value := gHK[1]
    hkBand.Value  := gHK[2]
    hkSpot.Value  := gHK[3]
    hkHov.Value   := gHK[4]
    gHKQuiet := false

    if ok {
        SyncHKLbls()
        BuildTray()
        SyncTray()
        SaveIni()
    }
    busy := false
}

; 各处 F1~F4 文案跟着实际热键变
SyncHKLbls() {
    global gHK, cbShow, cbBand, cbSpot, cbHov, gKeyHint

    if IsObject(cbShow)
        cbShow.Text := "开启十字辅助线"
    if IsObject(cbBand)
        cbBand.Text := "长条聚焦阅读"
    if IsObject(cbSpot)
        cbSpot.Text := "圆形聚光灯"
    if IsObject(cbHov)
        cbHov.Text := "悬停激活 + 窗口高亮"

    if IsObject(gKeyHint) {
        if (gHK[1] = "" && gHK[2] = "" && gHK[3] = "" && gHK[4] = "") {
            gKeyHint.Text := "功能热键都没设（在各自页里填）　托盘单击=暂停/恢复"
            return
        }
        t := ""
        t .= (gHK[1] = "") ? "十字线（未设）" : gHK[1] " 十字线"
        t .= "　"
        t .= (gHK[2] = "") ? "长条（未设）" : gHK[2] " 长条"
        t .= "　"
        t .= (gHK[3] = "") ? "圆形（未设）" : gHK[3] " 圆形"
        t .= "　"
        t .= (gHK[4] = "") ? "悬停（未设）" : gHK[4] " 悬停高亮"
        gKeyHint.Text := t "　托盘单击=暂停/恢复"
    }
}

; ==================== 按键映射 ====================
; 把 "源键" 转发成 "目标键"：^!1 / F5 / a 这种写法都能转成 Send 语法
HKToSend(hk) {
    mods := ""
    p := 1
    Loop {
        c := SubStr(hk, p, 1)
        if (c = "^" || c = "!" || c = "+" || c = "#") {
            mods .= c
            p += 1
        } else if (c = "~" || c = "$" || c = "*") {
            p += 1
        } else
            break
    }
    if (p > StrLen(hk))
        return ""
    k := SubStr(hk, p)
    return (StrLen(k) = 1) ? "{Blind}" mods k : "{Blind}" mods "{" k "}"
}

MapFn(dst) {
    return (*) => Send(HKToSend(dst))
}

; 注销旧的、按 gMap 重新注册
MapApply(*) {
    global gMap, gMapReg

    bad := ""
    HotIf(HK_Ctx)
    for s in gMapReg {
        try Hotkey(s, "Off")
    }
    gMapReg := []
    Loop gMap.Length {
        m := gMap[A_Index]
        if (!m.on || m.src = "" || m.dst = "")
            continue
        if (StrLower(m.src) = StrLower(m.dst))       ; 自己映射自己会死循环
            continue
        try {
            Hotkey(m.src, MapFn(m.dst), "On")
            gMapReg.Push(m.src)
        } catch {
            bad := m.src
        }
    }
    HotIf()

    if (bad != "")
        Flash("「" bad "」注册不了，可能被别的程序占用")
}

; 按当前行数显示/隐藏池子里的行
ApplyRows(*) {
    global gMap, mapRowCtl, gTab, MAP_MAX

    if !IsObject(mapRowCtl)
        return
    n := gMap.Length
    Loop MAP_MAX {
        i := A_Index
        vis := (gTab = 4 && i = MAP_MAX) {
        Flash("最多 " MAP_MAX " 行")
        return
    }
    gMap.Push({src: "", dst: "", on: 1})
    MapSyncUI()
    ApplyRows()
    SaveIni()
}

MapDelFn(i) {                  ; 每行的 × 绑定到固定的行号
    return (*) => MapDelete(i)
}

MapDelete(i) {
    global gMap

    if (i > gMap.Length)
        return
    if (gMap.Length  ClipSwitch(which)
}

ClipSwitch(which) {
    global CFG_CDrag, CFG_CClick, CFG_CWheel

    if (which = "drag")
        CFG_CDrag := !CFG_CDrag
    else if (which = "click")
        CFG_CClick := !CFG_CClick
    else
        CFG_CWheel := !CFG_CWheel

    SyncClipUI()
    SaveIni()
    Flash(ClipState())
}

ClipSndFn(*) {
    global CFG_CSnd
    CFG_CSnd := !CFG_CSnd
    SyncClipUI()
    SaveIni()
    Flash(CFG_CSnd ? "提示音已开" : "提示音已关")
}

ClipState() {
    global CFG_CDrag, CFG_CClick, CFG_CWheel
    t := ""
    if CFG_CDrag
        t .= "拖动复制 "
    if CFG_CClick
        t .= "点击粘贴 "
    if CFG_CWheel
        t .= "滚轮 "
    return (t = "") ? "复制粘贴：全部关闭" : "复制粘贴：" RTrim(t)
}

; 注销旧的、按 gCHK 重挂三个开关热键
ClipApply(*) {
    global gCHK, gCHKReg

    fns := [ClipFn("drag"), ClipFn("click"), ClipFn("wheel")]
    HotIf(HK_Ctx)
    for k in gCHKReg
        try Hotkey(k, "Off")
    gCHKReg := []

    bad := ""
    Loop 3 {
        k := gCHK[A_Index]
        if (k = "")
            continue
        try {
            Hotkey(k, fns[A_Index], "On")
            gCHKReg.Push(k)
        } catch {
            bad := k
        }
    }
    HotIf()

    if (bad != "")
        Flash("「" bad "」注册不了，可能被别的程序占用")
}

; 光标离开热键框且内容变了 → 提交
ClipPoll(*) {
    global hkClipDrag, hkClipClick, hkClipWheel, gCHK

    static busy := false
    if busy
        return
    if !IsObject(hkClipDrag)
        return

    f := DllCall("GetFocus", "ptr")
    if (f && (f = hkClipDrag.Hwnd || f = hkClipClick.Hwnd || f = hkClipWheel.Hwnd))
        return

    if (hkClipDrag.Value = gCHK[1] && hkClipClick.Value = gCHK[2] && hkClipWheel.Value = gCHK[3])
        return

    busy := true
    ClipCommit()
    busy := false
}

ClipCommit(*) {
    global hkClipDrag, hkClipClick, hkClipWheel, gCHK, gHK

    static busy := false
    if busy
        return
    busy := true

    vals := [hkClipDrag.Value, hkClipClick.Value, hkClipWheel.Value]
    ok := true
    Loop 3 {
        i := A_Index
        v := Trim(vals[i])
        if !HK_Valid(v) {
            Flash("「" v "」只按了修饰键，不是完整键位")
            ok := false
            break
        }
        if (v = "")
            continue
        Loop 3 {
            j := A_Index
            if (j  ToolTip(), -dur)
}

ClipBeep(kind) {
    global CFG_CSnd

    if !CFG_CSnd
        return
    SoundBeep((kind = "copy") ? 850 : 500, (kind = "copy") ? 80 : 150)
}

; 子菜单勾选状态（子菜单不是 A_TrayMenu，不能用 SetChk）
ClipChk(menu, name, on) {
    try {
        if on
            menu.Check(name)
        else
            menu.Uncheck(name)
    }
}

; ==================== 搜图 / 路径 / 数字键 ====================
UI_QuickCfg(*) {
    global CFG_QPathOn, cbQPath

    CFG_QPathOn := cbQPath.Value ? true : false

    QuickApply()
    SyncQuickUI()
    SaveIni()
}

SyncQuickUI(*) {
    global cbQPath, hkQPath, CFG_QPathOn, gQHK

    if IsObject(cbQPath)
        cbQPath.Value := CFG_QPathOn ? 1 : 0
    if IsObject(hkQPath)
        hkQPath.Value := gQHK[1]
}

QuickApply(*) {
    global gQHK, gQReg

    HotIf(HK_Ctx)
    for k in gQReg
        try Hotkey(k, "Off")
    gQReg := []

    k := gQHK[1]
    if (k != "") {
        try {
            Hotkey(k, PathCopy, "On")
            gQReg.Push(k)
        } catch
            Flash("「" k "」注册不了，可能被别的程序占用")
    }
    HotIf()
}

QuickPoll(*) {
    global hkQPath, gQHK

    static busy := false
    if busy
        return
    if !IsObject(hkQPath)
        return

    f := DllCall("GetFocus", "ptr")
    if (f && f = hkQPath.Hwnd)
        return
    if (hkQPath.Value = gQHK[1])
        return

    busy := true
    QuickCommit()
    busy := false
}

QuickCommit(*) {
    global hkQPath, gQHK, gHK, gCHK, gFSHK

    static busy := false
    if busy
        return
    busy := true

    v := Trim(hkQPath.Value)
    ok := HK_Valid(v)
    if !ok
        Flash("「" v "」只按了修饰键，不是完整键位")

    if ok && v != "" {
        Loop 4 {
            j := A_Index
            if (gHK[j] != "" && StrLower(gHK[j]) = StrLower(v)) {
                Flash("热键 " v " 和功能热键重复")
                ok := false
            }
        }
        Loop 3 {
            j := A_Index
            if (gCHK[j] != "" && StrLower(gCHK[j]) = StrLower(v)) {
                Flash("热键 " v " 和复制粘贴热键重复")
                ok := false
            }
        }
        if (gFSHK != "" && StrLower(gFSHK) = StrLower(v)) {
            Flash("热键 " v " 和文件分类热键重复")
            ok := false
        }
    }

    if ok {
        gQHK[1] := v
        QuickApply()
        SaveIni()
    }

    hkQPath.Value := gQHK[1]
    busy := false
}

; 点一下鼠标处的文件 / 结果行，把它的「路径」放进剪贴板
PathCopy(*) {
    global CFG_QPathOn, gClipBusy

    CBQuiet()                        ; 这一串 ^c 与改写剪贴板不进记录

    if !CFG_QPathOn
        return

    gClipBusy := true                ; 这次点击是程序点的，跳过复制粘贴钩子
    Click()
    gClipBusy := false

    A_Clipboard := ""                ; 先清空，避免把旧内容当成结果
    Send("^c")
    Sleep(250)

    p := ClipPathText()              ; 复制过来的是「文件」→ 转成路径
    if (p = "")
        p := Trim(A_Clipboard)       ; Everything 这种直接把路径写成文本的
    if (p = "") {
        ClipTip("没取到路径", 2000)
        return
    }

    A_Clipboard := p                 ; 剪贴板里换成纯路径文本，粘贴出来就是路径
    ClipTip(p, 3000)
}

; 剪贴板里若是文件列表（CF_HDROP），取成路径文本，多行分隔
ClipPathText() {
    if !DllCall("IsClipboardFormatAvailable", "uint", 15)
        return ""
    if !DllCall("OpenClipboard", "ptr", 0)
        return ""

    out := ""
    try {
        h := DllCall("GetClipboardData", "uint", 15)
        if h {
            n := DllCall("shell32\DragQueryFileW", "ptr", h, "uint", 0xFFFFFFFF, "ptr", 0, "uint", 0)
            Loop n {
                i := A_Index - 1
                len := DllCall("shell32\DragQueryFileW", "ptr", h, "uint", i, "ptr", 0, "uint", 0)
                buf := Buffer((len + 1) * 2, 0)
                DllCall("shell32\DragQueryFileW", "ptr", h, "uint", i, "ptr", buf, "uint", len + 1)
                if (A_Index > 1)
                    out .= "`n"
                out .= StrGet(buf, "UTF-16")
            }
        }
    } finally {
        DllCall("CloseClipboard")
    }
    return out
}

; ==================== 剪贴板记录 ====================
CB_Toggle(*) {
    global CFG_CBOn, cbCbOn

    CFG_CBOn := cbCbOn.Value ? true : false
    CBApply()
    SaveIni()
    Flash(CFG_CBOn ? "已开始记录剪贴板" : "已停止记录")
}

CBCommit(*) {
    global CFG_CBOn, CFG_CBPath, CFG_CBMax, cbCbOn, edCbPath, edCbMax

    if IsObject(cbCbOn)
        CFG_CBOn := cbCbOn.Value ? true : false

    if IsObject(edCbPath) {
        p := Trim(edCbPath.Value)
        if (p != "")
            CFG_CBPath := p
        edCbPath.Value := CFG_CBPath
    }

    if IsObject(edCbMax) {
        n := 0
        try n := Integer(Trim(edCbMax.Value))
        if (n > 0)
            CFG_CBMax := n
        edCbMax.Value := CFG_CBMax
    }

    CBApply()
}

SyncCBUI(*) {
    global cbCbOn, edCbPath, edCbMax, btnCbPause
    global CFG_CBOn, CFG_CBPath, CFG_CBMax, gCBPaused

    if IsObject(cbCbOn)
        cbCbOn.Value := CFG_CBOn ? 1 : 0
    if IsObject(edCbPath)
        edCbPath.Value := CFG_CBPath
    if IsObject(edCbMax)
        edCbMax.Value := CFG_CBMax
    if IsObject(btnCbPause)
        btnCbPause.Text := gCBPaused ? "继续记录" : "暂停记录"
}

CBApply(*) {
    global CFG_CBOn, CFG_CBPath, gCBPaused, btnCbPause

    try OnClipboardChange(CBClipChange, CFG_CBOn ? 1 : 0)

    if CFG_CBOn {
        try {
            if !FileExist(CFG_CBPath)
                FileAppend("", CFG_CBPath, "UTF-8")
        }
    }

    if IsObject(btnCbPause)
        btnCbPause.Text := gCBPaused ? "继续记录" : "暂停记录"
}

CBQuiet(ms := 900) {                 ; 自己动剪贴板后的这段时间里别记录
    global gCBQuietUntil
    gCBQuietUntil := A_TickCount + ms
}

CBClipChange(dataType) {
    global CFG_CBOn, CFG_CBPath, CFG_CBMax, gCBPaused, gCBLast, gCBWarn
    global gCBQuietUntil, gClipBusy

    ; dataType：1=文本（含复制的文件名） 2=图片等非文本 0=空
    if (!CFG_CBOn || gCBPaused || dataType != 1)
        return
    if (gClipBusy || A_TickCount  0 && StrLen(line) > CFG_CBMax)
        line := SubStr(line, 1, CFG_CBMax) "…"

    try {
        FileAppend(line "`n", CFG_CBPath, "UTF-8")
        gCBWarn := false
    } catch {
        if (!gCBWarn) {                  ; 只提示一次，绝不弹模态框
            gCBWarn := true
            Flash("写入失败，记录文件可能被占用")
        }
    }
}

CB_Pause(*) {
    global gCBPaused, CFG_CBOn, btnCbPause

    if !CFG_CBOn {
        Flash("先勾选「记录剪贴板文字」")
        return
    }
    gCBPaused := !gCBPaused
    btnCbPause.Text := gCBPaused ? "继续记录" : "暂停记录"
    Flash(gCBPaused ? "记录已暂停" : "记录已恢复")
}

CB_Open(*) {
    global CFG_CBPath

    if !FileExist(CFG_CBPath) {
        Flash("文件还没生成，先勾选记录再复制一段文字")
        return
    }
    try
        Run(CFG_CBPath)
    catch
        try Run('notepad.exe "' CFG_CBPath '"')
}

CB_Clear(*) {
    global CFG_CBPath, gCBLast

    if !FileExist(CFG_CBPath) {
        Flash("文件还没生成")
        return
    }
    if MsgBox("确定清空所有记录？此操作不可恢复", "清空记录", 36) != "Yes"
        return

    try {
        f := FileOpen(CFG_CBPath, "w", "UTF-8")
        f.Close()
        gCBLast := ""
        Flash("记录已清空")
    } catch {
        Flash("清空失败，文件可能被别的程序占用")
    }
}

CB_Browse(*) {
    global CFG_CBPath, edCbPath

    sel := FileSelect("S", A_Desktop, "选择记录文件", "文本文件 (*.txt)")
    if (sel = "")
        return
    CFG_CBPath := sel
    edCbPath.Value := sel
    CBApply()
    SaveIni()
}

; 托盘菜单项的显示 / 隐藏
TrayCfg(*) {
    global cbTrayCtl, gTrayShow, TRAY_IDS

    Loop TRAY_IDS.Length
        gTrayShow[TRAY_IDS[A_Index]] := cbTrayCtl[A_Index].Value ? true : false

    BuildTray()
    SyncTray()
    SaveIni()
}

; ==================== 文件分类 ====================
UI_FSCfg(*) {
    global CFG_FSOn, CFG_FSWins, CFG_FSRecent
    global cbFSOn, cbFSWins, cbFSRecent

    CFG_FSOn := cbFSOn.Value ? true : false
    CFG_FSWins := cbFSWins.Value ? true : false
    CFG_FSRecent := cbFSRecent.Value ? true : false

    SyncFSUI()
    SaveIni()
}

SyncFSUI(*) {
    global cbFSOn, cbFSWins, cbFSRecent, hkFS
    global CFG_FSOn, CFG_FSWins, CFG_FSRecent, gFSHK

    if IsObject(cbFSOn)
        cbFSOn.Value := CFG_FSOn ? 1 : 0
    if IsObject(cbFSWins)
        cbFSWins.Value := CFG_FSWins ? 1 : 0
    if IsObject(cbFSRecent)
        cbFSRecent.Value := CFG_FSRecent ? 1 : 0
    if IsObject(hkFS)
        hkFS.Value := gFSHK

    SyncTray()
}

FSFn(*) {
    global CFG_FSOn
    CFG_FSOn := !CFG_FSOn
    SyncFSUI()
    SaveIni()
    Flash(CFG_FSOn ? "文件分类已开启" : "文件分类已关闭")
}

FSApply(*) {
    global gFSHK, gFSReg

    HotIf(HK_Ctx)
    if (gFSReg != "")
        try Hotkey(gFSReg, "Off")
    gFSReg := ""

    if (gFSHK != "") {
        try {
            Hotkey(gFSHK, FSShowMenu, "On")
            gFSReg := gFSHK
        } catch
            Flash("「" gFSHK "」注册不了，可能被别的程序占用")
    }
    HotIf()
}

FSPoll(*) {
    global hkFS, gFSHK

    static busy := false
    if busy
        return
    if !IsObject(hkFS)
        return

    f := DllCall("GetFocus", "ptr")
    if (f && f = hkFS.Hwnd)
        return
    if (hkFS.Value = gFSHK)
        return

    busy := true
    FSCommit()
    busy := false
}

FSCommit(*) {
    global hkFS, gFSHK, gHK, gCHK

    static busy := false
    if busy
        return
    busy := true

    v := Trim(hkFS.Value)
    ok := HK_Valid(v)
    if !ok
        Flash("「" v "」只按了修饰键，不是完整键位")

    if ok && v != "" {
        Loop 4 {
            i := A_Index
            if (gHK[i] != "" && StrLower(gHK[i]) = StrLower(v)) {
                Flash("热键 " v " 和功能热键重复")
                ok := false
            }
        }
        Loop 3 {
            i := A_Index
            if (gCHK[i] != "" && StrLower(gCHK[i]) = StrLower(v)) {
                Flash("热键 " v " 和复制粘贴热键重复")
                ok := false
            }
        }
    }

    if ok {
        gFSHK := v
        FSApply()
        SaveIni()
    }

    hkFS.Value := gFSHK
    busy := false
}

; 常用路径：读写脚本目录下的 常用路径.ini
FS_LoadPats(*) {
    ini := A_ScriptDir "\常用路径.ini"
    if !FileExist(ini)
        return ""
    try
        return IniRead(ini, "Favorites")
    return ""
}

FS_SavePats(*) {
    global edFSPaths

    ini := A_ScriptDir "\常用路径.ini"
    try IniDelete(ini, "Favorites")
    Loop Parse, edFSPaths.Value, "`n" {
        line := Trim(A_LoopField)
        if (line = "")
            continue
        eq := InStr(line, "=")
        if (eq > 0)
            IniWrite(Trim(SubStr(line, eq + 1)), ini, "Favorites", Trim(SubStr(line, 1, eq - 1)))
        else
            IniWrite(line, ini, "Favorites", line)
    }
    Flash("常用路径已保存")
}

FSExplorerPath() {
    cls := WinGetClass(h := WinExist("A"))
    if !(cls ~= "(Cabinet|Explore)WClass")
        return ""
    try {
        for w in ComObject("Shell.Application").Windows
            if (h = w.hWnd)
                return w.Document.Folder.Self.Path
    }
    return ""
}

; 弹目标菜单：先把选中项抓进内存，再列候选目标
FSShowMenu(*) {
    global CFG_FSOn, CFG_FSWins, CFG_FSRecent

    CBQuiet(1500)                    ; 抓选中项时的剪贴板来回不算记录
    global gFSTargets, gFSDir, gFSOldClip, gFSWin, uiWin

    if !CFG_FSOn
        return

    gFSWin := WinExist("A")
    gFSDir := FSExplorerPath()
    gFSOldClip := A_Clipboard          ; 原来的文字，用来给“包裹”起名

    clipSaved := ClipboardAll()
    A_Clipboard := ""
    Send("^c")
    got := ClipWait(0.35)
    sel := got ? A_Clipboard : ""
    A_Clipboard := clipSaved

    gFSTargets := []
    if (sel != "") {
        Loop Parse, sel, "`n", "`r" {
            p := A_LoopField
            if (p != "" && (FileExist(p) || DirExist(p)))
                gFSTargets.Push(p)
        }
    }

    cands := []
    if (gFSDir != "") {
        SplitPath(gFSDir, , &papa)
        SplitPath(papa, , &yaya)
        if (papa != "")
            cands.Push(papa)
        if (yaya != "")
            cands.Push(yaya)
    }

    if CFG_FSWins {
        try {
            for w in ComObject("Shell.Application").Windows {
                p := ""
                try p := w.Document.Folder.Self.Path
                if (p != "")
                    cands.Push(p)
            }
        }
    }

    if WinExist("ahk_class TTOTAL_CMD") {
        try {
            cs := ClipboardAll()
            A_Clipboard := ""
            SendMessage(1075, 2029, 0, , "ahk_class TTOTAL_CMD")
            Sleep(40)
            p1 := A_Clipboard
            if (p1 != "")
                cands.Push(p1)
            A_Clipboard := ""
            SendMessage(1075, 2030, 0, , "ahk_class TTOTAL_CMD")
            Sleep(40)
            p2 := A_Clipboard
            if (p2 != "")
                cands.Push(p2)
            A_Clipboard := cs
        }
    }

    ini := A_ScriptDir "\常用路径.ini"
    if FileExist(ini) {
        try {
            content := IniRead(ini, "Favorites")
            Loop Parse, content, "`n" {
                line := Trim(A_LoopField)
                if (line = "")
                    continue
                eq := InStr(line, "=")
                p := (eq > 0) ? Trim(SubStr(line, eq + 1)) : line
                if (p != "")
                    cands.Push(p)
            }
        }
    }

    if CFG_FSRecent {
        cnt := 0
        try {
            Loop Files, A_AppData "\Microsoft\Windows\Recent\*.lnk", "F" {
                t := ""
                try FileGetShortcut(A_LoopFilePath, &t)
                if (t != "" && DirExist(t)) {
                    cands.Push(t)
                    cnt += 1
                    if (cnt >= 5)
                        break
                }
            }
        }
    }

    ; 去重（不区分大小写）+ 去掉当前目录
    seen := Map()
    if (gFSDir != "")
        seen[StrLower(gFSDir)] := true
    targets := []
    for p in cands {
        k := StrLower(p)
        if seen.Has(k)
            continue
        seen[k] := true
        targets.Push(p)
    }

    m := Menu()
    m.Add("包裹到新文件夹", FSWrapFn())
    try m.SetIcon("包裹到新文件夹", "shell32.dll", 301)

    names := Map()
    for i, p in targets {
        nm := (StrLen(p) > 52) ? "…" SubStr(p, -50) : p
        if names.Has(StrLower(nm))
            nm := nm " (" i ")"
        names[StrLower(nm)] := true
        m.Add(nm, FSMoveFn(p))
        try m.SetIcon(nm, "shell32.dll", 5)
    }

    m.Add()
    m.Add("文件分类设置…", (*) => (uiWin.Show(), UI_Tab(7)))
    m.Show()
}

FSMoveFn(target) {
    return (*) => FSMove(target)
}

FSWrapFn() {
    return (*) => FSWrap()
}

FSMove(target) {
    global gFSTargets, gFSWin

    if (gFSWin)
        try WinActivate("ahk_id " gFSWin)

    if (gFSTargets.Length = 0) {          ; 没选中东西：把窗口跳过去
        FSNavigate(target)
        return
    }

    if !DirExist(target)
        try DirCreate(target)

    errs := 0
    for p in gFSTargets {
        try {
            if DirExist(p) {
                SplitPath(p, &nm)
                DirMove(p, target "\" nm, 0)
            } else
                FileMove(p, target "\", 0)
        } catch
            errs++
    }
    Flash(errs ? errs " 项没移成（可能同名已存在）" : "已移动 " gFSTargets.Length " 项")
}

; 包裹到新文件夹：文件夹名取复制前的剪贴板文字
FSWrap(*) {
    global gFSTargets, gFSDir, gFSOldClip, gFSWin

    name := Trim(gFSOldClip)
    if (name = "") {
        name := "新建文件夹"
    } else {
        name := SubStr(name, 1, 60)
        name := RegExReplace(name, "[\\/:*?`"<>|]", "")
        name := StrReplace(name, "`r", "")
        name := StrReplace(name, "`n", "")
        name := Trim(name)
        if (name = "")
            name := "新建文件夹"
    }

    dir := gFSDir
    if (dir = "")
        dir := A_Desktop
    if (gFSTargets.Length && (gFSDir = "")) {
        SplitPath(gFSTargets[1], , &d)
        dir := d
    }

    tgt := dir "\" name
    if DirExist(tgt)
        tgt := dir "\" name "_" FormatTime(A_Now, "HHmmss")

    try DirCreate(tgt)
    if (gFSWin)
        try WinActivate("ahk_id " gFSWin)

    errs := 0
    for p in gFSTargets {
        try {
            if DirExist(p) {
                SplitPath(p, &nm)
                DirMove(p, tgt "\" nm, 0)
            } else
                FileMove(p, tgt "\", 0)
        } catch
            errs++
    }
    Flash(errs ? "已建文件夹，但有 " errs " 项没移成" : "已包裹 " gFSTargets.Length " 项到 " name)
}

FSNavigate(path) {
    try {
        Send("!d")
        Sleep(90)
        addr := ControlGetFocus("A")
        ControlSetText(path, addr, "A")
        ControlSend("{Enter}", addr, "A")
    } catch
        Flash("当前窗口不是资源管理器，跳不过去")
}

; ==================== 键盘控鼠 ====================
UI_Mouse(*) {
    global cbMouse
    MouseOn(cbMouse.Value ? true : false)
}

UI_MouseCfg(*) {
    global CFG_MSpd, CFG_MInt, CFG_MBtn, CFG_MBlk
    global slMSpd, slMInt, txtMSpd, txtMInt, cbMBtn, cbMBlk
    global gMouseOn

    CFG_MSpd := slMSpd.Value
    CFG_MInt := slMInt.Value
    CFG_MBtn := cbMBtn.Value ? true : false
    CFG_MBlk := cbMBlk.Value ? true : false

    txtMSpd.Text := CFG_MSpd " px/次"
    txtMInt.Text := CFG_MInt " ms"

    if gMouseOn
        SetTimer(MoveMouseByKeys, CFG_MInt)          ; 间隔改了要重挂定时器

    SyncMouseUI()
    SaveIni()
}

MouseOn(on) {
    global gMouseOn, CFG_MInt

    gMouseOn := on ? true : false
    if gMouseOn
        SetTimer(MoveMouseByKeys, CFG_MInt)
    else
        SetTimer(MoveMouseByKeys, 0)

    SyncMouseUI()
    SaveIni()
    Flash(gMouseOn ? "键盘控鼠已开启：方向键移鼠标" : "键盘控鼠已关闭")
}

SyncMouseUI(*) {
    global cbMouse, cbMBtn, cbMBlk, gMouseOn, CFG_MBtn, CFG_MBlk

    if IsObject(cbMouse)
        cbMouse.Value := gMouseOn ? 1 : 0
    if IsObject(cbMBtn)
        cbMBtn.Value := CFG_MBtn ? 1 : 0
    if IsObject(cbMBlk)
        cbMBlk.Value := CFG_MBlk ? 1 : 0
}

; 跟手循环：按住方向键就按固定步长挪鼠标，支持斜向
MoveMouseByKeys() {
    global gMouseOn, gPaused, gNoHK, CFG_MSpd

    if (!gMouseOn || gPaused || gNoHK)
        return

    dx := 0
    dy := 0
    if GetKeyState("Up", "P")
        dy -= CFG_MSpd
    if GetKeyState("Down", "P")
        dy += CFG_MSpd
    if GetKeyState("Left", "P")
        dx -= CFG_MSpd
    if GetKeyState("Right", "P")
        dx += CFG_MSpd

    if (dx != 0 || dy != 0)
        MouseMove(dx, dy, 0, "R")
}

MouseSpeed(step) {
    global CFG_MSpd, slMSpd, txtMSpd

    CFG_MSpd := Max(1, Min(30, CFG_MSpd + step))
    if IsObject(slMSpd)
        slMSpd.Value := CFG_MSpd
    if IsObject(txtMSpd)
        txtMSpd.Text := CFG_MSpd " px/次"
    Flash("移动速度 " CFG_MSpd)
}

; 暂停 或 禁用热键 任一成立，就挂起热键
SyncHotkeys() {
    global gPaused, gNoHK

    if (gPaused || gNoHK)
        Suspend(true)
    else
        Suspend(false)
}

UI_Show(*) {
    global cbShow
    SetCross(cbShow.Value ? true : false)
}

AddPg(arr, ctrl) {
    arr.Push(ctrl)
    return ctrl
}

Hint(ctrl) {
    ctrl.SetFont("s9 c9AA0A6", "Microsoft YaHei")
    return ctrl
}

; 切页：只显示当前页的控件，顶部标签高亮
UI_Tab(n) {
    global pgA, pgB, pgC, pgE, pgF, pgG, pgH, pgI, pgJ, pgK, tabBtns, gTab

    gTab := n
    for c in pgA
        c.Visible := (n = 1)
    for c in pgB
        c.Visible := (n = 2)
    for c in pgC
        c.Visible := (n = 3)
    for c in pgE
        c.Visible := (n = 4)
    for c in pgF
        c.Visible := (n = 5)
    for c in pgG
        c.Visible := (n = 6)
    for c in pgH
        c.Visible := (n = 7)
    for c in pgI
        c.Visible := (n = 8)
    for c in pgJ
        c.Visible := (n = 9)
    for c in pgK
        c.Visible := (n = 10)
    ApplyRows()

    Loop tabBtns.Length {
        b := tabBtns[A_Index]
        if (A_Index = n) {
            b.Opt("Background1F2329")
            b.SetFont("cFFFFFF", "Microsoft YaHei")
        } else {
            b.Opt("BackgroundF2F3F5")
            b.SetFont("c5F6368", "Microsoft YaHei")
        }
        b.Redraw()
    }
}

UI_Change(*) {
    ApplyFromUI(false)
}

UI_Pick(*) {
    global edColor, uiWin
    cur := Trim(edColor.Value)
    if (SubStr(cur, 1, 1) = "#")
        cur := SubStr(cur, 2)
    hex := PickColor(uiWin.Hwnd, cur)
    if (hex != "") {
        edColor.Value := hex
        ApplyFromUI(false)
    }
}

; 调系统拾色器（comdlg32\ChooseColorW），返回 "RRGGBB"，取消返回空
PickColor(ownerHwnd, curHex) {
    static cust := 0

    if !IsObject(cust) {
        cust := Buffer(64, 0)
        presets := ["FF3B30", "00E676", "00E5FF", "FFD400", "FFFFFF", "FF9800"
                  , "B388FF", "000000", "808080", "C0C0C0", "1E90FF", "32CD32"
                  , "FF69B4", "8B4513", "4B0082", "00CED1"]
        Loop 16
            NumPut("UInt", ColorRef(presets[A_Index]), cust, (A_Index - 1) * 4)
    }

    psize := (A_PtrSize = 8) ? 72 : 36
    cc := Buffer(psize, 0)
    NumPut("UInt", psize, cc, 0)
    NumPut("Ptr", ownerHwnd, cc, (A_PtrSize = 8) ? 8 : 4)
    NumPut("Ptr", 0, cc, (A_PtrSize = 8) ? 16 : 8)          ; hInstance
    NumPut("UInt", IsHex(curHex) ? ColorRef(curHex) : 0, cc, (A_PtrSize = 8) ? 24 : 12)
    NumPut("Ptr", cust.Ptr, cc, (A_PtrSize = 8) ? 32 : 16)  ; lpCustColors
    NumPut("UInt", 0x3, cc, (A_PtrSize = 8) ? 40 : 20)      ; CC_RGBINIT | CC_FULLOPEN

    if !DllCall("comdlg32\ChooseColorW", "ptr", cc, "Int")
        return ""

    rgb := NumGet(cc, (A_PtrSize = 8) ? 24 : 12, "UInt")
    return Format("{:02X}{:02X}{:02X}", rgb & 0xFF, (rgb >> 8) & 0xFF, (rgb >> 16) & 0xFF)
}

UI_Band(*) {
    global cbBand, gSpotOn, gSpotMode

    if (cbBand.Value)
        SpotShow("band")
    else if (gSpotOn && gSpotMode = "band")
        SpotHide()
}

UI_Spot(*) {
    global cbSpot, gSpotOn, gSpotMode

    if (cbSpot.Value)
        SpotShow("circle")
    else if (gSpotOn && gSpotMode = "circle")
        SpotHide()
}

UI_SpotCfg(*) {
    global CFG_BANDH, CFG_RADIUS, CFG_DIM, slBand, slRad, slDim, txtBand, txtRad, txtDim
    global gSpotOn, gSpotHwnd, gSpotDirty

    CFG_BANDH := slBand.Value
    CFG_RADIUS := slRad.Value
    CFG_DIM := slDim.Value

    txtBand.Text := CFG_BANDH " px"
    txtRad.Text := CFG_RADIUS " px"
    txtDim.Text := CFG_DIM

    if (gSpotOn && gSpotHwnd) {
        WinSetTransparent(CFG_DIM, "ahk_id " gSpotHwnd)
        gSpotDirty := true
        SpotUpdate()
    }
}

UI_Hov(*) {
    global cbHov, gHovOn, gPaused

    if (cbHov.Value)
        HovShow()
    else if gHovOn
        HovHide()
}

UI_HovCfg(*) {
    global CFG_HOVCOL, CFG_HOVW, CFG_HOVDIM, CFG_HOVDLY
    global edHov, swHov, slHovW, slHovDim, slHovDly, txtHovW, txtHovDim, txtHovDly
    global gHovOn, gHovMask, gHovEdge, gHovStrokeGui, gHovPos

    hex := Trim(edHov.Value)
    if (SubStr(hex, 1, 1) = "#")
        hex := SubStr(hex, 2)
    if IsHex(hex)
        CFG_HOVCOL := hex

    CFG_HOVW := Max(1, slHovW.Value)
    CFG_HOVDIM := slHovDim.Value
    CFG_HOVDLY := slHovDly.Value

    txtHovW.Text := CFG_HOVW " px"
    txtHovDim.Text := CFG_HOVDIM
    txtHovDly.Text := CFG_HOVDLY " ms"

    if IsObject(swHov) {
        swHov.Opt("Background" CFG_HOVCOL)
        swHov.Redraw()
    }

    if (gHovOn && IsObject(gHovStrokeGui)) {
        gHovStrokeGui.BackColor := CFG_HOVCOL
        WinSetTransparent(CFG_HOVDIM, "ahk_id " gHovMask)
        gHovPos := [0, 0, 0, 0]          ; 强制重算，粗细/颜色改了要立刻重画
        HovUpdate()
        if (gHovEdge) {                  ; 几何没变时也要重刷底色
            DllCall("InvalidateRect", "ptr", gHovEdge, "ptr", 0, "int", 1)
            DllCall("UpdateWindow", "ptr", gHovEdge)
        }
    }
}

UI_PickHov(*) {
    global edHov, swHov, uiWin

    cur := Trim(edHov.Value)
    if (SubStr(cur, 1, 1) = "#")
        cur := SubStr(cur, 2)
    hex := PickColor(uiWin.Hwnd, cur)
    if (hex != "") {
        edHov.Value := hex
        UI_HovCfg()
    }
}

UI_Reset(*) {
    global CFG_COLOR, CFG_WIDTH, CFG_STYLE, CFG_CAP, CFG_GAP, CFG_DASH_ON, CFG_DASH_OFF
    global edColor, slWidth, rSolid, rDash, rRound, rFlat, slGap, slDon, slDoff
    global CFG_BANDH, CFG_RADIUS, CFG_DIM, slBand, slRad, slDim, txtBand, txtRad, txtDim
    global txtDon, txtDoff
    global CFG_HOVCOL, CFG_HOVW, CFG_HOVDIM, CFG_HOVDLY
    global edHov, swHov, slHovW, slHovDim, slHovDly, txtHovW, txtHovDim, txtHovDly

    CFG_COLOR := "FF3B30", CFG_WIDTH := 2, CFG_STYLE := "solid"
    CFG_CAP := "round", CFG_GAP := 10, CFG_DASH_ON := 8, CFG_DASH_OFF := 6
    CFG_BANDH := 80, CFG_RADIUS := 150, CFG_DIM := 180
    CFG_HOVCOL := "119F21", CFG_HOVW := 5, CFG_HOVDIM := 160, CFG_HOVDLY := 300

    edColor.Value := CFG_COLOR
    slWidth.Value := CFG_WIDTH
    rSolid.Value := 1
    rDash.Value := 0
    rRound.Value := 1
    rFlat.Value := 0
    slGap.Value := CFG_GAP
    slDon.Value := CFG_DASH_ON
    slDoff.Value := CFG_DASH_OFF
    txtDon.Text := CFG_DASH_ON " px"
    txtDoff.Text := CFG_DASH_OFF " px"
    slBand.Value := CFG_BANDH
    slRad.Value := CFG_RADIUS
    slDim.Value := CFG_DIM
    txtBand.Text := CFG_BANDH " px"
    txtRad.Text := CFG_RADIUS " px"
    txtDim.Text := CFG_DIM

    edHov.Value := CFG_HOVCOL
    slHovW.Value := CFG_HOVW
    slHovDim.Value := CFG_HOVDIM
    slHovDly.Value := CFG_HOVDLY
    txtHovW.Text := CFG_HOVW " px"
    txtHovDim.Text := CFG_HOVDIM
    txtHovDly.Text := CFG_HOVDLY " ms"
    if IsObject(swHov) {
        swHov.Opt("Background" CFG_HOVCOL)
        swHov.Redraw()
    }

    ApplyFromUI(true)
    Flash("已恢复默认")
}

; ==================== 从界面读配置并生效 ====================
ApplyFromUI(save) {
    global CFG_COLOR, CFG_WIDTH, CFG_STYLE, CFG_CAP, CFG_GAP, CFG_DASH_ON, CFG_DASH_OFF
    global edColor, swatch, slWidth, txtWidth, rSolid, rDash, rRound, rFlat, slGap, txtGap
    global slDon, slDoff, txtDon, txtDoff
    global gOn, gSurfHW, gSurfHH, gSurfVW, gSurfVH, hkCross, mapSrcCtl

    hex := Trim(edColor.Value)
    if (SubStr(hex, 1, 1) = "#")
        hex := SubStr(hex, 2)
    if IsHex(hex)
        CFG_COLOR := hex
    ; 输入到一半不是合法 6 位时，保持上一个颜色，不打断用户打字

    CFG_WIDTH := Max(1, slWidth.Value)
    CFG_STYLE := (rDash.Value) ? "dash" : "solid"
    CFG_CAP := (rFlat.Value) ? "flat" : "round"
    CFG_GAP := slGap.Value
    CFG_DASH_ON := slDon.Value
    CFG_DASH_OFF := slDoff.Value

    txtWidth.Text := CFG_WIDTH " px"
    txtGap.Text := CFG_GAP " px"
    txtDon.Text := CFG_DASH_ON " px"
    txtDoff.Text := CFG_DASH_OFF " px"

    if IsObject(swatch) {                 ; 色块跟着当前颜色变
        swatch.Opt("Background" CFG_COLOR)
        swatch.Redraw()
    }

    on := (CFG_STYLE = "dash")
    slDon.Enabled := on
    slDoff.Enabled := on

    ApplyPen()

    if (gOn) {
        gSurfHW := 0, gSurfVW := 0        ; 线宽可能变了，强制重建画布
        Render()
    }

    if save {
        if IsObject(hkCross)          ; 顺手把各页热键框里刚录的键位落盘
            HK_Commit()
        if IsObject(mapSrcCtl)
            MapCommit()
        CBCommit()
        SaveIni()
    }
}

; ==================== ini ====================
SaveIni() {
    global iniPath, CFG_COLOR, CFG_WIDTH, CFG_STYLE, CFG_CAP, CFG_GAP, CFG_DASH_ON, CFG_DASH_OFF
    global CFG_BANDH, CFG_RADIUS, CFG_DIM
    global CFG_HOVCOL, CFG_HOVW, CFG_HOVDIM, CFG_HOVDLY, gNoHK, gHK, gMap, MAP_MAX
    global gMouseOn, CFG_MSpd, CFG_MInt, CFG_MBtn, CFG_MBlk
    global CFG_CDrag, CFG_CClick, CFG_CWheel, CFG_CSnd, gCHK
    global CFG_FSOn, CFG_FSWins, CFG_FSRecent, gFSHK, gTrayShow, TRAY_IDS
    global CFG_QPathOn, gQHK
    global CFG_CBOn, CFG_CBPath, CFG_CBMax

    try {
        IniWrite(CFG_COLOR, iniPath, "cfg", "color")
        IniWrite(CFG_WIDTH, iniPath, "cfg", "width")
        IniWrite(CFG_STYLE, iniPath, "cfg", "style")
        IniWrite(CFG_CAP, iniPath, "cfg", "cap")
        IniWrite(CFG_GAP, iniPath, "cfg", "gap")
        IniWrite(CFG_DASH_ON, iniPath, "cfg", "dash_on")
        IniWrite(CFG_DASH_OFF, iniPath, "cfg", "dash_off")
        IniWrite(CFG_BANDH, iniPath, "cfg", "band_h")
        IniWrite(CFG_RADIUS, iniPath, "cfg", "radius")
        IniWrite(CFG_DIM, iniPath, "cfg", "dim")
        IniWrite(CFG_HOVCOL, iniPath, "cfg", "hov_col")
        IniWrite(CFG_HOVW, iniPath, "cfg", "hov_w")
        IniWrite(CFG_HOVDIM, iniPath, "cfg", "hov_dim")
        IniWrite(CFG_HOVDLY, iniPath, "cfg", "hov_dly")
        IniWrite(gNoHK ? 1 : 0, iniPath, "cfg", "no_hk")
        IniWrite((gHK[1] = "") ? "-" : gHK[1], iniPath, "cfg", "hk_cross")
        IniWrite((gHK[2] = "") ? "-" : gHK[2], iniPath, "cfg", "hk_band")
        IniWrite((gHK[3] = "") ? "-" : gHK[3], iniPath, "cfg", "hk_spot")
        IniWrite((gHK[4] = "") ? "-" : gHK[4], iniPath, "cfg", "hk_hov")
        IniWrite(gMap.Length, iniPath, "cfg", "mcount")
        Loop gMap.Length {
            m := gMap[A_Index]
            IniWrite((m.src = "") ? "-" : m.src, iniPath, "cfg", "m" A_Index "s")
            IniWrite((m.dst = "") ? "-" : m.dst, iniPath, "cfg", "m" A_Index "d")
            IniWrite(m.on, iniPath, "cfg", "m" A_Index "o")
        }
        IniWrite(gMouseOn ? 1 : 0, iniPath, "cfg", "ms_on")
        IniWrite(CFG_MSpd, iniPath, "cfg", "ms_spd")
        IniWrite(CFG_MInt, iniPath, "cfg", "ms_int")
        IniWrite(CFG_MBtn ? 1 : 0, iniPath, "cfg", "ms_btn")
        IniWrite(CFG_MBlk ? 1 : 0, iniPath, "cfg", "ms_blk")
        IniWrite(CFG_CDrag ? 1 : 0, iniPath, "cfg", "clip_drag")
        IniWrite(CFG_CClick ? 1 : 0, iniPath, "cfg", "clip_click")
        IniWrite(CFG_CWheel ? 1 : 0, iniPath, "cfg", "clip_wheel")
        IniWrite(CFG_CSnd ? 1 : 0, iniPath, "cfg", "clip_snd")
        IniWrite((gCHK[1] = "") ? "-" : gCHK[1], iniPath, "cfg", "chk_drag")
        IniWrite((gCHK[2] = "") ? "-" : gCHK[2], iniPath, "cfg", "chk_click")
        IniWrite((gCHK[3] = "") ? "-" : gCHK[3], iniPath, "cfg", "chk_wheel")
        IniWrite(CFG_FSOn ? 1 : 0, iniPath, "cfg", "fs_on")
        IniWrite((gFSHK = "") ? "-" : gFSHK, iniPath, "cfg", "fs_hk")
        IniWrite(CFG_FSWins ? 1 : 0, iniPath, "cfg", "fs_wins")
        IniWrite(CFG_FSRecent ? 1 : 0, iniPath, "cfg", "fs_recent")
        tmask := ""
        for id in TRAY_IDS
            tmask .= gTrayShow[id] ? "1" : "0"
        IniWrite(tmask, iniPath, "cfg", "tray_mask")
        IniWrite(CFG_QPathOn ? 1 : 0, iniPath, "cfg", "q_path_on")
        IniWrite((gQHK[1] = "") ? "-" : gQHK[1], iniPath, "cfg", "q_hk_path")
        IniWrite(CFG_CBOn ? 1 : 0, iniPath, "cfg", "cb_on")
        IniWrite(CFG_CBPath, iniPath, "cfg", "cb_path")
        IniWrite(CFG_CBMax, iniPath, "cfg", "cb_max")
    }
}

LoadIni() {
    global iniPath, CFG_COLOR, CFG_WIDTH, CFG_STYLE, CFG_CAP, CFG_GAP, CFG_DASH_ON, CFG_DASH_OFF
    global CFG_BANDH, CFG_RADIUS, CFG_DIM
    global CFG_HOVCOL, CFG_HOVW, CFG_HOVDIM, CFG_HOVDLY, gNoHK, gHK, gMap, MAP_MAX
    global gMouseOn, CFG_MSpd, CFG_MInt, CFG_MBtn, CFG_MBlk
    global CFG_CDrag, CFG_CClick, CFG_CWheel, CFG_CSnd, gCHK
    global CFG_FSOn, CFG_FSWins, CFG_FSRecent, gFSHK, gTrayShow, TRAY_IDS
    global CFG_QPathOn, gQHK
    global CFG_CBOn, CFG_CBPath, CFG_CBMax

    if !FileExist(iniPath)
        return

    hex := IniRead(iniPath, "cfg", "color", CFG_COLOR)
    if IsHex(hex)
        CFG_COLOR := hex

    CFG_WIDTH := Integer(IniRead(iniPath, "cfg", "width", CFG_WIDTH))
    CFG_STYLE := IniRead(iniPath, "cfg", "style", CFG_STYLE)
    CFG_CAP := IniRead(iniPath, "cfg", "cap", CFG_CAP)
    CFG_GAP := Integer(IniRead(iniPath, "cfg", "gap", CFG_GAP))
    CFG_DASH_ON := Integer(IniRead(iniPath, "cfg", "dash_on", CFG_DASH_ON))
    CFG_DASH_OFF := Integer(IniRead(iniPath, "cfg", "dash_off", CFG_DASH_OFF))
    CFG_BANDH := Integer(IniRead(iniPath, "cfg", "band_h", CFG_BANDH))
    CFG_RADIUS := Integer(IniRead(iniPath, "cfg", "radius", CFG_RADIUS))
    CFG_DIM := Integer(IniRead(iniPath, "cfg", "dim", CFG_DIM))

    hovCol := IniRead(iniPath, "cfg", "hov_col", CFG_HOVCOL)
    if IsHex(hovCol)
        CFG_HOVCOL := hovCol
    CFG_HOVW := Integer(IniRead(iniPath, "cfg", "hov_w", CFG_HOVW))
    CFG_HOVDIM := Integer(IniRead(iniPath, "cfg", "hov_dim", CFG_HOVDIM))
    CFG_HOVDLY := Integer(IniRead(iniPath, "cfg", "hov_dly", CFG_HOVDLY))
    gNoHK := Integer(IniRead(iniPath, "cfg", "no_hk", 0)) ? true : false
    hkVer := Integer(IniRead(iniPath, "cfg", "hk_ver", 0))

    k1 := IniRead(iniPath, "cfg", "hk_cross", gHK[1])
    k2 := IniRead(iniPath, "cfg", "hk_band",  gHK[2])
    k3 := IniRead(iniPath, "cfg", "hk_spot",  gHK[3])
    k4 := IniRead(iniPath, "cfg", "hk_hov",   gHK[4])
    gHK[1] := (Trim(k1) = "-") ? "" : Trim(k1)
    gHK[2] := (Trim(k2) = "-") ? "" : Trim(k2)
    gHK[3] := (Trim(k3) = "-") ? "" : Trim(k3)
    gHK[4] := (Trim(k4) = "-") ? "" : Trim(k4)

    ; 老配置里的 F1~F4 默认热键：升级后一次性清空，改成“需要时自己设”
    if (hkVer  MAP_MAX)
        cnt := MAP_MAX
    gMap := []
    Loop cnt
        gMap.Push({src: "", dst: "", on: 0})

    Loop cnt {
        m := gMap[A_Index]
        a := IniRead(iniPath, "cfg", "m" A_Index "s", "-")
        b := IniRead(iniPath, "cfg", "m" A_Index "d", "-")
        m.src := (Trim(a) = "-") ? "" : Trim(a)
        m.dst := (Trim(b) = "-") ? "" : Trim(b)
        m.on  := Integer(IniRead(iniPath, "cfg", "m" A_Index "o", 0)) ? 1 : 0
    }

    gMouseOn := Integer(IniRead(iniPath, "cfg", "ms_on", 0)) ? true : false
    CFG_MSpd := Integer(IniRead(iniPath, "cfg", "ms_spd", CFG_MSpd))
    CFG_MInt := Integer(IniRead(iniPath, "cfg", "ms_int", CFG_MInt))
    CFG_MBtn := Integer(IniRead(iniPath, "cfg", "ms_btn", 1)) ? true : false
    CFG_MBlk := Integer(IniRead(iniPath, "cfg", "ms_blk", 1)) ? true : false

    CFG_CDrag := Integer(IniRead(iniPath, "cfg", "clip_drag", 0)) ? true : false
    CFG_CClick := Integer(IniRead(iniPath, "cfg", "clip_click", 0)) ? true : false
    CFG_CWheel := Integer(IniRead(iniPath, "cfg", "clip_wheel", 0)) ? true : false
    CFG_CSnd := Integer(IniRead(iniPath, "cfg", "clip_snd", 0)) ? true : false

    c1 := IniRead(iniPath, "cfg", "chk_drag", "-")
    c2 := IniRead(iniPath, "cfg", "chk_click", "-")
    c3 := IniRead(iniPath, "cfg", "chk_wheel", "-")
    gCHK[1] := (Trim(c1) = "-") ? "" : Trim(c1)
    gCHK[2] := (Trim(c2) = "-") ? "" : Trim(c2)
    gCHK[3] := (Trim(c3) = "-") ? "" : Trim(c3)

    CFG_FSOn := Integer(IniRead(iniPath, "cfg", "fs_on", 0)) ? true : false
    CFG_FSWins := Integer(IniRead(iniPath, "cfg", "fs_wins", 1)) ? true : false
    CFG_FSRecent := Integer(IniRead(iniPath, "cfg", "fs_recent", 1)) ? true : false
    fhk := IniRead(iniPath, "cfg", "fs_hk", "-")
    gFSHK := (Trim(fhk) = "-") ? "" : Trim(fhk)

    CFG_QPathOn := Integer(IniRead(iniPath, "cfg", "q_path_on", 0)) ? true : false
    q1 := IniRead(iniPath, "cfg", "q_hk_path", "-")
    gQHK[1] := (Trim(q1) = "-") ? "" : Trim(q1)

    CFG_CBOn := Integer(IniRead(iniPath, "cfg", "cb_on", 0)) ? true : false
    CFG_CBPath := IniRead(iniPath, "cfg", "cb_path", CFG_CBPath)
    CFG_CBMax := Integer(IniRead(iniPath, "cfg", "cb_max", CFG_CBMax))

    tmask := Trim(IniRead(iniPath, "cfg", "tray_mask", "111111111"))
    Loop TRAY_IDS.Length {
        i := A_Index
        gTrayShow[TRAY_IDS[i]] := (i  ToolTip(), -1500)
}

; ==================== 托盘 ====================
MENU_CROSS := "十字辅助线"
MENU_BAND  := "长条聚焦阅读"
MENU_SPOT  := "圆形聚光灯"
MENU_HOV   := "悬停激活高亮"
MENU_PAUSE := "暂停脚本（单击托盘切换）"
MENU_FS    := "文件分类"

A_IconTip := "十字辅助线 · 右键看菜单，单击暂停/恢复"

BuildTray() {
    global MENU_CROSS, MENU_BAND, MENU_SPOT, MENU_HOV, MENU_PAUSE, MENU_FS
    global gClipMenu, gTrayShow

    ; 菜单名带上当前热键，改热键后重建一次
    MENU_CROSS := "十字辅助线" HKTag(1)
    MENU_BAND  := "长条聚焦阅读" HKTag(2)
    MENU_SPOT  := "圆形聚光灯" HKTag(3)
    MENU_HOV   := "悬停激活高亮" HKTag(4)

    tr := A_TrayMenu
    tr.Delete()
    gClipMenu := ""

    anyFn := gTrayShow["cross"] || gTrayShow["band"] || gTrayShow["spot"] || gTrayShow["hov"]
    if anyFn {
        if gTrayShow["cross"]
            tr.Add(MENU_CROSS, Toggle)
        if gTrayShow["band"]
            tr.Add(MENU_BAND, (*) => SpotToggle("band"))
        if gTrayShow["spot"]
            tr.Add(MENU_SPOT, (*) => SpotToggle("circle"))
        if gTrayShow["hov"]
            tr.Add(MENU_HOV, HovToggle)
        tr.Add()
    }

    tr.Add(MENU_PAUSE, TogglePause)        ; 暂停项始终显示

    if gTrayShow["clip"] {
        gClipMenu := Menu()
        gClipMenu.Add("拖动复制", ClipFn("drag"))
        gClipMenu.Add("点击粘贴", ClipFn("click"))
        gClipMenu.Add("滚轮复制粘贴", ClipFn("wheel"))
        gClipMenu.Add()
        gClipMenu.Add("提示音", ClipSndFn)
        tr.Add("复制粘贴", gClipMenu)
    }

    if gTrayShow["fs"]
        tr.Add(MENU_FS, FSFn)

    if gTrayShow["panel"]
        tr.Add("设置面板…", (*) => uiWin.Show())

    if (gTrayShow["reload"] || gTrayShow["exit"]) {
        tr.Add()
        if gTrayShow["reload"]
            tr.Add("重新加载", (*) => Reload())
        if gTrayShow["exit"]
            tr.Add("退出", (*) => ExitApp())
    }

    tr.Default := MENU_PAUSE
    tr.ClickCount := 1          ; 单击托盘图标 = 暂停/恢复；右键才弹出菜单
}

SetChk(name, on) {
    try {
        if on
            A_TrayMenu.Check(name)
        else
            A_TrayMenu.Uncheck(name)
    }
}

; 菜单勾选 + 托盘图标 + 气泡提示，全部按当前真实状态刷新
SyncTray(*) {
    global gOn, gSpotOn, gSpotMode, gHovOn, gPaused, gIcoOn, gIcoOff
    global MENU_CROSS, MENU_BAND, MENU_SPOT, MENU_HOV, MENU_PAUSE
    global gClipMenu, CFG_CDrag, CFG_CClick, CFG_CWheel, CFG_CSnd, CFG_FSOn
    global MENU_FS

    SetChk(MENU_CROSS, gOn)
    SetChk(MENU_HOV, gHovOn)
    SetChk(MENU_BAND, gSpotOn && (gSpotMode = "band"))
    SetChk(MENU_SPOT, gSpotOn && (gSpotMode = "circle"))
    SetChk(MENU_PAUSE, gPaused)
    SetChk(MENU_FS, CFG_FSOn)

    if IsObject(gClipMenu) {
        ClipChk(gClipMenu, "拖动复制", CFG_CDrag)
        ClipChk(gClipMenu, "点击粘贴", CFG_CClick)
        ClipChk(gClipMenu, "滚轮复制粘贴", CFG_CWheel)
        ClipChk(gClipMenu, "提示音", CFG_CSnd)
    }

    ; 图标即状态：深底白十字 = 运行中，琥珀双竖杠 = 已暂停
    SetTrayIcon(gPaused ? "off" : "on")
}

; 暂停 / 恢复：关掉所有覆盖层、挂起热键，恢复时还原到暂停前的状态
TogglePause(*) {
    global gPaused, gOn, gSpotOn, gSpotMode, gSavedOn, gSavedSpot, gSavedHov, gHovOn

    if gPaused {
        gPaused := false
        SyncHotkeys()
        if gSavedOn
            SetCross(true)
        if (gSavedSpot != "")
            SpotShow(gSavedSpot)
        if gSavedHov
            HovShow()
        SyncTray()
        Flash("已恢复运行")
        return
    }

    gSavedOn := gOn
    gSavedSpot := gSpotOn ? gSpotMode : ""
    gSavedHov := gHovOn
    gPaused := true
    if gHovOn
        HovHide()
    if gSpotOn
        SpotHide()
    if gOn
        SetCross(false)
    SetTimer(SpotUpdate, 0)
    SyncHotkeys()
    SyncTray()
    Flash("已暂停，热键全部失效")
}

; 十六进制 → 二进制文件（内嵌图标写盘用）
HexToFile(hex, path) {
    n := StrLen(hex) // 2
    buf := Buffer(n, 0)
    i := 0
    while (i  3) {
        Send("^c")
        if ClipWait(0.4) {
            ClipTip("&#9989; 已复制")
            ClipBeep("copy")
        } else
            ClipTip("&#10060; 复制失败")
    }

    if (CFG_CClick && dist  (SpotHide(), HovHide(), HideCross(), SaveIni()))

---

[查看原文](https://www.52pojie.cn/thread-2141781-1-1.html)
