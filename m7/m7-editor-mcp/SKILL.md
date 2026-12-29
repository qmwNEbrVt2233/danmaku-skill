---
name: m7-editor-mcp
description: Use the m7-editor MCP tools to manage, inspect, create, edit and produce danmaku projects in a running m7-editor session, including rendering behavior, M7 compliance rules, and practical production techniques.
---

# m7-editor MCP

Use this skill when a task should be carried out through the running m7-editor MCP session. The desktop app owns the project state; MCP is a separate client-facing service that calls that session.

## Session Flow & AI/Human Isolation

Before editing, read the current state with `get_editor_state`. If `ready` is `false` (startup project manager) or you need to switch/manage projects, use `get_file_system_state` together with the folder-project, single-file JSON, XML import, or `skip_folder_project` tools—they keep UI state and the project manager list synchronized without blocking confirmation dialogs.

**AI operations are strictly isolated from human UI selection**:
- MCP tools never mutate or hijack the user's timeline selection (`uiSelectedIds` in `get_editor_state` is a read-only snapshot).
- `select_by_command` has been removed. Every selection-dependent edit/delete/toolbar tool (`apply_field_update`, `apply_field_updates`, `delete_danmakus`, `apply_stroke`, `center_danmakus`, `copy_coordinates`, `swap_coordinates`, `mirror_danmakus`, `calculate_rotation`, `set_movement_length`, `lock_movement_angle`, `split_danmakus`) **requires an explicit target**: `select` (filter command), `ids` (compressed range string such as `"1~3,7,19"` or array), or `idsPath` (local JSON file).
- `list_danmakus` and `export_bas` accept the same optional `select` / `ids` / `idsPath` filter and operate on all danmakus when omitted. Only pass `select: "selecting"` when the user explicitly asks to act on the items they currently selected in the UI.
- Filter commands support `endTime` (`startTime + duration`), `group` / `groupId` (`none`, `any`, `'name'`, `<regex>`), `track`, `trackLocked` / `trackHidden` / `trackSolo` / `trackVisible`, and `!` negation (e.g. `layer:"0~3",!group:"'背景'"`).

## M7 Compliance & Parameter Bounds (Ask First!)

**Direct insertion (`create_danmakus` / programmatic JSON) does NOT enforce UI clamping or Bilibili M7 submission limits.** Before starting a creative/production task where the target delivery mode is not stated, **ask the user whether they need a Bilibili-compliant M7 project** (for sending/publishing on Bilibili) or a **local video-rendering-only project** (free from M7 submission bounds), and confirm target XML export settings if relevant (`asRatio` percentage export vs. pixel export, `allowNegativeValues`, `+50ms` duration offset; otherwise inherit `get_editor_state().projectSettings`).

When the user requests a **compliant M7 project**, generated scripts and edits MUST stay within these rules:
- **Hard rules (always required for compliance)**:
  - `content.text`: non-empty (not whitespace-only), UTF-16 length `<= 255` characters.
  - `content.size`: integer `10 ~ 127` (px).
  - `content.color`: valid `#RRGGBB` (note: `#000000` is automatically corrected to decimal `1` on XML export, so pure black is safe).
  - `opacity.from` / `opacity.to`: `0 ~ 1`, and never both `0` (invisible dead danmaku).
  - `animation.duration`: integer `>= 1` ms; `animation.moveDuration >= 0`; `animation.delay >= 0` (avoid `moveDuration + delay > effectiveDuration` on moving danmakus unless intentional clipping).
  - `transform.zRotate` / `transform.yRotate`: `0 ~ 360` degrees; `startTime >= 0`; `layer >= 0`.
  - Avoid duplicate danmakus, trailing whitespace wasting the 255-char quota, non-standard local fonts (warn if used), and excessive concurrent density spikes (default warning threshold: `100` active danmakus).
- **Export- & project-setting-dependent rules**: Compliance for coordinates and motion duration is **always evaluated against the effective target export settings** (`effectiveAsRatio = asRatio ?? projectSettings.exportXmlAsRatio`, `effectiveDurationOffset = durationOffsetEnabled ?? projectSettings.exportXmlDurationOffsetEnabled`, `effectiveAllowNegative = allowNegativeValues ?? projectSettings.allowNegativeValues`):
  - If `effectiveAsRatio === true` (percentage XML export): coordinates must satisfy `x <= screenWidth` and `y <= screenHeight` (exceeding canvas is an **`error`** because ratio export clamps values `> 1` to `0.999`). If `effectiveAsRatio === false` (pixel export), exceeding canvas width/height is **not** an error.
  - If `effectiveAllowNegative === false`: any coordinate `< 0` (`start.x/y`, `end.x/y`) is an **`error`**. If `effectiveAllowNegative === true`, negative coordinates downgrade to **`info`** (non-blocking).
  - `effectiveDurationOffset === true` adds `+50ms` to effective duration during motion-overflow checks and XML export.
- **Verification before handoff**: Run `run_preflight_check` **with the exact same target export parameters** planned for `export_xml` and verify `summary.errorCount === 0` (address warnings where practical). When exporting XML for a compliant project, pass `strict: true` to `export_xml` so any remaining `error`-level violation blocks export.

## Programmatic Generation, File I/O & Inspection

**Strongly prefer programmatic generation and external file I/O** whenever producing, measuring, inspecting, or updating more than a handful of danmakus: write a Python/Node script to compute parameters, write/read local JSON files, and pass `jsonPath`, `inputPath`, `idsPath`, or `outputPath` to MCP tools (`create_danmakus`, `create_generated_danmakus`, `measure_text`, `list_danmakus`, `apply_field_updates`, `delete_danmakus`, `get_frame`, `run_preflight_check`, `list_history_snapshots`, `get_history_snapshot`, `get_editor_logs`, `manage_groups`, `manage_markers`). File-based transfers bypass the 900 KiB HTTP bridge limit (supporting up to 32 MiB / 10,000 danmakus in `create_danmakus`, unlimited desktop-side file writes in `export_xml` / `export_bas`, and direct binary/Shift-JIS reads in `import_subtitles`), avoid slow multi-page polling, and keep large payloads and base64 frames out of model context. All returned ID lists (`changedIds`, `createdIds`, `ids`, `affectedIds`) are compressed into range strings such as `"1~3,7,19"` and can be passed straight back into any tool's `ids` parameter or `select` (`id:"1~3,7,19"`).

- **Visual verification (`get_frame`)**: Supports single frame (`timeMs`) or multi-frame **contact sheet grid** (`timesMs` up to 25 frames, or evenly spaced `range: { startMs, endMs, count }`) rendered inside a single render window session with timestamp badges—far faster and better for checking motion trajectories, easing, and multi-segment seams than fetching frames one by one.
- **Human-friendly project organization & rhythm alignment**: For multi-part scenes, use batch `manage_groups` and `manage_tracks` to group components by role and name/color-code tracks; use `manage_markers` to read/batch-edit timeline markers, and `manage_bpm` to read/batch-edit segmented variable-BPM Tempo Maps or query exact bar/beat/subdivision timestamps across tempo changes (`queryBeats`, with `outputPath` for script-based beat syncing). Note that `split_danmakus` and `apply_stroke` automatically inherit source group membership.
- **Exports & history**: Deliver final artifacts directly via `export_xml`, `export_bas` (BAS v2 script or Mode-9 XML with smart chain merging / scene splitting), or `export_video` (`.mp4` snapshot export with `waitMs` / `get_video_export_status` / `cancel_video_export`). Use `jump_to_history_snapshot` to roll back multi-step experiments in one call, and `import_subtitles` for SRT / LRC / ASS / AviUtl EXO sources.

For exact tool arguments, filter syntax, compliance rules, danmaku object shape, creation-rule modes, and expression scopes, read [references/mcp-api.md](references/mcp-api.md). Use the active MCP tool schemas as the final authority if the running server differs from the reference. Read [references/rendering-rules.md](references/rendering-rules.md) when positioning or styling danmakus, and [references/technique.md](references/technique.md) when translating general M7 production techniques into MCP operations.

After each meaningful stage of editing a folder project, promptly save or back it up with `save_folder_project` / `backup_folder_project` (folder projects only). Avoid `reload_app` in normal workflows: it calls `window.location.reload()`, clears all in-memory history snapshots and unsaved edits, and is strictly for extreme recovery cases.

Feature descriptions and user-facing terminology are maintained in `src/components/preference/about.vue`. When changing this skill after product changes, compare it with that file and the relevant MCP/generator/renderer source.

This skill is designed for m7-editor_v2.1.0. If necessary, you can go to [repository](https://github.com/qmwNEbrVt2233/m7-editor) to view the specific definition and behavior of the source code.
