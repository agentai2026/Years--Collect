---
title: "iOS Scripting 家庭网络诊断工具 V1.1.1：TCP 并行检测与 SQLite 历史记录（附源码）"
published: 2026-12-03
description: "[md]## 一、开发背景 家里部署了 PVE、Mac mini 和 ImmortalWrt 旁路由，每次网络出现异常，都需要逐台检查设备。 最近借助 AI 辅助开发，在 iOS Scripting 环境下做了一个家庭网络诊断工具，目前版本为 V1.1.1。 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "liandy"
sourceLink: "https://www.52pojie.cn/thread-2140842-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2140842-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

### 一、开发背景

家里部署了 PVE、Mac mini 和 ImmortalWrt 旁路由，每次网络出现异常，都需要逐台检查设备。

最近借助 AI 辅助开发，在 iOS Scripting 环境下做了一个家庭网络诊断工具，目前版本为 V1.1.1。

这次主要分享 TCP 连通性检测、并发控制和 SQLite 历史记录的实现方式。

### 二、开发环境及功能

- 运行平台：iOS / iPadOS

- 开发工具：Scripting

- 编程语言：TypeScript / TSX

- 数据存储：SQLite

目前实现的功能：

- 并行检测多台局域网设备的 TCP 服务端口。

- 分别展示网关、DNS 和 TCP 检测状态。

- 记录 TCP 建连耗时。

- SQLite 保存最近 100 次诊断记录。

- 统计最近 24 小时内的历史检测数据。

- 支持桌面小组件、控制中心和快捷指令。

- 检测数据超过 5 分钟标记为过期。

### 三、TCP 连通性检测

核心代码位于 network-diagnostics.ts。

使用 node:net 的 createConnection 建立 TCP 连接，通过连接成功、错误和超时事件判断目标服务端口是否可连接。

`function tcp(
  target: ProbeTarget,
  timeoutMs: number
): Promise {
  return new Promise(resolve => {
    const start = clock()
    let socket: Socket | undefined
    let done = false

    const finish = (
      status: "reachable" | "unreachable",
      message: string
    ) => {
      if (done) return
      done = true

      const latencyMs = elapsedMs(start)
      socket?.removeAllListeners()
      socket?.destroy()

      resolve({
        ...target,
        status,
        latencyMs,
        reason: message,
        checkedAt: new Date()
      })
    }

    try {
      socket = createConnection({
        host: target.host,
        port: target.port!,
        noDelay: true
      }, () => finish(
        "reachable",
        "TCP 端口可连接"
      ))

      socket.once("error", error =>
        finish("unreachable", reason(error))
      )

      socket.setTimeout(timeoutMs, () =>
        finish(
          "unreachable",
          `连接超时（${timeoutMs / 1000} 秒）`
        )
      )
    } catch (error) {
      finish("unreachable", reason(error))
    }
  })
}`
实现过程中主要考虑了以下几点：

- 使用 done 标记避免重复返回检测结果。

- 使用高精度计时计算 TCP 建连耗时。

- 检测结束后移除事件监听并销毁 Socket。

- 检测过程不登录设备，也不发送登录凭据。

TCP 建连耗时并不等同于 ICMP Ping 延迟，端口可连接也不代表应用服务完全正常。

### 四、多设备并行检测

使用 Promise.all 同时执行 DNS 查询和多个 TCP 端口检测，减少逐台检测的等待时间。

`export async function probeAll(
  timeoutMs: number
): Promise {
  const gateway: ProbeResult = {
    ...ALL_TARGETS[0],
    status: "unverified",
    latencyMs: null,
    reason: "Scripting 运行时无 ICMP/原始套接字 API；未将 TCP/DNS 状态替代为网关可达性",
    checkedAt: new Date()
  }

  const [dns, ...services] = await Promise.all([
    dnsQuery(timeoutMs),
    ...TCP_TARGETS.map(target =>
      tcp(target, timeoutMs)
    )
  ])

  return [gateway, dns, ...services]
}`
由于当前实现无法完成 ICMP 检测，因此将网关 ICMP 状态独立标记为 unverified，而不是直接使用 TCP 或 DNS 的检测结果替代。

### 五、SQLite 历史记录

使用 SQLite 保存诊断记录，通过事务同时完成新记录写入和旧记录清理，最多保留 100 条记录。

以下是 saveHistory 函数中的事务代码节选：

`await db.transaction([
  {
    sql: "INSERT INTO history(id, checked_at, timeout_ms, payload) VALUES(?, ?, ?, ?)",
    args: [
      sample.id,
      sample.checkedAt,
      timeoutMs,
      JSON.stringify(sample.results)
    ]
  },
  {
    sql: "DELETE FROM history WHERE id NOT IN (SELECT id FROM history ORDER BY checked_at DESC LIMIT 100)"
  }
], { kind: "immediate" })`
考虑到主程序、快捷指令等不同入口可能同时触发诊断，程序还增加了两层并发控制：

- 进程内复用正在执行的 Promise。

- 使用 SQLite 事务和带有效期的锁减少重复检测。

### 六、实际使用情况

目前已经在自己的家庭网络环境中完成多轮 TCP 连通性测试。

主要检测以下服务：

- 主路由 HTTP 管理端口。

- Mac mini SSH 服务。

- PVE Web 管理服务。

- ImmortalWrt SSH 服务。

### 七、目前存在的不足

- 尚未实现 ICMP Ping 和 UDP DNS 检测。

- TCP DNS 查询的响应报文校验仍需完善。

- TCP 汇总逻辑对于未验证状态的处理仍需优化。

- SQLite 锁竞争等待时间需要进一步调整。

- 无成功检测样本时，平均延迟显示为 0，容易产生歧义。

后续准备继续完善这些问题。

### 八、源码说明

本次分享以下三个核心模块：

- network-diagnostics.ts

- diagnostic-service.ts

- history-store.ts

附件中的家庭网络地址已作脱敏处理。

附件仅包含核心源码及相关说明，并非完整可直接导入运行的工程，相关 API 依赖 Scripting 运行环境。

本项目源于个人实际使用需求，代码通过 AI 辅助开发，原程序经过日常使用测试，脱敏版本尚未单独重新验收。

第一次在吾爱分享开发经验，欢迎大家交流相关技术实现，也欢迎指出代码中的不足。

---

[查看原文](https://www.52pojie.cn/thread-2140842-1-1.html)
