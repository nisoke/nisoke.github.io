---
title: 周结
layout: page
---

<style>
.post-body li.done { text-decoration: line-through; opacity: 0.5; }
.post-body li input[type="checkbox"] { cursor: pointer; margin-right: 0.4em; transform: scale(1.15); }
.planner-toolbar { margin: 0.8em 0 1.4em; }
.planner-toolbar button {
  display: inline-block; padding: 0.35em 0.9em; margin-right: 0.6em;
  border: 1px solid #ccc; border-radius: 4px; cursor: pointer;
  font-size: 0.9em; background: #fff; color: #333; font-family: inherit;
}
.planner-toolbar button:hover { border-color: #888; }
.planner-hint { font-size: 0.85em; color: #888; margin-left: 0.4em; }
</style>

> 每周计划与周结。点击计划行前的方框即可打勾，状态自动存在本机浏览器。
> 点「**保存到本地文件**」把状态写进你选定的 JSON 文件（推荐放仓库里，如 `E:\Git\nisoke.github.io\planner.json`），点「**从本地文件读取**」恢复。**不会再下载缓存文件**。

<div class="planner-toolbar">
  <button id="planner-save" type="button">保存到本地文件</button>
  <button id="planner-load" type="button">从本地文件读取</button>
  <span class="planner-hint" id="planner-hint"></span>
</div>

## 2026 年 12 月

### 第 49 周（12/01 - 12/07）

#### 12/01 周一

1. [ ] 09:00 复习 FEM 收敛性理论
2. [ ] 14:00 读 DG 相关文献
3. [ ] 19:00 运动 30 分钟

#### 12/02 周二

1. [ ] 09:00 准备组会材料
2. [ ] 15:00 实现 Newton 算法
3. [ ] 21:00 整理本周笔记

#### 本周总结

- 完成情况：
- 主要问题：
- 下周安排：

---

## 2026 年 11 月

### 第 48 周（11/24 - 11/30）

#### 11/24 周一

1. [ ] 09:00 写周报
2. [ ] 14:00 读论文

#### 本周总结

- 完成情况：

### 本月大总结（11 月）

- 本月完成：
- 反思与调整：

<script>
(function () {
  var KEY = 'planner:' + location.pathname;
  var boxes = document.querySelectorAll('.post-body input[type="checkbox"]');
  var state = {};
  try { state = JSON.parse(localStorage.getItem(KEY) || '{}'); } catch (e) { state = {}; }
  var hint = document.getElementById('planner-hint');
  function setHint(t) { if (hint) hint.textContent = t; }

  function keyOf(box) {
    var li = box.closest('li');
    var text = li ? li.textContent.replace(/\s+/g, ' ').trim() : '';
    var h = 0;
    for (var i = 0; i < text.length; i++) { h = (h * 31 + text.charCodeAt(i)) | 0; }
    return 'c' + h;
  }
  function paint() {
    for (var j = 0; j < boxes.length; j++) {
      var b = boxes[j];
      var li = b.closest('li');
      b.checked = !!state[keyOf(b)];
      if (li) li.classList.toggle('done', b.checked);
    }
  }
  for (var j = 0; j < boxes.length; j++) {
    (function (box) {
      var k = keyOf(box);
      var li = box.closest('li');
      box.disabled = false;
      box.checked = !!state[k];
      if (li && box.checked) li.classList.add('done');
      box.addEventListener('change', function () {
        state[k] = box.checked;
        try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {}
        if (li) li.classList.toggle('done', box.checked);
      });
    })(boxes[j]);
  }

  // ===== 记住用户选过的文件（IndexedDB） =====
  var DB = 'planner-db', STORE = 'handles', HKEY = 'weekly-json';
  function idbOpen() {
    return new Promise(function (res, rej) {
      var req = indexedDB.open(DB, 1);
      req.onupgradeneeded = function () { req.result.createObjectStore(STORE); };
      req.onsuccess = function () { res(req.result); };
      req.onerror = function () { rej(req.error); };
    });
  }
  function idbGet(key) {
    return idbOpen().then(function (db) {
      return new Promise(function (res, rej) {
        var tx = db.transaction(STORE, 'readonly');
        var r = tx.objectStore(STORE).get(key);
        r.onsuccess = function () { res(r.result); };
        r.onerror = function () { rej(r.error); };
      });
    });
  }
  function idbSet(key, val) {
    return idbOpen().then(function (db) {
      return new Promise(function (res, rej) {
        var tx = db.transaction(STORE, 'readwrite');
        tx.objectStore(STORE).put(val, key);
        tx.oncomplete = function () { res(); };
        tx.onerror = function () { rej(tx.error); };
      });
    });
  }

  // 确保对文件有 read/readwrite 权限（刷新后需重新请求一次）
  function ensurePermission(handle, mode) {
    if (!handle.queryPermission) return Promise.resolve(handle);
    return handle.queryPermission({ mode: mode }).then(function (p) {
      if (p === 'granted') return handle;
      return handle.requestPermission({ mode: mode }).then(function (p2) {
        if (p2 !== 'granted') throw new Error('未获得文件权限，请重试并允许');
        return handle;
      });
    });
  }

  function saveToFile() {
    if (!window.showSaveFilePicker) { alert('当前浏览器不支持直接写本地文件，请用 Edge / Chrome 打开本页'); return; }
    idbGet(HKEY).then(function (handle) {
      if (!handle) {
        return window.showSaveFilePicker({
          suggestedName: 'planner.json',
          types: [{ description: 'JSON', accept: { 'application/json': ['.json'] } }]
        }).then(function (h) { idbSet(HKEY, h); return h; });
      }
      return handle;
    }).then(function (handle) {
      return ensurePermission(handle, 'readwrite');
    }).then(function (handle) {
      return handle.createWritable().then(function (w) {
        return w.write(JSON.stringify(state, null, 2)).then(function () { return w.close(); });
      }).then(function () {
        setHint('已保存到本地文件');
        alert('已保存到本地文件（不再产生下载缓存文件）');
      });
    }).catch(function (err) {
      if (err && err.name === 'AbortError') return;
      alert('保存失败：' + (err && err.message ? err.message : err));
    });
  }

  function loadFromFile() {
    if (!window.showOpenFilePicker) { alert('当前浏览器不支持直接读本地文件，请用 Edge / Chrome 打开本页'); return; }
    idbGet(HKEY).then(function (handle) {
      if (!handle) {
        return window.showOpenFilePicker({
          multiple: false,
          types: [{ description: 'JSON', accept: { 'application/json': ['.json'] } }]
        }).then(function (arr) { idbSet(HKEY, arr[0]); return arr[0]; });
      }
      return handle;
    }).then(function (handle) {
      return ensurePermission(handle, 'read');
    }).then(function (handle) {
      return handle.getFile().then(function (file) { return file.text(); }).then(function (txt) {
        var data = JSON.parse(txt);
        for (var k in data) { if (Object.prototype.hasOwnProperty.call(data, k)) { state[k] = !!data[k]; } }
        try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {}
        paint();
        setHint('已从本地文件读取');
        alert('已从本地文件读取');
      });
    }).catch(function (err) {
      if (err && err.name === 'AbortError') return;
      alert('读取失败：' + (err && err.message ? err.message : err));
    });
  }

  var saveBtn = document.getElementById('planner-save');
  if (saveBtn) saveBtn.addEventListener('click', function () { saveToFile(); });
  var loadBtn = document.getElementById('planner-load');
  if (loadBtn) loadBtn.addEventListener('click', function () { loadFromFile(); });
})();
</script>
