---
title: "油猴chatgpt,gemini,grok,doubao,qianwen网页增强，快速复制功能"
published: 2026-12-07
description: "chatgpt,gemini,grok,doubao,qianwen网页增强 按 Ctrl+B 聚焦输入框；按 Alt+C 复制最新回答 这是代码 [mw_shl_code=javascript,true]// ==UserScript== // @name AI 网页增强快捷键聚焦输入框 (Ctrl+B) 与 复制最"
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "zqbinary"
sourceLink: "https://www.52pojie.cn/thread-2141520-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141520-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

chatgpt,gemini,grok,doubao,qianwen网页增强

按 Ctrl+B 聚焦输入框；按 Alt+C 复制最新回答

这是代码

[JavaScript] *纯文本查看* *复制代码*
// ==UserScript==
// [url=home.php?mod=space&uid=170990]@name[/url]         AI 网页增强快捷键聚焦输入框 (Ctrl+B) 与 复制最新回答 (Alt+C)
// [url=home.php?mod=space&uid=467642]@namespace[/url]    http://tampermonkey.net/
// [url=home.php?mod=space&uid=1248337]@version[/url]      1.6
// @description  按 Ctrl+B 聚焦输入框；按 Alt+C 复制最新回答
// [url=home.php?mod=space&uid=686208]@AuThor[/url]       zqbinary
// [url=home.php?mod=space&uid=195849]@match[/url]        https://gemini.google.com/app*
// @match        https://www.qianwen.com/chat/*
// @match        https://www.doubao.com/chat/*
// @match        https://chatgpt.com/*
// @match        https://*.bilibili.com/*
// @match        https://grok.com/c/*
// @match        https://grok.com/chat/*
// @match        https://grok.com/*
// [url=home.php?mod=space&uid=609072]@grant[/url]        none
// ==/UserScript==

(function() {
    'use strict';

    // 强制把元素临时设为可见并点击
    function forceClick(el) {
        if (!el) return false;
        const original = {
            opacity: el.style.opacity,
            visibility: el.style.visibility,
            pointerEvents: el.style.pointerEvents,
            display: el.style.display
        };
        el.style.opacity = '1';
        el.style.visibility = 'visible';
        el.style.pointerEvents = 'auto';
        el.style.display = 'inline-flex';

        // 模拟真实鼠标事件
        ['pointerdown', 'mousedown', 'pointerup', 'mouseup', 'click'].forEach(type => {
            el.dispatchEvent(new MouseEvent(type, {
                bubbles: true,
                cancelable: true,
                view: window
            }));
        });

        // 恢复样式
        setTimeout(() => {
            el.style.opacity = original.opacity;
            el.style.visibility = original.visibility;
            el.style.pointerEvents = original.pointerEvents;
            el.style.display = original.display;
        }, 300);

        return true;
    }

    // 从 Grok 最后一条回答提取纯文本
    function getLastGrokAnswerText() {
        // 优先找 response- 容器
        const turns = document.querySelectorAll('div[id^="response-"]');
        if (turns.length > 0) {
            // 从后往前找 assistant 的回答（通常 items-start）
            for (let i = turns.length - 1; i >= 0; i--) {
                const turn = turns[i];
                // assistant 一般是 items-start，且按钮较多
                const isAssistant = turn.classList.contains('items-start') ||
                                    turn.querySelectorAll('button').length >= 4;

                if (isAssistant) {
                    const content = turn.querySelector('.response-content-markdown') ||
                                    turn.querySelector('.message-bubble .markdown') ||
                                    turn.querySelector('.markdown') ||
                                    turn.querySelector('[class*="response-content"]');
                    if (content) {
                        return content.innerText.trim();
                    }
                }
            }
        }

        // 兜底：直接找最后一个 .response-content-markdown
        const contents = document.querySelectorAll('.response-content-markdown, .message-bubble .markdown');
        if (contents.length > 0) {
            return contents[contents.length - 1].innerText.trim();
        }
        return null;
    }

    document.addEventListener('keydown', async function(e) {
        // ========== Ctrl + B 聚焦输入框 ==========
        if (e.ctrlKey && e.code === 'KeyB') {
            e.preventDefault();
            const selectors = [
                'textarea[aria-label*="Ask Grok"]',
                'textarea[aria-label*="Grok"]',
                '.tiptap.ProseMirror[contenteditable="true"]',
                '[data-testid="chat-input"] textarea',
                '[data-testid="chat-input"] [contenteditable="true"]',
                '#prompt-textarea',
                'div[contenteditable="true"]',
                '[aria-label="输入提示词"]',
                '[aria-label="Input prompt"]',
                '#chat-input',
                'textarea[placeholder*="提示词"]',
                'textarea[placeholder*="发送消息"]',
                'textarea[placeholder*="Ask"]',
                '.ant-input',
                'textarea',
                '[role="textbox"]'
            ];

            for (const selector of selectors) {
                const input = document.querySelector(selector);
                if (input && input.getBoundingClientRect().height > 0) {
                    input.focus();
                    input.click();
                    if (input.contentEditable === 'true') {
                        input.dispatchEvent(new MouseEvent('click', { bubbles: true }));
                    }
                    break;
                }
            }
        }

        // ========== Alt + C 复制最新回答 ==========
        if (e.altKey && e.code === 'KeyC') {
            e.preventDefault();

            // 方法1：直接提取文本并写入剪贴板（最可靠，尤其是 Grok）
            const text = getLastGrokAnswerText();
            if (text && text.length > 10) {
                try {
                    await navigator.clipboard.writeText(text);
                    console.log('&#9989; 已直接复制最新回答文字（长度：' + text.length + '）');
                    // 可选：给个简单提示
                    const tip = document.createElement('div');
                    tip.textContent = '已复制最新回答';
                    tip.style.cssText = 'position:fixed;top:20px;right:20px;background:#10b981;color:white;padding:8px 16px;border-radius:8px;z-index:99999;font-size:14px;';
                    document.body.appendChild(tip);
                    setTimeout(() => tip.remove(), 1500);
                    return;
                } catch (err) {
                    console.warn('直接复制失败，尝试点击按钮', err);
                }
            }

            // 方法2：强制点击最后一个 Copy 按钮
            const copyBtns = Array.from(document.querySelectorAll(
                'button[aria-label="Copy"], button[aria-label="Copy text"], button[aria-label*="Copy" i], button[aria-label*="复制"], button[data-testid="message_action_copy"]'
            )).filter(btn => {
                const rect = btn.getBoundingClientRect();
                return rect.width > 0 && rect.height > 0;
            });

            if (copyBtns.length > 0) {
                const lastBtn = copyBtns[copyBtns.length - 1];
                forceClick(lastBtn);
                console.log('&#9989; 已强制点击最新复制按钮');
            } else {
                console.warn('&#10060; 未找到可复制的内容或按钮');
            }
        }
    }, true);
})();

---

[查看原文](https://www.52pojie.cn/thread-2141520-1-1.html)
