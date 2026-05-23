# Roadmap

## Phase 0: Local MCP Smoke Tests

- Install `ghchen99/mcp-musescore`.
- Install `xDarkzx/Reaper-MCP`.
- Configure Codex MCP servers locally.
- Verify MuseScore can report cursor/selection and accept a test note.
- Verify REAPER can list tracks and create a test MIDI item.

## Phase 1: Read-Only Musical Context

- Read selected melody from MuseScore.
- Read current score metadata: key, meter, tempo, parts, selection.
- Read selected MIDI item from REAPER.
- Read track/instrument metadata from REAPER.
- Normalize both into shared musical data structures.

## Phase 2: Safe Write Workflows

- Add melody variation as a new MuseScore passage/voice.
- Add chord symbols and simple harmony to MuseScore.
- Create REAPER MIDI item from generated notes.
- Duplicate selected REAPER tracks/items before destructive transformations.

## Phase 3: Composition Tools

- Melody variation by style.
- Harmonization from melody.
- Reharmonization from existing chord symbols.
- Bassline generation from harmony.
- Drum groove and fill generation.
- MIDI humanization profiles.

## Phase 4: Arrangement and Production

- Region-aware arrangement suggestions.
- FX parameter automation.
- Instrument-aware voicing and range checks.
- Mix feedback loops using REAPER analysis tools.
- Project templates for common genres.

## Phase 5: Robustness

- Regression fixtures for MuseScore and REAPER.
- Tool-level dry-run mode.
- Before/after summaries for each write workflow.
- Recovery guidance when host bridge is not running.
