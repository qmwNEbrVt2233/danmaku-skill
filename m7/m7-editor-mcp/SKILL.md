---
name: m7-editor-mcp
description: Use the m7-editor MCP tools to manage, inspect, create, edit and produce danmaku projects in a running m7-editor session, including rendering behavior and practical production techniques.
---

# m7-editor MCP

Use this skill when a task should be carried out through the running m7-editor MCP session. The desktop app owns the project state; MCP is a separate client-facing service that calls that session.

Before editing, read the current state with `get_editor_state`. If `ready` is `false` (startup project manager) or you need to switch/manage projects, use `get_file_system_state` together with the folder-project, single-file JSON, XML import, or `skip_folder_project` tools—they keep UI state and the project manager list synchronized without blocking confirmation dialogs. Ordinary field and toolbar edits act on the current selection. Read the relevant danmaku first when the requested target or values are not clear. After an edit, use the returned result and, when useful, `list_danmakus` or `get_frame` to verify it. Successful edits are separate undo steps; a generated batch is one edit.

For exact tool arguments, project filesystem tools, danmaku object shape, creation-rule modes, expression scopes, and tool behavior, read [references/mcp-api.md](references/mcp-api.md). Use the active MCP tool schemas as the final authority if the running server differs from the reference. Read [references/rendering-rules.md](references/rendering-rules.md) when positioning or styling danmakus, and [references/technique.md](references/technique.md) when translating general M7 production techniques into MCP operations.

Use the number of danmakus that best expresses the result; do not let broad performance concerns unnecessarily limit the design. Very large numbers of simultaneously moving danmakus or rapid frame-by-frame node creation and removal can make preview playback stutter. Frame-by-frame export (`useWebgl: false`, dedicated render window) may take longer, but provides WYSIWYG parity with preview without reducing final quality; default WebGL offscreen export (`useWebgl` following the editor setting, `true` by default) is much faster, though tiny font kerning may differ slightly from preview. Video export (`export_video` with required `.mp4` `outputPath`) captures a snapshot of danmakus when started—so subsequent edits do not interfere—supports `waitMs` short-wait / background continuation alongside `get_video_export_status` and `cancel_video_export`, and synchronizes live progress with the desktop export UI. Use generated batches when their shared formulas fit. After each meaningful stage of editing a folder project, promptly save or back it up with the MCP project tools; local work still needs recovery points. Those tools only support folder projects. Avoid `reload_app` in normal workflows: it calls `window.location.reload()`, clears all in-memory history snapshots and unsaved edits, and is strictly for extreme recovery cases.

Feature descriptions and user-facing terminology are maintained in `src/components/preference/about.vue`. When changing this skill after product changes, compare it with that file and the relevant MCP/generator/renderer source. This skill documents interface behavior, rendering semantics, and practical mappings from common animation techniques to available MCP operations.

This skill is designed for m7-editor_v1.12.0. If necessary, you can go to [repository](https://github.com/qmwNEbrVt2233/m7-editor) to view the specific definition and behavior of the source code.
