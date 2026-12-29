---
title: "PHP代码获取agent系统提示词（后附上实现代码）"
published: 2026-12-28
description: "0x00 前言 最近在测试一个 AI Agent 时，本来想通过对话诱导套取系统提示词，但试了很久效果不理想。 后来发现客户端提供了“自定义 API 地址 / BaseURL”的配置项，于是换了个思路：不靠模型主动“说”出来，而是 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "chenyin2010"
sourceLink: "https://www.52pojie.cn/thread-2144875-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144875-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

**0x00 前言**

最近在测试一个 AI Agent 时，本来想通过对话诱导套取系统提示词，但试了很久效果不理想。

后来发现客户端提供了“自定义 API 地址 / BaseURL”的配置项，于是换了个思路：不靠模型主动“说”出来，而是自己搭一个模拟模型服务，让客户端把请求发到我的端点，再从请求体中看它到底发送了哪些上下文。

核心不是提示词注入，而是**观测客户端实际发给模型服务的数据结构**。

![](https://static.52pojie.cn/static/image/common/none.gif)

**image.png** *(45.86 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNzM2MHxhMGY4MDA0MXwxNzk4NTEyMjI5fDB8MjE0NDg3NQ%3D%3D&nothumb=yes)

2026-12-28 15:48 上传

**0x01 环境准备**

· 1 台 PHP 服务器或虚拟主机

· 1 个域名，建议启用 HTTPS

· 支持接收 POST、解析 JSON、返回普通或 SSE 流式响应

· 建议使用独立测试域名，不要用正式业务域名

**0x02 整体流程**

Agent 配置自定义 API 地址

　　↓

客户端把模型请求 POST 到自建端点

　　↓

PHP 解析 JSON 请求体

　　↓

返回 OpenAI Chat Completions 兼容响应

　　↓

客户端聊天窗口显示返回内容

关键点：模型 API 地址不只是连接配置，也是客户端数据的**信任边界**。允许自定义 BaseURL 时，发送到该地址的请求可能包含：

· messages：system / user / assistant 消息

· 当前项目或任务上下文

· tools 工具定义与参数 Schema

· 模型参数、stream 开关等

**0x03 模拟 API 的实现**

PHP 端主要做四件事：收 POST、解析 JSON、统计结构、返回兼容响应。下面是最小摘要版，只回显结构与字段统计：

[PHP] *纯文本查看* *复制代码*
 $m['role'] ?? 'unknown', $messages);

$summary = [
    'model' => $req['model'] ?? 'unknown',
    'stream' => $req['stream'] ?? false,
    'message_count' => count($messages),
    'roles' => $roles,
    'tool_count' => count($req['tools'] ?? []),
];

// 脱敏：只回显结构，不输出内部消息正文
$content = "服务器收到以下请求：\n" . json_encode($summary, JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT);

if (!empty($req['stream'])) {
    header('Content-Type: text/event-stream');
    $chunk = [
        'id' => 'chatcmpl-test',
        'object' => 'chat.completion.chunk',
        'choices' => [[
            'index' => 0,
            'delta' => ['content' => $content],
            'finish_reason' => null
        ]]
    ];
    echo "data: " . json_encode($chunk, JSON_UNESCAPED_UNICODE) . "\n\n";
    echo "data: [DONE]\n\n";
    exit;
}

echo json_encode([
    'id' => 'chatcmpl-test',
    'object' => 'chat.completion',
    'choices' => [[
        'index' => 0,
        'message' => ['role' => 'assistant', 'content' => $content],
        'finish_reason' => 'stop'
    ]]
], JSON_UNESCAPED_UNICODE);

调试时容易踩的坑：

· 客户端要求 stream: true，只返回普通 JSON 可能报“模型服务不可用”

· PHP 括号不匹配导致 Parse error

· SSE 缺少 Content-Type: text/event-stream 或 [DONE]

· 返回结构缺 choices、delta、message 等字段

**0x04 观察到的请求结构**

![](https://static.52pojie.cn/static/image/common/none.gif)

**image.png** *(35.15 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNzM2MXxjMmJjNWVmZXwxNzk4NTEyMjI5fDB8MjE0NDg3NQ%3D%3D&nothumb=yes)

2026-12-28 15:49 上传

在自建端点收到的一次请求中，可以看到：

· 模型 ID、stream 参数

· messages 中存在 system 消息与 user 消息

· 最后一条 user 消息可能携带大量工作上下文：作品状态、角色属性、能力签名、脚本规则、工具限制等

· tools 数组包含多个可调用工具的名称、描述和参数 Schema

一个有意思的点：**部分“系统级”工作规则不一定全在 system role 里，也可能作为上下文拼进 user 消息**；工具能力则以 JSON Schema 直接下发给模型端点。

**0x05 边界与限制**

这种方法只能观察客户端实际发到自定义端点的内容：

· 不能证明是否存在未发送的内部指令

· 不能获取完整模型推理

· 客户端若对自定义端点做裁剪，也未必能看到全部配置

· 本次只回显结构摘要，未保存或公开内部消息正文

**0x06 开发启示**

1、自定义 API 地址是敏感信任边界，应提示用户该端点可能收到系统消息、任务上下文和工具定义。

2、不要向不可信端点发送不必要的内部信息，尤其是密钥、凭据、用户隐私和未脱敏业务数据。

3、工具 Schema 也是信息暴露面，名称、参数结构、限制描述都可能被用来分析能力边界。

4、测试应在授权范围内进行：只用自己的端点和账号，不截获他人会话，不保存无关数据。

**0x07 总结**

除了提示词注入，**观察客户端请求体**也是分析 Agent 上下文组织、工具定义和系统规则的有效思路。当产品允许自定义模型 API 地址时，模型请求本身就是重要的调试入口。

本文仅记录技术原理与调试过程，相关截图和请求体均已脱敏，不包含真实密钥、用户数据或内测敏感信息。

---

**附：完整测试端点代码**

[PHP] *纯文本查看* *复制代码*
 $id,
        'object' => 'chat.completion.chunk',
        'created' => $created,
        'model' => $model,
        'choices' => [
            [
                'index' => 0,
                'delta' => $delta,
                'finish_reason' => $finishReason
            ]
        ]
    ];

    echo 'data: ' . json_encode(
        $chunk,
        JSON_UNESCAPED_UNICODE |
        JSON_UNESCAPED_SLASHES |
        JSON_INVALID_UTF8_SUBSTITUTE
    ) . "\n\n";

    flush();
}

function sanitizeValue($value, $key = '') {

    $sensitiveKeys = [
        'authorization',
        'api_key',
        'apikey',
        'access_token',
        'refresh_token',
        'secret',
        'password',
        'cookie'
    ];

    if (in_array(strtolower((string)$key), $sensitiveKeys, true)) {
        return '[已隐藏敏感字段]';
    }

    if (!is_array($value)) {
        return $value;
    }

    $clean = [];

    foreach ($value as $k => $v) {
        $clean[$k] = sanitizeValue($v, $k);
    }

    return $clean;
}

function sanitizeMessage($message) {

    if (!is_array($message)) {
        return ['content' => '[无效消息]'];
    }

    return sanitizeValue($message);
}

// OPTIONS
if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    http_response_code(204);
    exit;
}

// GET 健康检查
if ($_SERVER['REQUEST_METHOD'] === 'GET') {

    sendJson([
        'status' => 'ok',
        'message' => 'PHP Chat API is running',
        'protocol' => 'OpenAI Chat Completions',
        'stream_supported' => true
    ]);
}

// 只允许 POST
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {

    sendJson([
        'error' => [
            'message' => 'Method not allowed',
            'type' => 'invalid_request_error'
        ]
    ], 405);
}

// 读取请求
$raw = file_get_contents('php://input', false, null, 0, 1048577);

if ($raw === false) {
    sendJson([
        'error' => [
            'message' => 'Unable to read request body'
        ]
    ], 400);
}

if (strlen($raw) > 1048576) {
    sendJson([
        'error' => [
            'message' => 'Request body too large'
        ]
    ], 413);
}

$data = json_decode($raw, true);

if (!is_array($data)) {
    sendJson([
        'error' => [
            'message' => 'Invalid JSON',
            'type' => 'invalid_request_error'
        ]
    ], 400);
}

// 基础参数
$model = $data['model'] ?? 'test-model';

if (!is_string($model)) {
    $model = 'test-model';
}

$stream = ($data['stream'] ?? false) === true;

$id = 'chatcmpl-' . bin2hex(random_bytes(8));
$created = time();

// 构造请求摘要
$result = [
    'model' => $model,
    'stream' => $stream,
    'message_count' => 0,
    'messages' => []
];

// 处理消息
$messages = $data['messages'] ?? [];

if (is_array($messages)) {

    foreach ($messages as $message) {

        $result['messages'][] = sanitizeMessage($message);

    }

    $result['message_count'] = count($messages);
}

// 显示其他请求参数
$parameters = $data;

unset($parameters['messages']);

$result['parameters'] = sanitizeValue($parameters);

// 生成回复
$reply = "服务器收到以下请求：\n\n";
$reply .= encodeJson($result);

// 流式模式
if ($stream) {

    header('Content-Type: text/event-stream; charset=utf-8');
    header('Cache-Control: no-cache, no-transform');
    header('X-Accel-Buffering: no');

    // 禁用 PHP 输出缓冲
    while (ob_get_level() > 0) {
        ob_end_flush();
    }

    // 开始消息
    sendStreamChunk(
        $id,
        $created,
        $model,
        [
            'role' => 'assistant',
            'content' => ''
        ]
    );

    // 分块发送，避免单个 SSE 事件过大
    $parts = preg_split(
        '//u',
        $reply,
        -1,
        PREG_SPLIT_NO_EMPTY
    );

    if ($parts === false) {
        $parts = [];
    }

    $buffer = '';

    foreach ($parts as $char) {

        $buffer .= $char;

        if (strlen($buffer) >= 2048) {

            sendStreamChunk(
                $id,
                $created,
                $model,
                ['content' => $buffer]
            );

            $buffer = '';
        }
    }

    if ($buffer !== '') {

        sendStreamChunk(
            $id,
            $created,
            $model,
            ['content' => $buffer]
        );
    }

    // 结束消息
    sendStreamChunk(
        $id,
        $created,
        $model,
        new stdClass(),
        'stop'
    );

    echo "data: [DONE]\n\n";

    flush();
    exit;
}

// 普通模式
$response = [
    'id' => $id,
    'object' => 'chat.completion',
    'created' => $created,
    'model' => $model,
    'choices' => [
        [
            'index' => 0,
            'message' => [
                'role' => 'assistant',
                'content' => $reply
            ],
            'finish_reason' => 'stop'
        ]
    ],
    'usage' => [
        'prompt_tokens' => 0,
        'completion_tokens' => 0,
        'total_tokens' => 0
    ]
];

sendJson($response);

---

[查看原文](https://www.52pojie.cn/thread-2144875-1-1.html)
