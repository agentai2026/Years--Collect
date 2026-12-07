---
title: "Cheat Engine 高亮 +AI修改"
published: 2026-12-06
description: "原帖地址:https://www.52pojie.cn/thread-2077472-1-1.html 在这里下载了使用起来很不方便,于是乎想到了AI 把自己的想法加了进去,这样用起来就舒服很多了 复制到CE目录autorun里, 不要跟原版的那个highlight.lua同时存 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "321573"
sourceLink: "https://www.52pojie.cn/thread-2141379-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141379-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

原帖地址:https://www.52pojie.cn/thread-2077472-1-1.html

在这里下载了使用起来很不方便,于是乎想到了AI 把自己的想法加了进去,这样用起来就舒服很多了

复制到CE目录autorun里, 不要跟原版的那个highlight.lua同时存在,不然会出错,目录不要有中文,也会出错!

使用方法跟原版的一样, 在反汇编区域右键>寄存器高亮> 自动高亮选中行   然后就可以在选中的那行代码来回切了  鼠标左键 是在mov esi,eax  ESI 和EAX来回切   ctrl+鼠标左键则是选中 mov rax,[rsp+08]     把[]里视为一个整体高亮. 寄存器颜色自己摸索!

插件是在原作者的代码里直接丢给AI让 AI按照我的想法去改的.

插件是在原作者的代码里直接丢给AI让 AI按照我的想法去改的.

插件是在原作者的代码里直接丢给AI让 AI按照我的想法去改的.

![](https://static.52pojie.cn/static/image/common/none.gif)

**1.png** *(26.18 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTIzNXxhYWZiNDkzNXwxNzk2NjI4NTM0fDB8MjE0MTM3OQ%3D%3D&nothumb=yes)

2026-12-6 16:53 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**2.png** *(19.23 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTIzNnwwNjk2ZThhOXwxNzk2NjI4NTM0fDB8MjE0MTM3OQ%3D%3D&nothumb=yes)

2026-12-6 16:53 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**3.png** *(37.97 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTIzN3xhNjNkMDJlZXwxNzk2NjI4NTM0fDB8MjE0MTM3OQ%3D%3D&nothumb=yes)

2026-12-6 16:53 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**4.png** *(16.64 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTIzOHwxODIyN2I3NXwxNzk2NjI4NTM0fDB8MjE0MTM3OQ%3D%3D&nothumb=yes)

2026-12-6 16:53 上传

[Lua] *纯文本查看* *复制代码*
============================================================
--  highlight_click.lua  v18
--  选中行自动高亮 + 修饰键扩展（x64dbg / OD 风格）
--
--  两档交互（都只看“当前选中行”的操作数，且焦点必须在反汇编窗口）：
--    · 普通单击            → 在该行的“高亮单位”之间轮换（再点一次切下一个，到头回第一个）
--                            单位顺序：先方括号内寄存器，再其余寄存器
--                            lea rbx,[r8+r12] → r8 → r12 → rbx → 回到 r8
--    · Ctrl + 单击         → 把方括号里的内容当成一个整块高亮（r8+r12、rdx+18，Ctrl+Alt 同效）
--  右键菜单：手动指定寄存器 / 清除全部 / 自动高亮开关 / 高亮配色 / 按寄存器配色
--  开关默认：首次载入时“自动高亮选中行”和“寄存器配色”都是【关】，
--           寄存器保持 CE 自带配色，需要你到菜单里手动打开（菜单标题和勾选状态实时反映开关）
--  默认配色：寄存器默认 = CE 自带那套（统一红字 FF0000、不加底色），
--           “恢复所有默认色 / 恢复默认寄存器配色”都回到这个状态；
--           想区分各寄存器可点“恢复彩色配色（区分各寄存器）”
--  配色说明：所有颜色都用系统自带取色器（createColorDialog）选，不用手输十六进制；
--           每个寄存器族（RAX…R15）用一个菜单项同时设“底色 + 字色”（连开两个取色器，
--           第一项取消 = 不加底色、只留字色）；
--           另有“寄存器配色”总开关，关掉即回到 CE 默认色（配置不会丢），开时自动沿用上次配色
--  配置写入 \highlight_click.cfg（开关状态 + 高亮色 + 16 个寄存器配色）
--
--  实现要点：全程不取屏幕像素、不做字符坐标计算；只读 SelectedAddress 和
--  isKeyPressed 两个廉价属性，渲染时在参数串上做文本匹配。
-- ============================================================
local str_format = string.format
local str_gsub   = string.gsub
local str_lower  = string.lower
local str_upper  = string.upper
local str_find   = string.find
local str_sub    = string.sub
local os_date    = os.date
local pcall, type, tonumber, ipairs, pairs = pcall, type, tonumber, ipairs, pairs
local CONFIG = {
    HIGHLIGHT_OPEN  = "{BFFFF00}{C000000}",
    HIGHLIGHT_CLOSE = "{N}",
    POLL_INTERVAL   = 70,
    CLICK_SETTLE_MS = 90,
    DEBUG = false,        -- 调试日志开关（要排查就改回 true）
    CFG_VER = "18",       -- 配置版本：版本不符时两个开关回到“关”、寄存器配色回到 CE 自带红，由你手动激活
}
local VK_LBUTTON = 1
local VK_CONTROL = 17
local VK_MENU    = 18
-- ------------------------------------------------------------
-- 日志
-- ------------------------------------------------------------
local logPath
local function log(fmt, ...)
    if not CONFIG.DEBUG then return end
    if not logPath then
        local ok, dir = pcall(getCheatEngineDir)
        if ok and dir then logPath = dir .. "\\highlight_debug.log" end
    end
    if not logPath then return end
    local text = fmt
    if select("#", ...) > 0 then
        local args = { ... }
        local okFmt, formatted = pcall(str_format, fmt, table.unpack(args))
        if okFmt and formatted then text = formatted end
    end
    local f = io.open(logPath, "a")
    if f then
        f:write(os_date("%Y-%m-%d %H:%M:%S") .. "  " .. text .. "\n")
        f:close()
    end
end
-- ------------------------------------------------------------
-- 寄存器族
-- ------------------------------------------------------------
local registerFamilies = {
    { name = "RAX", label = "RAX/EAX", aliases = { "rax", "eax", "ax", "al", "ah" } },
    { name = "RBX", label = "RBX/EBX", aliases = { "rbx", "ebx", "bx", "bl", "bh" } },
    { name = "RCX", label = "RCX/ECX", aliases = { "rcx", "ecx", "cx", "cl", "ch" } },
    { name = "RDX", label = "RDX/EDX", aliases = { "rdx", "edx", "dx", "dl", "dh" } },
    { name = "RSI", label = "RSI/ESI", aliases = { "rsi", "esi", "si", "sil" } },
    { name = "RDI", label = "RDI/EDI", aliases = { "rdi", "edi", "di", "dil" } },
    { name = "RBP", label = "RBP/EBP", aliases = { "rbp", "ebp", "bp", "bpl" } },
    { name = "RSP", label = "RSP/ESP", aliases = { "rsp", "esp", "sp", "spl" } },
}
for i = 8, 15 do
    registerFamilies[#registerFamilies + 1] = {
        name = "R" .. i,
        label = "R" .. i,
        aliases = { "r" .. i, "r" .. i .. "d", "r" .. i .. "w", "r" .. i .. "b" },
    }
end
local aliasToFamily = {}
for _, fam in ipairs(registerFamilies) do
    fam.set = {}
    for _, a in ipairs(fam.aliases) do
        fam.set[a] = true
        aliasToFamily[a] = fam
    end
end
-- ------------------------------------------------------------
-- 状态
-- ------------------------------------------------------------
local disasmView
local installed = false
local hookTarget = nil
local activeTarget = nil
local autoEnabled = false        -- 首次载入默认“关”，要你在菜单里手动打开
local lastSelected = 0
local lastKey = ""
local lineCache, cachedCount = {}, 0
local setActiveTarget           -- 前向声明
local evaluate                  -- 前向声明
local cycleAddr, cycleIdx = nil, 1
-- ------------------------------------------------------------
-- 配色 & 配置文件（写在 CE 安装目录，下次打开自动沿用）
--   · colors      ：高亮（选中单位）用的底色/字色
--   · regColors   ：每个寄存器族各自的配色，bg = "-" 表示只改字色不改底色
--   · colorEnabled：寄存器配色总开关（跟自动高亮互相独立）
-- ------------------------------------------------------------
local colors = { bg = "FFFF00", fg = "000000" }     -- 背景色、字体色（各 6 位十六进制）
local colorEnabled = false
-- CE 自带反汇编的默认样子：寄存器统一是纯红 FF0000，而且没有额外底色
-- （背景就是窗口本身那层浅灰），所以这里的“默认配色”= 字色 FF0000 + 不设底色（bg = "-"）
local CE_REGISTER_FG = "FF0000"
-- 原来的彩色方案（想区分 RAX / RBX … 时仍可一键切回来）
local RAINBOW_COLOR_DEFAULTS = {
    RAX = "FF5555", RBX = "55AAFF", RCX = "55D955", RDX = "E0B000",
    RSI = "FF9955", RDI = "FF66CC", RBP = "66CCCC", RSP = "B0B0FF",
    R8  = "FFAA33", R9  = "33AAFF", R10 = "BB88FF", R11 = "88DD55",
    R12 = "FF8888", R13 = "88BBFF", R14 = "CCCC55", R15 = "CC88CC",
}
local REG_COLOR_DEFAULTS = {}    -- 默认跟随 CE：统一红字、无额外底色
for _, fam in ipairs(registerFamilies) do
    REG_COLOR_DEFAULTS[fam.name] = CE_REGISTER_FG
end
local regColors = {}          -- [族名] = { bg = "..." 或 "-", fg = "..." }
local CONFIG_PATH
local function validHex(s)
    return type(s) == "string" and #s == 6 and str_find(s, "%X") == nil
end
-- 某个族的着色代码（bg 为 "-" 时只设字色）
local function regColorOpen(name)
    local c = regColors[name]
    if not c then return nil end
    if c.bg == "-" or c.bg == "" then
        return "{C" .. c.fg .. "}"
    end
    return "{B" .. c.bg .. "}{C" .. c.fg .. "}"
end
local function initRegColors()
    regColors = {}
    for _, fam in ipairs(registerFamilies) do
        regColors[fam.name] = { bg = "-", fg = REG_COLOR_DEFAULTS[fam.name] or CE_REGISTER_FG }
    end
end
-- 一键切到原来的“彩色区分”方案（每个寄存器一个颜色）
local function initRainbowColors()
    regColors = {}
    for _, fam in ipairs(registerFamilies) do
        regColors[fam.name] = { bg = "-", fg = RAINBOW_COLOR_DEFAULTS[fam.name] or CE_REGISTER_FG }
    end
end
local function applyColors()
    CONFIG.HIGHLIGHT_OPEN = "{B" .. colors.bg .. "}{C" .. colors.fg .. "}"
    CONFIG.HIGHLIGHT_CLOSE = "{N}"
end
local function configFile()
    if CONFIG_PATH ~= nil then return CONFIG_PATH end
    CONFIG_PATH = false
    local ok, dir = pcall(getCheatEngineDir)
    if ok and dir and dir ~= "" then
        CONFIG_PATH = dir .. "\\highlight_click.cfg"
    end
    return CONFIG_PATH
end
-- "bg,fg"，允许 bg 写 "-"
local function parseColorPair(str)
    if type(str) ~= "string" then return nil end
    local bgc, fgc = str:match("([%-(%x)]+)%s*,%s*([%x]+)")
    if not bgc or not fgc then return nil end
    if bgc ~= "-" and not validHex(bgc) then return nil end
    if not validHex(fgc) then return nil end
    return (bgc == "-" and "-" or str_upper(bgc)), str_upper(fgc)
end
-- TColor(0x00BBGGRR)  RRGGBB
local function hexToTColor(hex)
    if not validHex(hex) then return 0 end
    local r = tonumber(str_sub(hex, 1, 2), 16) or 0
    local g = tonumber(str_sub(hex, 3, 4), 16) or 0
    local b = tonumber(str_sub(hex, 5, 6), 16) or 0
    return b * 65536 + g * 256 + r
end
local function tColorToHex(c)
    if type(c) ~= "number" then return nil end
    local r = c & 0xFF
    local g = (c >> 8) & 0xFF
    local b = (c >> 16) & 0xFF
    return str_format("%02X%02X%02X", r, g, b)
end
-- 取色器弹出前的提示：明确这一步改的是“底色”还是“字色”
local function showHint(text)
    if not messageDialog then return end
    local ok = pcall(function() return messageDialog("配色提示", text, mtInformation, mbOK) end)
    if ok then return end
    pcall(function() return messageDialog(text) end)
end
-- 调用系统自带的取色器，返回 "RRGGBB"；取消返回 nil
-- hintText 不为空时，先弹一句提示，说明当前改的是底色还是字色
local function pickColor(curHex, hintText, title)
    showHint(hintText)
    if not createColorDialog then return nil end
    local ok, dlg = pcall(createColorDialog)
    if not ok or not dlg then return nil end
    if title then pcall(function() dlg.Title = title end) end
    pcall(function() dlg.Color = hexToTColor(curHex or "FFFFFF") end)
    local okRun, confirmed = pcall(function() return dlg.execute() end)
    if not okRun or not confirmed then return nil end
    local okGet, c = pcall(function() return dlg.Color end)
    if not okGet or c == nil then return nil end
    return tColorToHex(c)
end
local function saveConfig()
    local p = configFile()
    if not p then return end
    local f = io.open(p, "w")
    if not f then
        log("配置写入失败：%s", tostring(p))
        return
    end
    f:write("ver=" .. CONFIG.CFG_VER .. "\n")
    f:write("auto=" .. (autoEnabled and "1" or "0") .. "\n")
    f:write("color=" .. (colorEnabled and "1" or "0") .. "\n")
    f:write("bg=" .. colors.bg .. "\n")
    f:write("fg=" .. colors.fg .. "\n")
    for _, fam in ipairs(registerFamilies) do
        local c = regColors[fam.name]
        if c then
            f:write("c_" .. fam.name .. "=" .. c.bg .. "," .. c.fg .. "\n")
        end
    end
    f:close()
end
local function loadConfig()
    initRegColors()
    local needResave = false
    local p = configFile()
    if not p then applyColors() return end
    local f = io.open(p, "r")
    if not f then applyColors() return end
    local kv = {}
    for line in f:lines() do
        local k, v = line:match("([^=]+)=([^=]*)")
        if k then
            kv[str_gsub(k, "%s", "")] = str_gsub(v or "", "%s", "")
        end
    end
    f:close()
    if kv.auto == "1" or kv.auto == "0" then
        autoEnabled = (kv.auto == "1")
    end
    if kv.color == "1" or kv.color == "0" then
        colorEnabled = (kv.color == "1")
    end
    -- 旧版配置（ver 对不上）→ 两个开关回到“关”，寄存器配色也回到 CE 自带的红色
    local migrating = (kv.ver ~= CONFIG.CFG_VER)
    if migrating then
        autoEnabled = false
        colorEnabled = false
        initRegColors()          -- 旧的彩色方案不再当作“默认”，要彩色请点“恢复彩色配色”
        needResave = true
    end
    if validHex(kv.bg) then colors.bg = str_upper(kv.bg) end
    if validHex(kv.fg) then colors.fg = str_upper(kv.fg) end
    if not migrating then
        for _, fam in ipairs(registerFamilies) do
            local pair = kv["c_" .. fam.name]
            if pair then
                local bgc, fgc = parseColorPair(pair)
                if bgc then
                    regColors[fam.name] = { bg = bgc, fg = fgc }
                end
            end
        end
    end
    applyColors()
    if needResave then saveConfig() end     -- 迁移后立刻落盘，下次打开就不会又被判定成旧配置
end
-- ------------------------------------------------------------
-- 工具
-- ------------------------------------------------------------
local function repaintView()
    if not disasmView then return end
    if not pcall(function() disasmView.Repaint() end) then
        pcall(function() disasmView.repaint() end)
    end
end
local function visibleText(s)
    if not s then return "" end
    return (str_gsub(s, "{[^}]*}", ""))
end
-- 可见文字 → 原始串下标映射（跳过 {...} 代码段）
local function mapVisible(raw)
    local chars, map = {}, {}
    local i, len = 1, #raw
    while i = 2 then
            local lit = str_sub(vis, r[1] + 1, r[2] - 1)
            if not seen[lit] then
                seen[lit] = true
                list[#list + 1] = lit
            end
        end
    end
    return list
end
-- 该行的“高亮单位”列表（按出现顺序，按族去重）：
-- 先方括号内的寄存器，再其余寄存器。lea rbx,[r8+r12] → r8、r12、rbx
local function orderedUnits(params)
    local vis = visibleText(params)
    local list, seen = {}, {}
    local function scanRange(a, b)
        local seg = str_sub(vis, a, b)
        local pos = 1
        while true do
            local s, e, tok = str_find(seg, "([%a_][%w_]*)", pos)
            if not s then break end
            local fam = aliasToFamily[str_lower(tok)]
            if fam and not seen[fam.name] then
                seen[fam.name] = true
                list[#list + 1] = { fam = fam, tok = tok }
            end
            pos = e + 1
        end
    end
    for _, r in ipairs(bracketRanges(vis)) do
        scanRange(r[1], r[2])          -- 1) 方括号内
    end
    scanRange(1, #vis)                 -- 2) 整行（补上目标寄存器等）
    return list
end
-- ------------------------------------------------------------
-- 渲染钩子
-- ------------------------------------------------------------
local function renderHook(sender, address, data, result, description)
    if data then
        if not lineCache[address] then
            cachedCount = cachedCount + 1
            if cachedCount > 3000 then lineCache, cachedCount = {}, 0 end
        end
        lineCache[address] = { opcode = data.opcode or "", params = data.parameters or "" }
        if data.parameters and (activeTarget or colorEnabled) then
            data.parameters = paintParams(data.parameters, activeTarget)
        end
    end
    return result, description
end
local helperDisassembler
local function queryLine(address)
    if not pcall(function()
        if not helperDisassembler then helperDisassembler = createDisassembler() end
    end) or not helperDisassembler then
        return nil
    end
    if not pcall(function() helperDisassembler.disassemble(address) end) then return nil end
    local ok, data = pcall(function() return helperDisassembler.getLastDisassembleData() end)
    if not ok or not data then return nil end
    return { opcode = data.opcode or "", params = data.parameters or "" }
end
-- ------------------------------------------------------------
-- 菜单
-- ------------------------------------------------------------
local mainMenuItem, subMenuItems = nil, {}
local autoItem, colorToggleItem
local regColorItems = {}
local function syncMenuCaptions()
    if not mainMenuItem then return end
    local marked = (activeTarget and activeTarget.marked) or {}
    for _, fam in ipairs(registerFamilies) do
        local item = subMenuItems[fam.name]
        if item then
            local on = marked[fam.name] and true or false
            item.Caption = on and ("● " .. fam.label) or fam.label
            pcall(function() item.Checked = on end)
        end
    end
    if autoItem then
        autoItem.Caption = "自动高亮选中行（" .. (autoEnabled and "开" or "关") .. "）"
        pcall(function() autoItem.Checked = autoEnabled end)   -- 勾选状态也跟着实际开关走
    end
    if colorToggleItem then
        colorToggleItem.Caption = "寄存器配色（" .. (colorEnabled and "开" or "关") .. "）"
        pcall(function() colorToggleItem.Checked = colorEnabled end)
    end
    for name, item in pairs(regColorItems) do
        local c = regColors[name]
        local famLabel = name
        for _, fam in ipairs(registerFamilies) do
            if fam.name == name then famLabel = fam.label end
        end
        if c then
            item.Caption = famLabel .. "  [" .. (c.bg == "-" and "仅字色" or c.bg) .. "," .. c.fg .. "]"
        end
    end
end
setActiveTarget = function(target)
    local oldSig = activeTarget and activeTarget.sig or ""
    local newSig = target and target.sig or ""
    if oldSig == newSig then return end
    activeTarget = target
    syncMenuCaptions()
    repaintView()
end
local function familyTarget(fam)
    return {
        kind = "family",
        set = fam.set,
        marked = { [fam.name] = true },
        sig = "family:" .. fam.name,
    }
end
local function addMenuItems()
    if mainMenuItem then return end
    pcall(function()
        local popup = disasmView.PopupMenu
        if not popup then return end
        local exists = false
        pcall(function()            -- 索引风格不确定，单独 pcall 保护，别让这段拖垮整个菜单
            for i = 0, popup.Items.Count - 1 do
                local it = popup.Items[i] or popup.Items[i + 1]
                if it and it.Caption == "寄存器高亮" then exists = true end
            end
        end)
        if exists then
            log("已存在『寄存器高亮』菜单（旧的 highlight.lua 仍在跑），跳过菜单创建")
            return
        end
        mainMenuItem = createMenuItem(popup)
        mainMenuItem.Caption = "寄存器高亮"
        mainMenuItem.ImageIndex = 38
        popup.Items.add(mainMenuItem)
        for _, fam in ipairs(registerFamilies) do
            local item = createMenuItem(mainMenuItem)
            item.Caption = fam.label
            item.Checked = false
            mainMenuItem.add(item)
            subMenuItems[fam.name] = item
            item.OnClick = function()
                if activeTarget and activeTarget.sig == "family:" .. fam.name then
                    setActiveTarget(nil)
                else
                    setActiveTarget(familyTarget(fam))
                end
            end
        end
        local sep = createMenuItem(mainMenuItem)
        sep.Caption = '-'
        mainMenuItem.add(sep)
        local clearItem = createMenuItem(mainMenuItem)
        clearItem.Caption = "清除全部高亮"
        mainMenuItem.add(clearItem)
        clearItem.OnClick = function() setActiveTarget(nil) end
        autoItem = createMenuItem(mainMenuItem)
        autoItem.Caption = "自动高亮选中行（开）"
        mainMenuItem.add(autoItem)
        autoItem.OnClick = function()
            autoEnabled = not autoEnabled
            if not autoEnabled then
                setActiveTarget(nil)         -- 关掉时把现有高亮一起清掉
                cycleAddr, cycleIdx = nil, 1
                lastKey = ""
            else
                pcall(evaluate, "开启")
            end
            syncMenuCaptions()
            saveConfig()
            log("自动高亮 = %s", tostring(autoEnabled))
        end
        -- 配色器：总开关 + 预设色 + 系统取色器 + 按寄存器配色
        local colorItem = createMenuItem(mainMenuItem)
        colorItem.Caption = "高亮配色"
        mainMenuItem.add(colorItem)
        colorToggleItem = createMenuItem(colorItem)
        colorToggleItem.Caption = "寄存器配色（关）"
        colorItem.add(colorToggleItem)
        colorToggleItem.OnClick = function()
            colorEnabled = not colorEnabled
            syncMenuCaptions()
            saveConfig()
            repaintView()
        end
        local tsep = createMenuItem(colorItem)
        tsep.Caption = '-'
        colorItem.add(tsep)
        local presets = {
            { name = "黄底黑字（默认）", bg = "FFFF00", fg = "000000" },
            { name = "青底红字",         bg = "00FFFF", fg = "FF0000" },
            { name = "青底黑字",         bg = "00FFFF", fg = "000000" },
            { name = "绿底黑字",         bg = "00FF00", fg = "000000" },
            { name = "橙底黑字",         bg = "FFA000", fg = "000000" },
            { name = "蓝底白字",         bg = "0000FF", fg = "FFFFFF" },
            { name = "紫底黄字",         bg = "800080", fg = "FFFF00" },
            { name = "黑底黄字",         bg = "000000", fg = "FFFF00" },
            { name = "白底红字",         bg = "FFFFFF", fg = "FF0000" },
            { name = "灰底白字",         bg = "808080", fg = "FFFFFF" },
            { name = "洋红底白字",       bg = "FF00FF", fg = "FFFFFF" },
        }
        for _, ps in ipairs(presets) do
            local it = createMenuItem(colorItem)
            it.Caption = ps.name
            colorItem.add(it)
            it.OnClick = function()
                colors.bg, colors.fg = ps.bg, ps.fg
                applyColors()
                saveConfig()
                repaintView()
            end
        end
        local csep = createMenuItem(colorItem)
        csep.Caption = '-'
        colorItem.add(csep)
        -- 高亮配色：一次设置底色 + 字色（两个系统取色器，取消第一项 = 不要底色）
        local hiColorItem = createMenuItem(colorItem)
        hiColorItem.Caption = "选择高亮配色…"
        colorItem.add(hiColorItem)
        hiColorItem.OnClick = function()
            local bgHex = pickColor(colors.bg,
                "【第 1 步 / 共 2 步】正在设置：高亮【底色】\n当前底色：" .. colors.bg ..
                "\n\n点“确定”打开系统取色器；取色器里点“取消”＝不设底色（用白色兜底）。",
                "高亮 底色")
            if bgHex == nil then
                colors.bg = "FFFFFF"     -- 没底色就用白色兜底，靠字色区分
            else
                colors.bg = bgHex
            end
            local fgHex = pickColor(colors.fg,
                "【第 2 步 / 共 2 步】正在设置：高亮【字色】\n当前字色：" .. colors.fg ..
                "\n\n点“确定”打开系统取色器；取色器里点“取消”＝保持原字色。",
                "高亮 字色")
            if fgHex then colors.fg = fgHex end
            applyColors()
            saveConfig()
            repaintView()
        end
        local rsep = createMenuItem(colorItem)
        rsep.Caption = '-'
        colorItem.add(rsep)
        -- 按寄存器配色：每个寄存器一个菜单项，内部依次选底色、字色
        local regMenuItem = createMenuItem(colorItem)
        regMenuItem.Caption = "按寄存器配色"
        colorItem.add(regMenuItem)
        for _, fam in ipairs(registerFamilies) do
            local it = createMenuItem(regMenuItem)
            it.Caption = fam.label
            regMenuItem.add(it)
            regColorItems[fam.name] = it
            it.OnClick = function()
                local c = regColors[fam.name] or { bg = "-", fg = "FFFFFF" }
                local curBg = (c.bg == "-") and "仅字色（没有底色）" or c.bg
                local bgHex = pickColor(c.bg == "-" and "FFFFFF" or c.bg,
                    "【第 1 步 / 共 2 步】正在设置：" .. fam.label .. " 的【底色】\n当前：" .. curBg ..
                    "\n\n点“确定”打开系统取色器；取色器里点“取消”＝只用字色、不加底色。",
                    fam.label .. " 底色")
                if bgHex == nil then bgHex = "-" end
                local fgHex = pickColor(c.fg,
                    "【第 2 步 / 共 2 步】正在设置：" .. fam.label .. " 的【字色】\n当前字色：" .. c.fg ..
                    "\n\n点“确定”打开系统取色器；取色器里点“取消”＝保持原字色。",
                    fam.label .. " 字色")
                if fgHex == nil then fgHex = c.fg end
                regColors[fam.name] = { bg = bgHex, fg = fgHex }
                syncMenuCaptions()
                saveConfig()
                repaintView()
            end
        end
        local regResetItem = createMenuItem(regMenuItem)
        regResetItem.Caption = "恢复默认寄存器配色（同 CE 自带）"
        regMenuItem.add(regResetItem)
        regResetItem.OnClick = function()
            initRegColors()
            syncMenuCaptions()
            saveConfig()
            repaintView()
        end
        local rainbowItem = createMenuItem(regMenuItem)
        rainbowItem.Caption = "恢复彩色配色（区分各寄存器）"
        regMenuItem.add(rainbowItem)
        rainbowItem.OnClick = function()
            initRainbowColors()
            syncMenuCaptions()
            saveConfig()
            repaintView()
        end
        local allSep = createMenuItem(colorItem)
        allSep.Caption = '-'
        colorItem.add(allSep)
        local resetAllItem = createMenuItem(colorItem)
        resetAllItem.Caption = "恢复所有默认色"
        colorItem.add(resetAllItem)
        resetAllItem.OnClick = function()
            colors.bg, colors.fg = "FFFF00", "000000"
            initRegColors()
            applyColors()
            syncMenuCaptions()
            saveConfig()
            repaintView()
        end
        syncMenuCaptions()          -- 建完先按真实状态刷新一遍（开/关、勾选、当前配色）
        log("菜单项已添加")
    end)
end
-- ------------------------------------------------------------
-- 模式判定与目标计算
-- ------------------------------------------------------------
local function keyDown(vk)
    if not isKeyPressed then return false end
    local ok, v = pcall(isKeyPressed, vk)
    if not ok or v == nil or v == false then return false end
    if type(v) == "number" then return v ~= 0 end   -- 防 CE 返回 0/1 时 0 被当真的坑
    return v and true or false
end
-- bracket = 普通单击（在该行的高亮单位之间轮换）
-- whole   = Ctrl 单击（Ctrl+Alt 也一样：把方括号里的内容当成一个整体）
local function currentMode()
    local ctrl = keyDown(17)
    if ctrl then return "whole" end
    return "bracket"
end
local function buildTarget(mode, params, units, idx)
    local vis = visibleText(params)
    if vis == "" then return nil, "空操作数" end
    -- Ctrl（或 Ctrl+Alt）：把方括号里的内容当成一个整体
    if mode == "whole" then
        local lits = bracketLiterals(params)
        if #lits > 0 then
            return {
                kind = "literal",
                literals = lits,
                marked = {},
                sig = "literal:" .. table.concat(lits, "|"),
            }, "整体高亮 " .. table.concat(lits, "  ")
        end
        -- 没有方括号 → 退化为按单位轮换
    end
    if not units or #units == 0 then return nil, "无寄存器" end
    idx = ((idx or 1) - 1) % #units + 1
    local u = units[idx]
    return familyTarget(u.fam), str_format("单位 %d/%d：%s（%s）", idx, #units, u.fam.name, tostring(u.tok))
end
-- ------------------------------------------------------------
-- 评估
-- ------------------------------------------------------------
-- 焦点是否在反汇编窗口：WinControl 提供 focused()，取不到时退一步看 Memory View 窗体是否在前台
local function disasmFocused()
    if not disasmView then return false end
    local ok, v = pcall(function() return disasmView.focused() end)
    if ok and v ~= nil then
        if type(v) == "number" then return v ~= 0 end
        return v and true or false
    end
    if getMemoryViewForm then
        local ok2, mv = pcall(getMemoryViewForm)
        if ok2 and mv and mv.isForegroundWindow then
            local ok3, fg = pcall(function() return mv.isForegroundWindow() end)
            if ok3 and fg ~= nil then
                if type(fg) == "number" then return fg ~= 0 end
                return fg and true or false
            end
        end
    end
    return true        -- 两个接口都取不到时放行，避免完全不工作
end
evaluate = function(trigger)
    if not installed or not disasmView then return end
    if not autoEnabled then return end
    if not disasmFocused() then return end
    local addr = disasmView.SelectedAddress
    if not addr or addr == 0 then return end
    local info = lineCache[addr] or queryLine(addr)
    if not info then
        log("%s 0x%X：取不到该行数据", trigger, addr)
        return
    end
    local mode = currentMode()
    local units = orderedUnits(info.params)
    -- 同一行反复单击 → 高亮单位往后轮换一位，到头回到第一个
    if trigger == "点击" and not (mode == "whole" and #bracketLiterals(info.params) > 0) then
        if cycleAddr == addr then
            cycleIdx = cycleIdx + 1
        else
            cycleAddr, cycleIdx = addr, 1
        end
        if #units > 0 then
            cycleIdx = ((cycleIdx - 1) % #units) + 1
        end
    elseif cycleAddr ~= addr then
        cycleAddr, cycleIdx = addr, 1
    end
    local target, desc = buildTarget(mode, info.params, units, cycleIdx)
    -- 去重键里带上“单位序号”，否则同一行反复点击会被当成同一状态跳过
    local sigKey
    if target and target.kind == "literal" then
        sigKey = str_format("%X/%s", addr, target.sig)
    else
        sigKey = str_format("%X/%s/%d", addr, mode, cycleIdx)
    end
    if sigKey == lastKey then return end
    lastKey = sigKey
    log("%s 0x%X 模式=%s (ctrl=%s alt=%s/%s/%s) 参数=[%s] → %s", trigger, addr, mode,
        tostring(keyDown(17)), tostring(keyDown(18)),
        tostring(keyDown(0xA4)), tostring(keyDown(0xA5)),
        visibleText(info.params), desc or "无")
    setActiveTarget(target)
end
-- ------------------------------------------------------------
-- 轮询：选中变化 + 左键边沿
-- ------------------------------------------------------------
local prevDown = false
local pendingAt = nil
local function tick()
    if not installed or not disasmView then return end
    local addr = disasmView.SelectedAddress
    -- 先判断左键是否刚落下一 若刚点击，本轮先不按“选中变化”评估，
    -- 等 settle 后统一按修饰键评估，避免先闪一下普通高亮
    local down = keyDown(VK_LBUTTON)
    if down and not prevDown then
        pendingAt = getTickCount()
    end
    prevDown = down
    if addr and addr ~= 0 and addr ~= lastSelected then
        lastSelected = addr
        if not pendingAt then
            evaluate("选中")           -- 键盘上下移动等
        end
    end
    if pendingAt and getTickCount() - pendingAt >= CONFIG.CLICK_SETTLE_MS then
        pendingAt = nil
        local a2 = disasmView.SelectedAddress
        if a2 and a2 ~= 0 then
            lastSelected = a2
            evaluate("点击")
        end
    end
end
-- ------------------------------------------------------------
-- 安装
-- ------------------------------------------------------------
local function tryInstall()
    if installed then return true end
    local ok, mv = pcall(getMemoryViewForm)
    if not ok or not mv then return false end
    local ok2, dv = pcall(function() return mv.DisassemblerView end)
    if not ok2 or not dv then return false end
    disasmView = dv
    local okHook, vd = pcall(getVisibleDisassembler)
    if okHook and vd then
        if pcall(function() vd.OnPostDisassemble = renderHook end) then
            hookTarget = vd
        end
    end
    installed = true
    log("安装完成 hook=%s isKeyPressed=%s",
        tostring(hookTarget ~= nil), tostring(isKeyPressed ~= nil))
    addMenuItems()
    lastSelected = 0
    pcall(evaluate, "初始")
    return true
end
-- ------------------------------------------------------------
-- 启动
-- ------------------------------------------------------------
pcall(loadConfig)
pcall(applyColors)
log("=== highlight_click.lua v18 载入 ===")
local okInit, errInit = pcall(function()
    local timer
    if not pcall(function() timer = createTimer() end) or not timer then
        pcall(function() timer = createTimer(nil) end)
    end
    if timer then
        timer.Interval = CONFIG.POLL_INTERVAL
        timer.OnTimer = function()
            if not installed then
                tryInstall()
                return
            end
            local ok, err = pcall(tick)
            if not ok then log("轮询异常：%s", tostring(err)) end
        end
        timer.Enabled = true
    else
        log("createTimer 不可用，自动高亮无法工作")
    end
    tryInstall()
end)
if not okInit then log("载入异常：%s", tostring(errInit)) end
if installed then repaintView() end

在对应的地方鼠标左键可以来回切换  ctrl+鼠标左键 选中[ebp+8]   如图所示

右键可以开关配色了,自己摸索...

![](https://static.52pojie.cn/static/image/common/none.gif)

**5.png** *(383.16 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMTIzOXxiODdkNWQwN3wxNzk2NjI4NTM0fDB8MjE0MTM3OQ%3D%3D&nothumb=yes)

2026-12-6 16:56 上传

---

[查看原文](https://www.52pojie.cn/thread-2141379-1-1.html)
