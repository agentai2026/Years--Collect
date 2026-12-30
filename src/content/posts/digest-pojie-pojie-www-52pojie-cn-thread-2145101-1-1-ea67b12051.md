---
title: "【浏览器被动接口监听扩展】"
published: 2026-12-29
description: "开发了一个浏览器被动接口监听扩展，支持Chrome / Edge ，预先输入接口路径关键词并开启监听后，手动操作目标网页，扩展会自动记录当前标签页命中的 XHR / Fetch 请求与响应；停止监听后，全部记录可合并导出为一个 JSON ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "ck_young"
sourceLink: "https://www.52pojie.cn/thread-2145101-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2145101-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

开发了一个浏览器被动接口监听扩展，支持Chrome / Edge ， 实现功能是：可预先输入需监测的接口路径关键词并开启监听，手动操作目标网页，扩展会自动记录当前标签页命中的 XHR / Fetch 请求与响应；停止监听后，全部记录可合并导出为一个 JSON 文件。在要获取有反爬性质网站数据的一些特定场景有很大作用，第一次发贴，请多多支持。

关键hook代码如下：

const INSTALL_KEY = Symbol.for('api-capture.hook.v1');

const MAX_RESPONSE_BYTES = CAPTURE_LIMITS.maxResponseBytes;

/** 当前生效的监听配置；默认关闭。 */

let activeConfig: CaptureConfig = {

  enabled: false,

  sessionId: null,

  rules: [],

  redactSensitive: true,

};

let requestCounter = 0;

const hookInstanceId = Math.random().toString(36).slice(2, 8);

function nextRequestId(): string {

  requestCounter += 1;

  return `${hookInstanceId}-${Date.now().toString(36)}-${requestCounter}-${Math.random().toString(36).slice(2, 7)}`;

}

function nowPerf(): number {

  return typeof performance !== 'undefined' && typeof performance.now === 'function' ? performance.now() : Date.now();

}

function emitHookMessage(type: 'HOOK_READY' | 'START' | 'COMPLETE', payload?: HookStartPayload | HookCompletePayload): void {

  try {

    window.postMessage(

      {

        channel: POST_MESSAGE_CHANNEL,

        source: HOOK_SOURCE,

        type,

        ...(payload ? { payload } : {}),

      },

      '*',

    );

  } catch {

    // 插件内部错误不能影响页面

  }

}

function contentTypeFromHeaders(headers: HeaderMap): string {

  return headers['content-type'] ?? '';

}

function isRequestLike(value: unknown): value is Request {

  return typeof Request !== 'undefined' && value instanceof Request;

}

function serializeBinaryLike(value: unknown, contentType: string): ParsedRequestBodyLike | null {

  if (typeof Blob !== 'undefined' && value instanceof Blob) {

    return {

      value: binaryPlaceholder(value instanceof File ? 'File' : 'Blob', value.size, value.type || contentType),

      type: 'binary',

    };

  }

  if (typeof ArrayBuffer !== 'undefined' && value instanceof ArrayBuffer) {

    return { value: binaryPlaceholder('ArrayBuffer', value.byteLength, contentType), type: 'binary' };

  }

  if (typeof ArrayBuffer !== 'undefined' && ArrayBuffer.isView(value)) {

    return {

      value: binaryPlaceholder(value.constructor?.name || 'TypedArray', value.byteLength, contentType),

      type: 'binary',

    };

  }

  if (typeof ReadableStream !== 'undefined' && value instanceof ReadableStream) {

    return { value: binaryPlaceholder('ReadableStream', null, contentType), type: 'binary' };

  }

  return null;

}

/** 同步序列化请求体（XHR body 与 fetch init.body 共用）。 */

function serializeBodySync(body: unknown, contentType: string): ParsedRequestBodyLike {

  if (body === null || body === undefined) return { value: null, type: 'empty' };

  if (typeof body === 'string') {

    return parseTextBody(body, contentType, { allowForm: true });

  }

  if (typeof URLSearchParams !== 'undefined' && body instanceof URLSearchParams) {

    const entries = Array.from(body.entries());

    if (entries.length === 0) return { value: null, type: 'empty' };

    return { value: entriesToObject(entries) as JsonValue, type: 'form' };

  }

  if (typeof FormData !== 'undefined' && body instanceof FormData) {

    return { value: serializeFormData(body), type: 'form', forceType: 'form' } as ParsedRequestBodyLike;

  }

  const binary = serializeBinaryLike(body, contentType);

  if (binary) return binary;

  if (typeof Document !== 'undefined' && body instanceof Document) {

    try {

      return { value: new XMLSerializer().serializeToString(body), type: 'text' };

    } catch {

      return { value: null, type: 'empty' };

    }

  }

  return { value: String(body), type: 'text' };

}

喜欢的可以在这个链接自取https://wwamp.lanzouu.com/b01891ddna    密码:52pj或下载附件

---

[查看原文](https://www.52pojie.cn/thread-2145101-1-1.html)
