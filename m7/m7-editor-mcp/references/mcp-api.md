# m7-editor MCP 调用参考

此参考描述仓库 `src/mcp/server.ts`、`src/utils/danmakuGenerator.ts`、`src/core/danmaku.ts`、`src/components/player/DanmakuLayer.vue`、`src/components/preference/projectManager.vue`、`src/store/editor.ts` 和 `src/components/preference/about.vue` 中的行为。实际调用时以 MCP 当前注册的 Zod schema 为准。

## 会话与常用流程

- 编辑器必须正在运行并连接 MCP 本机桥。`get_editor_state` 返回离线错误时，先让用户启动或重新连接桌面应用；MCP stdio 服务与桌面应用可分别运行。
- 先 `get_editor_state` 确认工程（`projectMode`、`activeFolderProject`、`showProjectManager`）、播放头、画布、时间轴弹幕范围（`timelineRange`）与选择范围；需要检查具体对象时用 `list_danmakus`。
- 若 `ready` 为 `false`（应用停留在启动工程管理界面），或需要切换/新建/导入/管理工程，可直接使用文件系统与工程管理工具：先调 `get_file_system_state` 查看 `defaultProjectsDir`、已注册的 `projects`、日志目录与全局设置，再按需要调用 `create_folder_project`、`load_folder_project`、`import_folder_project`、`import_single_project`、`import_xml_danmakus` 或 `skip_folder_project` 进入编辑状态；若需向用户确认打开哪个工程，也应先读取工程列表再询问。
- 所有工程/文件系统 MCP 工具与 `src/components/preference/projectManager.vue` 复用同一套 store 动作与 UI 同步逻辑，会刷新工程管理列表、关闭工程管理弹窗并记录非阻塞日志/告警，但不会弹出阻塞人工点击的确认对话框。
- 普通字段编辑和工具栏操作默认作用于当前选择。可先用 `select_by_command` 筛选（支持 `id:"'1','2'"` 等条件，MCP 调用时可省略 `/s`），也可在读取弹幕时用 ID 列表缩小检查范围。需要预先排版对齐或估算底板宽度时，可先用只读工具 `measure_text` 获取渲染宽高和居中参考坐标。
- 创建或编辑后检查操作结果的新增、修改、删除和选中 ID；需要视觉检查时调用 `get_frame`。创建成功会自动分配新 ID 并选中新弹幕。
- 不要把 `get_frame` 当作截图当前播放头：它渲染传入的 `timeMs`，不会改变主窗口播放头或工程。
- `save_folder_project` 与 `backup_folder_project` 只适用于文件夹工程；单文件工程会返回错误。
- `reload_app` 会调用前端 `window.location.reload()`，立即清空内存中的所有历史快照（`historySnapshots`）与未保存的编辑状态并回到启动阶段（`ready=false`），仅在界面卡死、状态严重损坏等极特殊情况下使用；若当前有重要修改，先尽量保存或备份文件夹工程。

## 弹幕对象结构

`create_danmakus` 接收单个对象、对象数组或本机 JSON 文件。对象使用下面的字段结构；输入的 `id` 会忽略并重新分配。坐标单位为像素，时间单位为毫秒，角度单位为度。

```json
{
  "layer": 0,
  "startTime": 1000,
  "content": {
    "text": "示例",
    "font": "Microsoft YaHei",
    "size": 60,
    "color": "#FFFFFF",
    "stroke": false
  },
  "transform": {
    "start": { "x": 0, "y": 0 },
    "end": { "x": 1280, "y": 720 },
    "zRotate": 0,
    "yRotate": 0
  },
  "opacity": { "from": 1, "to": 1 },
  "animation": {
    "duration": 1000,
    "moveDuration": 500,
    "delay": 0,
    "easing": "speedup"
  }
}
```

调用结构：

```json
{
  "danmaku": { "...": "一个弹幕对象" },
  "relativeToCurrentTime": false
}
```

或：

```json
{
  "jsonPath": "C:/path/to/danmakus.json",
  "relativeToCurrentTime": true
}
```

`danmaku` 与 `jsonPath` 必须二选一。文件可包含一个弹幕对象、弹幕数组，或包含 `danmakus` 数组的工程 JSON；相对文件路径按 MCP 服务工作目录解析。`relativeToCurrentTime=false` 保留输入的绝对 `startTime`，只分配新 ID 后添加。设为 `true` 时把整批最早的弹幕对齐到当前播放头，并按插入规则分配层级。

## `create_generated_danmakus`

结构：

```json
{
  "quantity": 4,
  "relativeToCurrentTime": false,
  "rules": {
    "startTime": { "mode": "relative", "start": 1000, "step": "+250" },
    "transform.start.x": { "mode": "range", "start": 0, "end": 800 },
    "transform.end.x": {
      "mode": "range",
      "start": 1280,
      "end": 1280,
      "expression": "S + (E - S) * t"
    },
    "content.text": { "mode": "assign", "value": "`第 ${i + 1} 条`" },
    "content.color": { "mode": "range", "start": "#FFFFFF", "target": "#FF6600" },
    "animation.easing": { "mode": "assign", "value": "speeddown" }
  }
}
```

`quantity` 是 1–1000 的整数；`rules` 至少提供一个字段。未指定的字段继续使用 creationTools 默认值。所有规则对象都严格校验，未知字段、未知模式或额外属性会被拒绝。

### 支持字段和模式

数值字段允许 `range`、`relative`、`cycle`：

| 字段路径 | `range` | `relative` | `cycle` |
| --- | --- | --- | --- |
| `layer`, `startTime`, `content.size` | `{ "mode":"range", "start":0, "end":100, "expression":"..." }` | `{ "mode":"relative", "start":0, "step":"+1" }` | `{ "mode":"cycle", "values":[0,1,2] }` |
| `transform.start.x`, `transform.start.y`, `transform.end.x`, `transform.end.y` | 同上 | 同上 | 同上 |
| `transform.zRotate`, `transform.yRotate` | 同上 | 同上 | 同上 |
| `opacity.from`, `opacity.to` | 同上 | 同上 | 同上 |
| `animation.duration`, `animation.moveDuration`, `animation.delay` | 同上 | 同上 | 同上 |

`expression` 只用于 `range`，省略时按首尾值线性均分。`relative.step` 推荐使用带运算符的字符串：`"+20"`、`"-10"`、`"*1.1"`、`"/2"`。按当前解析规则，正向增量要写 `"+20"`；裸值 `20` 表示把后续项设为 20，而非增加 20。`cycle.values` 按数组循环，数值项可为表达式字符串。

颜色字段 `content.color` 允许：

```json
{ "mode": "range", "start": "#FFFFFF", "target": "#FF6600" }
{ "mode": "relative", "start": "#FFFFFF", "target": "#FF6600", "alpha": 0.2 }
{ "mode": "cycle", "values": ["#FFFFFF", "FF6600"] }
```

`range` 从起始色逐步混合到目标色，最后一项到达目标色；`relative` 使用每步 Alpha 增量，索引 `i` 对应的混合比例为 `min(1, alpha * i)`；`cycle` 按颜色列表循环。颜色使用十六进制色值。

直接字段允许 `assign` 或 `cycle`：

| 字段 | 赋值示例 | 循环示例 |
| --- | --- | --- |
| `content.text` | `{ "mode":"assign", "value":"你好" }` | `{ "mode":"cycle", "values":["你好","再见"] }` |
| `content.font` | `{ "mode":"assign", "value":"Microsoft YaHei" }` | `{ "mode":"cycle", "values":["Arial","Microsoft YaHei"] }` |
| `content.stroke` | `{ "mode":"assign", "value":true }` | `{ "mode":"cycle", "values":[true,false] }` |
| `animation.easing` | `{ "mode":"assign", "value":"speedup" }` | `{ "mode":"cycle", "values":["speedup","speeddown"] }` |

文本和字体值为字符串；描边值为布尔值；缓动仅接受 `speedup` 或 `speeddown`。循环长度可以小于 `quantity`，到末尾后从第一项重复。

未覆盖字段的默认值来自 creationTools：Layer 从 0 开始每条加 1；开始时间从当前播放头开始每条加 100 ms；字号 60；起终点坐标、旋转、延迟为 0；颜色从 `#FFFFFF` 到 `#FFAA00`；透明度从 1 到 1；生存时间 1000 ms；运动时间 500 ms；字体 `Microsoft YaHei`；描边关闭；缓动 `speedup`；默认文本为“欢迎使用高级创建工具”。明确传入规则可覆盖对应默认值。

### 表达式与可用变量

创建规则的数值 `range.expression` 和 `cycle.values` 使用 math.js 表达式，不要加 `$`。每条生成项都会求值一次：

- `S`、`E`：该数值规则的起始值和结束值。
- 在 `cycle.values` 和文本模板中，`S`、`E` 为 0；它们主要用于 `range` 表达式。
- `i`：当前生成索引，从 0 开始。
- `n`：生成数量。
- `t`：归一化进度；数量大于 1 时为 `i / (n - 1)`，否则为 0。
- `width`、`height`：当前工程画布尺寸。
- `pi`、`e`：math.js 常量。
- `bezier(x1, y1, x2, y2, t)`：三阶贝塞尔缓动函数。
- `seededRandom(seed, index?)`：确定性伪随机函数，返回 `[0, 1)` 区间浮点数。省略 `index` 时自动使用当前索引 `i`；需要同一生成项多个独立随机通道时可传入偏移（例如 `seededRandom(42, i * 2 + 1)`）。
- 其他生成字段路径：例如 `transform.start.x`、`startTime`。引用的是同一索引的生成值；数值计算应引用数值字段。字段引用会自动确定计算依赖，直接自引用或循环引用会报错。

基础运算包括 `+ - * / ^ () %`；math.js 的标准数学函数可用，例如 `sin`、`cos`、`abs`、`sqrt`、`min`、`max`、`floor`、`ceil`、`round`、`log`、`exp`、`random()`。例如：

```json
{
  "mode": "range",
  "start": 0,
  "end": 1000,
  "expression": "S + (E - S) * bezier(0.42, 0, 0.58, 1, t)"
}
```

`content.text` 的 `value` 只有在整个值以反引号包住时才按模板解析，`${...}` 内使用同一生成表达式作用域，例如 `` `进度 ${round(t * 100)}%` ``。普通字符串不会被插值。

## 字段编辑表达式

`apply_field_update` 输入为 `{ "field": "字段路径", "method": ... }`，编辑字段使用带点的路径，例如 `transform.start.x`、`content.text`、`opacity.from`。数值字段支持直接赋值 `1000`、相对运算 `+100` / `-50` / `*2` / `/2`、随机范围 `r+50` / `r-30` / `r100`，以及以 `$` 开头的 math.js 表达式（`$` 后不写为空格分隔语法，例如 `"$startTime + duration / 2"`）。表达式按当前选择中的每条弹幕分别求值。

所有字段（包括文本 `content.text`、字体 `content.font`、颜色 `content.color`、描边 `content.stroke`、缓动 `animation.easing` 与全部数值字段）还支持传入 `{"op": "upset", "seed?": 数字}`，在当前选中弹幕范围内随机打乱该字段现有值（可选 `seed` 固定顺序）。`upset` 只能作为完整 `method` 对象单独使用，不可与赋值或表达式混用；对于文本/字体字段，纯字符串 `"upset"` 会按字面文本正常写入，只有传入 `{ "op": "upset" }` 才会触发打乱。

若需在**单次原子操作（单个撤销步骤）**中修改多个字段或执行多阶段联动更新，使用 `apply_field_updates({ "steps": [ [步骤1更新...], [步骤2更新...] ] })`：
- **外层 `steps`（步骤间串行）**：按数组顺序依次执行，后一步可读取前一步更新后的新值。
- **内层数组（同一步内快照并行）**：同一内层数组中的规则统一基于**该步开始前的原值快照**求值（适合变量交叉引用/互换，如 `[[{ "field": "transform.start.x", "method": "$endX" }, { "field": "transform.end.x", "method": "$startX" }]]`）；同一步内禁止重复出现同一字段，如需对同一字段连续多次修改请拆到不同步骤。

字段编辑表达式使用别名：`layer`、`startTime`、`size`、`startX`、`startY`、`endX`、`endY`、`zRotate`、`yRotate`、`opacityFrom`、`opacityTo`、`duration`、`moveDuration`、`delay`。这些别名与创建规则用的带点字段路径作用域不同。
颜色可使用普通十六进制色值或 Alpha 混合格式，例如 `FFFFFF@0.5`。

`select_by_command` 使用筛选语法：`;` 分隔 OR 规则组，`,` 分隔 AND 条件，在双引号内 `,` 的含义相反为 OR；数值范围写 `数值/表达式~数值/表达式`，严格匹配用单引号（数值字段或 `id` 精确匹配也需单引号，如 `id:"'1','2'"`、`startTime:"'6250'"`），正则用尖括号，当前选择：`selecting`
例如 `endX:"startX~startX+200,'300'",text:"<^sample>";selecting`，意为 新选择项 = (向右移动小于200 || endX为300) && 文本字段以sample开头 || 当前选择项

## 工程文件系统与应用控制

除 `reload_app` 与编辑类工具外，工程/文件系统工具均支持在启动阶段（`ready: false`）与正常编辑阶段调用，并与前端 `projectManager.vue` 共享同一套 store 动作与 UI 同步状态：

- **相对路径解析**：所有本机路径参数（`parentDir`、`projectPath`、`fromProjectPath`、`mediaPath`、`newParentDir`、`mediaExternalPath`、`xmlPath`）由 MCP server 按其工作目录解析为绝对路径；大体积 `.json` / `.xml` 文件由 Tauri 后端直接读取，不经过 900 KiB HTTP 桥接载荷上限。
- **工程切换与历史快照重置**：`create_folder_project`、`load_folder_project`、`import_folder_project`、`import_single_project` 与 `import_xml_danmakus` 都会先暂停播放、替换工程内容、清空并重建历史快照（其中 `import_single_project` 与 `import_xml_danmakus` 会切换到 `single` 模式并刷新 `importTimestamp`）、关闭工程管理弹窗并将 `ready` 置为 `true`。
- **创建来源互斥**：`create_folder_project` 中 `fromCurrent` 与 `fromProjectPath` 不能同时指定；二者都不传时创建默认空白文件夹工程；`copyMedia` 默认 `true`（传 `mediaPath` 时拷贝到工程 `media/` 目录，设为 `false` 则保存外部链接）。
- **编辑当前活动工程**：`edit_folder_project` 允许修改 `name`、`newParentDir`、`description`、`mediaUseExternalLink`、`mediaExternalPath` 中的一个或多个字段；若目标正是当前打开的文件夹工程，会同步更新 `activeFolderProject` 路径、配置与媒体绑定（仅在修改媒体配置时重新解析媒体），同时保留内存中未保存的弹幕编辑。
- **删除安全保护**：`delete_folder_project` 仅允许删除 `get_file_system_state` 已注册列表中的文件夹工程，并移入系统回收站；若删除的是当前活动工程，会与 UI 一致地退回单文件模式而不清空当前内存画布状态。
- **跳过工程管理**：`skip_folder_project` 在启动初始化阶段（`ready: false`）会进入单文件模式并尝试加载本地缓存工程；若已经完成初始化（`ready: true`），则仅关闭工程管理弹窗。
- **应用强制重载（慎用）**：`reload_app` 会先返回响应，再取消后端就绪标志并调用前端 `window.location.reload()`。这会立即销毁全部内存历史快照（`historySnapshots`）和未保存状态，回到初始启动阶段（`ready: false`），仅在直接对工程本体进行修改的情况下使用，运行的示例不会主动同步本地存放的更改，若要使更改生效，需调用 `reload_app` 后重新进入工程；若出现极特殊故障情况，可使用此方法尝试恢复；调用后应轮询 `get_editor_state` 或 `get_file_system_state` 等待前端重新就绪。

## 视频导出

MCP 视频导出（`export_video`、`get_video_export_status`、`cancel_video_export`）同一时间仅允许一个导出任务运行。

- **输出路径校验与目录准备**：`outputPath` 为必填项（按 MCP 进程工作目录解析，须以 `.mp4` 结尾）；后端在启动渲染前会校验路径不能指向目录，并自动创建缺失的父目录。
- **默认范围与参数约束**：
  - `startMs` 默认 `0`；省略 `endMs` 时默认取 `max(弹幕最晚结束时间, 媒体时长)`（若工程已绑定媒体但尚未读取到有效媒体时长，会等待元数据加载或报错提示显式传入 `endMs`）。
  - `width`、`height` 均须为偶数整数（`width` 范围 `16..7680`，`height` 范围 `16..4320`），且输出宽高比须与工程画布比例一致（容差 `0.002`）。省略时默认取工程画布尺寸（对齐为偶数）；仅传单边时自动按画布比例计算另一边并对齐为偶数。
  - `fps` 可选 `24 | 30 | 60 | 120`（默认 `60`）；`quality` 可选 `'low' | 'high' | 'very-high' | 'near-lossless'`（默认 `'very-high'`，其中 `low` 为低质量快速预览、`very-high` 体积更大、`near-lossless` 速度很慢且文件极大）。
- **渲染模式与音轨**：`useWebgl` 省略时沿用编辑器全局设置 `useWebglVideoExport`（默认开启；单次传入不会覆盖用户的持久设置）。
  - `useWebgl: true`：WebGL 离屏渲染，速度比逐帧窗口快数十倍（极小字号文字与预览的细微字距可能略有差异）。
  - `useWebgl: false`：使用独立桌面渲染窗口逐帧截图（所见即所得），但耗时将大幅增加数十倍。
  - 导入视频媒体时保留源视频音轨并与 H.264 视频封装为 MP4；未导入视频时导出无音轨的纯弹幕画布 MP4。
- **快照锁定与非阻塞编辑**：导出开始时立即复制当前 `danmakus` 快照，不占用编辑器编辑操作锁；导出进行期间仍可继续编辑弹幕、读写工程或调用 `get_frame` 截图，后续编辑不会改变已开始导出的内容。
- **异步等待与任务查询/取消**：
  - `export_video` 的 `waitMs` 默认 `15000`（范围 `0..60000` ms）：若在 `waitMs` 内完成则直接返回 `status: 'completed'` 及结果信息；若在 `waitMs` 内失败则直接返回工具错误；若超时仍在渲染，则返回 `{ ok: true, completed: false, status: 'running', jobId, ... }`。
  - `get_video_export_status` 为只读工具（`readOnlyHint: true`），可不传 `jobId` 查询当前活跃/最近一次任务，或传具体 `jobId`（内存保留最近 20 条记录）；传入 `waitMs`（默认 `0`，范围 `0..60000` ms）可对运行中的任务长轮询等待完成。
  - `cancel_video_export` 会中止当前（或指定）运行中任务，并等待渲染编码器、独立渲染窗口与临时文件句柄彻底清理完成后返回；对已结束任务或空闲状态可安全幂等返回。

## 工具索引

以下功能名对应 MCP 工具名；可选参数使用当前工具 schema 的默认值。

| 工具名与接收结构 | 参数意义和用途 |
| --- | --- |
| `get_editor_state({})` | 无参数。读取当前编辑会话、`projectMode`、`activeFolderProject`、`showProjectManager`、播放头、画布、媒体信息（`media`：`hasMedia`/`filePath`/`durationMs`）、时间轴弹幕范围（`timelineRange`）、视频导出全局开关与任务状态（`useWebglVideoExport`、`videoExport`）和选择状态。 |
| `get_file_system_state({})` | 无参数。读取应用配置路径、日志目录、默认工程目录（`defaultProjectsDir`）、全局设置和已注册文件夹工程列表（`projects`），并同步刷新界面列表；`ready=false` 时可用。 |
| `check_folder_project_path({name, parentDir?})` | 检查指定父目录（省略时取默认工程目录）下按工程名安全化后的工程路径是否已存在。 |
| `create_folder_project({name, parentDir?, fromCurrent?, fromProjectPath?, mediaPath?, copyMedia?, description?})` | 创建文件夹工程并立即加载、刷新列表、重置历史快照且关闭工程管理弹窗。`fromCurrent` 与 `fromProjectPath` 互斥；`copyMedia` 默认 `true`。 |
| `load_folder_project({projectPath})` | 按工程目录路径非阻塞加载文件夹工程，重置历史快照、刷新列表并关闭工程管理弹窗；媒体脱机告警以非阻塞提示与返回值返回。 |
| `import_folder_project({projectPath})` | 按外部文件夹路径导入并注册文件夹工程，随后立即加载、重置历史快照、刷新列表并关闭工程管理弹窗。 |
| `edit_folder_project({projectPath, name?, newParentDir?, mediaUseExternalLink?, mediaExternalPath?, description?})` | 至少传一个待更新字段。修改工程名称、说明、父目录或媒体引用配置；若编辑的是当前活动工程，会同步更新内存路径、配置与媒体绑定。 |
| `delete_folder_project({projectPath})` | 仅限删除已注册列表中的文件夹工程并移入回收站；若为当前活动工程则切换到单文件模式，保留当前内存画布状态。 |
| `import_single_project({projectPath})` | 读取本机 `.json` 工程文件并切换到单文件模式加载，重置历史快照、触发缓冲重构并关闭工程管理弹窗。 |
| `import_xml_danmakus({xmlPath})` | 读取本机 `.xml` 弹幕文件并按当前画布与设置解析，切换到单文件模式、重置历史快照、触发缓冲重构并关闭工程管理弹窗。 |
| `skip_folder_project({})` | 无参数。启动阶段（`ready=false`）跳过文件夹工程并进入单文件模式（加载本地缓存如有）；非启动阶段仅关闭工程管理弹窗。 |
| `reload_app({})` | 无参数。触发前端 `window.location.reload()`；会清空所有历史快照与未保存状态并回到 `ready=false`，仅极特殊情况使用。 |
| `measure_text({text XOR items, font?, size?, zRotate?, stroke?})` | 只读测量文本在当前编辑器渲染层的像素宽高（`rawWidth`/`rawHeight`）、`zRotate` 包围盒宽高（`width`/`height`）与居中参考坐标（`centerX`/`centerY`）。传 `text` 测单条，或传 `items` 批量测量。 |
| `list_danmakus({selectedOnly?, ids?, offset?, limit?})` | `selectedOnly` 只读取当前选择；`ids` 限定弹幕 ID；`offset`、`limit` 用于分页。读取当前选择或全部弹幕。 |
| `apply_field_update({field, method})` | `field` 为要编辑的字段路径，`method` 为赋值/运算/随机/`$` 表达式，或 `{ "op": "upset", "seed?": 数字 }`。编辑当前选择。 |
| `apply_field_updates({steps})` | `steps` 为二维数组 `[[{ field, method }, ...], ...]`。在单次撤销步骤内按步更新多字段；同一步内共享步前原值快照（支持互换/交叉引用，字段不可重复），步间按顺序传递结果；支持全部字段与 `upset`，任一项失败整批回滚。 |
| `create_danmakus({danmaku XOR jsonPath, relativeToCurrentTime})` | `danmaku` 为弹幕对象或对象数组，`jsonPath` 为本机 JSON 文件路径，二者必选其一；`relativeToCurrentTime` 决定是否将整批弹幕对齐到当前播放头。直接创建弹幕。 |
| `create_generated_danmakus({quantity, rules, relativeToCurrentTime?})` | `quantity` 为生成数量，`rules` 为字段生成规则；`relativeToCurrentTime` 控制是否相对当前播放头创建。按规则生成弹幕。 |
| `delete_danmakus({ids?})` | `ids` 指定要删除的弹幕 ID；省略时删除当前选择。 |
| `select_by_command({command})` | 筛选命令。支持按 `id`、文本、数值范围等重新选择匹配的弹幕。 |
| `update_current_time({currentTime})` | `currentTime` 为目标播放头时间，单位毫秒。 |
| `update_editor_settings({screenWidth?, screenHeight?, maxLayers?})` | `screenWidth`、`screenHeight` 设置画布像素宽高；`maxLayers` 设置最大层数，决定自动分配的层级上限 |
| `save_folder_project({})` | 无参数。保存当前文件夹工程；单文件工程不支持。 |
| `backup_folder_project({})` | 无参数。备份当前文件夹工程到工程的 `backup` 目录；单文件工程不支持。 |
| `get_editor_logs({type?, offset?, limit?})` | `type` 可筛选日志类型；`offset`、`limit` 用于分页。读取当前会话日志。 |
| `list_history_snapshots({})` | 无参数。列出可读取的历史快照。 |
| `get_history_snapshot({snapshotId, offset?, limit?})` | `snapshotId` 指定快照；`offset`、`limit` 用于分页读取快照中的弹幕。 |
| `apply_stroke({width, color})` | `width` 为描边宽度，`color` 为描边颜色。为当前选择生成描边副本。 |
| `center_danmakus({axis, scope?})` | `axis=x` 居中 X 坐标（沿画布垂直中轴线左右居中，对应工具栏“垂直居中”）；`axis=y` 居中 Y 坐标（沿画布水平中轴线上下居中，对应工具栏“水平居中”）；`scope` 指定起点 `S`、终点 `E` 或两端 `B`。居中当前选择。 |
| `copy_coordinates({direction?})` | 可选 `direction` 指定坐标复制方向。复制当前选择的起点/终点坐标。 |
| `swap_coordinates({})` | 无参数。互换当前选择的起点与终点坐标。 |
| `mirror_danmakus({axis})` | `axis` 为 `horizontal` 或 `vertical`。按画布指定轴镜像当前选择。 |
| `calculate_rotation({})` | 无参数。根据当前选择的起终点坐标计算运动角度。 |
| `set_movement_length({length, angle?})` | `length` 为运动长度，`angle` 为可选角度。按长度和角度设置当前选择的运动终点。 |
| `lock_movement_angle({changedAxis, angle?})` | `changedAxis` 指定正在修改的坐标轴，`angle` 为可选运动角度。修改一轴时保持运动角度。 |
| `split_danmakus({mode})` | `mode` 为 `line`、`letter` 或 `time`。按行、字或按 `currentTime` 时间分割当前选择 |
| `undo_edit({})` | 无参数。撤销最近一次编辑操作，并恢复当时的选择。 |
| `redo_edit({})` | 无参数。重做最近一次撤销的编辑操作，并恢复当时的选择。 |
| `get_frame({timeMs, maxDimension?})` | `timeMs` 指定渲染时间，单位毫秒；`maxDimension` 为可选图片最大尺寸。获取指定时间的画面图片，不改变主窗口播放头。 |
| `export_video({outputPath, startMs?, endMs?, width?, height?, fps?, quality?, useWebgl?, waitMs?})` | 导出当前工程为 `.mp4`（H.264）。`outputPath` 必填且须为 `.mp4`（自动创建父目录）；支持 `waitMs`（0~60000 ms，默认 15000）等待完成或超时转后台并返回 `jobId`；导出开始即锁定弹幕快照，不阻塞继续编辑。 |
| `get_video_export_status({jobId?, waitMs?})` | 只读查询当前或指定 `jobId` 视频导出任务的实时进度、速度统计与状态；可传 `waitMs`（0~60000 ms，默认 0）长轮询等待完成。 |
| `cancel_video_export({jobId?})` | 中止当前或指定 `jobId` 的运行中视频导出任务，并等待编码器、独立渲染窗口和临时文件句柄彻底清理完成后返回。 |

工具栏操作默认对当前选择执行。遇到测量失败时，居中或按字分割会整批取消，不会留下部分修改。
