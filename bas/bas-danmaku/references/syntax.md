# BAS 语法与属性参考

本文档完整描述 B 站 BAS（Bilibili Animation Script）的词法规则、文法结构、对象属性及字符串清洗语义。依据官方 `bas/docs` 文档、早期混淆实现 `bas/docs/bas.js`（以下称 **v1**）与现行 `bilibiliplayer/bas-danmaku` 及其内置 `@jsc/video 2.87.0` 解析器（以下称 **v2**）源码整理。

## 1. 词法规则（Lexical Rules）

### 1.1 空白与注释

- **空白字符**：空格（`0x20`）、水平制表符 `\t`（`0x09`）、换页符 `\f`（`0x0c`）、换行 `\n`（`0x0a`）、回车 `\r`（`0x0d`），词法阶段直接跳过。
- **注释**：仅支持 `//` 单行注释（直到 `\n` 或 `\r` 结束）。**不支持 `/* ... */` 块注释**，出现 `/*` 会直接触发词法错误（尽管部分编辑器高亮规则会为其着色）。

### 1.2 关键字与标识符

- **保留关键字（区分大小写）**：
  - v1 仅保留：`def`、`set`、`then`。
  - v2 保留：`def`、`set`、`then`、`let`、`apply`、`clone`。
  - 注：`clone` 仅在词法层保留，无对应文法规则，但不能用作标识符；`apply id(k=v ...)` 可通过语法解析，但预编译阶段会直接忽略。
  - `text`、`button`、`path`、`av`、`bangumi`、`seek` **不是**词法关键字，而是语义层识别的普通标识符。
- **标识符（`id`）**：
  - 词法正则：`[a-zA-Z_$@][a-zA-Z0-9_$@]*`（仅限 ASCII，不支持中文或 `-`）。
  - **命名规范**：渲染器会将对象名直接拼入 CSS 选择器 `.bas-danmaku-item--<name>` 与 `@keyframes bas-<dmid>-<name>-<idx>`。若对象名包含 `$` 或 `@`，会导致 `querySelector` 抛异常或 `@keyframes` 失效。**对象名务必限制为 `[a-zA-Z_][a-zA-Z0-9_]*`**。

### 1.3 字面量

| 字面量类型 | 词法/语法格式 | 合法示例 | 注意事项 |
| --- | --- | --- | --- |
| 数值 | `[+-]? (\d+(\.\d+)? \| \.\d+) ([eE][+-]?\d+)?` | `0`, `-12.5`, `.5`, `+1e-2` | `1.`（末尾小数点后无数字）非法；正负号为语法前缀，允许与数字间有空格。 |
| 百分比 | `<数值> %` | `50%`, `-12.5%`, `.5%` | 仅对 `x`、`y`、`fontSize`、`width`、`height` 按容器尺寸换算；其余属性不会除以 100（详见渲染规则）。 |
| 十六进制 | `0[xX][0-9a-fA-F]+` | `0xffffff`, `0x00a1d6`, `0XFF` | 仅用于颜色/整数；**不支持正负号与 `%`**；渲染取低 24 位 RGB。 |
| 时间 | 按 `h` → `m` → `s` → `ms` 严格降序拼接的非空序列，每段数值支持小数与科学计数法 | `500ms`, `1.5s`, `20.5s500ms`, `1h5m30s`, `.5s`, `1e2ms` | **不可带负号**；单位不可倒序或重复（如 `1s2h`、`1m2m` 会切分为两个 token 并报错）；内部统一转为毫秒数。 |
| 字符串 | 双引号 `"..."` | `"bilibili"`, `"第一行\n第二行"`, `"\u4e2d\x41"` | **不支持单引号 `'...'`**；字符串内部**禁止出现未转义换行符 `\n`/`\r`**；仅支持转义 `\"` `\'` `\\` `\n` `\r` `\t` `\xHH`（2 位十六进制）`\uHHHH`（4 位十六进制），其他 `\a`、`\b`、`\/` 等均会触发词法错误。 |

---

## 2. 完整语法结构

### 2.1 程序结构

脚本由零条或多条顶层声明/动画语句自由顺序组成：

```ebnf
Program   ::= Statement*
Statement ::= DefStmt | SetExpr
```

- **定义先于使用**：`set` 解析时会立即查表获取目标对象类型，因此 `def` / `let` **必须写在引用它的 `set` 语句之前**，否则解析抛错。
- **同名覆盖**：v2 中 `variableTable` 按名称索引，后定义的同名对象会覆盖前者；v1 会保留重复项并导致 DOM 选择器冲突。**始终为每个对象使用唯一名称**。

### 2.2 对象声明（`def`）

```ebnf
DefStmt ::= "def" ClassName ObjName "{" AttrList "}" ";"?
AttrList ::= (AttrName "=" Value ","?)*
```

- `ClassName`：`text`、`button`、`path`。
- 属性块 `{ ... }` 内每条赋值 `key = value` 之间可用换行、空格或可选尾逗号 `,` 分隔（v1 无尾逗号支持，推荐每行一条不加逗号以兼顾 v1/v2）；不可使用分号 `;` 分隔属性。
- `def` / `let` 声明末尾允许可选分号 `;`（v2）；`set` 语句后不可加 `;`。
- 同一属性块内重复赋同一属性时，以最后一次为准。

### 2.3 动画语句（`set` / `then` / `{ ... }`）

```ebnf
SetExpr ::= "set" ObjName "{" AttrList "}" Time ("," EasingString)?
          | "set" "(" ObjExpr ")" "{" AttrList "}" Time ("," EasingString)?   // 仅 v2
          | SetExpr "then" SetExpr
          | "{" SetExpr+ "}"
```

- **简单动画（Unit）**：`set t { x = 50% y = 50% } 1s, "ease-in-out"`
  - `Time`：动画持续时长。语法表虽允许省略，但 **v2 省略时间会直接抛出 `TypeError`**（v1 视为 `0ms`），**必须显式写出时间**（瞬时可写 `0s`）。
  - `EasingString`：可选，省略时默认为 `"linear"`。映射到 CSS `animation-timing-function`（如 `"linear"`、`"ease"`、`"ease-in"`、`"ease-out"`、`"ease-in-out"`、`"cubic-bezier(0.42,0,0.58,1)"`、`"steps(4,end)"`）。**函数型缓动内部严禁出现空格**（原因见第 4 节）。
  - 空动画 `set t {} 2s` 合法，常用作串联中的等待/停留段。
- **串联动画（Serial）**：`set a { ... } 1s then set b { ... } 2s then set a { ... } 1s`
  - 可串联同一对象或不同对象；后一段在前一段结束后开始（时间累加）。
- **并联动画（Parallel）**：
  - 方式一（推荐）：直接写多个独立的顶层 `set` 语句（或顶层 `then` 链），它们均从 `t = 0` 并行启动。
  - 方式二：用 `{ set a { ... } 1s  set b { ... } 1s }` 包裹。
- **严禁嵌套 `then` 与 `{ ... }`**：
  - 虽然文法上允许 `{ A B } then C` 或 `{ A then B  C }`，但 **v1 与 v2 的预编译/解析代码均仅展开一层 `items`**。嵌套后的内层语句既不会被正确解析属性，也会在预编译时因缺失 `targetName`/`duration` 被静默丢弃或导致 `delay` 变为 `NaN`。
  - 需要多条串联动画并行时，拆成多个顶层 `then` 链，并用前置 `set obj {} <延迟>` 对齐起播时间。
- **禁用数组式单属性缓动 `[val, "easing"]`**：
  - 文法保留了数组字面量 `[val, "easing"]`（官方文档亦提及），但 v1 渲染器完全忽略其中的单属性缓动，而 **v2 解析器不会拆包数组，导致渲染计算出 `NaNpx`**。需要不同属性用不同缓动时，拆分为多个顶层 `set` 语句（互不冲突的属性组可并行）。

### 2.4 v2 扩展语法（`let`、对象克隆与模板）

以下语法存在于现行 B 站播放器（`@jsc/video 2.87.0`）及 `bilibiliplayer/bas-danmaku` 中，**早期 `bas.js`（v1）不支持**：

```ebnf
// 模板定义：形参列表中的每个参数都必须写成 "参数名 = 默认值" 形式
DefTemplate ::= "def" ClassName TplName "(" (Param "=" Value ","?)* ")" "{" AttrList "}" ";"?

// let 绑定
LetStmt     ::= "let" ObjName "=" ObjExpr ";"?

// 对象表达式（生成新对象）
ObjExpr     ::= ExistingObj "{" AttrList "}"        // 克隆已有对象并覆盖部分属性
              | ClassName "{" AttrList "}"          // 匿名构造（text / button / path）
              | TplName "(" ArgList? ")"            // 模板实例化
              | "(" ObjExpr ")"                     // 括号分组
              | "(" ObjExpr "{" AttrList "}" ")"    // 对临时对象链式覆盖属性

ArgList     ::= Arg ("," Arg)*
Arg         ::= Value | Param "=" Value             // 位置参数或命名参数
```

- **模板求值规则**：
  1. 模板体内可将任意属性值写为形参标识符（如 `content = msg`）。
  2. 实例化时先匹配所有命名参数（`param = val`），再按定义顺序将位置参数依次填入剩余未匹配形参；未提供的形参取模板定义中的默认值。
- **临时目标 `set`**：如 `set (myTpl("hi")) { x = 80% } 2s`、`set (text { content = "hi" }) { x = 80% } 2s`，或带链式覆盖的双括号形式 `set ((myTpl("hi") { y = 30% })) { x = 80% } 2s`，均会注册一个内部临时名对象（`tpl_...` / `obj_...`）并直接对其施加动画。

---

## 3. 对象类型与全量属性表

### 3.1 通用属性（所有对象类型均支持）

| 属性 | 类型 | 默认值 | `set` 可变 | 可渐变 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `x` | number / percent | `0` | 是 | 是 | X 坐标。纯数字为 px，百分比为舞台（或父对象）宽度百分比。 |
| `y` | number / percent | `0` | 是 | 是 | Y 坐标。纯数字为 px，百分比为舞台（或父对象）高度百分比。 |
| `zIndex` | number | `0` | 否* | 否 | CSS `z-index`，值越大越靠上；同值按定义顺序后盖前。 |
| `scale` | number | `1` | 仅 `text` | 仅 `text` | 缩放倍率（无单位小数）。`button` 在 `set` 位移时会丢失初始 `scale`；`path` 的 `scale` 作用在 `<svg>` 上，不可动画且不能为 `0`。 |
| `duration` | time | 无 | 否 | 否 | 对象存活时间。显式设置时严格按该值销毁；省略时有动画则取动画总长，无动画默认 `4s`。 |

> \* 注：v2 解析器未对 `set` 属性做类型白名单过滤，写入 `zIndex` 虽会输出到关键帧 CSS 但呈离散跳变；v1 会忽略。

### 3.2 文本对象（`def text`）

| 属性 | 类型 | 实际默认值 | `set` 可变 | 可渐变 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `content` | string | `"请输入内容"` | 是（瞬变） | 否 | 文本内容。`\n` 转为 `<br>`，空格转为 `&nbsp;`。在 `set` 中修改会覆盖 `innerHTML` 并清除子元素。 |
| `alpha` | number | `1` | 是 | 是 | 不透明度 `[0, 1]`（无单位小数，勿加 `%`）。 |
| `color` | hex / number | `0xffffff` | 是 | 是 | 文字颜色（24 位 RGB）。 |
| `anchorX` | number | `0` | 否 | 否 | 水平锚点比例（如 `0.5` 为居中，**无单位小数，勿写 `50%`**）。 |
| `anchorY` | number | `0` | 否 | 否 | 垂直锚点比例（如 `0.5` 为居中，**无单位小数，勿写 `50%`**）。 |
| `fontSize` | number / percent | `25` | 是（瞬变） | 否 | 字号。纯数字为 px；百分比为**舞台宽度**百分比。支持 `<12px`（通过 `scale(fontSize/12)` 实现）。 |
| `fontFamily` | string | `"SimHei"` | 否 | 否 | 字体名，支持逗号分隔字体回退列表（如 `"Microsoft YaHei,SimHei"`），最终自动追加 `,sans-serif`。 |
| `bold` | number | `1` | 否 | 否 | 非 0 为 `bold`，`0` 为 `normal`。 |
| `textShadow` | number | `1` | 否 | 否 | 非 0 开启四向 `1px` 黑色文字阴影，`0` 关闭。 |
| `strokeWidth` | number | `0` | 否 | 否 | `-webkit-text-stroke` 描边宽度（px）。 |
| `strokeColor` | hex / number | `0xffffff` | 否 | 否 | 描边颜色。**注意：`0x000000`（数值 0）因假值判断会导致描边不生效，纯黑描边请写 `0x000001`**。 |
| `rotateX` | number | `0` | 是 | 是 | 绕锚点 X 轴 3D 旋转角度（度）。 |
| `rotateY` | number | `0` | 是 | 是 | 绕锚点 Y 轴 3D 旋转角度（度）。 |
| `rotateZ` | number | `0` | 是 | 是 | 绕锚点 Z 轴平面旋转角度（度）。 |
| `parent` | string | 无 | 否 | 否 | 父对象名称（必须已定义）。子元素挂载于父元素内部，随父元素整体变换、缩放、透明与销毁。 |

### 3.3 交互按钮（`def button`）

按钮默认自带固定 CSS 样式：`pointer-events: auto; padding: 10px 20px; border-radius: 3px;`。

| 属性 | 类型 | 实际默认值 | `set` 可变 | 可渐变 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `text` | string | `"请输入内容"` | 是（瞬变） | 否 | 按钮文字内容。 |
| `fontSize` | number / percent | `25` | 是（瞬变） | 否 | 按钮字号（百分比按舞台宽度换算）。 |
| `textColor` | hex / number | `0x000000` | 否 | 否 | 按钮文字颜色。 |
| `textAlpha` | number | `1` | 否 | 否 | 按钮文字不透明度 `[0, 1]`。 |
| `fillColor` | hex / number | `0xffffff` | 否 | 否 | 按钮背景填充色。 |
| `fillAlpha` | number | `1` | 否 | 否 | 按钮背景不透明度 `[0, 1]`。 |
| `target` | object | 无 | 否 | 否 | 点击跳转目标，取值为 `seek { ... }`、`av { ... }` 或 `bangumi { ... }`。 |
| `alpha` *(v2)* | number | 无 | 是 *(v2)* | 是 *(v2)* | 整体不透明度（同时作用于文字与背景）；v1 不支持。 |
| `anchorX/Y` *(v2)* | number | 无 | 否 | 否 | v2 中显式同时传入 `anchorX` 和 `anchorY` 亦可生效；v1 忽略。 |

#### `target` 目标对象属性

| 目标写法 | 字段 | 类型 | 必填 | 默认值 | 点击行为 |
| --- | --- | --- | --- | --- | --- |
| `seek { ... }` | `time` | time | 是 | 无 | 当前视频跳转到 `time`（秒 = `ms / 1000`）。 |
| `av { ... }` | `av` / `bvid` *(v2)* | number / string | 二选一 | 无 | 新窗口打开视频并暂停当前播放器。**v2 陷阱**：解析器按属性名推断类型，若只写 `bvid` 未写 `av` 或 `page`，类型会误判为 `seek`！使用 `bvid` 时务必补上 `page = 1`。 |
| | `page` | number | 否 | `1` | 视频分 P 号。 |
| | `time` | time | 否 | `0s` | 起始播放时间点。 |
| `bangumi { ... }` | `seasonId` | number | 是 | 无 | 番剧季 ID（`ss<seasonId>`），新窗口打开并暂停当前播放器。 |
| | `episodeId` | number | 是 | 无 | 番剧分集 ID（`#<episodeId>`）。 |
| | `time` | time | 否 | `0s` | 起始播放时间点。 |

### 3.4 矢量路径（`def path`）

渲染为内联 `<svg><path .../></svg>`。**形状与颜色属性（`d`、`fill*`、`border*`、`width`、`height`、`scale`）均不可通过 `set` 渐变**。

| 属性 | 类型 | 实际默认值 | `set` 可变 | 可渐变 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `d` | string | 无 | 否 | 否 | SVG `<path>` 路径指令字符串（如 `"M0,0 L10,10 Z"`）。 |
| `viewBox` | string | 无 | 否 | 否 | SVG 视口 `"minX minY width height"`，**四项之间请用单个空格分隔**（未设 `width`/`height` 时按空格切分取第 3 项）。 |
| `width` | number / percent | 无 | 否 | 否 | 显示宽度（百分比按舞台宽度）。**仅在设置 `viewBox` 时生效**。 |
| `height` | number / percent | 无 | 否 | 否 | 显示高度（百分比按舞台高度）。**仅在设置 `viewBox` 时生效**。 |
| `fillColor` | hex / number | `0xffffff` | 否 | 否 | 填充色（与 `fillAlpha` 组成 `rgba()`）。 |
| `fillAlpha` | number | `1` | 否 | 否 | 填充不透明度 `[0, 1]`。 |
| `borderColor` | hex / number | `0x000000` | 否 | 否 | 描边色（与 `borderAlpha` 组成 `rgba()`；此处 `0` 正常表示黑色）。 |
| `borderAlpha` | number | `1` | 否 | 否 | 描边不透明度 `[0, 1]`。 |
| `borderWidth` | number | `0` | 否 | 否 | SVG `stroke-width`（受 `viewBox` 坐标系缩放）。 |
| `alpha` *(v2)* | number | 无 | 是 *(v2)* | 是 *(v2)* | 整体元素 `opacity`；v1 忽略。 |
| `rotateX/Y/Z` *(v2)* | number | `0` | 是 *(v2)* | 是 *(v2)* | 三轴旋转角度（`bilibiliplayer/bas-danmaku` 补齐支持；v1 不支持）。 |
| `strokeDasharray` *(v2)* | string / number | 无 | 否 | 否 | SVG `stroke-dasharray`。因模板未加属性引号，**多段值请用逗号分隔（如 `"6,4"`），禁止空格**。 |
| `strokeDashoffset` *(v2)* | string / number | 无 | 否 | 否 | SVG `stroke-dashoffset`（同上，禁止空格）。 |
| `parent` *(v2)* | string | 无 | 否 | 否 | 归属父层；`path` 作为父层时须同时指定 `width` 和 `height`。 |
| `anchorX/Y` *(v2)* | number | 无 | 否 | 否 | v2 中显式同时设置 `anchorX` 和 `anchorY` 可使内层偏移生效。 |

---

## 4. 字符串清洗规则（`htmlEncode`）

所有字符串值在解析阶段都会经由 `htmlEncode(str, hasSpace, hasSpecial)` 处理，这直接影响部分属性的可写字符：

- 当 `hasSpecial = false` 时，先**直接删除** `&` `<` `>` `"` `'` `/` `:` `;`。
- 随后转义 HTML 实体，并将 `\n` 替换为 `<br>`。
- 当 `hasSpace = false` 时，将普通空格 `' '` 替换为 `&nbsp;`（HTML 解析后变为 U+00A0，而非 CSS 空白符）。

| 属性字段 | `hasSpace` | `hasSpecial` | 实际影响 |
| --- | --- | --- | --- |
| `content`、`text` | `false` | `true` | 安全保留所有符号（自动转义防 HTML 注入）；连续空格保留为 `&nbsp;`；`\n` 换行。 |
| `fontFamily`、`d`、`viewBox` | `true` | `false` | 保留空格；剔除 `& < > " ' / : ;`。 |
| `parent`、`set` 缓动字符串、其余字符串字段（如 `bvid`、`strokeDasharray`） | `false` | `false` | 剔除特殊字符且**将空格替换为 `&nbsp;`**。因此 `"cubic-bezier(0.42,0,0.58,1)"` 与 `"steps(4,end)"` **绝对不能包含空格**。 |

---

## 5. 最小完整示例

### 5.1 文本动画与父子层（v1 / v2 通用）

```js
// 居中入场、停留后变字并淡出
def text title {
    content = "BAS 弹幕"
    fontSize = 6%
    fontFamily = "Microsoft YaHei,SimHei"
    x = 50%
    y = 60%
    anchorX = 0.5
    anchorY = 0.5
    color = 0x00a1d6
    strokeWidth = 1
    strokeColor = 0x000001
    textShadow = 0
    alpha = 0
    zIndex = 2
}

def text badge {
    parent = "title"
    content = "LIVE"
    fontSize = 2%
    x = 100%
    y = 0%
    color = 0xff9100
}

// 顶层多条 then 链并行：一条控制位移，一条控制透明度
set title {
    y = 50%
} 0.8s, "cubic-bezier(0.22,1,0.36,1)"
then set title {} 2.2s

set title {
    alpha = 1
} 0.5s, "ease-out"
then set title {} 2s
then set title {
    alpha = 0
} 0.5s, "ease-in"
```

### 5.2 按钮与矢量路径

```js
def button jumpBtn {
    text = "跳转到 01:30"
    x = 10%
    y = 80%
    fontSize = 3%
    textColor = 0xffffff
    fillColor = 0x00a1d6
    fillAlpha = 0.85
    duration = 5s
    target = seek {
        time = 1m30s
    }
}

def path diamond {
    d = "M50,0 L100,50 L50,100 L0,50 Z"
    viewBox = "0 0 100 100"
    width = 10%
    x = 45%
    y = 20%
    fillColor = 0xff6699
    fillAlpha = 0.8
    borderColor = 0xffffff
    borderWidth = 4
    duration = 3s
}
```

### 5.3 模板与 `let` 复用（仅 v2）

```js
def text subtitleTpl(msg = "", posY = 85%) {
    content = msg
    fontSize = 4%
    x = 50%
    y = posY
    anchorX = 0.5
    anchorY = 0.5
    color = 0xffffff
    duration = 3s
}

let line1 = subtitleTpl("第一行字幕")
let line2 = subtitleTpl("第二行字幕", posY = 92%)
let line2Shadow = line2 {
    color = 0x00a1d6
    zIndex = -1
}
```
