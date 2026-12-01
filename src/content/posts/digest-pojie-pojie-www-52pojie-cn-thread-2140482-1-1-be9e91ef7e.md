---
title: "AdobeBlock Hosts 区块管理批处理脚本"
published: 2026-12-01
description: "AdobeBlock Hosts 区块管理批处理脚本"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "Ccwtpot"
sourceLink: "https://www.52pojie.cn/thread-2140482-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140482-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

**AdobeBlock Hosts 区块管理批处理脚本**

**

**

本项目是**开源、代码可审计、纯本地运行**的 hosts 区块管理批处理脚本。
>

&#9888;&#65039; 重要声明：本脚本仅为 Windows hosts 文件管理工具，仅用于技术学习、网络调试用途；请勿用于绕过软件正版授权校验，相关版权与法律风险由使用者自行承担。

**核心机制**

采用固定首尾标记隔离管理，**只操作标记内部区块，不会覆盖、改动区块以外原有 hosts 内容**；更新时先清掉旧区块内容再写入新规则，移除时只删掉整套标记 + 内部规则。

**兼容**

支持 Windows XP (SP2/SP3) ~ Win11；XP 无管理员右键选项，需要管理员账户登录；AGS 模块在 XP 会自动静默跳过，不影响核心功能。

**理论支持：Windows XP（SP2/SP3）、Vista、Win7、Win8、Win10、Win11 都可以跑**，hosts 路径完全一致。

**功能**
一键写入 / 更新屏蔽区块，自动刷新 DNS一键精准移除区块，保留 hosts 其余配置修改前自动生成时间戳备份，脚本目录 + hosts 目录双备份，支持自选备份还原AGS 服务、文件、注册表检测与一键清理写入失败提供手动操作兜底指引配套独立行数统计脚本，避免大附件拖慢主脚本菜单加载

**文件清单**
hosts 管理.bat（主程序，管理员运行）附件.txt（规则库，和 bat 同目录）readme.txt（说明）

**约束提醒**

不要手动修改首尾标记文字；不要在标记中间自行添加内容，脚本更新会清空标记区间内所有内容。

即# >>> ADOBE_HOSTS_BLOCK_START >>> 和 #

![](https://static.52pojie.cn/static/image/common/none.gif)

**Snipaste_2026-11-30_16-38-03.png** *(41.2 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTc0Nnw4OTMxN2NmZHwxNzk2MTIwNjUzfDB8MjE0MDQ4Mg%3D%3D&nothumb=yes)

2026-12-1 08:04 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**Snipaste_2026-11-30_16-55-39.png** *(57.34 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTc0N3xmMjkzNjM2MnwxNzk2MTIwNjUzfDB8MjE0MDQ4Mg%3D%3D&nothumb=yes)

2026-12-1 08:04 上传

[Asm] *纯文本查看* *复制代码*
@echo off
setlocal EnableDelayedExpansion

set "HOSTS_PATH=%SystemRoot%\System32\drivers\etc\hosts"
set "HOSTS_DIR=%SystemRoot%\System32\drivers\etc"
set "ADD_FILE=%~dp0附件.txt"
set "SCRIPT_BAK_DIR=%~dp0"
set "DESKTOP_DIR=%USERPROFILE%\Desktop"
set "START_TAG=# >>> ADOBE_HOSTS_BLOCK_START >>>"
set "END_TAG=# nul 2>&1
if !errorlevel! equ 0 (
    set "IS_ADMIN=1"
) else (
    if exist "%HOSTS_DIR%\" (
        set "PERM_TEST=%HOSTS_DIR%\perm_test_%RANDOM%.tmp"
        > "!PERM_TEST!" echo test 2>nul
        if exist "!PERM_TEST!" (
            set "IS_ADMIN=1"
            del /q "!PERM_TEST!" >nul 2>&1
        )
    )
)

if "!IS_ADMIN!"=="0" (
    echo [警告] 当前未以管理员身份运行，hosts写入/备份可能失败
    echo [提示] 请右键脚本 → 以管理员身份运行
    pause
)

:MENU
cls
set "IS_APPLIED=0"
set "AGS_FOUND=0"

rem 仅判断区块是否存在，不再读取附件统计行数
if exist "%HOSTS_PATH%" (
    findstr /c:"%START_TAG%" "%HOSTS_PATH%" >nul 2>&1
    if !errorlevel! equ 0 set "IS_APPLIED=1"
)

rem AGS组件检测
if defined ProgramFiles (
    if exist "%ProgramFiles%\Common Files\Adobe\AdobeGCClient" set "AGS_FOUND=1"
    if exist "%ProgramFiles%\Adobe\Adobe Genuine Software Client" set "AGS_FOUND=1"
)
if defined ProgramFiles(x86) (
    if exist "%ProgramFiles(x86)%\Common Files\Adobe\AdobeGCClient" set "AGS_FOUND=1"
    if exist "%ProgramFiles(x86)%\Adobe\Adobe Genuine Software Client" set "AGS_FOUND=1"
)
sc query "AGSService" >nul 2>&1
if !errorlevel! equ 0 set "AGS_FOUND=1"
sc query "AdobeLicensingService" >nul 2>&1
if !errorlevel! equ 0 set "AGS_FOUND=1"
reg query "HKLM\SOFTWARE\Adobe\AdobeGenuineClient" >nul 2>&1
if !errorlevel! equ 0 set "AGS_FOUND=1"

echo ========================================================
if "!IS_APPLIED!"=="1" (
    echo   [状态] 已启用屏蔽区块
) else (
    echo   [状态] 未启用屏蔽区块
)
echo   [说明] 附件较大，已关闭实时行数统计，菜单秒加载
echo --------------------------------------------------------
echo   [1] 重新写入屏蔽
echo   [2] 移除屏蔽
echo   [3] 还原备份
echo   [4] 打开 Hosts 目录
echo --------------------------------------------------------
echo   Adobe Genuine Service (AGS)
if "!AGS_FOUND!"=="1" (
    echo   [提示] 检测到 Adobe 校验组件
) else (
    echo   [提示] 未检测到 Adobe 校验组件
)
echo   [5] 卸载 AGS
echo   [0] 退出
echo ========================================================
set /p "CHOICE=请选择操作 [0-5]: "

if "%CHOICE%"=="1" goto REWRITE_BLOCK
if "%CHOICE%"=="2" goto REMOVE_BLOCK
if "%CHOICE%"=="3" goto RESTORE_BACKUP
if "%CHOICE%"=="4" goto OPEN_HOSTS_DIR
if "%CHOICE%"=="5" goto UNINSTALL_AGS
if "%CHOICE%"=="0" exit /b 0

echo [提示] 无效输入，请重新选择
ping -n 1 127.0.0.1 >nul
goto MENU

:MANUAL_FALLBACK
echo.
echo ========================================================
echo [失败提示] 自动修改hosts失败，请手动操作
echo   hosts路径：%HOSTS_PATH%
echo   附件路径：%ADD_FILE%
echo --------------------------------------------------------
echo 手动步骤：
echo 1. 复制hosts到桌面
echo 2. 记事本打开，把附件内容粘贴到末尾
echo 3. 保存后放回原目录覆盖
echo ========================================================
if exist "%HOSTS_DIR%\" start "" explorer "%HOSTS_DIR%"
if exist "%DESKTOP_DIR%\" start "" explorer "%DESKTOP_DIR%"
exit /b 0

:BACKUP_HOSTS
if not exist "%HOSTS_PATH%" (
    echo [错误] 找不到hosts文件
    pause
    exit /b 1
)

set "RAW_DATE=%date:/=%"
set "RAW_DATE=%RAW_DATE:-=%"
set "RAW_DATE=%RAW_DATE:\=%"
set "RAW_DATE=%RAW_DATE: =%"
set "RAW_TIME=%time: =0%"
set "TS=%RAW_DATE%_%RAW_TIME:~0,2%%RAW_TIME:~3,2%%RAW_TIME:~6,2%"

set "BAK_NAME=hosts.bak_%TS%"
set "BAK_SCRIPT_DIR=%SCRIPT_BAK_DIR%%BAK_NAME%"
set "BAK_HOSTS_DIR=%HOSTS_DIR%\%BAK_NAME%"

copy /y "%HOSTS_PATH%" "%BAK_SCRIPT_DIR%" >nul
if errorlevel 1 (
    echo [错误] 备份到脚本目录失败，请确认管理员权限
    pause
    exit /b 1
)
copy /y "%HOSTS_PATH%" "%BAK_HOSTS_DIR%" >nul
if errorlevel 1 (
    echo [错误] 备份到hosts目录失败，请确认管理员权限
    pause
    exit /b 1
)
echo [成功] 已生成两份备份
exit /b 0

:STRIP_BLOCK
if not exist "%HOSTS_PATH%" exit /b 0
set "START_LINE=0"
set "END_LINE=0"
for /f "tokens=1 delims=:" %%N in ('findstr /n /c:"%START_TAG%" "%HOSTS_PATH%" 2^>nul') do (
    if "!START_LINE!"=="0" set "START_LINE=%%N"
)
if "!START_LINE!"=="0" exit /b 0
for /f "tokens=1 delims=:" %%N in ('findstr /n /c:"%END_TAG%" "%HOSTS_PATH%" 2^>nul') do (
    if %%N geq !START_LINE! if "!END_LINE!"=="0" set "END_LINE=%%N"
)
if "!END_LINE!"=="0" set "END_LINE=!START_LINE!"
set "TMP_HOSTS=%TEMP%\hosts_clean_%RANDOM%_%RANDOM%.tmp"
(
    for /f "tokens=1* delims=:" %%A in ('findstr /n "^" "%HOSTS_PATH%" 2^>nul') do (
        set "LINE_NO=%%A"
        set "CUR=%%B"
        if !LINE_NO! lss !START_LINE! (echo(!CUR!) else if !LINE_NO! gtr !END_LINE! (echo(!CUR!))
    )
) > "%TMP_HOSTS%"
copy /y "%TMP_HOSTS%" "%HOSTS_PATH%" >nul
set "CP_ERR=!errorlevel!"
del /q "%TMP_HOSTS%" >nul 2>&1
if !CP_ERR! neq 0 (
    echo [错误] 更新hosts失败
    call :MANUAL_FALLBACK
    pause
    exit /b 1
)
exit /b 0

:REWRITE_BLOCK
if not exist "%ADD_FILE%" (
    echo [错误] 找不到附件.txt，和bat放在同一目录
    pause
    goto MENU
)
call :BACKUP_HOSTS
if errorlevel 1 goto MENU
call :STRIP_BLOCK
if errorlevel 1 goto MENU

(
    echo.
    echo %START_TAG%
    type "%ADD_FILE%"
    echo.
    echo %END_TAG%
) >> "%HOSTS_PATH%"

if errorlevel 1 (
    echo [错误] 写入屏蔽规则失败
    call :MANUAL_FALLBACK
    pause
    goto MENU
)
findstr /c:"%START_TAG%" "%HOSTS_PATH%" >nul 2>&1
set "CHK1=!errorlevel!"
findstr /c:"%END_TAG%" "%HOSTS_PATH%" >nul 2>&1
set "CHK2=!errorlevel!"
if not "!CHK1!"=="0" (
    echo [错误] 写入校验失败，起始标记缺失
    call :MANUAL_FALLBACK
    pause
    goto MENU
)
if not "!CHK2!"=="0" (
    echo [错误] 写入校验失败，结束标记缺失
    call :MANUAL_FALLBACK
    pause
    goto MENU
)
ipconfig /flushdns >nul 2>&1
echo [成功] 屏蔽写入完成，已刷新DNS缓存
pause
goto MENU

:REMOVE_BLOCK
call :BACKUP_HOSTS
if errorlevel 1 goto MENU
call :STRIP_BLOCK
if errorlevel 1 goto MENU
ipconfig /flushdns >nul 2>&1
echo [成功] 屏蔽区块已移除，已刷新DNS缓存
pause
goto MENU

:RESTORE_BACKUP
set "IDX=0"
echo 可用备份（新→旧）：
for /f "delims=" %%F in ('dir /o-d /b "%SCRIPT_BAK_DIR%hosts.bak_*" 2^>nul') do (
    if exist "%SCRIPT_BAK_DIR%%%F" (
        set /a IDX+=1
        set "BAK_!IDX!=%SCRIPT_BAK_DIR%%%F"
        echo   [!IDX!] [脚本目录] %%F
    )
)
for /f "delims=" %%F in ('dir /o-d /b "%HOSTS_DIR%\hosts.bak_*" 2^>nul') do (
    if exist "%HOSTS_DIR%\%%F" (
        set /a IDX+=1
        set "BAK_!IDX!=%HOSTS_DIR%\%%F"
        echo   [!IDX!] [hosts目录] %%F
    )
)
if "!IDX!"=="0" (
    echo [提示] 无备份文件
    pause
    goto MENU
)
set /p "BAK_SEL=输入编号（回车直接选最新1号）: "
if "!BAK_SEL!"=="" set "BAK_SEL=1"
set "TARGET_BAK=!BAK_%BAK_SEL%!"
if not defined TARGET_BAK (
    echo [错误] 编号无效
    pause
    goto MENU
)
for %%A in ("!TARGET_BAK!") do set "BAK_SIZE=%%~zA"
if "!BAK_SIZE!"=="" set "BAK_SIZE=0"
if !BAK_SIZE! leq 0 (
    echo [错误] 备份为空，禁止还原
    pause
    goto MENU
)
findstr /i /c:"localhost" "!TARGET_BAK!" >nul 2>&1
if !errorlevel! neq 0 (
    findstr /r "^[0-9][0-9]*\.[0-9][0-9]*\.[0-9][0-9]*\.[0-9][0-9]*" "!TARGET_BAK!" >nul 2>&1
    if !errorlevel! neq 0 (
        echo [警告] 这份备份不像标准hosts，确认还原？Y确认
        set /p "FORCE_RESTORE="
        if /i not "!FORCE_RESTORE!"=="Y" (
            echo [提示] 取消还原
            pause
            goto MENU
        )
    )
)
copy /y "!TARGET_BAK!" "%HOSTS_PATH%" >nul
if errorlevel 1 (
    echo [错误] 还原失败，权限不足或文件占用
    call :MANUAL_FALLBACK
    pause
    goto MENU
)
ipconfig /flushdns >nul 2>&1
echo [成功] 还原完成，DNS缓存已刷新
pause
goto MENU

:OPEN_HOSTS_DIR
start "" explorer "%HOSTS_DIR%"
goto MENU

:UNINSTALL_AGS
echo [提示] 停止并清理AGS相关服务、文件、注册表
sc stop "AGSService" >nul 2>&1
sc delete "AGSService" >nul 2>&1
sc stop "AdobeLicensingService" >nul 2>&1
sc delete "AdobeLicensingService" >nul 2>&1
taskkill /f /im "AGSService.exe" >nul 2>&1
taskkill /f /im "AdobeGCClient.exe" >nul 2>&1
taskkill /f /im "Adobe Genuine Software Service.exe" >nul 2>&1
if defined ProgramFiles (
    if exist "%ProgramFiles%\Common Files\Adobe\AdobeGCClient" rmdir /s /q "%ProgramFiles%\Common Files\Adobe\AdobeGCClient" >nul 2>&1
    if exist "%ProgramFiles%\Adobe\Adobe Genuine Software Client" rmdir /s /q "%ProgramFiles%\Adobe\Adobe Genuine Software Client" >nul 2>&1
)
if defined ProgramFiles(x86) (
    if exist "%ProgramFiles(x86)%\Common Files\Adobe\AdobeGCClient" rmdir /s /q "%ProgramFiles(x86)%\Common Files\Adobe\AdobeGCClient" >nul 2>&1
    if exist "%ProgramFiles(x86)%\Adobe\Adobe Genuine Software Client" rmdir /s /q "%ProgramFiles(x86)%\Adobe\Adobe Genuine Software Client" >nul 2>&1
)
reg delete "HKLM\SOFTWARE\Adobe\AdobeGenuineClient" /f >nul 2>&1
echo [完成] AGS清理执行完毕
echo [提醒] Adobe新版会自动重装AGS，脚本无法永久阻止
pause
goto MENU

下载：

![](https://static.52pojie.cn/static/image/filetype/rar.gif)

[Hosts-AdobeBlock.rar](forum.php?mod=attachment&aid=Mjg5OTc0NXwwMWExMTFiYXwxNzk2MTIwNjUzfDB8MjE0MDQ4Mg%3D%3D)

*(71.59 KB, 下载次数: 7)*

2026-12-1 08:04 上传

点击文件名下载附件

下载积分: 吾爱币 -1 CB

蓝奏云地址：

下载:https://wwbcj.lanzouu.com/i5PB94hvwpmh 密码:dwb8

By：Ccwtpot

By：時 過境＇遷灬

---

[查看原文](https://www.52pojie.cn/thread-2140482-1-1.html)
