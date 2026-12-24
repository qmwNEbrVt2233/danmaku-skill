---
name: bas-danmaku
description: Author, analyze, debug, and review Bilibili BAS (Bilibili Animation Script) danmaku scripts using exact lexical/grammar syntax, attribute semantics, animation compilation rules, and DOM/CSS/SVG rendering behavior. Use whenever writing, converting, explaining, or troubleshooting BAS high-level danmaku code.
---

# BAS 高级弹幕（Bilibili Animation Script）

本 skill 说明 B 站 BAS 高级弹幕的完整词法/语法规范、对象属性、动画编译与冲突消解机制，以及 DOM/CSS/SVG 渲染规则。内容基于 BAS 官方文档、早期混淆实现 `bas.js`（v1 语义）及现行 TypeScript 重写版 `bilibiliplayer/bas-danmaku`（内嵌 `@jsc/video 2.87.0` 解析器，v2 语义）源码交叉验证。

## 执行模型速览

每条 BAS 弹幕是一段独立脚本，在视频播放到该弹幕的 `stime` 时触发，按以下流水线运行：

1. **词法与语法解析**：将脚本解析为对象定义表 `defs`（`DefText` / `DefButton` / `DefPath`）与动画语句列表 `sets`（`Unit` / `Serial` / `Parallel`），并对所有字符串字段执行 `htmlEncode` 清洗。
2. **动画预编译**：将 `sets` 按目标对象归类为 `def2set[name]`，计算每段动画的 `delay`、`duration` 与累积的 `valueStart`/`valueEnd`，补齐生命周期空动画，按属性时间区间做冲突检测与整组剔除，并汇总整条弹幕总时长 `dm.duration`。
3. **DOM/CSS/SVG 渲染**：创建单条弹幕的 `.bas-danmaku-item-wrap` 容器（带 55° 水平视场角 `perspective`），生成内联 `<style>`（`@keyframes`）与双层 DOM（外层 `.bas-danmaku-item` 承载变换/透明度/颜色/层级与 CSS 动画，内层 `.bas-danmaku-item-inner` 承载字号/字体/描边/阴影/锚点偏移与内容/SVG/子元素），通过 `animationend` 推进瞬变属性与节点销毁。

## 编写与审查时的核心铁律

在编写或排查 BAS 脚本前，务必牢记以下由真实解析器与渲染器决定的硬性约束：

- **词法限制**：仅支持单行注释 `//`（**不支持 `/* */`**）；字符串仅支持双引号 `"..."` 且禁止原生换行（用 `\n`）；标识符仅允许 ASCII，且为避免破坏 CSS 选择器与 `@keyframes` 名称，**只使用 `[a-zA-Z_][a-zA-Z0-9_]*`**（勿用 `$`、`@`）。
- **声明顺序与时间**：所有 `def`/`let` 必须位于引用它的 `set` 之前；每条 `set` 语句必须显式提供时长（如 `0s`、`1s`），v2 省略时长会直接报错；不要使用文档提及的数组式单属性缓动 `[val, "easing"]`（v1 忽略，v2 算成 `NaN`），缓动必须写在 `set` 块末尾。
- **缓动禁止空格**：`defaultEasing` 经 `htmlEncode` 会将空格替换为 `&nbsp;`（U+00A0），导致 CSS 解析失败。写贝塞尔或步进函数时**不得含空格**，例如 `"cubic-bezier(0.42,0,0.58,1)"`、`"steps(4,end)"`。
- **动画组合限制**：渲染器仅展开一层 `sets`，**禁止在 `{ ... }` 并联组与 `then` 串联链之间互相嵌套**；需要多条串联链并行时，直接写为多个顶层语句并用前置空 `set obj {} T` 对齐延迟。
- **变换与冲突**：`x`、`y`、`rotateX`、`rotateY`、`rotateZ`、`scale` 共享同一个 `transform` 通道，不同顶层语句若在时间上重叠修改同一对象的 `transform`，**较早的整组动画都会被删除**；同一对象的连续位移/旋转/缩放必须写在同一条 `then` 链中，否则后续新组的 `0%` 关键帧会回跳到 `def` 初始位置。
- **单位与常见陷阱**：
  - `anchorX`/`anchorY`、`alpha`/`fillAlpha`/`borderAlpha`/`textAlpha`、`scale` 均为无单位小数（如 `0.5`），**不要加 `%`**（渲染器不会除以 100）。
  - `text` 描边判断条件为 `strokeWidth && strokeColor`，**纯黑 `strokeColor = 0x000000` 为假值会被忽略**，黑描边须写 `0x000001`。
  - 带 `parent` 的子元素必须用百分比 `%` 指定 `x`/`y`（纯数字会被错误缩放），且父元素销毁或修改 `content` 都会立刻清除子元素。
  - `content`/`text`/`fontSize` 为瞬变属性，在对应动画**开始时**（上一动画结束或初始 `t=0`）立刻生效；要延迟变字须先写空动画 `set t {} 2s then set t { content = "新文字" } 3s`。
  - `button` 动画 `x`/`y` 时关键帧不含 `scale`，会导致非 1 倍缩放丢失；`target` 使用 `bvid` 时须同时写 `page = 1`（或 `av`），否则目标类型会误判为 `seek`。

## 参考文档

按任务需要按需读取以下详细规范：

- **[references/syntax.md](references/syntax.md)**：完整词法/文法规则、时间与字面量格式、v2 模板与 `let`/克隆语法、`text`/`button`/`path`/`target` 全量属性表、`htmlEncode` 清洗规则及 v1/v2 兼容差异。
- **[references/rendering-rules.md](references/rendering-rules.md)**：舞台与 3D 透视公式、单位换算与父子坐标系、双层 DOM/CSS/SVG 映射、动画编译与关键帧生成、冲突消解算法、生命周期/seek/瞬变机制及完整避坑清单。
