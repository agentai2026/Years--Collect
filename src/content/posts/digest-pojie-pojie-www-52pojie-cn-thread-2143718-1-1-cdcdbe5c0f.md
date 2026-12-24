---
title: "证照总裁 V2.00 [V1.99已更新]"
published: 2026-12-21
description: "零安装，极简操作，无须联网（支持网络识别人形抠图），证件照快速成片。支持摄像头拍照（支持添加文字logo），支持导入名单批量照相、语音播报。成片支持直接排版拼接相纸。更新了拼接相纸功能，可以混用不同 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "hsxxtgl"
sourceLink: "https://www.52pojie.cn/thread-2143718-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2143718-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

*  *

         零安装，极简操作，无须联网（支持网络识别人形抠图），证件照快速成片。支持摄像头拍照（支持添加文字logo），支持导入名单批量照相、语音播报。成片支持直接排版拼接相纸。更新了拼接相纸功能，可以混用不同背景色、不同规格的照片拼接成一张相纸，使用方法如：在拼接相纸功能中选择好底色和规格后，再点【A4按钮】直接下载拼接好的相纸。都想要app，特制作了移动端网页版，链接已经加在下方。使用时要保证运行脚本的服务器电脑上有PowerShell，同时移动端要和服务器电脑在同一局域网内。

         核心代码：

[HTML] *纯文本查看* *复制代码*
function setEngine(next){
  if(next !== 'ml' && next !== 'local') return;
  if(next === segEngine) return;
  segEngine = next;
  syncEngineUI();
  mlMaskCache.key = ''; mlMaskCache.mask = null;
  maskCache.key = '';   maskCache.mask = null;
  state.contour = null;
  state.contourOriginal = null;
  state.contourDirty = false;
  state.contourVersion++;
  state.contourMode = false;
  stage.classList.remove('contour-on');
  if(segEngine === 'ml'){
    try{ if(mpSeg && mpSeg.close) mpSeg.close(); }catch(e){}
    mpSeg = null;
    mpPromise = null;
    mpFailed = false;
    mpCdnIndex = 0;
    document.querySelectorAll('script[data-mp-seg]').forEach(el => el.remove());
    window.SelfieSegmentation = undefined;
  }
  setModelStatus(segEngine === 'ml' ? '抠图引擎：网络模型（待加载）' : '抠图引擎：本地算法');
  refreshBgUI();
  if(state.bgMode) renderBackground();
}
engineSeg.addEventListener('click', (e) => {
  const b = e.target.closest('button[data-engine]');
  if(b) setEngine(b.dataset.engine);
});
contourToggle.addEventListener('click', async () => {
  if(!state.img){ toast('请先上传一张照片'); return; }
  if(!state.bgMode){ toast('先选一个背景色，再调整抠图边界'); return; }
  if(state.brushMode){
    state.brushMode = false;
    brushDrawing = false;
    stage.classList.remove('brush-on');
    brushCursor.style.display = 'none';
  }
  state.contourMode = !state.contourMode;
  stage.classList.toggle('contour-on', state.contourMode);
  refreshBgUI();
  if(state.contourMode && !state.contour){
    busyBox.hidden = false;
    try{
      const mask = await getBaseMask(state.original);
      state.contour = contourFromMask(mask);
      if(!state.contour){
        toast('没有提取到人物轮廓');
      }else{
        state.contourOriginal = state.contour.map(p => ({ x:p.x, y:p.y }));
        state.contourDirty = false;
      }
    }catch(e){
      toast('轮廓提取失败');
      state.contourMode = false;
      stage.classList.remove('contour-on');
    }finally{
      busyBox.hidden = true;
    }
  }
  draw();
  schedulePreview();
});
stage.addEventListener('dblclick', async (e) => {
  if(!state.contourMode || !state.img) return;
  e.preventDefault();
  busyBox.hidden = false;
  try{
    const mask = await getBaseMask(state.original);
    state.contour = contourFromMask(mask);
    if(state.contour){
      state.contourOriginal = state.contour.map(p => ({ x:p.x, y:p.y }));
      state.contourDirty = false;
      state.contourVersion++;
      recomposeContour();
      toast('抠图边界已复位');
    }
  }catch(err){
    toast('轮廓提取失败');
  }finally{
    busyBox.hidden = true;
  }
  draw();
});
let stageW = 0, stageH = 0;
const DPR = Math.min(window.devicePixelRatio || 1, 2);
function toast(msg){
  toastEl.textContent = msg;
  toastEl.classList.add('show');
  clearTimeout(toastEl._t);
  toastEl._t = setTimeout(() => toastEl.classList.remove('show'), 2200);
}
function setModelStatus(text, cls){
  if(!modelStatusText) return;
  modelStatus.hidden = false;
  modelStatusText.textContent = text;
  modelStatus.title = text;
  modelStatus.className = 'model-status' + (cls ? ' ' + cls : '');
}
function clamp(v, lo, hi){ return v  hi ? hi : v); }
function imgW(){
  const im = state.img;
  if(!im) return 1;
  return im.width || im.naturalWidth || 1;
}
function imgH(){
  const im = state.img;
  if(!im) return 1;
  return im.height || im.naturalHeight || 1;
}
function sizeLabel(){
  const s = currentSize();
  return s === state.customSize ? `自定义${s.w}x${s.h}mm` : s.name;
}
function currentSize(){
  return state.sizeIndex  maxX) ? (minX + maxX) / 2 : clamp(state.offX, minX, maxX);
  const minY = c.y + c.h - dh / 2 - cy;
  const maxY = c.y + dh / 2 - cy;
  state.offY = (minY > maxY) ? (minY + maxY) / 2 : clamp(state.offY, minY, maxY);
}
function computeCrop(){
  const pad = 20;
  const availW = Math.max(40, stageW - pad * 2);
  const availH = Math.max(40, stageH - pad * 2);
  const { pw, ph } = pxSize();
  const ar = pw / ph;
  let h = availH;
  let w = h * ar;
  if(w > availW){ w = availW; h = w / ar; }
  state.crop = { x:(stageW - w) / 2, y:(stageH - h) / 2, w, h };
}
function draw(){
  ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
  ctx.clearRect(0, 0, stageW, stageH);
  ctx.fillStyle = '#e3eee4';
  ctx.fillRect(0, 0, stageW, stageH);
  if(!state.img) return;
  if(state.img){
    ctx.save();
    ctx.translate(stageW / 2 + state.offX, stageH / 2 + state.offY);
    ctx.rotate(state.rot * Math.PI / 180);
    ctx.scale(state.scale, state.scale);
    ctx.imageSmoothingEnabled = true;
    ctx.imageSmoothingQuality = 'high';
    ctx.drawImage(state.img, -imgW() / 2, -imgH() / 2);
    ctx.restore();
      drawContourOverlay();
  }
  const c = state.crop;
  ctx.save();
  ctx.beginPath();
  ctx.rect(0, 0, stageW, stageH);
  ctx.rect(c.x, c.y, c.w, c.h);
  ctx.fillStyle = 'rgba(16,40,26,.55)';
  ctx.fill('evenodd');
  ctx.lineWidth = 2;
  ctx.strokeStyle = 'rgba(255,255,255,.94)';
  ctx.strokeRect(c.x + 1, c.y + 1, c.w - 2, c.h - 2);
  ctx.lineWidth = 1;
  ctx.strokeStyle = 'rgba(255,255,255,.28)';
  ctx.beginPath();
  for(let i = 1; i  {
  if(!state.img) return;
    if(state.contourMode){
    e.preventDefault();
    const rect = stage.getBoundingClientRect();
    const ex = e.clientX - rect.left, ey = e.clientY - rect.top;
    let best = -1, bd = 14 * 14;
    contourUndoBefore = snapshotContourState();
    for(const hh of contourHandles){
      const d2 = (hh.x - ex) * (hh.x - ex) + (hh.y - ey) * (hh.y - ey);
      if(d2  ({ x:p.x, y:p.y, h:p.h }))
    };
    stage.classList.add('dragging');
    draw();
    return;
  }
  if(state.brushMode){
    if(!state.bgMode){ toast('先选一个背景色，再用画笔修补'); return; }
    if(e.button !== 0 && e.button !== 2) return;
    e.preventDefault();
    stage.setPointerCapture(e.pointerId);
    updateBrushCursorPos(e);
    brushDrawing = true;
     brushBtn = e.button === 2 ? 2 : (e.altKey ? 2 : 0);
    brushLast = stageToImage(e);
    const mode = brushBtn === 0 ? 'erase' : 'restore';
     brushUndoBefore = snapshotBrushState();
    stampBrush(brushLast.x, brushLast.y, mode);
    previewBrush(brushLast, mode);
    draw();
    schedulePreview();
    return;
  }
  stage.setPointerCapture(e.pointerId);
  pointers.set(e.pointerId, { x:e.clientX, y:e.clientY });
  if(pointers.size === 1){
    dragOrigin = { x:e.clientX, y:e.clientY, ox:state.offX, oy:state.offY };
    stage.classList.add('dragging');
  }else if(pointers.size === 2){
    dragOrigin = null;
    pinchPrev = pointerDistance();
  }
});
stage.addEventListener('pointermove', (e) => {
    if(state.contourMode){
    if(!contourDrag) return;
   contourDrag.moved = true;
    const pt = stageToImage(e);
    const dx = pt.x - contourDrag.start.x;
    const dy = pt.y - contourDrag.start.y;
    const r2 = Math.pow(Math.min(imgW(), imgH()) * 0.06, 2);
    if(!state.contourDirty){
      state.contourDirty = true;
      state.contourOriginal = contourDrag.origin.map(p => ({ x:p.x, y:p.y, h:p.h }));
    }
    state.contour = contourDrag.origin.map(p => {
      const ddx = p.x - contourDrag.ox, ddy = p.y - contourDrag.oy;
      const wgt = Math.exp(-(ddx * ddx + ddy * ddy) / (2 * r2));
      return { x: p.x + dx * wgt, y: p.y + dy * wgt, h: p.h };
    });
    draw();
    scheduleContourCompose();
    return;
  }
  if(state.brushMode){
    updateBrushCursorPos(e);
    if(!brushDrawing) return;
    const pt = stageToImage(e);
    const mode = brushBtn === 0 ? 'erase' : 'restore';
    brushLine(brushLast, pt, mode);
    brushLast = pt;
    previewBrush(pt, mode);
    draw();
    schedulePreview();
    return;
  }
  if(!state.img || !pointers.has(e.pointerId)) return;
  pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  if(pointers.size === 1 && dragOrigin){
    state.offX = dragOrigin.ox + (e.clientX - dragOrigin.x);
    state.offY = dragOrigin.oy + (e.clientY - dragOrigin.y);
    clampOffsets();
    draw();
  }else if(pointers.size === 2){
    const d = pointerDistance();
    if(pinchPrev > 0 && d > 0){
      const factor = d / pinchPrev;
      state.scale = clamp(state.scale * factor, minScale(), maxScale());
      clampOffsets();
      syncZoomUI();
      draw();
    }
    pinchPrev = d;
  }
  schedulePreview();
});
stage.addEventListener('pointerup', (e) => {
      if(state.contourMode){
    if(contourDrag){
      const moved = !!contourDrag.moved;
      const beforeLen = contourUndoBefore && contourUndoBefore.contour ? contourUndoBefore.contour.length : -1;
      const afterLen = state.contour ? state.contour.length : -1;
      const lenChanged = beforeLen !== afterLen;
      const changed = state.contourDirty;

      if(contourUndoBefore && (moved || lenChanged)){
        pushUndo({ type:'contour', data: contourUndoBefore });
      }
      contourUndoBefore = null;
      contourDrag = null;
      stage.classList.remove('dragging');

      if(changed){
        state.contourVersion++;
        recomposeContour();
      }else{
        draw();
      }
    }
    return;
  }
  if(state.brushMode){
    if(brushDrawing){
      brushDrawing = false;
      finishBrushStroke();
      scheduleBrushCompose();
    }
    return;
  }
  endPointer(e);
});
stage.addEventListener('pointercancel', (e) => {
      if(state.contourMode){
    if(contourDrag){
      const moved = !!contourDrag.moved;
      const beforeLen = contourUndoBefore && contourUndoBefore.contour ? contourUndoBefore.contour.length : -1;
      const afterLen = state.contour ? state.contour.length : -1;
      const lenChanged = beforeLen !== afterLen;
      const changed = state.contourDirty;
      if(contourUndoBefore && (moved || lenChanged)){
        pushUndo({ type:'contour', data: contourUndoBefore });
      }
      contourUndoBefore = null;
      contourDrag = null;
      stage.classList.remove('dragging');
      if(changed){
        state.contourVersion++;
        recomposeContour();
      }else{
        draw();
      }
    }
    return;
  }
  if(state.brushMode){
    if(brushDrawing){
      brushDrawing = false;
      finishBrushStroke();
      scheduleBrushCompose();
    }
    return;
  }
  endPointer(e);
});
function endPointer(e){
  if(!pointers.has(e.pointerId)) return;
  pointers.delete(e.pointerId);
  if(pointers.size === 0){
    dragOrigin = null;
    pinchPrev = null;
    stage.classList.remove('dragging');
  }else if(pointers.size === 1){
    const p = [...pointers.values()][0];
    dragOrigin = { x:p.x, y:p.y, ox:state.offX, oy:state.offY };
    pinchPrev = null;
  }
  schedulePreview();
}

       运行界面：

![](https://static.52pojie.cn/static/image/common/none.gif)

**1.jpg** *(132.36 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNTM0NnxlZTZiYTgwM3wxNzk4MDg0ODg4fDB8MjE0MzcxOA%3D%3D&nothumb=yes)

2026-12-21 15:45 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**2.jpg** *(152.32 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNTM0N3wzMjIxMzU5YnwxNzk4MDg0ODg4fDB8MjE0MzcxOA%3D%3D&nothumb=yes)

2026-12-21 15:45 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**3.jpg** *(165.25 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNTM0OHw1NzZlMGFiYXwxNzk4MDg0ODg4fDB8MjE0MzcxOA%3D%3D&nothumb=yes)

2026-12-21 15:45 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**4.jpg** *(103.37 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNTM0OXwxY2QxNTZiYXwxNzk4MDg0ODg4fDB8MjE0MzcxOA%3D%3D&nothumb=yes)

2026-12-21 15:45 上传

![](https://static.52pojie.cn/static/image/common/none.gif)

**5.jpg** *(127.4 KB, 下载次数: 0)*

[下载附件](forum.php?mod=attachment&aid=MjkwNTM1MHxmNjdmMGM3MnwxNzk4MDg0ODg4fDB8MjE0MzcxOA%3D%3D&nothumb=yes)

2026-12-21 15:45 上传

       下载地址：https://zbzj.lanzout.com/iW4ut4kgorhe
       移动端网页版：https://zbzj.lanzout.com/ixeAW4kiipvc

       如果觉得有用请免费评分鼓励一下。

---

[查看原文](https://www.52pojie.cn/thread-2143718-1-1.html)
