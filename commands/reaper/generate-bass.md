---
description: Generate a bassline in REAPER from selected harmony or chord MIDI.
---

# Generate Bassline

Use REAPER MCP to create a bassline from the selected harmony/chord material.

Workflow:

1. Read selected MIDI/chord material and project tempo/meter.
2. Infer chord roots, harmonic rhythm, phrase boundaries, and style.
3. Create a new bass track or new item on the selected bass track.
4. Generate a playable bassline with appropriate register, rhythm, velocities, and subtle humanization.
5. Avoid clashing with kick drums if a drum track exists.
6. Summarize the created track/item and musical assumptions.

Default: do not overwrite existing MIDI.

User style/constraints: `$ARGUMENTS`
