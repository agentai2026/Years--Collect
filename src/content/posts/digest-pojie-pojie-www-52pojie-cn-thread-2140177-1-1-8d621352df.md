---
title: "局域网学生成绩检测系统"
published: 2026-11-28
description: "机房仅需局域网即可检测学生成绩。流程：准备好考生名单和题库，一、运行“0.启动 教师端.bat”自动运行服务器脚本，防火墙须放行，杀毒、安全软件误杀服务器请退出安全软件，确保服务器脚本窗口正常运行；二、测验设 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hsxxtgl"
sourceLink: "https://www.52pojie.cn/thread-2140177-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140177-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

    机房仅需局域网即可检测学生成绩。流程：准备好考生名单和题库，一、运行“0.启动 教师端.bat”自动运行服务器脚本，防火墙须放行，杀毒、安全软件误杀服务器请退出安全软件，确保服务器脚本窗口正常运行；二、测验设置：模式、信息核对项、等级评价、组卷与计分等；三、导入学生名单；四、导入题库；五、开始考试，将教师端显示的考场链接分发至学生机，学生用浏览器打开即可。服务器运行窗口：

![](https://static.52pojie.cn/static/image/common/none.gif)

**016.jpg** *(48.41 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIwN3xmNmQ3MjNhNnwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:34 上传

    功能介绍：学生极简登录答题，仅用鼠标、无须键盘，不用管Num Lock灯亮不亮。随机抽题、乱序防作弊、三种模式，前二种学生可查看错题和得分情况，教师可查看每个人的答题详情。读题功能，低年级学生识字量不多也可顺利答题。卷面分析帮助教师精准施教。

    服务端代码（须Win 10以上系统自带的PowerShell）：
[PowerShell] *纯文本查看* *复制代码*
# 本地考试服务器 v5 · Windows 自带 PowerShell · 零安装 · 纯局域网
# v5 新增：考场号登记与下发（配套教师端 v4.32+ / 学生端 v5.25+）
#   POST /api/announce {room,venue}   教师端登记（内存 + 本地 json 落盘）
#   GET  /api/info                    返回 {ok,ip,port,room,venue}，学生端免输入识别考场号
#   OPTIONS 预检 + 全局 CORS 头        兼容 file:// 场景跨源访问
#   登记持久化到脚本同目录「考场登记.json」，服务重启不丢
# v3 修复保留：
#   ① BeginInvoke 误用 2 参重载导致服务崩溃 → 恢复无参调用 + 运行空间池 + 完成自动回收
#   ② 教师 SSE 通道误传整数导致通道失效 → 改为携带队列的条目对象
#   ③ 教师重连时回放缓冲裁剪到最近 200 条，避免全量重放
#   ④ 接收循环包 try/catch，单连接异常不再拖垮整个服务
$ErrorActionPreference='Stop'

$srv=$null;$port=0
foreach($p in 8000..8009){
  try{ $t=New-Object System.Net.Sockets.TcpListener([Net.IPAddress]::Any,$p); $t.Start(); $srv=$t;$port=$p;break }catch{}
}
if(-not $srv){ Write-Host 'Ports 8000-8009 all busy.'; exit 1 }

$root=Split-Path -Parent $MyInvocation.MyCommand.Path

$state=[hashtable]::Synchronized(@{})
$state.TQ=[System.Collections.Concurrent.ConcurrentQueue[string]]::new()
$state.STU=[System.Collections.Concurrent.ConcurrentDictionary[string,object]]::new()
$state.TGEN=0
$state.ROOM=[hashtable]::Synchronized(@{room='';venue=''})

# 启动时恢复上次登记（考场登记.json 与本脚本同目录）
$regPath=Join-Path $root '考场登记.json'
if(Test-Path -LiteralPath $regPath){
  try{
    $r=ConvertFrom-Json ([IO.File]::ReadAllText($regPath,[Text.Encoding]::UTF8))
    if($r.room){$state.ROOM.room=[string]$r.room}
    if($r.venue){$state.ROOM.venue=[string]$r.venue}
  }catch{}
}

$handler=@'
param($client,$root,$state)
$enc=[Text.Encoding]::UTF8
$utf8nb=New-Object System.Text.UTF8Encoding($false)
$regPath=Join-Path $root '考场登记.json'
function SB($s,[byte[]]$b){ $s.Write($b,0,$b.Length); $s.Flush() }
function RT($s,$code,$ct,$text){
  $b=$enc.GetBytes($text)
  $h=[Text.Encoding]::ASCII.GetBytes("HTTP/1.1 $code`r`nContent-Type: $ct; charset=utf-8`r`nContent-Length: $($b.Length)`r`nCache-Control: no-store`r`nAccess-Control-Allow-Origin: *`r`nConnection: close`r`n`r`n")
  SB $s $h; SB $s $b
}
function PUSH($to,[string]$json){
  if($to -eq 'teacher'){ $state.TQ.Enqueue($json); return }
  if($to -eq 'all'){ foreach($kv in $state.STU.ToArray()){ try{$kv.Value.Q.Enqueue($json)}catch{} }; return }
  $e=$null
  if($state.STU.TryGetValue([string]$to,[ref]$e)){ try{$e.Q.Enqueue($json)}catch{} }
}
function SSEHDR($s){
  $h=[Text.Encoding]::ASCII.GetBytes("HTTP/1.1 200 OK`r`nContent-Type: text/event-stream; charset=utf-8`r`nCache-Control: no-cache`r`nConnection: close`r`n`r`n")
  SB $s $h
  SB $s ([Text.Encoding]::ASCII.GetBytes("retry: 3000`n`n"))
}
function SSE($ns,$entry,$kind,$key){
  try{ SSEHDR $ns }catch{ return }
  $myGen=$entry.Gen
  $ka=[Diagnostics.Stopwatch]::StartNew()
  try{
    while($true){
      if($kind -eq 'teacher'){ if($state.TGEN -ne $myGen){ return } }
      else{ $e2=$null
        if(-not $state.STU.TryGetValue($key,[ref]$e2)){ return }
        if($e2.Gen -ne $myGen){ return } }
      $msg=$null
      if($entry.Q.TryDequeue([ref]$msg)){
        SB $ns ($enc.GetBytes("data: $msg`n`n")); $ka.Restart()
      }else{
        if($ka.ElapsedMilliseconds -ge 10000){ $ka.Restart(); SB $ns ([Text.Encoding]::ASCII.GetBytes(": ka`n`n")) }
        Start-Sleep -Milliseconds 120
      }
    }
  }catch{}
}
try{
  $client.NoDelay=$true
  $client.SendTimeout=15000
  $ns=$client.GetStream()
  $buf=New-Object System.Collections.Generic.List[byte]
  $tmp=New-Object byte[] 65536
  $he=-1;$hs=''
  while($he -lt 0){ $rd=$ns.Read($tmp,0,$tmp.Length); if($rd -le 0){return}
    for($i=0;$i -lt $rd;$i++){$buf.Add($tmp[$i])}
    $hs=[Text.Encoding]::ASCII.GetString($buf.ToArray()); $he=$hs.IndexOf("`r`n`r`n") }
  $rl=($hs.Substring(0,$he) -split "`r`n")[0]; $pp=$rl -split ' '
  if($pp.Count -lt 2){return}
  $method=$pp[0]; $full=$pp[1]
  $iq=$full.IndexOf('?'); if($iq -ge 0){$path=$full.Substring(0,$iq);$qs=$full.Substring($iq+1)}else{$path=$full;$qs=''}
  $cl=0
  foreach($l in ($hs.Substring(0,$he) -split "`r`n")){ if($l -match '(?i)^content-length:\s*(\d+)'){$cl=[int]$matches[1]} }
  $body=''
  if($cl -gt 0 -and $cl -lt 4194304){
    $need=$he+4+$cl
    while($buf.Count -lt $need){ $rd=$ns.Read($tmp,0,[Math]::Min($tmp.Length,$need-$buf.Count)); if($rd -le 0){break}; for($i=0;$i -lt $rd;$i++){$buf.Add($tmp[$i])} }
    $arr=$buf.ToArray(); if($buf.Count -ge $need){ $body=$enc.GetString($arr,$he+4,$cl) }
  }
  if($method -eq 'OPTIONS'){
    $h=[Text.Encoding]::ASCII.GetBytes("HTTP/1.1 204 No Content`r`nAccess-Control-Allow-Origin: *`r`nAccess-Control-Allow-Methods: GET,POST,OPTIONS`r`nAccess-Control-Allow-Headers: Content-Type`r`nConnection: close`r`n`r`n")
    SB $ns $h; return }
  if($method -eq 'POST' -and $path -eq '/api/announce'){
    $o=$null
    try{ if($body){$o=ConvertFrom-Json $body} }catch{ $o=$null }
    $rm=if($o -and $o.room){([string]$o.room).Trim()}else{''}
    $vn=if($o -and $o.venue){([string]$o.venue).Trim()}else{''}
    if($rm){ $state.ROOM.room=$rm }
    if($vn){ $state.ROOM.venue=$vn }
    try{
      $pj=@{room=[string]$state.ROOM.room;venue=[string]$state.ROOM.venue}|ConvertTo-Json -Compress
      [IO.File]::WriteAllText($regPath,$pj,$utf8nb)
    }catch{}
    $rj=@{ok=1;room=[string]$state.ROOM.room;venue=[string]$state.ROOM.venue}|ConvertTo-Json -Compress
    RT $ns '200 OK' 'application/json' $rj
    return }
  if($method -eq 'POST' -and $path -eq '/api/send'){
    try{ $o=ConvertFrom-Json $body; $to=[string]$o.to; if(-not $to){$to='teacher'}
      $mj=$o.msg|ConvertTo-Json -Compress -Depth 25
      PUSH $to $mj
      RT $ns '200 OK' 'application/json' '{"ok":1}' }
    catch{ RT $ns '400 Bad Request' 'application/json' '{"ok":0}' }
    return }
  if($method -eq 'GET'){
    if($path -eq '/api/ping'){ RT $ns '200 OK' 'application/json' '{"ok":1}'; return }
    if($path -eq '/api/info'){
      $rj=@{ok=1;ip=[string]$state.IP;port=[int]$state.PORT;room=[string]$state.ROOM.room;venue=[string]$state.ROOM.venue}|ConvertTo-Json -Compress
      RT $ns '200 OK' 'application/json' $rj; return }
    if($path -eq '/events'){
      if($qs -match '(^|&)as=teacher(&|$)'){
        $state.TGEN=$state.TGEN+1
        $tmp2=New-Object System.Collections.Generic.List[string]
        $mm=$null
        while($state.TQ.TryDequeue([ref]$mm)){ $tmp2.Add($mm) }
        $keep=$tmp2
        if($keep.Count -gt 200){ $keep=$keep.GetRange($keep.Count-200,200) }
        foreach($m in $keep){ $state.TQ.Enqueue($m) }
        $te=@{ Q=$state.TQ; Gen=$state.TGEN }
        SSE $ns $te 'teacher' $null
        return }
      $cid=$null
      foreach($kv in $qs -split '&'){ if($kv -like 'cid=*'){ $cid=[Uri]::UnescapeDataString($kv.Substring(4)) } }
      if($cid){
        $ne=@{ Q=(New-Object 'System.Collections.Concurrent.ConcurrentQueue[string]'); Gen=0 }
        $e=$state.STU.GetOrAdd($cid,$ne)
        $e.Gen=$e.Gen+1
        SSE $ns $e 'student' $cid
        return }
      RT $ns '400 Bad Request' 'application/json' '{"ok":0}'; return }
    $kw=''; if($path -in @('/','/index.html','/teacher')){$kw='t'} elseif($path -in @('/student','/student.html')){$kw='s'}
    if($kw){
      $file=$null
      Get-ChildItem -Path $root -Filter *.html -File -ErrorAction SilentlyContinue | ForEach-Object {
        if(-not $file){ if($kw -eq 't' -and $_.Name -like '*教师端*'){$file=$_.FullName}
          if($kw -eq 's' -and $_.Name -like '*学生端*'){$file=$_.FullName} } }
      if($file){ $b=[IO.File]::ReadAllBytes($file)
        $h=[Text.Encoding]::ASCII.GetBytes("HTTP/1.1 200 OK`r`nContent-Type: text/html; charset=utf-8`r`nContent-Length: $($b.Length)`r`nCache-Control: no-store`r`nConnection: close`r`n`r`n")
        SB $ns $h; SB $ns $b }
      else{ RT $ns '200 OK' 'text/html' '未找到页面文件：请把「教师端…html」「学生端…html」与本程序放在同一文件夹。

' }
      return }
  }
  RT $ns '404 Not Found' 'application/json' '{"ok":0}'
}catch{}finally{ try{$client.Close()}catch{} }
'@

function Get-LanIP(){
  try{ $s=New-Object System.Net.Sockets.Socket([Net.Sockets.AddressFamily]::InterNetwork,[Net.Sockets.SocketType]::Dgram,[Net.Sockets.ProtocolType]::Udp)
    $s.Connect('10.255.255.255',1); $ip=$s.LocalEndPoint.Address.ToString(); $s.Close(); return $ip }
  catch{ return '127.0.0.1' }
}
$ip=Get-LanIP; $state.IP=$ip; $state.PORT=$port
Write-Host '======================================================'
Write-Host ' 本地考试服务器 v5 已启动(纯局域网 · 零安装 · 不联网)' -ForegroundColor Yellow
if($state.ROOM.room){ Write-Host (" 当前登记考场：{0} {1}" -f $state.ROOM.room,$state.ROOM.venue)  -ForegroundColor Blue}
else{ Write-Host ' 考场号：等待教师端打开后自动登记（教师端 v4.31+）' -ForegroundColor Red}
Write-Host (" 教师端：http://{0}:{1}/" -f $ip,$port) -ForegroundColor Yellow
if($state.ROOM.room){ Write-Host (" 考生端：http://{0}:{1}/student?room={2}" -f $ip,$port,$state.ROOM.room) -ForegroundColor Green}
else{ Write-Host (" 考生端：教师端/student?room=????(以教师下发为准)") -ForegroundColor Red}
#Write-Host (" 考生端：http://{0}:{1}/student?room={2}" -f $ip,$port,$state.ROOM.room) -ForegroundColor Green
Write-Host ' 请保持本窗口开启(可最小化)；防火墙拦截请点"允许访问"' -ForegroundColor Blue
Write-Host " 考试服务无异常，正常运行中……" -ForegroundColor Yellow
Write-Host '======================================================'
try{ Start-Process ("http://127.0.0.1:{0}/" -f $port) }catch{}

# 运行空间池：复用执行环境；连接数上限 200，足够一个考场
$pool=[runspacefactory]::CreateRunspacePool(1,200)
$pool.Open()
$active=[System.Collections.ArrayList]::Synchronized((New-Object System.Collections.ArrayList))
$cnt=0
while($true){
  try{
    $c=$srv.AcceptTcpClient()
    $ps=[powershell]::Create()
    $ps.RunspacePool=$pool
    [void]$ps.AddScript($handler).AddArgument($c).AddArgument($root).AddArgument($state)
    $iar=$ps.BeginInvoke()          # ★ 无参重载——v3 修复点
    [void]$active.Add(@{PS=$ps;IAR=$iar})
    $cnt++
    if(($cnt % 8) -eq 0){           # 每接 8 个连接回收一次已完成的实例
      foreach($it in @($active.ToArray())){
        if($it.IAR.IsCompleted){
          try{ [void]$it.PS.EndInvoke($it.IAR) }catch{}
          try{ $it.PS.Dispose() }catch{}
          [void]$active.Remove($it)
        }
      }
    }
  }catch{ Start-Sleep -Milliseconds 300 }
}

运行界面：

![](https://static.52pojie.cn/static/image/common/none.gif)

**001.jpg** *(84.86 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxMHw4MTNjN2RkN3wxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**002.jpg** *(81.03 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxMXw5ZTQ2NTE0NXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**003.jpg** *(131.54 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxMnxjM2E5YWE1NXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**004.jpg** *(159.6 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxM3xhNDVhMDQ2OXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**005.jpg** *(78.01 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxNHwyOWJjNzE2N3wxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**006.jpg** *(126.45 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxNXw5ZDg0OGQwM3wxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**007.jpg** *(164.39 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxNnxmZDYyYmVkZnwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**008.jpg** *(216.54 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxN3xiOGUxZjY3YXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**009.jpg** *(196.67 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxOHw5OGU5NGFlNXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**010.jpg** *(212.85 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIxOXw3MmI4NDExM3wxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**011.jpg** *(245.15 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIyMHw4Y2UxOTZmOXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**012.jpg** *(239.77 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIyMXw5NTU5YzcxOXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**013.jpg** *(220.34 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIyMnw4OWRlODBiNHwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**014.jpg** *(217.29 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIyM3w1MDBjYmE2OHwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**015.jpg** *(222.76 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=Mjg5OTIyNHw1YWYyYmVjNXwxNzk1OTIxNjU4fDB8MjE0MDE3Nw%3D%3D&nothumb=yes)

2026-11-28 21:37 上传

     下载地址：https://zbzj.lanzout.com/iFTQ04g9h0fc

        请免费评分鼓励。

---

[查看原文](https://www.52pojie.cn/thread-2140177-1-1.html)
