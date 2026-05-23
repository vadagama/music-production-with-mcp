# AGENTS.md

## Project Purpose

This repository is a Codex-friendly workspace for building AI-assisted music production workflows over MCP.

The target integrations are:

- MuseScore Studio 4 for notation-first composition, analysis, harmonization, melody variation, and score editing.
- REAPER for DAW control, MIDI composition/editing, track operations, FX/plugin parameter automation, humanization, drum programming, bass generation, and arrangement workflows.

The project should prefer integrating and extending proven MCP servers before rewriting their host bridges from scratch.

## Current Integration Choices

- MuseScore baseline: `ghchen99/mcp-musescore`, because it supports MuseScore 3.x/4.x through a QML WebSocket plugin and already exposes notation editing/navigation primitives.
- REAPER baseline: `xDarkzx/Reaper-MCP`, because it exposes broad music-production tools over a local Lua IPC bridge, including tracks, MIDI, FX, envelopes, humanization, patterns, mixing, and analysis.

See `docs/mcp-selection.md` for the decision record and alternatives.

## Design Direction

- Keep musical intelligence separate from host automation.
- Represent musical material in portable intermediate forms before writing to MuseScore or REAPER:
  - notes, durations, voices, bars, meter, key, tempo, chord symbols, articulations, lyrics, MIDI CC, and track/instrument metadata;
  - MusicXML/LilyPond-oriented score data for notation workflows;
  - MIDI item/event data plus track/FX/envelope metadata for REAPER workflows.
- Prefer deterministic transformations for operations that must be repeatable: transpose, quantize, voice-leading checks, chord labeling, bass pattern generation, drum pattern expansion.
- Let LLM prompts propose creative options, but make write operations explicit and reviewable when they can overwrite user work.

## Safety Rules

- Never destructively edit a MuseScore score or REAPER project without first reading current state and making the intended target explicit.
- For REAPER tools, prefer creating new takes/items/tracks for generated alternatives unless the user asks to replace material.
- For MuseScore tools, prefer adding new measures/staves/voices for alternatives unless the user asks to overwrite.
- Treat generated audio, renders, and project backups as disposable artifacts; do not commit them unless requested.
- Do not store API keys, plugin licenses, local VST paths, or private project paths in committed files.

## Repo Conventions

- Documentation lives in `docs/`.
- Example MCP/client config lives in `configs/`.
- Reusable REAPER prompt commands live in `commands/reaper/`.
- REAPER agent role briefs live in `agents/reaper/`.
- Project Codex skills live in `.codex/skills/`.
- Future Python source should live under `src/`.
- Future tests should live under `tests/`.
- Keep files ASCII unless there is a clear reason to use non-ASCII content.

## Verification

Current repo is documentation-only. For now, verification is:

```bash
git status --short
find . -maxdepth 3 -type f -not -path './.git/*' -print
```

When code is added, update this section with the real test and lint commands.
