---
name: reaper-midi-composition
description: Use when creating, editing, arranging, humanizing, or analyzing MIDI in REAPER through MCP, including melody variation, chord editing, bassline generation, drum programming, groove creation, and MIDI CC expression.
---

# REAPER MIDI Composition

Use this skill for musical MIDI work in REAPER through MCP.

## Workflow

1. Read context: selected MIDI item or time selection, tempo, meter, grid, regions, instrument track, and nearby harmony/bass/drums.
2. Infer musical structure: key, scale, harmonic rhythm, phrase length, downbeats, pickups, cadences, repetitions.
3. Create a short plan: style, density, register, rhythmic feel, and target output location.
4. Write MIDI with batch operations when available.
5. Humanize deliberately: timing, velocity, note length, and optional CC curves.
6. Summarize output.

## Safe Defaults

- Generated alternatives go to a new item, take, or track.
- Bass parts should avoid clashing with kick drums and stay in playable range unless the user asks for synth extremes.
- Drum parts should include velocity accents and fills, not just repeated fixed-velocity notes.
- Humanization should be subtle by default: preserve groove and bar alignment.
- Do not quantize expressive performances unless requested.

## Bassline Heuristics

- Pop: root/fifth/octave, strong downbeats, passing tones into chord changes.
- Funk: syncopation, ghost notes, octave pops, short note lengths.
- Motown: stepwise movement, chord-tone approach notes, melodic contour.
- Rock: root emphasis, eighth-note drive, occasional fifth/octave movement.
- Electronic: stable sub root, sidechain-friendly gaps, restrained pitch motion.

## Drum Heuristics

- Start with kick/snare/hat skeleton.
- Add ghost notes before fills.
- Add fills at phrase boundaries, usually every 4 or 8 bars.
- Vary velocity by role: accents, ghost notes, cymbal swell, hat openings.
- Keep kick/bass relationship intentional.

## Humanization Profiles

- Tight electronic: very small timing variation, more velocity variation.
- Live pop: modest timing and velocity variation, phrase-level accents.
- Funk/R&B: microtiming around backbeat, ghost-note dynamics.
- Rock: stronger velocity accents, small timing looseness.
- Orchestral MIDI: use CC curves and note length more than timing randomness.
