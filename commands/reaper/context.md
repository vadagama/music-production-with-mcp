---
description: Inspect the current REAPER project and selected musical material through MCP.
---

# REAPER Context

Use REAPER MCP to inspect the current session.

Return:

- project path/name, tempo, meter, play state, time selection, edit cursor;
- selected tracks and selected items;
- track names, instruments/FX if available, mute/solo/arm state;
- selected MIDI item summary: bar range, note count, pitch range, velocity range, likely key/chords if inferable;
- recommended safe target for the next write operation.

Do not modify the project.

Additional user instruction: `$ARGUMENTS`
