# BAS 渲染规则与动画编译机制

本文档说明 BAS 脚本在浏览器/播放器中的精确编译逻辑、DOM/CSS/SVG 渲染映射、时间轴与生命周期行为，以及实战避坑要点。依据 `bilibiliplayer/bas-danmaku`（`index.ts`、`preprocess.ts`、`renderer.ts`、`lifetime.ts`、`css/index.less`）并与 `bas/docs/bas.js` 对照确认。

---

## 1. 舞台容器、坐标系与 3D 透视

### 1.1 舞台尺寸适配

外层舞台 `.bas-danmaku` 在播放器容器中绝对定位居中（`left: 50%; top: 50%; transform: translate(-50%, -50%)`）。当播放器传入视频分辨率 `(videoW, videoH)` 调用 `resize` 时，舞台按视频宽高比**等比缩放并居中铺满**（保留黑边区域不溢出）：

- 容器更宽（`containerW / videoW > containerH / videoH`）：`height: 100%`，`width` 收缩至与视频同比例。
- 容器更高：`width: 100%`，`height` 收缩至与视频同比例。

所有百分比计算均以 `.bas-danmaku` 实测宽高 `(W, H)` 为基准，定义比例因子：

$$x_{\text{prop}} = \frac{W}{100}, \quad y_{\text{prop}} = \frac{H}{100}$$

### 1.2 3D 透视距离

每条 BAS 弹幕会创建一个铺满舞台的 `.bas-danmaku-item-wrap`（`z-index: 10`），其 `perspective` 动态计算为 **55° 水平视场角（FOV）**：

$$\text{perspective} = \frac{W}{2 \cdot \tan(27.5^\circ)} \approx 0.9605 \cdot W$$

- `perspective-origin` 为默认 `50% 50%`（舞台中心），因此相同 `rotateX`/`rotateY` 在舞台边缘与中心会产生不同的透视斜切。
- `.bas-danmaku-item` **未设置 `transform-style: preserve-3d`**，子元素（`parent`）会被压平到父元素的 2D 平面后再整体做 3D 变换，不会与父级之外的兄弟元素产生 3D 空间穿插。

### 1.3 单位换算（`percentObj2Num`）与子元素坐标陷阱

渲染前会对所有 `defs`、`sets`、`def2set` 执行一次数值归一化：

| 属性 | 纯数字 `N` 的实际像素 | 百分比 `P%` 的实际像素 |
| --- | --- | --- |
| `x`（顶层对象） | `N` px | `P * W / 100` px |
| `y`（顶层对象） | `N` px | `P * H / 100` px |
| `x`（带 `parent` 子对象） | **`N * (W_parent / W)` px（被错误缩放！）** | `P * W_parent / 100` px |
| `y`（带 `parent` 子对象） | **`N * (H_parent / H)` px（被错误缩放！）** | `P * H_parent / 100` px |
| `fontSize` | `N` px | `P * W / 100` px（始终按舞台宽度，即使有 `parent`） |
| `width`（`path`） | `N` px | `P * W / 100` px |
| `height`（`path`） | `N` px | `P * H / 100` px |
| 其余数值（`alpha`、`anchorX/Y`、`scale`、`rotate*`、`*Alpha`、`*Width`） | 原值 `N` | **原值 `P`（不除以 100！）** |

> **关键结论**：
> 1. 凡是带 `parent` 的子对象，`x`/`y` **必须使用百分比 `%`**，避免纯数字在 `percentObj2Num` 被除以舞台尺寸后又乘以父元素尺寸导致坐标错乱。
> 2. `anchorX`、`anchorY`、`alpha`、`scale` 等比率属性**绝不能写 `%`**（写 `anchorX = 50%` 会变成 `translate(-5000%, 0%)` 飞出屏幕）。

---

## 2. 双层 DOM 结构与 CSS/SVG 映射

每个定义的对象最终渲染为嵌套的双层 `<div>`：

```html
<div class="bas-danmaku-item bas-danmaku-item-<type> bas-danmaku-item--<name>" style="/* 外层样式 */">
  <div class="bas-danmaku-item-inner" style="/* 内层样式 */">
    <!-- text: 文本 + 子元素 | button: 文本 | path: <svg><path .../></svg> + 子元素(v2) -->
  </div>
</div>
```

### 2.1 外层 `.bas-danmaku-item`

基础 CSS：`position: absolute; line-height: 1; transform-origin: 0 0; animation-fill-mode: forwards; pointer-events: none; user-select: none;`（子元素额外有 `left: 0; top: 0;`）。

外层内联样式承载：
- 动画绑定：`animation-name`、`animation-duration`、`animation-timing-function`、`animation-delay`（同时输出无前缀与 `-webkit-`）。
- 通用外层属性：`alpha` → `opacity`、`color` → `color`、`zIndex` → `z-index`。
- 初始 `transform`：
  - `text`：`translate(Xpx, Ypx) [rotateX(RXdeg) rotateY(RYdeg) rotateZ(RZdeg)] scale(S)`（三轴角度全为 0 时省略 `rotate*`）。
  - `button`：`translate(Xpx, Ypx) scale(S)`，同时写入 `color: rgba(textColor, textAlpha)`、`background-color: rgba(fillColor, fillAlpha)`，且 CSS 附加 `pointer-events: auto; padding: 10px 20px; border-radius: 3px;`。
  - `path`：`translate(Xpx, Ypx)[ rotateX(...) rotateY(...) rotateZ(...)]`（v2 `bilibiliplayer` 支持三轴旋转；v1 仅 `translate`）。`scale` 不写在外层。

### 2.2 内层 `.bas-danmaku-item-inner`

基础 CSS：`border: 0; transform-origin: 0 0;`（`text` 附加 `pointer-events: none; border-style: solid;`）。

内层内联样式由 `getStyleIn` 生成：
- **描边**：仅在 `strokeWidth && strokeColor` 均为真值时输出 `-webkit-text-stroke: <strokeWidth>px #<hex>;`。**`strokeColor = 0x000000` 为假值，会完全跳过描边**；黑色描边应使用 `0x000001`。注意 `-webkit-text-stroke` 居中于字形轮廓，与阴影不同。
- **字体**：按逗号拆分 `fontFamily` 后逐项加双引号并追加 `,sans-serif`。
- **阴影**：`textShadow` 为真值（默认 `1`）时设为四向 `1px` 黑色模糊阴影：`rgb(0, 0, 0) 1px 0px 1px, 0px 1px 1px, 0px -1px 1px, -1px 0px 1px`；为 `0` 时 `none`。
- **字重**：`bold` 为真值（默认 `1`）时 `bold`，否则 `normal`。
- **字号与突破 12px 下限**：
  - `fontSize >= 12`：`font-size: <fontSize>px;`
  - `fontSize < 12`：`font-size: 12px;`，并在内层 `transform` 前缀插入 `scale(<fontSize / 12>) `。
- **锚点偏移**：同时存在 `anchorX` 与 `anchorY` 属性时，在内层 `transform` 追加 `translate(-anchorX * 100%, -anchorY * 100%)`。
  - 因为外层与内层 `transform-origin` 均为 `0 0`，内层先将元素以自身宽高偏移到锚点对齐原点 `(0, 0)`，外层再做 `translate(x, y) rotate* scale(s)`，从而保证**定位、旋转与缩放均精确围绕锚点执行**。

### 2.3 `DefPath` 的 SVG 尺寸与绘制规则

`<svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg" ...>` 属性按以下三种分支生成：

1. **有 `viewBox` 且设置了 `width` 或 `height`**：输出 `viewBox="..."` 及对应的 `width="w * (scale || 1)"`、`height="h * (scale || 1)"`。
2. **有 `viewBox` 但未设 `width` 和 `height`**：取 `parseInt(viewBox.split(' ')[2], 10) * (scale || 1)` 作为像素 `width`。因此 `viewBox` 四项必须以单空格分隔。
3. **无 `viewBox` 且 `scale` 非 0**：输出 `style="transform:scale(<scale>);transform-origin: 0 0;overflow:visible;"`（SVG 布局框保持浏览器默认 `300×150`，通过 `overflow:visible` 显示越界路径）。

注意：三种分支均把 `scale = 0` 当作假值（回退为 `1` 或省略缩放），无法通过 `scale = 0` 隐藏 `path`。

`<path>` 属性：`fill="rgba(fillColor, fillAlpha)"`、`stroke="rgba(borderColor, borderAlpha)"`、`stroke-width="<borderWidth>"`、`d="<d>"`，v2 另带无引号的 `stroke-dasharray=<val> stroke-dashoffset=<val>`（因此虚线参数禁止空格，改用逗号如 `"6,3"`）。

### 2.4 父子层（`parent`）测量与层级规则

- **谁能挂载子元素**：v1 仅 `DefText` 会渲染子元素；v2 `bilibiliplayer/bas-danmaku` 同时支持 `DefText` 和 `DefPath`。
- **父尺寸测量（`defSize`）**：当父元素未同时具备 `width` 和 `height` 时，使用离屏 Canvas 2D 测量 `content` 单行宽度作为 `width`，并以 `fontSize` 作为 `height`。
  - **测量偏差**：此时 `content` 已经过 `htmlEncode`，空格已变成 6 字符的 `&nbsp;`，换行已变成 `<br>`，且 Canvas 不计算多行高度。因此含空格或换行的父文本，其子元素的 `x`/`y` 百分比基准宽度会明显偏大、高度固定为单行 `fontSize`。
  - `DefPath` 作为父元素时，务必同时显式设置 `width` 和 `height`，否则退回文本测量得到 `NaN`。
- **堆叠上下文**：外层元素带有 `transform`（以及 `opacity < 1`），会建立独立 CSS 堆叠上下文，子元素的 `zIndex` 仅在同父级内部排序。

---

## 3. 动画编译、关键帧与冲突消解

### 3.1 `def2set` 编译规则（`prepareDanmaku`）

遍历顶层 `sets[group]`（`group = 0, 1, 2, ...`）：

- **`Unit`（单条 `set`）**：`delay = 0`，`valueStart = null`，`valueEnd = set.attrs`。
- **`Parallel`（`{ ... }` 语句组）**：组内每条 `set` 共享同一 `group`，`delay = 0`，`valueStart` 未写入，`valueEnd = extend(prevValueEnd, set.attrs)`。
- **`Serial`（`then` 串联链）**：整条链共享同一 `group`。维护单一累加游标 `delay`（初始 `0`），每经过一项（无论目标是哪个对象）都将 `delay += set.duration`。
  - 对同一对象的后续串联步骤，`valueStart` 向前查找同一链内最近一次非空的 `valueEnd`；`valueEnd = extend(valueStart, set.attrs)`。
  - **重要推论**：`Serial` 链中每一步的 `valueEnd` 会**累积保留前面步骤修改过的所有属性**！

### 3.2 `@keyframes` 生成规则（`keyframesTemplate`）

每个动画项生成一个 `@keyframes bas-<dmid>-<name>-<idx>`：

1. **Transform 通道**：只要 `valueStart` 或 `valueEnd` 含 `x`、`y`、`rotateX`、`rotateY`、`rotateZ`、`scale` 中的任意一项，就同时生成 `0%` 和 `100%` 的完整 `transform`：
   - 起点分量取 `valueStart[k] ?? def.attrs[k] ?? 0`（v1 对 `0` 有假值回退 bug，v2 用 `!== undefined` 修正）。
   - 终点分量取 `valueEnd[k] ?? valueStart[k] ?? def.attrs[k] ?? 0`。
   - `DefText` / `DefPath`（v2）：`translate(x, y) rotateX(rx) rotateY(ry) rotateZ(rz) scale(s)`（`DefPath` 的 `s` 恒为 `1`）。
   - `DefButton`（及 v1 `DefPath`）：**仅输出 `translate(x, y)`**。因此对 `scale != 1` 的按钮施加 `x`/`y` 动画时，`scale` 会在动画开始瞬间丢失！
2. **其他渐变属性**：遍历 `valueStart`（若有）与 `valueEnd`，经 `getStyleOut` 仅输出 `alpha`（`opacity`）、`color`（`color`）、`zIndex`（`z-index`）。
3. **空关键帧**：若 `styleEnd` 为空且存在 `styleStart`（或非现代 Chromium 引擎），补写 `line-height: 1;` 以保证 `animationend` 事件正常派发。

> **关键推论（非同组二次位移回跳）**：
> 因为 `transform` 只要进入生成分支就必然写出 `0%`（且 `valueStart` 为 `null` 时取 `def.attrs` 初始值），若把同一对象的两段位移拆到两个不同的顶层语句（如 `set a { x=50% } 1s` 与 `set a {} 1s then set a { x=80% } 1s`），第二段在 `t = 1s` 时会**先瞬间回跳到 `def` 初始坐标再移动到 `80%`**。同一对象的连续变换必须放在同一条 `then` 链中！

### 3.3 属性冲突消解

按对象逐个检查 `def2set[name]` 中所有非空动画的时间区间 `[delay, delay + duration]`（四舍五入到 10 位小数）：

- **属性合并**：`x`、`y`、`rotateX`、`rotateY`、`rotateZ`、`scale` 统一映射到同一冲突键 `'transform'`；其余属性以各自属性名为键。
- **重叠判定**：两段动画来自**不同 `group`**、双方时长均 `> 0`，且时间开区间相交（含包含与完全重合；端点相接如 `[0, 1]` 与 `[1, 2]` 不冲突）。
- **处置方式**：保留较晚出现的 `group`，**将较早的整个 `group` 在该对象上的全部动画整组删除**（不止删冲突属性，而是整条串联链全部清除）。
- **隐性冲突陷阱**：由于 `Serial` 会把前一步的 `valueEnd` 累积复制到后一步，若组 0 为 `set a { x = 50% } 1s then set a { alpha = 0 } 1s`，组 0 第 2 步 `[1s, 2s]` 的 `valueEnd` 仍包含 `x`；此时若组 1 在 `[1s, 2s]` 修改 `x`，同样会判定冲突并删除整个组 0！
  - **正确并行模式**：不同顶层组各管各的正交通道（例如组 0 全程只动 `transform` 属性，组 1 全程只动 `alpha`，组 2 全程只动 `color`），互不交叉即可稳定并行。

---

## 4. 生命周期、`seek` 与瞬变属性

### 4.1 元素与整条弹幕的生命周期

对每个对象 `name`，在预编译末尾按三选一补齐寿命计时：

1. **显式指定了 `def` 的 `duration > 0`**：追加一个 `group = -1`、名为 `bas-<dmid>-<name>-duration`、`delay = 0`、时长为 `duration` 的空动画。
   - 无论其他 `set` 动画总长更短还是更长，该对象均**严格在 `duration` 时刻销毁**（更短则以 `animation-fill-mode: forwards` 停留在终态直到 `duration`；更长则在 `duration` 触发 `animationend` 时被强行提前移除）。
2. **未指定 `duration`，且有 ≥ 1 条有效 `set` 动画**：所有 `set` 动画全部结束时销毁（即 `max(delay + duration)`）。动画结束即消失，不会自动停留；需停留时在末尾追加 `then set obj {} <停留时间>` 或显式设置 `duration`。
3. **未指定 `duration`，且无任何 `set` 动画**：自动补一条 `4s` 空动画（`bas-<dmid>-<name>-0`），默认存活 **4 秒**。

- **父子联动**：父节点销毁移除 DOM 时，所有子元素立即随子树一同消失，即使子元素自身 `duration` 更长。
- **整条弹幕时长**：`dm.duration = max(delay + duration)`（遍历所有对象冲突消解后的动画）。
- **实时播放与 `seek`**：播放循环每帧触发 `stime ∈ [pTime, cTime)` 的新弹幕；拖拽或 `resize` 触发 `refresh()`，清空舞台并重建所有满足 `stime < t < stime + duration` 的弹幕，将每段动画的 `animation-delay` 减去已流逝时间 `t - stime`（负延迟快进到当前进度）。

### 4.2 瞬变属性机制（`content` / `text` / `fontSize`）

这三项不可渐变属性不通过 CSS `@keyframes` 生效，而是由 JS `transience(defName)` 驱动：

1. 弹幕插入 DOM 时（`t = 0`），`endProgress[name] = 0`，渲染器**立即调用一次 `transience(name)`**，直接应用 `def2set[name][0].valueEnd` 中的 `content`/`text`/`fontSize`！
2. 此后每触发一次该对象的 `animationend`，`endProgress[name]` 自增 `1`，并应用 `def2set[name][endProgress].valueEnd` 中的瞬变属性。

由此产生 4 个极其重要的行为特征：

- **生效时机是“该段动画开始时”而非“结束时”**：想让文本在 2s 后改变，必须先写前置空动画：
  ```js
  set t {} 2s
  then set t { content = "2秒后出现" } 3s
  ```
  如果直接写 `set t { content = "新内容" } 3s`，`"新内容"` 在 `t = 0` 就会立刻替换初始 `content`。
- **不可与并行动画或显式 `duration` 混用瞬变**：`endProgress` 仅按 `animationend` 到达次数计数，一旦多组动画交错结束，索引会错位。
- **修改 `content` 会清空子元素**：`transience` 直接覆写 `.bas-danmaku-item-inner` 的 `innerHTML`，同时因 `Serial` 累积 `valueEnd`，后续每个串联步骤开始时都会再次覆写 `innerHTML`。勿对含子元素的父文本动态修改 `content`。
- **动态切换 `<12px` 与 `>=12px` 字号的已知缺陷**：`transience` 设 `fontSize < 12` 时直接覆盖 `inner.style.transform = "scale(...)"`，会**冲掉锚点 `translate(-anchorX*100%, -anchorY*100%)`**；从 `<12px` 切回 `>=12px` 时又不会清除旧的 `scale(...)`。动态改 `fontSize` 时应保持均 `>= 12px`（或改用 `scale` 动画）。
- **`seek` 限制**：拖拽时间轴到串联链中后段时，前置已结束的负延迟动画在浏览器中通常不再补发 `animationend`，可能导致中段 `content`/`text`/`fontSize` 瞬变未触发。

---

## 5. 性能与渲染器内部优化说明

- 每条 BAS 弹幕会向 DOM 注入一个 `<style>` 和对应数量的 `<div>`/`<svg>` 节点；大量短周期频繁重建或同屏过多复杂 3D/SVG 动画会增加浏览器重绘开销。
- `bilibiliplayer/bas-danmaku` 包含以下对脚本语义透明的渲染优化（不影响常规脚本写法，但在调试 DOM 结构时可留意）：
  - **冗余子寿命省略（`lifetime.ts`）**：当子元素仅含纯计时空动画且父文本节点的销毁时间严格早于子元素时，省略该不可达子动画。
  - **静态相邻路径合并**：同层相邻、变换/样式/`viewBox` 完全一致、`alpha` 为 1、无 `target` 与子元素且已省略冗余寿命的多个 `DefPath`，会合并渲染为单个 `<svg>` 内的多个 `<path>`。
  - **精确帧捕获（`renderAt`）**：通过暂停播放、等待字体加载与 Web Animations API 将所有动画时间锚定在负延迟对应的 `currentTime = 0`，用于离线逐帧导出。

---

## 6. 常见陷阱速查表

| 现象 / 问题 | 根因 | 正确做法 |
| --- | --- | --- |
| 报错 `意外的字符` | 使用了 `/* */` 注释、单引号字符串、字符串内直接换行或非法转义（如 `\/`） | 仅用 `//` 注释、双引号字符串、`\n` 换行及合法转义 |
| `cubic-bezier(0.4, 0, 0.2, 1)` 缓动失效 | `htmlEncode` 将空格转为 `&nbsp;` 破坏 CSS 语法 | 去掉所有空格：`"cubic-bezier(0.4,0,0.2,1)"` |
| `set` 数组缓动 `[50%, "ease"]` 位置消失 | v2 不拆包数组，算出 `NaNpx`；v1 忽略单属性缓动 | 使用块级缓动 `set t { x = 50% } 1s, "ease"` |
| `{ ... } then ...` 或 `{ ... then ... }` 动画不执行 | 预编译仅展开一层 `items`，不支持嵌套 | 拆成多个顶层 `then` 链并用空 `set obj {} T` 对齐延迟 |
| 元素移动后突然消失 | 未设 `duration` 时，动画结束即销毁 | 末尾追加 `then set obj {} T` 或在 `def` 中设 `duration` |
| 第二段移动先闪回初始位置 | 两段位移分属不同顶层语句，`transform` 的 `0%` 回落到 `def` 初始值 | 将同一对象的连续位移/旋转/缩放放入同一条 `then` 链 |
| 并行动画中整条位移链莫名消失 | 两个顶层组在时间上重叠触碰了 `transform`（或 `Serial` 累积保留了 `x`） | 正交分组：`transform`、`alpha`、`color` 各自独占顶层组 |
| `anchorX = 50%` 或 `alpha = 50%` 异常 | 比率属性不支持 `%` 换算，`50%` 直接按 `50` 使用 | 写小数：`anchorX = 0.5`、`alpha = 0.5` |
| `strokeColor = 0x000000` 没有描边 | `if (strokeWidth && strokeColor)` 把 `0` 判为假 | 用 `strokeColor = 0x000001` |
| 按钮移动后缩放变回 1 倍 | `DefButton` 关键帧 `transform` 仅输出 `translate`，丢弃 `scale` | 避免对 `scale != 1` 的按钮做位移动画，改调 `fontSize` |
| `bvid` 按钮点击变成跳转时间轴 | v2 按属性名推断 `target` 类型，缺 `av`/`page` 时默认 `seek` | `av { bvid = "BV..." page = 1 }` |
| `parent` 子元素纯像素坐标位置错乱 | `percentObj2Num` 先除以舞台尺寸，渲染时再乘以父尺寸 | 子元素 `x`/`y` 一律使用 `%` |
| `content` 替换把子元素抹掉或立刻生效 | `transience` 在动画索引开始时直接覆写 `innerHTML` | 延迟变字须前置 `set obj {} T`；有子元素时勿动态改 `content` |
| 对象名含 `$` 或 `@` 导致运行时报错 | 词法虽允许，但拼接 CSS 选择器 `.bas-danmaku-item--<name>` 非法 | 对象名仅用 `[a-zA-Z_][a-zA-Z0-9_]*` |
