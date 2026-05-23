# MCP Selection

Decision date: 2026-05-23.

This document records the first integration choices for MuseScore and REAPER. The MCP ecosystem is moving quickly, so revisit these decisions after real smoke tests.

## MuseScore

### Selected: `ghchen99/mcp-musescore`

Repository: https://github.com/ghchen99/mcp-musescore

Why this is the best starting point:

- It explicitly supports MuseScore 3.x and 4.x.
- It uses a MuseScore QML plugin plus WebSocket bridge, which is the practical route for live control of the open score.
- It already includes a Python MCP server, `server.py`, requirements, test helpers, examples, and setup instructions.
- Its documented tool surface covers the low-level score operations needed for higher-level composition workflows: cursor navigation, measure/staff movement, note insertion, duration handling, lyrics, time signatures, and score manipulation.
- It is more mature than the smaller/basic MuseScore MCP listings found in directories.

Tradeoffs:

- It should be treated as a host bridge, not the final music intelligence layer.
- MuseScore plugin APIs can be brittle; every write workflow needs smoke tests against MuseScore Studio 4.
- Complex multi-staff analysis and rich notation semantics may still need project-owned parsing via MusicXML or a score-analysis library.

### Alternatives Considered

#### JordanSucher MuseScore MCP

Directory listing: https://mcp.so/server/musescore-mcp/JordanSucher

Useful as a reference, but the public listing describes a more limited server and notes a current limitation around understanding multiple staves. That is a poor fit for harmony, arrangement, and orchestration workflows.

#### `mcp-score` / Score-style servers

Directory listing: https://mcpmarket.com/server/score

This direction is interesting because it emphasizes natural-language score generation and MusicXML output, but the public directory signal is thinner. It may become useful later for MusicXML-first generation, but it is not the best first bridge for live MuseScore control.

## REAPER

### Selected: `xDarkzx/Reaper-MCP`

Repository/listing: https://mcpservers.org/servers/xdarkzx/reaper-mcp

Why this is the best starting point:

- It is explicitly built for AI-assisted music production in REAPER, not just generic scripting.
- It exposes a broad tool surface: transport, project, tracks, items, takes, MIDI, quantize/humanize, markers/regions, tempo map, envelopes, routing, FX, sidechain, mix/master, and audio analysis.
- Its documented MIDI and pattern tools map directly to the requested workflows: MIDI editing, humanization, drum parts, bass generation, automation, track duplication/deletion, and plugin parameter control.
- It runs locally via a file-based Lua IPC bridge inside REAPER, which is easier to reason about than UI automation and keeps DAW content local.
- It has a documented development model for adding new tool modules.

Tradeoffs:

- It requires REAPER to be open and the Lua bridge script to be running.
- Any project-specific musical taste still belongs in this repository's music intelligence layer.
- The large tool surface can be noisy for agents; wrappers should expose task-level operations rather than asking Codex to call many low-level tools directly.

### Alternatives Considered

#### `itsuzef/reaper-mcp`

Directory listing: https://machina.directory/mcp/itsuzef-reaper-mcp

This is a credible option and supports OSC plus ReaScript-style operation. It may be useful if OSC fallback becomes important. However, the public listing emphasizes a smaller core API such as project/track creation, listing tracks, adding MIDI notes, and project info. For this project's richer MIDI, FX, automation, drum, bass, and mix workflows, `xDarkzx/Reaper-MCP` is a better initial match.

#### `shiehn/total-reaper-mcp`

Directory listing: https://www.plugable.io/mcp/shiehn/total-reaper-mcp

This project is attractive if the goal is broad ReaScript coverage. For this repository, broad coverage is less valuable than musical task abstractions. It can remain a fallback/reference if a specific REAPER API call is missing from the selected server.

## Implementation Recommendation

Do not fork both selected servers immediately.

Start by:

1. Installing them as external local dependencies.
2. Creating thin project-owned adapters around their MCP tools.
3. Building musical workflows in this repository.
4. Forking or contributing upstream only when a missing host operation blocks a workflow.
