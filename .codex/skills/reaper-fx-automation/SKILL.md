---
name: reaper-fx-automation
description: Use when controlling REAPER tracks, instruments, plugins, FX chains, MIDI CC, envelopes, automation lanes, routing, sidechain setup, or mix-related parameters through MCP.
---

# REAPER FX and Automation

Use this skill for plugin, instrument, routing, and automation work in REAPER through MCP.

## Workflow

1. Inspect selected track and FX chain.
2. List available FX/plugins when the requested plugin is not already present.
3. Identify parameter names/indices before writing automation.
4. Prefer automation envelopes for mix parameters and MIDI CC for instrument performance controls.
5. Create or show the relevant envelope before adding points when supported.
6. Return a summary of plugin, parameter, lane, and time range changed.

## Safety Defaults

- Do not delete existing FX unless the user explicitly asks.
- Bypass rather than remove for reversible experiments.
- Add automation in the selected time range when one exists.
- For whole-song automation, use regions/markers to decide musical boundaries.
- For instrument expression, use MIDI CC curves instead of FX automation when it better matches the instrument.

## Common Mappings

- Filter movement: cutoff/resonance automation or instrument CC.
- Dynamics: track volume envelope, compressor threshold, or instrument expression CC.
- Orchestral libraries: CC1 dynamics, CC11 expression, CC7 volume, keyswitches when needed.
- Electronic sidechain feel: volume envelope, compressor sidechain, or LFO tool if installed.
- Reverb/delay throws: send volume or wet parameter automation at phrase endings.
