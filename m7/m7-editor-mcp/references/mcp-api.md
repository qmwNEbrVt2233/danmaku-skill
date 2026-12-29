# m7-editor MCP 调用参考

此参考描述仓库 `src/mcp/server.ts`、`src/core/editorApi.ts`、`src/utils/preflightChecker.ts`、`src/core/basExporter.ts`、`src/utils/subtitleImporter.ts`、`src/utils/danmakuGenerator.ts`、`src/core/danmaku.ts`、`src/components/player/DanmakuLayer.vue`、`src/store/editor.ts` 和 `src/components/preference/about.vue` 中的行为。实际调用时以 MCP 当前注册的 Zod schema 为准。

## 会话、隔离与常用流程

- 编辑器必须正在运行并连接 MCP 本机桥。`get_editor_state` 返回离线错误时，先让用户启动或重新连接桌面应用；MCP stdio 服务与桌面应用可分别运行。
- 先调用 `get_editor_state` 确认工程（`projectMode`、`activeFolderProject`、`showProjectManager`）、画布、工程合规/导出设置（`projectSettings`）、编组/轨道/标记计数、时间轴范围（`timelineRange`）与只读的界面当前选区（`uiSelectedIds`）。
- 若 `ready` 为 `false`（应用停留在启动工程管理界面），或需要切换/新建/导入/管理工程，可直接使用文件系统与工程管理工具：先调 `get_file_system_state`，再调用 `create_folder_project`、`load_folder_project`、`import_folder_project`、`import_single_project`、`import_xml_danmakus` 或 `skip_folder_project` 进入编辑状态。
- **AI 与人类选区彻底隔离**：
  - MCP 已移除 `select_by_command`。所有创建、编辑、删除、撤销、重做、快照跳转、字幕导入工具**绝不会修改或抢占人类在时间轴上的 UI 选区**（删除/撤销仅清理失效 ID）。
  - 所有依赖目标对象的编辑/删除工具（`apply_field_update`、`apply_field_updates`、`delete_danmakus`、`apply_stroke`、`center_danmakus`、`copy_coordinates`、`swap_coordinates`、`mirror_danmakus`、`calculate_rotation`、`set_movement_length`、`lock_movement_angle`、`split_danmakus`）都**强制要求显式传入目标**：`select`（筛选命令）、`ids`（压缩范围字符串或数组）或 `idsPath` 三选一。
  - `list_danmakus` 与 `export_bas` 的 `select` / `ids` / `idsPath` 为可选且互斥，三者均省略时作用于**全部弹幕**。仅当用户明确要求处理界面上当前选中的弹幕时，才显式传入 `select: "selecting"`（只读引用人类 UI 选区）。
  - 每次编辑/工具栏调用还支持可选的 `allowNegative?: boolean`，可单次放开/收紧负值钳制而不污染工程持久设置。

## M7 参数合规范围与导出判定规则

**注意**：`create_danmakus` 直接插入不会对字号、文本长度、负坐标或画布越界设防。在制作前应先向用户确认是否需要**可投稿至 B 站的合规 M7 工程**（还是仅用于本地导出视频的视觉工程）。

### 1. 硬性合规范围（所有合规 M7 工程必须遵守）

| 字段 | 合规要求 | 说明 |
| --- | --- | --- |
| `content.text` | 非空（去空白后不为空），UTF-16 长度 `<= 255` | 超过 255 字符会被 B 站截断或拒收；同时建议避免行尾多余空格 |
| `content.size` | 整数 `10 ~ 127` | B 站 M7 允许字号范围 |
| `content.color` | `#RRGGBB`（或 `#RGB` / `rgb(...)`） | 纯黑 `#000000` 在 XML 导出时会自动修正为十进制 `1`，无需手动避开 |
| `opacity.from`, `opacity.to` | `0 ~ 1`（两位小数），且不可同时为 `0` | `0 → 0` 属于不可见废弹幕 |
| `animation.duration` | 整数 `>= 1`（ms） | `<= 0` 为无效废弹幕 |
| `animation.moveDuration`, `animation.delay` | 整数 `>= 0`（ms） | 运动弹幕建议满足 `moveDuration + delay <= 有效生存时间`，否则产生位移截断 warning |
| `transform.zRotate`, `transform.yRotate` | `0 ~ 360`（度） | 角度归一化范围 |
| `startTime`, `layer` | 整数 `>= 0` | 时间（ms）与轨道层级 |
| 性能与字体建议 | 同屏密度 `< 100`（默认阈值）、优先标准字体、避免完全重复弹幕 | `run_preflight_check` 会给出 Top 5 密度峰值与字体兼容性分级 |

### 2. 依赖工程与导出设置的条件合规判定

坐标与运动截断是否合规取决于 3 个设置：`exportXmlAsRatio`（`asRatio`）、`allowNegativeValues`、`exportXmlDurationOffsetEnabled`（`durationOffsetEnabled`）。

- **统一判定原则**：`run_preflight_check` 与 `export_xml` 均以**实际生效的目标导出参数**为准——显式传入时覆盖本次判定，省略时自动继承 `get_editor_state().projectSettings`：
  - `effectiveAsRatio = asRatio ?? projectSettings.exportXmlAsRatio`
  - `effectiveDurationOffset = durationOffsetEnabled ?? projectSettings.exportXmlDurationOffsetEnabled`
  - `effectiveAllowNegative = allowNegativeValues ?? projectSettings.allowNegativeValues`
- **具体分级**：
  - **超出画布（`x > screenWidth` 或 `y > screenHeight`）**：仅在 `effectiveAsRatio === true`（按百分比导出）时报 **`error`**（导出时会被强行截断为 `0.999` 导致错位）；`effectiveAsRatio === false`（按像素导出）时**不报错**。
  - **负坐标（`x < 0` 或 `y < 0`）**：`effectiveAllowNegative === false` 时报 **`error`**；`effectiveAllowNegative === true` 时降级为 **`info`**（仅提示，不阻断合规）。
  - **`+50ms` 偏移**：`effectiveDurationOffset === true` 时，运动截断检查与 XML 导出均按 `duration + 50` ms 计算。
- **交付闭环**：合规工程在最终交付前，使用与目标 `export_xml` **完全一致的参数**调用 `run_preflight_check`，确认 `summary.errorCount === 0`；导出时建议传入 `export_xml({ ..., strict: true })` 确保零错误写出。

## 程序生成与外部文件交互模式（推荐）

当任务涉及大量弹幕的生成、排版测量、全量检查或批量计算时，**强烈建议采用“脚本计算 + 本机文件 I/O”工作流**，避免在模型上下文中直接构造或分页拉取大段 JSON：

1. **导出当前工程数据进行本地分析**：用 `list_danmakus({ outputPath: "tmp/current.json" })`（可配 `select` 过滤）一次性由桌面端写出完整数据，不受单页 500 条限制；只需要 ID 列表时用 `idsOnly: true` 获取压缩范围字符串。
2. **脚本预处理与批量文字测量**：用 Python/Node 脚本生成待测量条目 JSON（最多 2000 条），传给 `measure_text({ inputPath: "tmp/measure_in.json", outputPath: "tmp/measure_out.json" })`。
3. **脚本生成并导入弹幕 / 批量更新**：
   - 复杂动画/大量弹幕：脚本写入 JSON 文件，调用 `create_danmakus({ jsonPath: "tmp/out.json" })`——由桌面端直接读取，**不经过 900 KiB HTTP 桥接上限**（最大 **32 MiB / 10,000 条**）。
   - 规则生成、批量多步更新、批量编组/轨道/标记/变速 BPM：`create_generated_danmakus`、`apply_field_updates`、`manage_groups`、`manage_tracks`、`manage_markers`、`manage_bpm` 均支持 `inputPath`；其中 `manage_bpm({ queryBeats, outputPath })` 可直接输出跨变速段的全部小节/拍/细分毫秒时间戳供卡点脚本读取。
   - 导出成品：`export_xml`、`export_bas` 由桌面端直接原子写盘，同样不受 900 KiB 桥接上限限制；`import_subtitles` 传 `filePath` 由桌面端直接读原始字节（支持 Shift-JIS / UTF-16LE 的 `.exo`）。
4. **视觉检查（单帧 / 多帧网格拼图）**：
   - 单帧：`get_frame({ timeMs: 1500 })`
   - 多帧网格拼图（强烈推荐检查动画轨迹、缓动和接缝）：`get_frame({ range: { startMs: 0, endMs: 2000, count: 9 } })` 或 `get_frame({ timesMs: [0, 300, 600, 1000, 1500, 2000] })`，单次开窗连续截帧并合成带 `#序号 时间ms` 角标的一张 JPEG 拼图返回；传 `outputPath` 保存到磁盘且默认 `returnImage=false`。

## 返回格式与 ID 范围压缩

- **紧凑 JSON 文本**：单行紧凑 JSON，无重复 `structuredContent`，自动省略空数组与 `null` 字段。
- **ID 列表压缩**：`uiSelectedIds`、`changedIds`、`createdIds`、`ids`、`affectedIds`、`danmakuIds` 及历史快照涉及 ID 统一压缩为范围字符串，如 `"1~3,7,19"`（非规范 ID 保留单引号如 `"'007'"`），可直接回传给任意工具的 `ids` 或 `select`（`id:"1~3,7,19"`）。
- `save_folder_project` 与 `backup_folder_project` 仅适用于文件夹工程。
- `reload_app` 会立即销毁全部内存历史快照和未保存状态并回到 `ready=false`，仅极端恢复时使用。

## 筛选命令语法（`select` 参数）

所有支持 `select` 参数的工具与前端 `/s` 命令框共用同一套解析引擎（MCP 中可省略开头的 `/s`）：
- **逻辑组合**：`;` 分隔 OR 规则组，`,` 分隔 AND 条件；双引号内 `,` 表示同字段 OR；**任意单条规则前可加 `!` 取反**（如 `!group:"'背景'"`、`!id:"1~10"`、`!selecting`）。
- **关键字条件**：`all`（全部弹幕）、`none`（空集）、`selecting`（只读引用用户当前在 UI 中选中的弹幕）。
- **支持的字段与规则**：
  - `id` 与全部数值字段（`layer`、`startTime`、`endTime`（=`startTime+duration`）、`size`、`startX/Y`、`endX/Y`、`zRotate`、`yRotate`、`opacityFrom/To`、`duration`、`moveDuration`、`delay`）：支持单值或数学表达式（如 `id:"7"`、`endTime:"1000~5000"`、`endX:"startX~startX+200"`）、闭区间、半开区间（`10~` / `~5000`）。
  - 字符串字段（`text`、`font`、`color`、`track`/`trackName`）：精确匹配用单引号 `'...'`，正则用尖括号 `<...>`；`track` 匹配轨道显示名（自定义名或 `L1`/`L2`…）。
  - 编组字段（`group`、`groupId`）：支持 `none`（未编组）、`any`（已编组）、`'精确名或ID'`、`<正则>`。
  - 布尔字段（`stroke`、`trackLocked`、`trackHidden`、`trackSolo`、`trackVisible`）：直接写 `true` / `false`。
  - 缓动字段（`easing`）：直接写 `speedup` / `speeddown`。
- 示例：`startTime:"0~5000",endTime:"2000~",!group:"'背景'",trackVisible:"true"`

## 弹幕对象结构

`create_danmakus` 接收单个对象、对象数组或本机 JSON 文件（`danmaku` 与 `jsonPath` 二选一，输入的 `id` 会被忽略并重新分配）。坐标单位为像素，时间单位为毫秒，角度单位为度。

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

省略 `alignToTimeMs` 时保留输入的绝对 `startTime`；传入 `alignToTimeMs`（毫秒）时把整批最早的弹幕对齐到该时间点，并按插入规则分配层级。

## `create_generated_danmakus`

支持内联 `{ quantity, rules, alignToTimeMs? }` 或 `inputPath`（单次 1–10,000 条）。

### 支持字段和模式

数值字段允许 `range`、`relative`、`cycle`：

| 字段路径 | `range` | `relative` | `cycle` |
| --- | --- | --- | --- |
| `layer`, `startTime`, `content.size`, `transform.start/end.{x,y}`, `transform.{z,y}Rotate`, `opacity.{from,to}`, `animation.{duration,moveDuration,delay}` | `{ "mode":"range", "start":0, "end":100, "expression":"..." }` | `{ "mode":"relative", "start":0, "step":"+1" }` | `{ "mode":"cycle", "values":[0,1,2] }` |

- `relative.step` 正向增量需写 `"+20"`；裸值 `20` 表示直接赋值为 `20`。
- `content.color` 支持 `range`（`start`/`target`）、`relative`（`start`/`target`/`alpha`）、`cycle`（`values`）。
- 直接字段（`content.text`、`content.font`、`content.stroke`、`animation.easing`）支持 `assign` 或 `cycle`。
- 表达式（`range.expression`、`cycle.values`、反引号文本模板 `` `...${expr}...` ``）使用 math.js，**不要加 `$`**，可用变量：`S`、`E`、`i`、`n`、`t`、`pi`、`e`、`width`、`height`、`rawWidth`、`rawHeight`、`boxWidth`、`boxHeight`、`bezier(x1,y1,x2,y2,t)`、`seededRandom(seed, index?)` 及其他生成字段路径。

## 字段编辑表达式

- `apply_field_update` / `apply_field_updates` 修改目标弹幕的字段：数值字段支持直接赋值、相对运算（`+100`/`-50`/`*2`/`/2`）、随机范围（`r+50`/`r-30`/`r100`）、以 `$` 开头的 math.js 表达式（别名：`layer`、`startTime`、`size`、`startX`、`startY`、`endX`、`endY`、`zRotate`、`yRotate`、`opacityFrom`、`opacityTo`、`duration`、`moveDuration`、`delay`），颜色支持 `RRGGBB@Alpha`。
- 所有字段均支持 `{ "op": "upset", "seed?": 数字 }` 在目标范围内随机打乱该字段值。
- `apply_field_updates` 的二维数组 `steps` 保证单次撤销原子提交：外层串行，内层共享步前快照且字段不可重复。

## 工具索引（共 49 个工具）

| 工具名与接收结构 | 参数意义和用途 |
| --- | --- |
| `get_editor_state({})` | 只读。返回工程会话、画布、工程设置 `projectSettings`（`exportXmlAsRatio`/`exportXmlDurationOffsetEnabled`/`allowNegativeValues`）、编组摘要、自定义轨道/标记数、可变 BPM 分段配置（`bpm`）、媒体信息、`timelineRange`、视频导出状态及只读的界面选区 `uiSelectedIds`。 |
| `get_file_system_state({})` | 只读。返回配置路径、日志目录、默认工程目录、全局设置和已注册文件夹工程列表；`ready=false` 时可用。 |
| `check_folder_project_path({name, parentDir?})` | 只读。检查安全化后的文件夹工程路径是否存在。 |
| `create_folder_project({name, parentDir?, fromCurrent?, fromProjectPath?, mediaPath?, copyMedia?, description?})` | 创建并加载文件夹工程（`fromCurrent` 与 `fromProjectPath` 互斥）。 |
| `load_folder_project({projectPath})` | 非阻塞加载文件夹工程并重置历史快照。 |
| `import_folder_project({projectPath})` | 导入并注册外部文件夹工程后加载。 |
| `edit_folder_project({projectPath, name?, newParentDir?, mediaUseExternalLink?, mediaExternalPath?, description?})` | 编辑文件夹工程配置；若为当前活动工程则同步内存路径与媒体绑定。 |
| `delete_folder_project({projectPath})` | 将已注册文件夹工程移入回收站；若为当前活动工程则退回单文件模式并保留内存画布。 |
| `import_single_project({projectPath})` | 读取本机 `.json` 工程文件并进入单文件模式加载。 |
| `import_xml_danmakus({xmlPath})` | 读取本机 B 站 `.xml` 弹幕文件并进入单文件模式加载。 |
| `import_subtitles({filePath XOR content, format?, mode?, positionMode?, defaultFont?, defaultSize?, defaultColor?, defaultStroke?, scaleFromSourceResolution?, overrideSourceStyle?, timeOffsetMs?, alignEarliestToMs?, splitMultiline?, lrcDefaultDurationMs?, lrcMaxDurationMs?, lrcKaraokeMode?})` | 导入 SRT / LRC（含卡拉 OK 标签）/ ASS / SSA / AviUtl EXO（自动识别 UTF-8/Shift-JIS/UTF-16LE/GB18030），`merge` 或 `replace`，不抢占 UI 选区。 |
| `skip_folder_project({})` | 启动阶段跳过工程管理进入单文件模式，或非启动阶段关闭工程管理弹窗。 |
| `save_folder_project({})` | 保存当前文件夹工程。 |
| `backup_folder_project({})` | 保存并在文件夹工程 `backup/` 目录创建备份。 |
| `reload_app({})` | 强制重载前端（清空全部内存快照和未保存状态，慎用）。 |
| `measure_text({text XOR items XOR inputPath, font?, size?, zRotate?, stroke?, outputPath?})` | 只读批量测量文字渲染尺寸（`rawWidth`/`rawHeight`/`width`/`height`/`centerX`/`centerY`），支持最多 2000 条文件输入与输出。 |
| `list_danmakus({select XOR ids XOR idsPath?, offset?, limit?, outputPath?, idsOnly?})` | 只读查询或筛选弹幕（三者均省略时查全部）；支持 `idsOnly` 返回压缩 ID，或 `outputPath` 直接写出全量 JSON。 |
| `create_danmakus({danmaku XOR jsonPath, alignToTimeMs?})` | 创建弹幕（推荐 `jsonPath`，最高 32 MiB / 10,000 条），不改变 UI 选区。 |
| `create_generated_danmakus({(quantity, rules) XOR inputPath, alignToTimeMs?})` | 按 creationTools 规则引擎批量生成弹幕（最多 10,000 条），不改变 UI 选区。 |
| `apply_field_update({select XOR ids XOR idsPath, field, method, allowNegative?})` | 修改目标弹幕的单个字段，不干扰 UI 选区。 |
| `apply_field_updates({select XOR ids XOR idsPath, steps XOR inputPath, allowNegative?})` | 单次原子操作内按二维 `steps` 分步修改目标弹幕多字段，不干扰 UI 选区。 |
| `delete_danmakus({select XOR ids XOR idsPath XOR inputPath})` | 删除目标弹幕（指定 `ids` 含不存在 ID 时整批拒绝），不干扰其余 UI 选区。 |
| `apply_stroke({select XOR ids XOR idsPath, width, color, allowNegative?})` | 为目标弹幕生成 8 方向描边副本（已编组源弹幕的副本自动继承编组）。 |
| `center_danmakus({select XOR ids XOR idsPath, axis, scope?, allowNegative?})` | 按测量结果居中目标弹幕（`axis`: `x` 左右 / `y` 上下；`scope`: `S`/`E`/`B`）。 |
| `copy_coordinates({select XOR ids XOR idsPath, direction?, allowNegative?})` | 在目标弹幕内部复制起点/终点坐标（`startToEnd` 默认 / `endToStart`）。 |
| `swap_coordinates({select XOR ids XOR idsPath, allowNegative?})` | 互换目标弹幕的起点与终点坐标。 |
| `mirror_danmakus({select XOR ids XOR idsPath, axis, allowNegative?})` | 按画布宽/高镜像目标弹幕（`horizontal` / `vertical`）。 |
| `calculate_rotation({select XOR ids XOR idsPath, allowNegative?})` | 按目标弹幕起终点坐标重新计算 Z 轴旋转角。 |
| `set_movement_length({select XOR ids XOR idsPath, length, angle?, allowNegative?})` | 保持起点按长度与角度设置目标弹幕终点坐标。 |
| `lock_movement_angle({select XOR ids XOR idsPath, changedAxis, angle?, allowNegative?})` | 修改单轴坐标后按锁定角度投影另一轴。 |
| `split_danmakus({select XOR ids XOR idsPath, mode, timeMs?, allowNegative?})` | 按行（`line`）、按字（`letter`）或按时间点（`time`，必填 `timeMs`）分割目标弹幕（新片段自动继承源编组）。 |
| `update_editor_settings({screenWidth?, screenHeight?, maxLayers?, exportXmlAsRatio?, exportXmlDurationOffsetEnabled?, allowNegativeValues?})` | 更新画布尺寸、最大轨道层数及工程级 XML 导出与负值开关。 |
| `run_preflight_check({exportXmlAsRatio?, exportXmlDurationOffsetEnabled?, allowNegativeValues?, densityWarningThreshold?, outputPath?})` | 只读运行 B 站 M7 发送前体检、字体盘点与同屏密度 Top 5 峰值分析（参数省略时沿用工程设置）。 |
| `export_xml({outputPath, asRatio?, durationOffsetEnabled?, allowNegativeValues?, strict?})` | 桌面端直接写出 `.xml`；附带同参数体检摘要，`strict=true` 时存在 `error` 则拦截导出。 |
| `export_bas({outputPath, select XOR ids XOR idsPath?, format?, coordinateMode?, timeOrigin?, mergeChains?, includeComments?, splitScenes?, sceneGapThresholdMs?, maxSceneBytes?})` | 桌面端直接写出 BAS v2 `.bas` 脚本或 Mode-9 `.xml`（真实换行替换为 `\n`），支持零容差一致性优先的非重叠对象复用合并（动态 M7 `zIndex`）与场景切分。 |
| `manage_groups({operations XOR inputPath?, outputPath?})` | 查询编组，或单次原子批量执行 `create` / `ungroup` / `rename` / `setColor` / `dissolve`。 |
| `manage_tracks({operations XOR inputPath?})` | 查询轨道配置，或单次原子批量执行 `set`（命名/上色/锁定/隐藏/独奏）/ `clear` / `resetHidden` / `resetSolo` / `resetLocked` / `resetVisibility`。 |
| `manage_markers({operations XOR inputPath?, outputPath?})` | 读取时间轴标记，或单次原子批量执行 `add` / `update` / `remove` / `clear` / `replaceAll`。 |
| `manage_bpm({operations XOR inputPath?, queryBeats?, outputPath?})` | 读取可变 BPM 分段（Tempo Map），或单次原子批量执行 `setConfig` / `add` / `update` / `remove` / `replaceSegments`；支持 `queryBeats: { startMs, endMs, level?: 'bar'\|'beat'\|'sub', maxCount? }` 跨变速段计算精确节拍时间戳（支持 `outputPath` 写盘）。 |
| `get_editor_logs({type?, offset?, limit?, outputPath?})` | 只读查询当前会话日志。 |
| `list_history_snapshots({outputPath?})` | 只读列出内存历史快照栈（涉及 ID 压缩为范围字符串）。 |
| `get_history_snapshot({snapshotId, offset?, limit?, outputPath?})` | 只读查询指定历史快照中的弹幕。 |
| `jump_to_history_snapshot({snapshotId XOR index})` | 一步跳转到指定历史快照，不覆盖人类 UI 选区。 |
| `undo_edit({})` / `redo_edit({})` | 撤销 / 重做最近一次编辑，保留人类 UI 选区（仅清理失效 ID）。 |
| `get_frame({timeMs XOR timesMs XOR range, columns?, showTimestamp?, maxDimension?, outputPath?, returnImage?})` | 只读渲染单帧（`timeMs`）或多帧网格拼图（`timesMs` 1~25 帧或等分 `range`）；单窗口渲染，支持 `outputPath` 落盘与格角时间戳角标。 |
| `export_video({outputPath, startMs?, endMs?, width?, height?, fps?, quality?, useWebgl?, waitMs?})` | 异步/短等待导出 `.mp4`（快照锁定，不阻塞编辑）；配合只读 `get_video_export_status` 与 `cancel_video_export` 使用。 |
