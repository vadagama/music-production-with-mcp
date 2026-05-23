# Architecture

## Goal

Build a reliable Codex-driven music production workspace where creative music operations are expressed once and then rendered into either MuseScore or REAPER through MCP.

## Layers

### 1. MCP Host Layer

External applications:

- MuseScore Studio 4, controlled through a MuseScore plugin and MCP server.
- REAPER, controlled through a ReaScript/Lua bridge and MCP server.

This layer should stay close to the host application's API. It should answer questions like:

- What score/project is open?
- What is selected?
- What tracks/staves/items exist?
- Can I insert notes, MIDI events, automation, markers, or FX changes?

### 2. Adapter Layer

Project-owned wrappers that normalize host-specific MCP tools into stable domain operations:

- `get_current_musical_context`
- `read_selected_melody`
- `read_selected_chords`
- `write_melody_variant`
- `write_harmony`
- `write_bass_part`
- `write_drum_part`
- `humanize_midi`
- `duplicate_track`
- `apply_fx_parameter_automation`

Adapters should hide differences between notation and DAW APIs.

### 3. Music Intelligence Layer

The creative and analytical core:

- melodic analysis;
- chord detection and reharmonization;
- voice leading;
- style-aware accompaniment;
- bass generation from harmony;
- drum pattern generation;
- MIDI humanization;
- phrase variation;
- register/instrument-range validation.

This layer should operate on an intermediate representation, not directly on MuseScore or REAPER APIs.

## Intermediate Representation

Start with small, explicit schemas before introducing heavier libraries:

```text
ScoreContext
  title
  tempo
  meter
  key
  parts[]
  selection

NoteEvent
  pitch
  onset_beats
  duration_beats
  velocity
  voice
  articulation
  lyric

ChordEvent
  symbol
  root
  quality
  bass
  onset_beats
  duration_beats

TrackContext
  name
  instrument
  midi_channel
  items[]
  fx[]
  automation[]
```

## Write Strategy

Default behavior should preserve the user's original material:

- New melody or harmony variants go to new voices/staves/tracks/takes.
- Replacements require an explicit user request.
- Batch edits should produce a short operation summary before execution when destructive.

## First Workflows

1. MuseScore melody to harmony:
   - read selected melody;
   - infer key/meter/phrase boundaries;
   - propose chord progression;
   - write chord symbols and optional accompaniment staff.

2. MuseScore harmony enrichment:
   - read existing chord symbols or lower voices;
   - produce style-specific substitutions;
   - write as alternate chord symbols or a new section.

3. REAPER bass from harmony:
   - read selected MIDI chords or chord track;
   - infer harmonic rhythm;
   - generate bassline with style constraints;
   - write to a new bass MIDI item.

4. REAPER drum arrangement:
   - read tempo, meter, regions, style prompt;
   - generate groove, fills, velocity variation;
   - write drums to a dedicated MIDI track.

5. REAPER MIDI humanization:
   - read selected MIDI notes;
   - apply timing, velocity, length, and CC variation;
   - write to duplicate take/item by default.
