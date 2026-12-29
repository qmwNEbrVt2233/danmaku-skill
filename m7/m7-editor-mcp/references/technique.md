# 通用制作技巧到 MCP 的映射

本文说明如何用 m7-editor MCP 完成常见动画制作任务。工具参数的完整结构见 [mcp-api.md](mcp-api.md)，CSS 映射见 [rendering-rules.md](rendering-rules.md)。

## 制作规范

- **先确认是否需要合规工程。** 若用户未明示是发 B 站的合规 M7 工程还是仅本地渲染导视频，先向用户确认；若要求合规，生成脚本中必须遵守字号 `10~127`、文本非空且 `<= 255` 字符、有效时长/透明度及目标导出参数下的坐标边界，并在交付前跑 `run_preflight_check` 校验 0 错误。
- **按效果需要选择数量。** 一条弹幕是一个 DOM 元素。高密度逐帧会频繁创建和移除节点，同屏大量移动弹幕也会增加预览负担；通常不必因此限制设计，若预期会达到极端数量请进行优化。
- **先规划定位与层级，并用编组/轨道组织工程。** MCP 坐标是画布像素，字号也不会按宽高比例缩放。弹幕都以文字框左上角作为变换锚点。复杂场景生成完成后，建议用批量 `manage_groups` / `manage_tracks` 给模块建组、给轨道命名上色，方便用户在编辑器中继续精修；需要对齐用户手动打好的卡点或变速节拍时，可先调 `manage_markers({})` 读取全部时间轴标记，或用 `manage_bpm({ queryBeats: { startMs, endMs, level: "beat" }, outputPath })` 直接导出跨变速段的精确节拍时间表供生成脚本对齐。
- **每个阶段及时保存或备份。** 完成一段打轴、一个镜头/构图或一批生成并检查后，立即调用 `save_folder_project({})` 或 `backup_folder_project({})`。这两项仅适用于文件夹工程；本地工程也需要恢复点。若是单文件工程，应在制作完成后提醒用户导出工程以避免工作丢失。
- **程序生成 + 外部文件优先。** 需要生成多段轨迹、逐帧动画、复杂排版或批量变换现有弹幕时，优先编写 Python/Node 脚本处理本机 JSON 文件再调用 MCP：例如用 `list_danmakus({ outputPath })` 导出当前工程，用 `measure_text({ inputPath, outputPath })` 批量测字宽与居中坐标，最后通过 `create_danmakus({ jsonPath })`、`create_generated_danmakus({ inputPath })` 或 `apply_field_updates({ select, inputPath })` 一次性提交，既精确又节省上下文。单个批次或 `create_generated_danmakus` 均作为一次独立撤销操作，且不会干扰用户在界面上的选区。
- **规则简单时直接生成并用多帧拼图检查。** 单一公式能表达的规则用 `create_generated_danmakus`（支持最多 10,000 条）；完成后利用返回的压缩 ID 范围（如 `"1~3,7,19"`），直接传给 `list_danmakus({ ids })` 或各编辑工具的 `ids` / `select` 参数，并用 `get_frame({ range: { startMs, endMs, count: 6 } })` 一次性查看整段动画网格拼图。

## 连续运动与路径近似

一条 MCP 弹幕只有一组 start/end 坐标，沿一条直线运动，时间进度按 `speedup` 或 `speeddown` 二次缓动。需要多段路径时，在段与段之间安排多个弹幕：上一段的终点和下一段的起点相同，后段 `startTime` 接续前段的到达时间（前段 `startTime + delay + moveDuration`）。按 `animation.duration` 覆盖各段运动时间，必要时让两段生命周期轻微重叠，并用 `get_frame` 检查接缝。

段与段之间不需要固定增加额外寿命；先检查接缝，只有画面确实出现空隙时才调整 `duration` 或时间安排。路径可用少量直线段近似：将各段端点放在期望曲线上，按关键点时间安排 `startTime`，必要时用生成表达式计算坐标，或用脚本直接算出全部段与衔接时间戳写入 JSON 后通过 `create_danmakus({ jsonPath })` 一次导入。单段运动本身带二次缓动，许多柔和弯曲可以用少量采样表达；需要更细腻的曲线时也可以增加采样密度。

## 逐帧动画

逐帧动画有两种高效做法：
1. **程序脚本 + `create_danmakus({ jsonPath })`（复杂图形/多角色/分段控制首选）**：用脚本逐帧计算坐标、颜色、文字与尺寸，写出标准弹幕 JSON 数组后直接由 `jsonPath` 导入（单次最高 32 MiB / 10,000 条）。若涉及文本居中或动态排版，可先用 `measure_text({ inputPath, outputPath })` 批量测量再回填坐标。
2. **`create_generated_danmakus`（规律公式首选）**：创建一组短时弹幕，每条代表一个采样帧。用 `startTime` 的 `relative` 规则设置帧间距（例如 `"step": "+50"` 代表约 20 帧/秒）；用 `range.expression` 计算每帧的位置、字号或颜色，用 `content.text` 模板生成帧文字；用 `animation.duration` 设为帧间隔附近的时长。若帧只需静止显示，令每条弹幕 `transform.start` 与 `transform.end` 相同。

示意结构（具体坐标表达式按作品调整）：

```json
{
  "quantity": 20,
  "rules": {
    "startTime": { "mode": "relative", "start": 1000, "step": "+50" },
    "animation.duration": { "mode": "range", "start": 50, "end": 50 },
    "animation.moveDuration": { "mode": "range", "start": 1, "end": 1 },
    "transform.start.x": { "mode": "range", "start": 100, "end": 800 },
    "transform.end.x": { "mode": "range", "start": 100, "end": 800 },
    "transform.start.y": { "mode": "range", "start": 200, "end": 500 },
    "transform.end.y": { "mode": "range", "start": 200, "end": 500 },
    "content.text": { "mode": "assign", "value": "●" }
  }
}
```

逐帧需要保证同一索引的 start/end 坐标相同；示例中对应字段使用相同的 `range` 首尾值，因此每条都是静止采样点。若需要每帧的状态由复杂公式决定，可对 start/end 对应字段使用相同表达式，并为两条规则提供相同的 `start`、`end`。

帧间隔可按动作需要选择，例如 50ms（20fps）、33ms（30fps）或 17ms（60fps）。

## 近似匀速

MCP 的缓动只有 `speedup`（`p²`）和 `speeddown`（`1 - (1-p)²`），没有线性匀速选项。要做近似匀速，可让运动的大部分阶段发生在画布外，把画面内可见区域放在二次速度曲线相对平缓的一段；用画布尺寸计算屏外起终点，再用 `startTime`、`delay` 和 `duration` 控制可见时段。对需要精确速度的短路径，可改用多个短段配合时间采样并检查 `get_frame`。

## 控制层级与延迟瞬移

需要利用延迟预先布置对象时，应设置 `animation.moveDuration: 0`（毫秒），并把 `animation.delay` 设成所需等待时间。`duration` 要足够长以覆盖这段延迟和之后的可见时间。

例如一条弹幕要延迟 2000ms 后从画布外瞬移到目标点：设 start 为画布外坐标、end 为目标坐标、`delay: 2000`、`moveDuration: 0`，并令 `duration > 2001`。延迟期间弹幕留在起点；到延迟结束后约 1ms 到达终点。若屏外起点仍可能进入画面，应使用目标画布尺寸检查坐标。

MCP 中实际前后顺序由渲染排序控制：先按 `startTime` 升序，再按 `layer` 升序，序号写入 CSS `z-index`，所以较晚 `startTime` 或同一 `startTime` 下较大的 `layer` 会被分配更大的 `z-index`。优先显式规划这些字段；延迟瞬移不会改变排序键本身。

## 颜色相关

需要制作变色效果时，首选使用两条弹幕叠加的方法制作，一条作为起始色，一条作为终点色，两条弹幕使用相同的运动变换，叠加透明度变化即可做出变色效果。在使用 `create_generated_danmakus` 制作逐帧动画时可通过颜色字段自动混色功能

遮罩颜色滤镜可使用遮罩模板制作，如 `#FFFFFF` 透明度 0.2 的遮罩可使低层级弹幕更亮。
如果需要更精细的控制，建议使用 `split_danmakus` 时间分割后，直接在 `apply_field_update` 中通过 `select` 筛选目标（例如按 `startTime` 或 `group` 过滤）并操作颜色字段，如：`FFFFFF@0.2`。


## 常用模板

遮罩模板，可作为背景、滤镜等使用，原理是 `█` 字符在微软雅黑下近乎无缝

```json
{
  "layer": 0,
  "startTime": 0,
  "content": {
    "text": "███████████\n███████████\n███████████\n███████████",
    "font": "Microsoft YaHei",
    "size": 127,
    "color": "#FFFFFF",
    "stroke": false
  },
  "transform": {
    "start": { "x": 0, "y": 0 },
    "end": { "x": 0, "y": 0 },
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