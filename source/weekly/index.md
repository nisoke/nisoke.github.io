---
title: 周结
layout: page
---

<style>
.post-body li.done { text-decoration: line-through; opacity: 0.5; }
.post-body li input[type="checkbox"] { cursor: pointer; margin-right: 0.4em; transform: scale(1.15); }
</style>

> 每周计划与周结。点击计划行前的方框即可打勾，状态保存在本机浏览器（换设备或清缓存会重置）。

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
})();
</script>
