# REAPER Codex Pack

This project includes a REAPER-focused Codex pack:

- skills in `.codex/skills/`;
- agent role briefs in `agents/reaper/`;
- reusable prompt commands in `commands/reaper/`.

The pack assumes the selected REAPER MCP server is `xDarkzx/Reaper-MCP`.

## Skills

### `reaper-mcp-session`

Use for connection checks, project inspection, track/item operations, transport, and safe write orchestration.

### `reaper-midi-composition`

Use for MIDI editing, melody variation, harmony, bass, drums, CC expression, and humanization.

### `reaper-fx-automation`

Use for instruments, plugins, FX chains, automation envelopes, MIDI CC, routing, and mix movement.

## Agent Roles

- `session-operator`: REAPER connection, project state, track/item setup.
- `midi-composer`: melody, harmony, chord, and MIDI editing.
- `groove-drummer`: drum grooves, fills, velocity and timing feel.
- `bass-arranger`: bassline generation from harmony.
- `fx-automation-engineer`: plugins, automation, routing, MIDI CC.
- `safety-reviewer`: destructive-action review.

These are role prompts, not separate processes by default. Use them to split work when a future session explicitly asks for agent delegation or when creating dedicated automation workflows.

## Commands

The command prompts are stored as source files in `commands/reaper/`.

| File | Purpose |
| --- | --- |
| `context.md` | Inspect current REAPER project and selected material. |
| `smoke-test.md` | Verify REAPER MCP connectivity. |
| `humanize-midi.md` | Humanize selected MIDI safely. |
| `generate-bass.md` | Generate bassline from selected harmony/chords. |
| `generate-drums.md` | Generate or expand drum MIDI. |
| `edit-midi.md` | Apply targeted MIDI edits. |
| `duplicate-track.md` | Duplicate/copy/organize tracks. |
| `automate-fx.md` | Write FX, envelope, or MIDI CC automation. |

Codex custom prompts are normally loaded from `$CODEX_HOME/prompts`. If project-scoped prompts are not available in your Codex build, copy the files from `commands/reaper/` into `~/.codex/prompts/` with names like `reaper-context.md`.

## REAPER MCP Tool Families

The selected Reaper-MCP server advertises broad tool families that match this pack:

- transport and project tools;
- track, item, and take tools;
- MIDI tools;
- quantize and humanize tools such as `midi_quantize` and `midi_humanize`;
- markers and regions;
- FX and plugin tools;
- envelopes and automation;
- composition pattern helpers;
- routing, sidechain, mix, master, and analysis tools.

Keep project-owned workflows task-level. For example, prefer a workflow called "generate Motown bass from selected chords" over manually scripting a long sequence of unrelated low-level calls in a user prompt.

## First Smoke Test

1. Start REAPER.
2. Start the Reaper-MCP Lua/ReaScript bridge.
3. Start the MCP server from your local Codex MCP config.
4. Run the `commands/reaper/smoke-test.md` prompt.
5. If it passes, run `commands/reaper/context.md`.

Do not run generation commands on an important project until the smoke test can read project state reliably.
