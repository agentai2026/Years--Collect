---
title: "mysql数据库剩余空间太大怎么办，当然是拿来存图片和视频了（需要php）"
published: 2027-01-02
description: "压力大肥鱼给我做的，需要php8以上环境和mysql数据库（外部mysql数据库也行），php运行内存需要调大点，推荐512mb 首先连上你的mysql数据库（比如navicat）执行如下命令初始化 [mw_shl_code=sql,true]CREATE DATABASE IF NOT EXISTS `file_sh"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "xiaoyonggaoya"
sourceLink: "https://www.52pojie.cn/thread-2145650-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2145650-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

压力大肥鱼给我做的，需要php8以上环境和mysql数据库（外部mysql数据库也行），php运行内存需要调大点，推荐512mb

首先连上你的mysql数据库（比如navicat）执行如下命令初始化

[SQL] *纯文本查看* *复制代码*
CREATE DATABASE IF NOT EXISTS `file_share`
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;

USE `file_share`;

CREATE TABLE IF NOT EXISTS `files` (
  `id`         CHAR(32)        NOT NULL COMMENT '随机 ID，用于访问链接',
  `orig_name`  VARCHAR(255)    NOT NULL COMMENT '原始文件名',
  `mime_type`  VARCHAR(100)    NOT NULL COMMENT 'MIME 类型',
  `size`       BIGINT UNSIGNED NOT NULL COMMENT '字节数',
  `ext`        VARCHAR(16)     NOT NULL COMMENT '扩展名',
  `is_video`   TINYINT(1)      NOT NULL DEFAULT 0,
  `storage`    ENUM('db','disk') NOT NULL DEFAULT 'db' COMMENT '存储方式',
  `data`       LONGBLOB        NULL COMMENT 'storage=db 时存二进制内容',
  `ip`         VARCHAR(45)     NULL,
  `hits`       INT UNSIGNED    NOT NULL DEFAULT 0,
  `created_at` DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

然后把如下文件放到你的站点目录即可（config.php内的配置自己改一下）

config.php

[PHP] *纯文本查看* *复制代码*
 [
        'host'    => 'localhost', // 数据库地址
        'port'    => 3306, // 数据库端口
        'name'    => 'file_share',
        'user'    => 'root',
        'pass'    => 'root密码，没有留空',
        'charset' => 'utf8mb4',
    ],

    // 'db'   = 文件二进制存入 MySQL（LONGBLOB）
    // 'disk' = 文件存服务器磁盘，数据库只存元数据（大视频更推荐）
    'storage' => 'db',

    // storage=disk 时使用；建议放在 Web 根目录之外
    'disk_dir' => __DIR__ . '/var/www/html/files',

    // 允许的扩展名 => [类型, 期望 MIME]
    'allowed' => [
        'jpg'  => ['image', 'image/jpeg'],
        'jpeg' => ['image', 'image/jpeg'],
        'png'  => ['image', 'image/png'],
        'gif'  => ['image', 'image/gif'],
        'webp' => ['image', 'image/webp'],
        'bmp'  => ['image', 'image/bmp'],
        'mp4'  => ['video', 'video/mp4'],
        'webm' => ['video', 'video/webm'],
        'mov'  => ['video', 'video/quicktime'],
        'm4v'  => ['video', 'video/x-m4v'],
        'ogg'  => ['video', 'video/ogg'],
    ],

    'max_size' => 100 * 1024 * 1024, // 单文件最大 100MB

    // 对外访问域名，例如 https://files.example.com
    // 留空则自动使用当前请求的协议+域名+目录
    'public_base' => '',

    'admin_key' => '1234567890', // 这里改成管理面板登录密码
];

common.php

[PHP] *纯文本查看* *复制代码*
 PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ]);
    }
    return $pdo;
}

function json_out(array $data, int $code = 200): void
{
    http_response_code($code);
    header('Content-Type: application/json; charset=utf-8');
    header('Access-Control-Allow-Origin: *');
    echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    exit;
}

function detect_mime(string $path): string
{
    if (extension_loaded('fileinfo')) {
        $f = new finfo(FILEINFO_MIME_TYPE);
        return $f->file($path) ?: 'application/octet-stream';
    }

    $fh = @fopen($path, 'rb');
    if (!$fh) return 'application/octet-stream';
    $head = (string)fread($fh, 32);
    fclose($fh);

    // 图片
    if (str_starts_with($head, "\xFF\xD8\xFF"))                  return 'image/jpeg';
    if (str_starts_with($head, "\x89PNG\r\n\x1A\n"))            return 'image/png';
    if (str_starts_with($head, 'GIF87a') || str_starts_with($head, 'GIF89a')) return 'image/gif';
    if (str_starts_with($head, 'BM'))                            return 'image/bmp';
    if (str_starts_with($head, 'RIFF') && substr($head, 8, 4) === 'WEBP') return 'image/webp';

    // 视频
    if (substr($head, 4, 4) === 'ftyp')                          return 'video/mp4'; // mp4 / m4v / mov 通用
    if (str_starts_with($head, "\x1A\x45\xDF\xA3"))              return 'video/webm';
    if (str_starts_with($head, 'OggS'))                          return 'video/ogg';

    return 'application/octet-stream';
}

admin.php

[PHP] *纯文本查看* *复制代码*
 true, 'samesite' => 'Lax']);
session_start();

require __DIR__ . '/common.php';

$cfg      = cfg();
$adminKey = (string)($cfg['admin_key'] ?? '');

if ($adminKey === '') {
    http_response_code(500);
    exit('config.php 中未配置 admin_key，请先添加后再访问');
}

$authed     = !empty($_SESSION['admin_ok']);
$loginError = '';

// ---------- 登录 ----------
if (($_SERVER['REQUEST_METHOD'] ?? '') === 'POST' && isset($_POST['login_key'])) {
    if (hash_equals($adminKey, (string)$_POST['login_key'])) {
        session_regenerate_id(true);
        $_SESSION['admin_ok'] = true;
        $authed = true;
    } else {
        $loginError = '密钥错误';
    }
}

// ---------- 登出 ----------
if (($_GET['action'] ?? '') === 'logout') {
    $_SESSION = [];
    session_destroy();
    header('Location: admin.php');
    exit;
}

// ---------- 删除 ----------
if (($_SERVER['REQUEST_METHOD'] ?? '') === 'POST' && isset($_POST['delete_id'])) {
    $isJson = (($_POST['json'] ?? '') === '1');

    // 授权方式：session（页面操作） 或 直接带 key（API 调用）
    $okAuth = $authed || (isset($_POST['key']) && hash_equals($adminKey, (string)$_POST['key']));
    if (!$okAuth) {
        if ($isJson) json_out(['ok' => false, 'msg' => '未授权'], 403);
        http_response_code(403);
        exit('未授权');
    }

    $id = (string)$_POST['delete_id'];
    if (!preg_match('/^[0-9a-f]{32}$/', $id)) {
        if ($isJson) json_out(['ok' => false, 'msg' => '无效 ID'], 400);
        exit('无效 ID');
    }

    try {
        $pdo  = db();
        $stmt = $pdo->prepare('SELECT id, ext, storage FROM files WHERE id = ?');
        $stmt->execute([$id]);
        $row = $stmt->fetch();

        if ($row) {
            if ($row['storage'] === 'disk') {
                $dir  = rtrim($cfg['disk_dir'], '/') . '/' . substr($id, 0, 2);
                $path = $dir . '/' . $id . '.' . $row['ext'];
                if (is_file($path)) @unlink($path);
                @rmdir($dir); // 目录为空时一并清理，非空失败无副作用
            }
            $pdo->prepare('DELETE FROM files WHERE id = ?')->execute([$id]);
        }

        if ($isJson) json_out(['ok' => true, 'id' => $id]);
        header('Location: admin.php');
        exit;
    } catch (Throwable $e) {
        error_log('[admin delete] ' . $e->getMessage());
        if ($isJson) json_out(['ok' => false, 'msg' => $e->getMessage()], 500);
        http_response_code(500);
        exit('删除失败: ' . $e->getMessage());
    }
}

// ---------- 列表数据 ----------
$perPage = 20;
$page    = max(1, (int)($_GET['page'] ?? 1));
$offset  = ($page - 1) * $perPage;

$total   = 0;
$rows    = [];
$dbError = '';

if ($authed) {
    try {
        $pdo   = db();
        $total = (int)$pdo->query('SELECT COUNT(*) FROM files')->fetchColumn();
        $stmt  = $pdo->prepare(
            'SELECT id, orig_name, mime_type, size, ext, is_video, storage, hits, created_at
             FROM files ORDER BY created_at DESC LIMIT ? OFFSET ?'
        );
        $stmt->bindValue(1, $perPage, PDO::PARAM_INT);
        $stmt->bindValue(2, $offset, PDO::PARAM_INT);
        $stmt->execute();
        $rows = $stmt->fetchAll();
    } catch (Throwable $e) {
        $dbError = $e->getMessage();
    }
}

$scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';
$host   = $_SERVER['HTTP_HOST'] ?? 'localhost';
$dirUri = rtrim(str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME'] ?? '/')), '/');
$base   = $cfg['public_base'] !== '' ? rtrim($cfg['public_base'], '/') : $scheme . '://' . $host . $dirUri;

$totalPages = max(1, (int)ceil($total / $perPage));

function h(string $s): string { return htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8'); }
function fmt_size(int $b): string {
    if ($b

文件管理

# 文件管理

      *
      登录

# 文件管理 共  个

    [退出](?action=logout)

    数据库错误：

    还没有文件

          " preload="metadata" muted>

![]()

        ">

           ·
          ·
          · 访问  次

          " readonly>
          复制

            ">
            删除

     1): ?>

         1): ?>[上一页](?page=)

            [](?page=)

        [下一页](?page=)

upload.php

[PHP] 纯文本查看 复制代码
 false, 'msg' => '只接受 POST 请求'], 405);
}

if (empty($_FILES['file'])) {
    json_out(['ok' => false, 'msg' => '没有收到文件（通常是文件超过 php.ini 的 post_max_size / upload_max_filesize 限制）'], 400);
}

$f = $_FILES['file'];

if ($f['error'] !== UPLOAD_ERR_OK) {
    $map = [
        UPLOAD_ERR_INI_SIZE   => '文件超过 php.ini upload_max_filesize 限制',
        UPLOAD_ERR_FORM_SIZE  => '文件超过表单 MAX_FILE_SIZE 限制',
        UPLOAD_ERR_PARTIAL    => '文件只上传了一部分，请重试',
        UPLOAD_ERR_NO_FILE    => '没有选择文件',
        UPLOAD_ERR_NO_TMP_DIR => '服务器缺少临时目录',
        UPLOAD_ERR_CANT_WRITE => '写入磁盘失败',
        UPLOAD_ERR_EXTENSION  => 'PHP 扩展中断了上传',
    ];
    json_out(['ok' => false, 'msg' => $map[$f['error']] ?? '上传失败'], 400);
}

if (!is_uploaded_file($f['tmp_name'])) {
    json_out(['ok' => false, 'msg' => '非法上传'], 400);
}

$size = (int)$f['size'];
if ($size  false, 'msg' => '文件为空'], 400);
}
if ($size > $cfg['max_size']) {
    json_out(['ok' => false, 'msg' => '文件超过大小限制（' . round($cfg['max_size'] / 1048576) . 'MB）'], 400);
}

$orig = (string)$f['name'];
$ext  = strtolower(pathinfo($orig, PATHINFO_EXTENSION));

if ($ext === '' || !isset($cfg['allowed'][$ext])) {
    json_out(['ok' => false, 'msg' => '不允许的文件类型: ' . $ext], 415);
}

[$kind, $expectMime] = $cfg['allowed'][$ext];

$detected = detect_mime($f['tmp_name']);

if ($kind === 'image') {
    if (!str_starts_with($detected, 'image/')) {
        json_out(['ok' => false, 'msg' => '文件内容不是合法的图片'], 415);
    }
    if (@getimagesize($f['tmp_name']) === false) {
        json_out(['ok' => false, 'msg' => '图片解析失败'], 415);
    }
    $mime = $detected;
} else {
    if (str_starts_with($detected, 'video/')) {
        $mime = $detected;
    } elseif ($detected === 'application/octet-stream' || $detected === '') {
        $mime = $expectMime;
    } else {
        json_out(['ok' => false, 'msg' => '文件内容不是合法的视频'], 415);
    }
}

$id = bin2hex(random_bytes(16));

$safeName = preg_replace('/[^\w.\-\x{4e00}-\x{9fa5}]+/u', '_', $orig) ?? 'file';
$safeName = mb_substr($safeName, 0, 200);

$ip = $_SERVER['REMOTE_ADDR'] ?? null;

try {
    $pdo = db();

    if ($cfg['storage'] === 'db') {
        $data = file_get_contents($f['tmp_name']);
        if ($data === false) {
            json_out(['ok' => false, 'msg' => '读取临时文件失败'], 500);
        }

        $stmt = $pdo->prepare(
            'INSERT INTO files (id, orig_name, mime_type, size, ext, is_video, storage, data, ip)
             VALUES (?, ?, ?, ?, ?, ?, \'db\', ?, ?)'
        );
        $stmt->bindValue(1, $id, PDO::PARAM_STR);
        $stmt->bindValue(2, $safeName, PDO::PARAM_STR);
        $stmt->bindValue(3, $mime, PDO::PARAM_STR);
        $stmt->bindValue(4, $size, PDO::PARAM_INT);
        $stmt->bindValue(5, $ext, PDO::PARAM_STR);
        $stmt->bindValue(6, $kind === 'video' ? 1 : 0, PDO::PARAM_INT);
        $stmt->bindValue(7, $data, PDO::PARAM_LOB);
        $stmt->bindValue(8, $ip, PDO::PARAM_STR);
        $stmt->execute();
    } else {
        $dir = rtrim($cfg['disk_dir'], '/') . '/' . substr($id, 0, 2);
        if (!is_dir($dir) && !@mkdir($dir, 0775, true) && !is_dir($dir)) {
            json_out(['ok' => false, 'msg' => '创建存储目录失败'], 500);
        }
        $target = $dir . '/' . $id . '.' . $ext;
        if (!move_uploaded_file($f['tmp_name'], $target)) {
            json_out(['ok' => false, 'msg' => '保存文件失败'], 500);
        }
        @chmod($target, 0644);

        $stmt = $pdo->prepare(
            'INSERT INTO files (id, orig_name, mime_type, size, ext, is_video, storage, ip)
             VALUES (?, ?, ?, ?, ?, ?, \'disk\', ?)'
        );
        $stmt->execute([$id, $safeName, $mime, $size, $ext, $kind === 'video' ? 1 : 0, $ip]);
    }
} catch (Throwable $e) {
    error_log('[upload] ' . $e->getMessage());
    json_out(['ok' => false, 'msg' => '服务器错误：' . $e->getMessage()], 500);
}

// 生成访问链接
$scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';
$host   = $_SERVER['HTTP_HOST'] ?? 'localhost';
$dir    = rtrim(str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME'] ?? '/')), '/');
$base   = $cfg['public_base'] !== '' ? rtrim($cfg['public_base'], '/') : $scheme . '://' . $host . $dir;

json_out([
    'ok'   => true,
    'id'   => $id,
    'url'  => $base . '/view.php?id=' . $id,
    'name' => $safeName,
    'size' => $size,
    'mime' => $mime,
    'type' => $kind,
]);

view.php

[PHP] 纯文本查看 复制代码
prepare('SELECT id, orig_name, mime_type, size, ext, storage FROM files WHERE id = ?');
    $stmt->execute([$id]);
    $row = $stmt->fetch();
} catch (Throwable $e) {
    error_log('[view] ' . $e->getMessage());
    http_response_code(500);
    exit('server error');
}

if (!$row) {
    http_response_code(404);
    exit('file not found');
}

$size = (int)$row['size'];
$mime = $row['mime_type'] ?: 'application/octet-stream';

$start = 0;
$end   = $size - 1;

$range = trim($_SERVER['HTTP_RANGE'] ?? '');
if ($range !== '' && preg_match('/^bytes=(\d*)-(\d*)$/', $range, $m) && ($m[1] !== '' || $m[2] !== '')) {
    if ($m[1] === '') {
        $suffix = (int)$m[2];
        $start  = max(0, $size - $suffix);
        $end    = $size - 1;
    } else {
        $start = (int)$m[1];
        $end   = ($m[2] === '') ? $size - 1 : (int)$m[2];
    }

    if ($start > $end || $start >= $size) {
        http_response_code(416);
        header("Content-Range: bytes */$size");
        exit;
    }
    $end = min($end, $size - 1);

    http_response_code(206);
    header("Content-Range: bytes {$start}-{$end}/{$size}");
}

$length = $end - $start + 1;

while (ob_get_level() > 0) {
    ob_end_clean();
}

header('Content-Type: ' . $mime);
header('Content-Length: ' . $length);
header('Accept-Ranges: bytes');
header("Content-Disposition: inline; filename*=UTF-8''" . rawurlencode($row['orig_name']));
header('Cache-Control: public, max-age=86400');
header('X-Content-Type-Options: nosniff');
header('Access-Control-Allow-Origin: *'); // 允许其它网站调用

if ($row['storage'] === 'disk') {
    $path = rtrim(cfg()['disk_dir'], '/') . '/' . substr($id, 0, 2) . '/' . $id . '.' . $row['ext'];
    $fp   = @fopen($path, 'rb');
    if (!$fp) {
        http_response_code(500);
        exit('file missing on disk');
    }
    fseek($fp, $start);
    $remain = $length;
    while ($remain > 0 && !feof($fp)) {
        $buf = fread($fp, min(65536, $remain));
        if ($buf === false || $buf === '') {
            break;
        }
        echo $buf;
        $remain -= strlen($buf);
        flush();
        if (connection_aborted()) {
            break;
        }
    }
    fclose($fp);
} else {
    $offset  = $start + 1; // MySQL SUBSTRING 偏移从 1 开始
    $remain  = $length;
    $chunkSz = 2 * 1024 * 1024;

    $q = $pdo->prepare('SELECT SUBSTRING(data, ?, ?) AS part FROM files WHERE id = ?');

    while ($remain > 0) {
        $len = min($chunkSz, $remain);

        $q->bindValue(1, $offset, PDO::PARAM_INT);
        $q->bindValue(2, $len, PDO::PARAM_INT);
        $q->bindValue(3, $id, PDO::PARAM_STR);
        $q->execute();

        $r = $q->fetch();
        if (!$r || $r['part'] === null || $r['part'] === '') {
            break;
        }

        echo $r['part'];
        $offset += $len;
        $remain -= $len;
        flush();
        if (connection_aborted()) {
            break;
        }
    }
}

index.html

[HTML] 纯文本查看 复制代码

图片 / 视频上传

# 图片 / 视频上传

    点击选择文件，或把文件拖到这里
    支持 jpg / jpeg / png / gif / webp / bmp / mp4 / webm / mov / m4v / ogg

  *

---

[查看原文](https://www.52pojie.cn/thread-2145650-1-1.html)
