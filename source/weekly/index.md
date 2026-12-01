---
title: 周结
layout: page
---

<style>
.post-body li.done { text-decoration: line-through; opacity: 0.5; }
.post-body li input[type="checkbox"] { cursor: pointer; margin-right: 0.4em; transform: scale(1.15); }
.planner-toolbar { margin: 0.8em 0 1.4em; }
.planner-toolbar button, .planner-toolbar .planner-btn {
  display: inline-block; padding: 0.35em 0.9em; margin-right: 0.6em;
  border: 1px solid #ccc; border-radius: 4px; cursor: pointer;
  font-size: 0.9em; background: #fff; color: #333; font-family: inherit;
}
.planner-toolbar button:hover, .planner-toolbar .planner-btn:hover { border-color: #888; }
</style>

> 每周计划与周结。点击计划行前的方框即可打勾，状态自动保存在本机浏览器。换设备或清缓存会重置，可用下方按钮**导出/导入**备份。

<div class="planner-toolbar">
  <button class="planner-btn" id="planner-export" type="button">导出状态</button>
  <label class="planner-btn" for="planner-import">导入状态</label>
  <input id="planner-import" type="file" accept=".json,application/json" hidden>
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

  var exportBtn = document.getElementById('planner-export');
  if (exportBtn) {
    exportBtn.addEventListener('click', function () {
      var blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      var a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'planner.json';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(a.href);
    });
  }

  var importInput = document.getElementById('planner-import');
  if (importInput) {
    importInput.addEventListener('change', function () {
      var f = importInput.files[0];
      if (!f) return;
      var r = new FileReader();
      r.onload = function () {
        try {
          var data = JSON.parse(r.result);
          for (var k in data) {
            if (Object.prototype.hasOwnProperty.call(data, k)) { state[k] = !!data[k]; }
          }
          try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {}
          paint();
        } catch (e) { alert('导入失败：不是有效的 JSON 文件'); }
      };
      r.readAsText(f);
    });
  }
})();
</script>
