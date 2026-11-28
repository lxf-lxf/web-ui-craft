# 组件配方

每个配方都能直接抄进单文件 HTML。样式变量名对应 `assets/tokens.css`;
`templates/` 里的四个页面是这些配方的完整组合。

---

## 1. 卡片骨架

**何时用**:任何"一块数据 + 一个结论"的区域。

```css
.card{ background:var(--surface); border:1px solid var(--line); border-radius:var(--r-card);
       box-shadow:var(--shadow-card); overflow:hidden; }
.card-head{ display:flex; align-items:center; gap:11px; padding:14px 18px; }
.hair{ height:1px; background:var(--line); }
```

```html
<section class="card">
  <div class="card-head"> … </div>
  <div class="hair"></div>
  <div class="body"> … </div>
  <div class="hair"></div>
  <div class="foot"> … </div>
</section>
```

`overflow:hidden` 让满幅的分隔线自动被圆角裁掉,这是"卡片感"的关键。

---

## 2. 卡头:图标砖 + 两行标题

**何时用**:所有卡片的开头。图标提供"这是哪一类"的锚点,比纯文字快。

```html
<div class="card-head">
  <span class="tile"> <svg …> </span>
  <div><div class="t">Alert volume</div><div class="s">Triaged by Vigil</div></div>
  <div class="sp"></div>
  <div class="seg"> … </div>   <!-- 右侧永远是状态/控件 -->
</div>
```
```css
.tile{ width:30px;height:30px;border-radius:9px;background:var(--surface-2);
       border:1px solid var(--line);display:grid;place-items:center;color:var(--ink-2); }
.tile svg{ width:14px;height:14px; }
.t t{ font-size:14px;font-weight:550;letter-spacing:-.01em; }   /* .card-head .t */
```

图标统一用 1.7–1.8px 描边、`viewBox="0 0 24 24"`、无填充(除了 sparkle 这种实心点)。

---

## 3. 统计带:标签在上,值在下

**何时用**:卡片底部 3–4 个指标;筛选行。

```css
.stats{ display:grid; grid-template-columns:repeat(4,1fr); border-top:1px solid var(--line); }
.stats > div{ padding:12px 18px 14px; border-right:1px solid var(--line); }
.stats > div:last-child{ border-right:0; }
.stats .k{ font-size:10.5px; color:var(--ink-3); }
.stats .v{ font-family:var(--mono); font-size:14px; margin-top:3px; letter-spacing:-.02em; }
```

需要强调某个值时只改颜色,不改字号:

```html
<div class="v" style="color:var(--c6)">250</div>
```

---

## 4. 单位网格(unit chart)

**何时用**:容量/占用率/配额的"一格格"直觉表达,比进度条更有体量感。

三条硬规则:

1. **格子数 = 容量,填满的格子数 = 当前值**,两者都要能整除成整行,否则填充边缘会像 bug。
2. **从底部填**,上方留空——读作"容器在装满"。
3. 未来/预测的部分用**斜纹**而不是另一种纯色,90% 之类的阈值画**水平虚线**。

```css
.unitgrid{ display:grid; grid-template-columns:repeat(10,1fr); gap:4px; }
.unitgrid i{ aspect-ratio:1.55; border-radius:5px; background:var(--surface-3); display:block; }
.unitgrid i.on{ background:var(--accent); }
.unitgrid i.proj{
  background: repeating-linear-gradient(45deg,#C3D1FF 0 1px,transparent 1px 5px), var(--surface);
  box-shadow: inset 0 0 0 1px #DCE4FF;
}
```
```js
// 100 格 = 8 GB;70 格 = 5.6 GB(DOM 顺序自上而下,所以从 i>=30 开始填)
for (let i = 0; i < 100; i++) {
  cell.className = i >= 30 ? 'on' : i < 10 ? 'free' : 'proj';
}
```
```css
.level{ position:absolute; left:0; right:0; top:9.6%; border-top:1px dashed var(--accent); }
.level b{ position:absolute; right:0; top:-19px; font:400 10.5px var(--mono);
          color:var(--accent-deep); background:var(--surface); padding-left:8px; }
```

配一行等宽微标注说明比例:`1 cell = 0.08 GB`。没有它,网格只是装饰。

---

## 5. 分段堆叠柱

**何时用**:时间序列 + 少类目(≤6)+ 要一眼看出构成。比分颜色更"仪表"。

```css
.chart{ display:flex; align-items:flex-end; gap:8px; height:150px; }
.bar{ flex:1; display:flex; flex-direction:column-reverse; gap:2px; height:100%; }
.seg-part{ border-radius:3px; min-height:3px; transition:filter .15s var(--ease); }
.bar:hover .seg-part{ filter:brightness(1.25); }
```
```js
const y = v => (v / TOP) * H * 0.96;           // TOP = 轴上限,向上取整到干净的刻度
seg.style.height = Math.max(2.5, y(value)) + 'px';
seg.style.background = SRC[j].color;           // 每段一个 --c1..--c6
```

- 段与段之间 2px 间隙 → 读起来是"堆叠的段",不是一根柱子。
- 悬浮时只加一条竖高亮列,不整根变亮:
  ```css
  .col{ position:absolute; display:none; border-radius:7px; background:rgba(255,255,255,.035);
        box-shadow:inset 0 0 0 1px rgba(255,255,255,.07); pointer-events:none; }
  ```
- tooltip 用等宽数字、每行一个色块 + 名称 + 值,并且**在柱子正上方**而不是跟着鼠标跑。
- 轴:右侧 0 / 中值 / 上限三个刻度就够;x 轴只标 4–5 个日期。

---

## 6. 点阵密度行

**何时用**:多维 × 多时段的"热度",比折线更能一次看全。

```css
.dm-row{ display:grid; grid-template-columns:96px 1fr; gap:12px; align-items:center; padding:5.5px 0; }
.dm-cells{ display:flex; gap:3px; flex:1; justify-content:space-between; }
.dot{ width:3.5px; height:3.5px; border-radius:50%; }
```
```js
// 亮度即密度;两个高斯峰比一个更像真实数据
const g = (x, m, s) => Math.exp(-Math.pow(x - m, 2) / (2 * s * s));
const v = Math.min(1, Math.pow(g(i, centre, 3.1) * 0.95 + g(i, tail, 2.6) * 0.45 + 0.04, 0.85));
dot.style.background = `color-mix(in srgb, ${color} ${Math.round(5 + v * 95)}%, #131315)`;
if (v > 0.45) dot.style.boxShadow = `0 0 ${(v * 5).toFixed(1)}px ${color}`;   // 高密度处发光
```

- 每行左侧是名称 + 占比(等宽小字),右侧是点链;行与行之间不留分隔线,靠留白。
- 峰值用一条静止的竖直虚引线 + 悬浮小卡(`PEAK 12:30 / 504 alerts`),不要用 tooltip 跟鼠标。
- 底色上的点必须"暗部够暗":最低透明度约 5%,否则整条都是噪点。

---

## 7. 覆盖率矩阵(+ 缺口斜纹)

**何时用**:两个离散维度(战术 × 数据源、能力 × 区域)的覆盖/深度。

```css
.cov{ display:grid; grid-template-columns:104px repeat(6,1fr); gap:4px; align-items:center; }
.cov .ch{ writing-mode:vertical-rl; transform:rotate(180deg); font-size:9.5px; color:var(--ink-3); }
.cell{ height:19px; border-radius:4px; background:var(--fill,var(--surface-2)); }
.cell.gap{ background:repeating-linear-gradient(45deg,rgba(255,255,255,.16) 0 1px,transparent 1px 5px);
           box-shadow:inset 0 0 0 1px rgba(255,255,255,.08); }
```
```js
cell.style.setProperty('--fill', `color-mix(in srgb, ${srcColor} ${Math.round(depth * 88)}%, #131315)`);
```

- 深度 = 颜色浓淡,一列一个色相,不要一列一个色相 + 一个明度变量。
- 缺口(没有规则)用斜纹而不是留白——留白会被读成"没加载"。
- 矩阵下方必须有一句结论 + 一个动作:`Vigil can draft rules for the 3 gaps…` → `Draft 3 rules`。

---

## 8. 迷你条(表格/列表里的量)

**何时用**:排行榜、目录列表、资源占比。条只是"量"的暗示,不是主角。

```css
.trow{ display:grid; grid-template-columns:1fr auto; gap:0 12px; align-items:center;
       padding:11px 0 12px; border-bottom:1px solid var(--line); }
.trow .bar{ grid-column:1/-1; height:3px; border-radius:99px; background:var(--surface-3); margin-top:8px; }
.trow .bar i{ display:block; height:100%; border-radius:99px; background:#C9D4FF; }
.trow .bar i.top{ background:var(--accent); }     /* 只高亮第一名 */
```

条高 2–3px,颜色是强调色的 30% 浓度;只有排第一的那条用满色。

---

## 9. 时间线(攻击链/事件流)

**何时用**:有先后顺序的事件,顺序本身是信息。

```css
.tl{ position:relative; padding-left:18px; }
.tl::before{ content:""; position:absolute; left:4px; top:6px; bottom:6px; width:1px; background:var(--line); }
.tl li{ position:relative; padding:6px 0 10px; }
.tl li::before{ content:""; position:absolute; left:-18px; top:12px; width:7px; height:7px;
                border-radius:50%; background:var(--c1); box-shadow:0 0 0 3px var(--surface); }
```

- 时间戳用等宽字体放在**左侧独立列**,不要塞进句子。
- 节点颜色 = 数据源颜色;最后一个节点加光环表示"当前"。

---

## 10. 控件三件套

```html
<!-- 分段控件:用于切换粒度,只有一个被选中 -->
<div class="seg"><button aria-pressed="true">Day</button><button aria-pressed="false">Week</button></div>

<!-- 药丸:用于状态,永远带色彩语义 -->
<span class="pill pill--ok">Free</span><span class="pill">Busy until 13:35</span>

<!-- 开关:用于"自动"这种持续状态 -->
<button class="switch" role="switch" aria-checked="true" aria-label="Auto-assign"></button>
```
```css
.seg{ display:flex; gap:2px; padding:3px; background:var(--surface-2);
      border:1px solid var(--line); border-radius:9px; }
.seg button{ font-size:11.5px; color:var(--ink-3); padding:4px 10px; border-radius:6px; }
.seg button[aria-pressed="true"]{ background:var(--surface-3); color:var(--ink); }
```

按钮只有三档:主(与底色对比最强)、次(发丝线 + 透明底)、文字链接。
主按钮同一屏只出现一次。

---

## 11. 拖拽派活

**何时用**:把条目分配到容器(任务→Agent、卡片→列、文件→文件夹)。

```js
// 1. 位移超过 5px 才算拖拽,否则视为点击
if (!drag.active && Math.hypot(e.clientX - drag.x0, e.clientY - drag.y0) < 5) return;

// 2. 自己造 ghost,才能有倾斜和阴影
const ghost = card.cloneNode(true);
ghost.classList.add('ghost');
ghost.style.width = card.getBoundingClientRect().width + 'px';
document.body.append(ghost);

// 3. 用 elementFromPoint 找落点,给目标加 .drop
const agent = document.elementFromPoint(e.clientX, e.clientY)?.closest('.agent');
document.querySelectorAll('.agent').forEach(a => a.classList.toggle('drop', a === agent));
```
```css
.ghost{ position:fixed; z-index:99; pointer-events:none;
        box-shadow:var(--shadow-float); transform:rotate(1.6deg) scale(1.02); }
.agent.drop{ background:var(--accent-soft); border-color:#CBD8FF; }
.task.is-drag{ opacity:.35; }
```

- 原卡片半透明留在原位(35%),ghost 跟随光标,落点整行染色——三个信号同时存在,用户不会跟丢。
- `touch-action:none` 加在可拖元素上,否则移动端会被滚动抢走。
- 必须有键盘替代:每张卡带一个 `.assign` 下拉,`Enter` 时聚焦;`:focus-visible` 时才显示。
- 放下后立刻更新计数与合计,chip 用 `@keyframes pop` 200ms 出现。

---

## 12. 进度 + 一个 flourish

**何时用**:Agent 任务、长流程、批量导入。用"正在长出东西"替代转圈。

```js
const flower = (petal, core) => `
  <svg viewBox="0 0 26 46" preserveAspectRatio="none" aria-hidden="true">
    <path class="vine" d="M13 0 C 18.5 11, 7.5 23, 13 34 C 16 40, 11.5 43, 13 46"/>
    <g class="flower" transform="translate(13,23)">
      ${[...Array(6)].map((_, i) => `<ellipse cx="0" cy="-6.2" rx="3.6" ry="5.2"
        transform="rotate(${i * 60})" fill="${petal}" opacity=".95"/>`).join('')}
      <circle r="3.4" fill="${core}"/>
    </g>
  </svg>`;
```
```css
.vine{ fill:none; stroke:#5D6E4F; stroke-width:1.3; stroke-dasharray:80; stroke-dashoffset:80;
       animation:grow .8s var(--ease-out) forwards var(--vd,0s); }
@keyframes grow{ to{ stroke-dashoffset:0 } }
.flower{ opacity:0; transform-box:fill-box; transform-origin:center;
         transform:scale(.35) rotate(-22deg); animation:bloom .6s var(--ease-out) forwards var(--fd,.3s); }
@keyframes bloom{ to{ opacity:1; transform:scale(1) rotate(0) } }
```

- 每个已完成项一颗花,未完成项是花苞;藤蔓逐段长出,划线用渐变 `scaleX` 从 0 到 1。
- 错峰:`--d: 0.45 + i * 0.16s`,总时长控制在 1.5s 内。
- 装饰全部 `aria-hidden="true"`;状态文字(`4 of 5`、`2.9s`)必须是真数据。

---

## 13. 空状态 / 骨架屏

**何时用**:任何列表、图表、队列在"没数据"和"正在取数"时。

```html
<div class="empty">
  <div class="glyph"><svg …></svg></div>
  <p>No alerts in this range</p>
  <button class="btn">Widen the date range</button>
</div>
```
```css
.empty{ display:grid; justify-items:center; gap:10px; padding:44px 20px; text-align:center; }
.empty .glyph{ width:34px;height:34px;border-radius:10px;border:1px dashed var(--line-strong);
               display:grid;place-items:center;color:var(--ink-3); }
.empty p{ margin:0; font-size:12.5px; color:var(--ink-2); }
```

- 骨架屏用与最终布局同尺寸的块(不是为了好看,是为了不跳动):
  `background:linear-gradient(90deg,var(--surface-2),var(--surface-3),var(--surface-2))` + `animation: shimmer 1.4s infinite`。
- 空状态给一个**下一步动作**,不要只写"暂无数据"。
