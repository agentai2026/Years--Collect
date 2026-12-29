---
title: "用aardio语言编写一个《飞机大战》小游戏"
published: 2026-12-28
description: "借助Ai，用aardio编写了一个《飞机大战》的小游戏，找到了童年的乐趣~ [mw_shl_code=csharp,true]// 《飞机大战》小游戏 // AI： deepseek-flash + SAG wiki import win.ui; import gdip; import gdip.solidBrush;"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "sdsdsd2026"
sourceLink: "https://www.52pojie.cn/thread-2144814-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2144814-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

借助Ai，用aardio编写了一个《飞机大战》的小游戏，找到了童年的乐趣~

![](https://aar.chengxu.online/upload/files/20261228/1798424898.gif)

[C#] *纯文本查看* *复制代码*
// 《飞机大战》小游戏
// AI： deepseek-flash + SAG wiki
import win.ui;
import gdip;
import gdip.solidBrush;
import gdip.pen;
import gdip.font;
import gdip.stringformat;

/*DSG{{*/
var winform = win.form(text="飞机大战";right=600;bottom=800;border="dialog frame";max=false)
winform.add(
canvas={cls="canvas";left=0;top=0;right=600;bottom=800;anchors={left=1;top=1;right=1;bottom=1};z=1}
)
/*}}*/

// 键盘/鼠标按键的异步状态
var GetAsyncKeyState = ::User32.api("GetAsyncKeyState","WORD(int vKey)");
var VK_LEFT    = 0x25;   // 左移
var VK_RIGHT   = 0x27;   // 右移
var VK_A       = 0x41;   // 开火键
var VK_SPACE   = 0x20;   // 暂停 / 恢复
var VK_LBUTTON = 0x01;   // 左键（辅助开火）
var VK_RBUTTON = 0x02;   // 右键暂停 / 恢复

var dpi = 1;   // 真实值在 winform.show() 之后再取

// ===== 游戏数据 =====
var game = {
    stars = {};          // 星空背景
    player = { x = 0; y = 0; r = 18; invincible = 0; blink = true; moveDX = 0; };
    bullets = {};        // 我方子弹
    enemyBullets = {};   // 敌方子弹
    enemies = {};        // 敌机
    effects = {};        // 爆炸粒子
    shockwaves = {};     // 冲击波圆环
    flames = {};         // 我方尾焰粒子
    enemyFlames = {};    // 敌机尾焰粒子
    paused = false;      // 暂停标志
    frame = 0;           // 帧计数（给喷口闪烁用）
    score = 0;
    lives = 5;
    level = 1;
    gameOver = false;
    spawnTimer = 0;
    cooldown = 0;
    mouseX = 0;
};

// ===== 贴图资源 =====
var loadSprite = function(path){
    return gdip.bitmap(path);      // 读不到会返回 null
}

//** 图片链接是我发帖时换成在线图片链接的**
import inet.http;
var imgPlayer    = loadSprite("https://aar.chengxu.online/upload/attach/202612/62_S6ZEZV94GGFZEG8.png");        // 我方战机
var imgEnemy     = loadSprite("https://aar.chengxu.online/upload/attach/202612/62_CXBK3ACPEDTHC49.png");        // 普通敌机
var imgEnemyBoss = loadSprite("https://aar.chengxu.online/upload/attach/202612/62_SV6N7NRCSXCAGPJ.png");   // 精英机（可缺省）

// ===== 飞机轮廓（机头朝上为基准的相对坐标，没贴图时的保底）=====
var PLANE_HULL = {
    {0, -26}; {5, -10}; {9, -4}; {30, 4}; {30, 12}; {8, 8};
    {10, 24}; {-10, 24}; {-8, 8}; {-30, 12}; {-30, 4}; {-9, -4}; {-5, -10};
};

// dir = 1 机头朝上（玩家机），dir = -1 机头朝下（敌机）
var drawPlane = function(graphics, brush, x, y, scale, dir){
    var pts = {};
    for(i=1; #PLANE_HULL; 1){
        table.push(pts, ::POINTF(
            x + PLANE_HULL[i][1] * scale,
            y + PLANE_HULL[i][2] * scale * dir
        ));
    }
    graphics.fillPolygon(brush, pts);
}

// ===== 贴图绘制：以 (x,y) 为中心、按高度 size 等比缩放，angle 为旋转角度 =====
var drawSprite = function(graphics, bmp, x, y, size, angle){
    if(!bmp) return false;

    var drawH = size;
    var drawW = bmp.width / bmp.height * size;    // 等比缩放，别把飞机压扁

    var state = graphics.save();                  // 保护坐标系

    graphics.translateTransform(x, y);            // 1. 原点平移到飞机中心
    if(angle) graphics.rotateTransform(angle);    // 2. 绕中心旋转（180 = 掉头朝下）
    graphics.drawImageRect(bmp, -drawW/2, -drawH/2, drawW, drawH);   // 3. 以中心为基准绘制
    graphics.restore(state);                      // 4. 还原坐标系
    return true;
}

// --- 我方飞机 (有图用图，没图退回多边形) ---
var drawPlayerPlane = function(graphics, brush, x, y, size, angle){
    if(drawSprite(graphics, imgPlayer, x, y, size, angle)) return;
    brush.color = 0xFF7FD1FF;
    drawPlane(graphics, brush, x, y, size / 50, 1);
}

// --- 敌机：机身朝下 + 精英机换图 ---
var drawEnemyPlane = function(graphics, brush, e){
    var bmp = imgEnemy;
    if(e.maxHp > 1 && imgEnemyBoss) bmp = imgEnemyBoss;

    if(drawSprite(graphics, bmp, e.x, e.y, e.r * 2.4, 180)) return;   // 180° 掉头

    brush.color = e.color;                             // 没图兜底
    drawPlane(graphics, brush, e.x, e.y, e.r * 2.4 / 50, -1);
}

// ===== 在 (x,y) 处产生一次爆炸 =====
var spawnExplosion = function(x, y, baseColor){
    // 1. 主粒子：向四周随机方向飞散
    for(i=1; 26; 1){
        var angle = math.random() * math.pi * 2;
        var speed = (math.random() * 3.5 + 1.5) * dpi;
        var life = math.random(18, 34);

        var color = 0xFFFFD700;                          // 少量金色点缀
        if(math.random() > 0.35) color = baseColor;

        table.push(game.effects, {
            x = x; y = y;
            vx = math.cos(angle) * speed;
            vy = math.sin(angle) * speed;
            size = math.random(2, 5) * dpi;
            color = color;
            life = life;
            maxLife = life;
            alpha = 255;
        });
    }

    // 2. 中心闪光：白色、飞得慢、消失得快
    for(i=1; 10; 1){
        var angle = math.random() * math.pi * 2;
        var speed = math.random() * 2 * dpi;
        table.push(game.effects, {
            x = x; y = y;
            vx = math.cos(angle) * speed;
            vy = math.sin(angle) * speed;
            size = 4 * dpi;
            color = 0xFFFFFFFF;
            life = 14; maxLife = 16;
            alpha = 255;
        });
    }

    // 3. 冲击波圆环
    table.push(game.shockwaves, {
        x = x; y = y;
        r = 6 * dpi;
        maxR = 30 * dpi;
        life = 14; maxLife = 14;
        color = baseColor;
    });
}

// ===== 生成一架敌机 =====
var spawnEnemy = function(){
    var w = winform.canvas.width;
    var scale = math.random(75, 115) / 100 * dpi;          // 机身大小（同时是差异化）
    var r = 24 * scale;

    var e = {
        x = math.random(math.floor(r + 4*dpi), math.floor(w - r - 4*dpi));
        y = -40 * dpi;
        vx = math.random(-10, 10) / 10 * dpi;              // 水平漂移
        vy = (math.random(14, 30) / 10) * (1 + (game.level - 1) * 0.12) * dpi;  // 关卡越高下落越快
        scale = scale;
        r = r;
        shootTimer = math.random(60, 200);
        flameTimer = math.random(0, 4);                    // 喷火计时（错开相位）
        color = 0xFFFF7A18;
        hp = 1;
        maxHp = 1;
    };

    // 第 4 关起出现"精英机"：三发子弹才打掉（金色机身）
    if(game.level >= 4 && math.random()  0) return;
    game.cooldown = 7;                              // 约 7 帧冷却，按住 A 即自动连发

    var p = game.player;
    table.push(game.bullets, {
        x = p.x; y = p.y - 30*dpi;
        vx = 0; vy = -16*dpi;
        r = 4 * dpi;
    });

    // 枪口小闪光（复用冲击波）
    table.push(game.shockwaves, {
        x = p.x; y = p.y - 30*dpi;
        r = 3*dpi; maxR = 14*dpi;
        life = 6; maxLife = 6;
        color = 0xFFFFD700;
    });
}

// ===== 扣命 / 玩家受伤 =====
var loseLife = function(){
    game.lives--;
    if(game.lives  0) return;          // 无敌帧，防止一帧掉多条命
    spawnExplosion(game.player.x, game.player.y, 0xFF7FD1FF);
    game.player.invincible = 90;
    loseLife();
}

// ===== 每帧更新游戏逻辑 =====
var updateGame = function(){
    var w = winform.canvas.width;
    var h = winform.canvas.height;
    var p = game.player;

    // 星空滚动（结算后也继续滚）
    for(i=1; #game.stars; 1){
        var s = game.stars[i];
        s.y += s.speed * 2 * dpi;
        if(s.y > h){
            s.y = 0;
            s.x = math.random(0, math.floor(w));
        }
    }

    // 开火：键盘 A 键（按住连发，冷却由 fire() 的 cooldown 控制）
    // 放在 gameOver 判断之前，这样结算界面按 A 也能重开（fire() 内部会调 resetGame）
    if(GetAsyncKeyState(VK_A) & 0x8000){
        fire();
    }

    if(game.gameOver) return;

    if(game.cooldown > 0) game.cooldown--;
    if(p.invincible > 0){ p.invincible--; p.blink = !p.blink; }

    game.level = 1 + math.floor(game.score / 100);   // 每 100 分升一关

    // --- 1. 玩家移动：← → 方向键，不按键时平滑跟随鼠标 ---
    // （A 键已改为开火键，所以这里不再用 A/D 移动）
    var oldX = p.x;                                        // 记录移动前位置
    var moved = false;
    if(GetAsyncKeyState(VK_LEFT) & 0x8000){ p.x -= 7*dpi; moved = true; }
    if(GetAsyncKeyState(VK_RIGHT) & 0x8000){ p.x += 7*dpi; moved = true; }
    if(!moved) p.x += (game.mouseX - p.x) * 0.3;

    if(p.x  w - 32*dpi) p.x = w - 32*dpi;

    p.moveDX = p.x - oldX;                                 // 本帧横向位移，供尾焰拖曳用

    // --- 2. 生成敌机 ---
    game.spawnTimer--;
    if(game.spawnTimer  0){
        var b = game.bullets[i];
        b.y += b.vy;

        if(b.y  0){
            var e = game.enemies[j];
            var dx = b.x - e.x;
            var dy = b.y - e.y;
            if(math.sqrt(dx*dx + dy*dy)  0){
        var e = game.enemies[i];
        e.x += e.vx;
        e.y += e.vy;

        if(e.x - e.r  w){ e.x = w - e.r; e.vx = -e.vx; }

        // 敌机开火（进入画面后才打）
        if(e.y > 30*dpi){
            e.shootTimer--;
            if(e.shootTimer  h){
            spawnExplosion(e.x, h - 10*dpi, 0xFFFF7A45);
            table.remove(game.enemies, i);
            if(p.invincible  0){
        var b = game.enemyBullets[i];
        b.y += b.vy;

        if(b.y > h + 20*dpi){ table.remove(game.enemyBullets, i); i--; continue; }

        var dx = b.x - p.x;
        var dy = b.y - p.y;
        if(math.sqrt(dx*dx + dy*dy)  0){
        var f = game.flames[i];
        f.x += f.vx;
        f.y += f.vy;
        f.vx *= 0.94;                               // 收拢，不再横向散开
        f.vy *= 0.95;                               // 尾端减速 = 火焰被"拉长"
        f.r *= 0.90;                                // 越烧越细
        f.life--;
        f.alpha = math.floor((f.life / f.maxLife) * 255);   // 随寿命淡出

        if(f.life  1) color = 0xFFFFC040;   // 精英机换成金橙色

    table.push(game.enemyFlames, {
        x = fx; y = fy;
        vx = -e.vx * 0.8 + math.random(-12, 12) / 10 * dpi;   // 敌机横漂时火焰反向拖曳
        vy = -(math.random(16, 26) / 10) * dpi;               // 向上喷（负值）
        r = size;
        color = color;
        life = life;
        maxLife = life;
        alpha = 255;
    });
}

// ===== 每帧更新敌机尾焰 =====
var updateEnemyFlames = function(){
    // 1. 每架敌机按自己的节拍喷火：2~5 帧一粒 → 量少、不刷屏
    for(i=1; #game.enemies; 1){
        var e = game.enemies[i];
        if(e.flameTimer == null) e.flameTimer = 0;    // 兜底，防止字段丢失
        e.flameTimer--;
        if(e.flameTimer  0){
        var f = game.enemyFlames[i];
        f.x += f.vx;
        f.y += f.vy;
        f.vx *= 0.94;
        f.vy *= 0.94;
        f.r *= 0.88;                                  // 越烧越细
        f.life--;
        f.alpha = math.floor((f.life / f.maxLife) * 255);   // 随寿命淡出

        if(f.life  0){
        var p = game.effects[i];
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.12 * dpi;                               // 重力
        p.vx *= 0.97;                                     // 空气阻力
        p.vy *= 0.97;
        p.size *= 0.95;                                   // 越飞越小
        p.life--;
        p.alpha = math.floor((p.life / p.maxLife) * 255); // 随寿命淡出

        if(p.life  0){
        var s = game.shockwaves[i];
        s.life--;
        s.r += (s.maxR - s.r) * 0.25;
        if(s.life  255) a = 255;
        if(a  1){
            var barWidth = e.r * 2;
            var barHeight = 3 * dpi;
            var barX = e.x - barWidth / 2;
            var barY = e.y - e.r - 8 * dpi;

            // 血条底色
            brush.color = 0xFF493333;
            graphics.fillRectangle(
                brush, barX, barY, barWidth, barHeight
            );

            // 当前血量，按最大血量计算比例
            brush.color = 0xFF20FF60;
            graphics.fillRectangle(
                brush, barX, barY,
                barWidth * e.hp / e.maxHp, barHeight
            );
        }

    }

    // 2. 我方子弹（金色竖椭圆）
    brush.color = 0xFFFFE066;
    for(i=1; #game.bullets; 1){
        var b = game.bullets[i];
        graphics.fillEllipse(brush, b.x - b.r, b.y - b.r*2, b.r*2, b.r*4);
    }

    // 3. 敌方子弹（红色圆点）
    brush.color = 0xFFFF5A5A;
    for(i=1; #game.enemyBullets; 1){
        var b = game.enemyBullets[i];
        graphics.fillEllipse(brush, b.x - b.r, b.y - b.r, b.r*2, b.r*2);
    }

    // 4. 爆炸冲击波（半透明圆环）
    for(i=1; #game.shockwaves; 1){
        var s = game.shockwaves[i];
        var a = math.floor((s.life / s.maxLife) * 200);
        if(a  255) alpha = 255;
        if(alpha  1.5*dpi){
            brush.color = (math.floor(alpha * 0.3)  255) a = 255;
            if(a  1.5*dpi){
                brush.color = (math.floor(a * 0.28)  18)  tilt = 18;
        if(tilt

---

[查看原文](https://www.52pojie.cn/thread-2144814-1-1.html)
