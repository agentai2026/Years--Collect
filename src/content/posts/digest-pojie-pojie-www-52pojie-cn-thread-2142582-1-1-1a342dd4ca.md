---
title: "Windows更新暂停工具新版直接运行版"
published: 2026-12-14
description: "原创是看帖子https://www.52pojie.cn/thread-2142100-1-1.html 但因为试了2台机子，无法打开使用，又看了几个帖子也反馈这个情况，于是自己在原来的基础上改了一版，使用时建议用管理员权限，如果没有用管理员运行也 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "wufashihu"
sourceLink: "https://www.52pojie.cn/thread-2142582-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2142582-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

原创是看帖子https://www.52pojie.cn/thread-2142100-1-1.html

但因为试了2台机子，无法打开使用，又看了几个帖子也反馈这个情况，于是自己在原来的基础上改了一版，使用时建议用管理员权限，如果没有用管理员运行也会自动提示的。

直接上图上程序，希望能帮助到大家吧，希望能够给个评语给个心，谢谢。

![](https://static.52pojie.cn/static/image/common/none.gif)

**20261214.png** *(173.32 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMzE2N3w1MTY1NGViY3wxNzk3MjU1NTEyfDB8MjE0MjU4Mg%3D%3D&nothumb=yes)

2026-12-14 15:49 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**202612142.png** *(119.31 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwMzE2OHwyZmUyMGJiMHwxNzk3MjU1NTEyfDB8MjE0MjU4Mg%3D%3D&nothumb=yes)

2026-12-14 15:49 上传

![](https://static.52pojie.cn/static/image/filetype/zip.gif)

[Windows更新暂停工具20261214.zip](forum.php?mod=attachment&aid=MjkwMzE2OXw3MTlhNjAxMnwxNzk3MjU1NTEyfDB8MjE0MjU4Mg%3D%3D)

*(23.82 KB, 下载次数: 121)*

2026-12-14 15:50 上传

点击文件名下载附件

下载积分: 吾爱币 -1 CB

[C] *纯文本查看* *复制代码*
#define UNICODE
#define _UNICODE
#define _WIN32_WINNT 0x0601
#include
#include
#include
#include
__declspec(dllimport) HINSTANCE WINAPI ShellExecuteW(HWND,LPCWSTR,LPCWSTR,LPCWSTR,LPCWSTR,INT);
typedef HANDLE SC_HANDLE;
typedef struct { DWORD dwServiceType,dwCurrentState,dwControlsAccepted,dwWin32ExitCode,dwServiceSpecificExitCode,dwCheckPoint,dwWaitHint; } SERVICE_STATUS;
typedef struct { DWORD dwServiceType,dwStartType,dwErrorControl; LPWSTR lpBinaryPathName,lpLoadOrderGroup; DWORD dwTagId; LPWSTR lpDependencies,lpServiceStartName,lpDisplayName; } QUERY_SERVICE_CONFIGW;
#define SC_MANAGER_CONNECT 1
#define SERVICE_QUERY_CONFIG 1
#define SERVICE_CHANGE_CONFIG 2
#define SERVICE_QUERY_STATUS 4
#define SERVICE_STOP 32
#define SERVICE_RUNNING 4
#define SERVICE_STOPPED 1
#define SERVICE_NO_CHANGE 0xffffffff
#define SERVICE_CONTROL_STOP 1
__declspec(dllimport) SC_HANDLE WINAPI OpenSCManagerW(LPCWSTR,LPCWSTR,DWORD);
__declspec(dllimport) SC_HANDLE WINAPI OpenServiceW(SC_HANDLE,LPCWSTR,DWORD);
__declspec(dllimport) BOOL WINAPI QueryServiceStatus(SC_HANDLE,SERVICE_STATUS*);
__declspec(dllimport) BOOL WINAPI QueryServiceConfigW(SC_HANDLE,QUERY_SERVICE_CONFIGW*,DWORD,LPDWORD);
__declspec(dllimport) BOOL WINAPI ChangeServiceConfigW(SC_HANDLE,DWORD,DWORD,DWORD,LPCWSTR,LPCWSTR,LPDWORD,LPCWSTR,LPCWSTR,LPCWSTR,LPCWSTR);
__declspec(dllimport) BOOL WINAPI ControlService(SC_HANDLE,DWORD,SERVICE_STATUS*);
__declspec(dllimport) BOOL WINAPI CloseServiceHandle(SC_HANDLE);

/* Native x86 Win32 application. Never changes settings on launch. */
static const WCHAR *ux=L"SOFTWARE\\Microsoft\\WindowsUpdate\\UX\\Settings";
static const WCHAR *names[]={L"FlightSettingsMaxPauseDays",L"PauseUpdatesStartTime",L"PauseUpdatesExpiryTime",L"PauseFeatureUpdatesStartTime",L"PauseFeatureUpdatesEndTime",L"PauseQualityUpdatesStartTime",L"PauseQualityUpdatesEndTime"};
typedef struct { DWORD exists,type,size; BYTE data[1024]; } Value;
typedef struct { DWORD magic,version,uxActive,svcActive,start; Value vals[7]; } Backup;
static HWND mainWnd,statusWnd,daysWnd,logWnd;
static HFONT font;
static DWORD build;
static WCHAR backupPath[MAX_PATH],tempPath[MAX_PATH];
static BOOL testMode;
static void logText(const WCHAR *s) {
    int n=GetWindowTextLengthW(logWnd);
    SendMessageW(logWnd,EM_SETSEL,n,n);
    SendMessageW(logWnd,EM_REPLACESEL,FALSE,(LPARAM)s);
    SendMessageW(logWnd,EM_REPLACESEL,FALSE,(LPARAM)L"\r\n");
}
static void fail(const WCHAR *action,DWORD err) {
    WCHAR msg[1000],why[600];
    if(!FormatMessageW(FORMAT_MESSAGE_FROM_SYSTEM|FORMAT_MESSAGE_IGNORE_INSERTS,0,err,0,why,600,0)) lstrcpyW(why,L"未知错误");
    swprintf(msg,L"%s失败（错误 %lu）：%s",action,err,why);
    logText(msg); MessageBoxW(mainWnd,msg,L"操作未完成",MB_OK|MB_ICONERROR);
}
static LONG readValue(int i,Value *v) {
    HKEY k; LONG r; ZeroMemory(v,sizeof(*v));
    r=RegOpenKeyExW(HKEY_LOCAL_MACHINE,ux,0,KEY_QUERY_VALUE|KEY_WOW64_64KEY,&k);
    if(r==ERROR_FILE_NOT_FOUND) return 0;
    if(r) return r;
    v->size=sizeof(v->data);
    r=RegQueryValueExW(k,names[i],0,&v->type,v->data,&v->size); RegCloseKey(k);
    if(r==ERROR_FILE_NOT_FOUND) { ZeroMemory(v,sizeof(*v)); return 0; }
    if(!r) v->exists=1;
    return r;
}
static LONG writeValue(int i,Value *v) {
    HKEY k; LONG r;
    if(!v->exists) {
        r=RegOpenKeyExW(HKEY_LOCAL_MACHINE,ux,0,KEY_SET_VALUE|KEY_WOW64_64KEY,&k);
        if(r==ERROR_FILE_NOT_FOUND) return 0;
    } else r=RegCreateKeyExW(HKEY_LOCAL_MACHINE,ux,0,0,0,KEY_SET_VALUE|KEY_WOW64_64KEY,0,&k,0);
    if(r) return r;
    if(v->exists) r=RegSetValueExW(k,names[i],0,v->type,v->data,v->size);
    else { r=RegDeleteValueW(k,names[i]); if(r==ERROR_FILE_NOT_FOUND) r=0; }
    RegCloseKey(k); return r;
}
/* Return 0 on success; missing is allowed only when taking a new backup. */
static DWORD loadBackup(Backup *b,BOOL required) {
    HANDLE f; DWORD n,err;
    ZeroMemory(b,sizeof(*b)); b->magic=0x32505557; b->version=1;
    f=CreateFileW(backupPath,GENERIC_READ,FILE_SHARE_READ,0,OPEN_EXISTING,0,0);
    if(f==INVALID_HANDLE_VALUE) { err=GetLastError(); return err==ERROR_FILE_NOT_FOUND&&!required?0:err; }
    if(!ReadFile(f,b,sizeof(*b),&n,0)) { err=GetLastError(); CloseHandle(f); return err; }
    CloseHandle(f);
    if(n!=sizeof(*b)||b->magic!=0x32505557||b->version!=1||b->start>4) return ERROR_INVALID_DATA;
    for(n=0;nvals[n].size>1024||b->vals[n].exists>1) return ERROR_INVALID_DATA;
    return 0;
}
static DWORD saveBackup(Backup *b) {
    HANDLE f; DWORD n,err=0;
    f=CreateFileW(tempPath,GENERIC_WRITE,0,0,CREATE_ALWAYS,FILE_ATTRIBUTE_NORMAL,0);
    if(f==INVALID_HANDLE_VALUE) return GetLastError();
    if(!WriteFile(f,b,sizeof(*b),&n,0)||n!=sizeof(*b)||!FlushFileBuffers(f)) err=GetLastError();
    CloseHandle(f);
    if(!err&&!MoveFileExW(tempPath,backupPath,MOVEFILE_REPLACE_EXISTING|MOVEFILE_WRITE_THROUGH)) err=GetLastError();
    return err;
}
static SC_HANDLE openService(DWORD access,SC_HANDLE *sc) {
    *sc=OpenSCManagerW(0,0,SC_MANAGER_CONNECT);
    return *sc?OpenServiceW(*sc,L"wuauserv",access):0;
}
static void refresh(void) {
    Value v; SERVICE_STATUS ss; SC_HANDLE sc=0,s; WCHAR msg[900],until[100];
    DWORD start=99,err=0; BYTE buf[8192]; DWORD need;
    s=openService(SERVICE_QUERY_STATUS|SERVICE_QUERY_CONFIG,&sc);
    ZeroMemory(&ss,sizeof(ss));
    if(s) {
        if(!QueryServiceStatus(s,&ss)) err=GetLastError();
        if(QueryServiceConfigW(s,(QUERY_SERVICE_CONFIGW*)buf,sizeof(buf),&need)) start=((QUERY_SERVICE_CONFIGW*)buf)->dwStartType;
        else err=GetLastError();
        CloseServiceHandle(s);
    } else err=GetLastError();
    if(sc) CloseServiceHandle(sc);
    lstrcpyW(until,L"未设置");
    if(!readValue(2,&v)&&v.exists&&v.type==REG_SZ&&v.size>=2&&v.size=22000?L"11":build>=10240?L"10":build>=7600&&build32) PostMessageW(mainWnd,WM_CLOSE,0,0);
    else if(GetLastError()!=ERROR_CANCELLED) fail(L"管理员启动",GetLastError());
    return FALSE;
}
static void pauseUpdates(void) {
    WCHAR txt[32],msg[500],dt[32],*end; long days; SYSTEMTIME st; FILETIME ft;
    ULARGE_INTEGER u; Backup b; Value v; DWORD err; int i;
    if(build99999) { MessageBoxW(mainWnd,L"请输入 1～99999 的整数天数。",L"天数无效",MB_OK); return; }
    if(!requireAdmin()) return;
    swprintf(msg,L"将写入 %ld 天暂停设置，并备份原值。\n超长暂停不属于微软保证支持的范围，系统可能忽略或重置它。\n\n是否继续？",days);
    if(MessageBoxW(mainWnd,msg,L"确认暂停更新",MB_YESNO|MB_ICONQUESTION)!=IDYES) return;
    err=loadBackup(&b,FALSE); if(err) { fail(L"读取备份",err); return; }
    if(!b.uxActive) {
        for(i=0;idwStartType; b.svcActive=1; err=saveBackup(&b); if(err) goto done;
    }
    err=setServiceStart(s,SERVICE_DISABLED); if(err) goto done;
    if(!ControlService(s,SERVICE_CONTROL_STOP,&ss)) { err=GetLastError(); if(err==ERROR_SERVICE_NOT_ACTIVE) err=0; }
    if(!err) logText(L"更新服务已设为禁用；停止请求已处理。请稍后刷新确认停止状态。");
done:
    CloseServiceHandle(s); CloseServiceHandle(sc);
    if(err) fail(L"停用服务（如部分完成，可恢复备份）",err);
    refresh();
}
static void restore(void) {
    Backup b; DWORD err; int i; SC_HANDLE sc=0,s;
    if(!requireAdmin()) return;
    err=loadBackup(&b,TRUE); if(err) { fail(L"读取备份（未改动系统）",err); return; }
    if(!b.uxActive&&!b.svcActive) { logText(L"备份已恢复，没有待恢复的设置。"); return; }
    if(MessageBoxW(mainWnd,L"将恢复本工具修改前的原值；原先不存在的暂停值将被删除。\n不会清理其他工具的设置。更新服务恢复原启动类型后，可能需要重启电脑。\n\n是否继续？",L"确认恢复备份",MB_YESNO|MB_ICONQUESTION)!=IDYES) return;
    if(b.uxActive) {
        for(i=0;iMAX_PATH-35) { MessageBoxW(0,L"请将程序移到路径较短的文件夹。",L"路径过长",MB_OK);return 1; }
    lstrcpyW(backupPath,path);lstrcatW(backupPath,L"\\UpdatePause.backup");
    lstrcpyW(tempPath,backupPath);lstrcatW(tempPath,L".tmp");
    ZeroMemory(&wc,sizeof(wc));wc.lpfnWndProc=proc;wc.hInstance=inst;wc.lpszClassName=L"NativeUpdatePause";
    wc.hCursor=LoadCursorW(0,IDC_ARROW);wc.hIcon=LoadIconW(inst,MAKEINTRESOURCEW(101));wc.hbrBackground=(HBRUSH)(COLOR_BTNFACE+1);RegisterClassW(&wc);
    font=CreateFontW(-16,0,0,0,FW_NORMAL,0,0,0,DEFAULT_CHARSET,0,0,0,0,L"Microsoft YaHei");
    mainWnd=CreateWindowExW(0,wc.lpszClassName,L"Windows 更新暂停工具 · 轻量兼容版",WS_OVERLAPPED|WS_CAPTION|WS_SYSMENU|WS_MINIMIZEBOX,CW_USEDEFAULT,CW_USEDEFAULT,690,515,0,0,inst,0);
    if(!mainWnd) return 2;
    control(L"STATIC",L"Windows 更新暂停工具",0,22,18,630,28,0);
    control(L"STATIC",L"作者 52pojie[url=home.php?mod=space&uid=632564]@yagiza[/url] 2026.12.14",SS_RIGHT,300,20,340,24,0);
    statusWnd=control(L"STATIC",L"",0,22,58,630,83,0);
    control(L"STATIC",L"暂停天数（Windows 10 / 11）：",0,22,155,280,26,0);
    daysWnd=control(L"EDIT",L"3650",WS_BORDER|ES_NUMBER|WS_TABSTOP,310,151,115,28,0);
    control(L"BUTTON",L"按天暂停",WS_TABSTOP,440,150,200,32,101);
    control(L"BUTTON",L"停用更新服务",WS_TABSTOP,22,202,195,36,102);
    control(L"BUTTON",L"恢复修改前设置",WS_TABSTOP,232,202,195,36,103);
    control(L"BUTTON",L"刷新状态",WS_TABSTOP,442,202,198,36,104);
    control(L"STATIC",L"Win7：使用服务控制，无按天暂停。Win10/11：可按天暂停或控制服务。\r\n首次修改前备份在 EXE 同目录，请保留备份文件以便恢复。",0,22,255,630,52,0);
    logWnd=control(L"EDIT",L"",WS_BORDER|ES_MULTILINE|ES_READONLY|WS_VSCROLL|ES_AUTOVSCROLL,22,320,618,130,0);
    if(build0) { if(!IsDialogMessageW(mainWnd,&msg)) { TranslateMessage(&msg);DispatchMessageW(&msg); } }
    DeleteObject(font);return 0;
}

---

[查看原文](https://www.52pojie.cn/thread-2142582-1-1.html)
