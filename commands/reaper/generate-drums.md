---
description: Generate or expand a drum MIDI part in REAPER through MCP.
---

# Generate Drums

Use REAPER MCP to generate or expand drum MIDI.

Workflow:

1. Read tempo, meter, regions, time selection, selected drum item if any.
2. Identify style, density, section length, and fill frequency from `$ARGUMENTS`.
3. Create or duplicate a drum MIDI item.
4. Write kick/snare/hat skeleton, then add ghost notes, cymbals, velocity shaping, and fills.
5. Humanize timing and velocity according to style.
6. Summarize pattern length, fills, and target track.

Default: preserve original selected item.

User style/constraints: `$ARGUMENTS`
