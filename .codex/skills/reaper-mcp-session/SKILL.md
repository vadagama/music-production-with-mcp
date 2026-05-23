---
name: reaper-mcp-session
description: Use when working with REAPER through MCP: connection checks, project inspection, transport, track/item operations, safe writes, and general REAPER session management.
---

# REAPER MCP Session

Use this skill when the user wants Codex to control REAPER through MCP.

## Default Rules

- Read state before writing: project, selected tracks, selected items, time selection, edit cursor, tempo, meter, regions, and undo state when available.
- Prefer non-destructive edits: duplicate items, tracks, or takes before transforming unless the user explicitly asks to replace.
- Use REAPER undo blocks if the MCP server exposes them.
- Return a concise after-action summary: tracks/items changed, new objects created, and assumptions.
- If the REAPER bridge is not responding, ask the user to start REAPER and the ReaScript/Lua bridge.

## Startup Checklist

1. Verify the MCP server is available.
2. Verify REAPER is open and the bridge heartbeat is fresh.
3. Get project info: path, tempo, meter, play state, time selection.
4. Get selected tracks and selected media items.
5. Confirm the target before destructive actions.

## Tool Preference

Prefer high-level Reaper-MCP tools when available:

- transport/project tools for tempo, meter, play/stop, project notes, save, undo;
- track tools for create, duplicate, delete, rename, mute/solo/arm, input, color, folders;
- item/take tools for create, select, split, move, duplicate, delete, set length, MIDI item creation;
- marker/region tools for arrangement-aware work.

Use low-level MIDI, FX, or envelope tools only when the task requires precision.

## Failure Handling

- If the selected target is missing, inspect the project and ask for clarification only when a safe default is not obvious.
- If a tool call partially succeeds, stop and report what changed before continuing.
- If a requested plugin or instrument is missing, list available candidates and choose the closest stock REAPER option only for drafts.
