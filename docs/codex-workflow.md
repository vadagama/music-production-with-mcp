# Codex Workflow

## Why `AGENTS.md`

Codex reads project instructions from `AGENTS.md` files in a repository. This project uses the root `AGENTS.md` to tell future agents what the musical goals are, which MCP servers are preferred, and how to avoid destructive edits.

## Local Setup Checklist

1. Install MuseScore Studio 4 and REAPER.
2. Clone or install the selected MCP servers:
   - `ghchen99/mcp-musescore`
   - `xDarkzx/Reaper-MCP`
3. Create virtual environments for each server.
4. Install the MuseScore QML plugin from the MuseScore MCP server.
5. Load the REAPER Lua/ReaScript bridge from the REAPER MCP server.
6. Copy the relevant blocks from `configs/codex-mcp.example.toml` into your local Codex configuration and replace paths.

## Prompting Pattern

Good prompts should include:

- target application: MuseScore or REAPER;
- selected material or project area;
- intended musical style;
- whether to overwrite or create alternatives;
- constraints: key, tempo, meter, instrument range, complexity, density.

Examples:

```text
MuseScore: analyze the selected melody and create three jazz-pop reharmonization variants. Add them as chord symbols above three duplicated passages, do not overwrite the original.
```

```text
REAPER: read the selected chord MIDI item and create a Motown-style bassline on a new track. Keep the groove playable and humanize timing and velocity subtly.
```

```text
REAPER: duplicate the selected drum MIDI item, add fills every 4 bars, and increase chorus density. Preserve the original item.
```

## Development Pattern

When implementing new tools:

1. Read the host state first.
2. Convert host data into the intermediate representation.
3. Transform musical content in pure code.
4. Write results through the selected MCP adapter.
5. Return a concise summary of what changed.

## Verification Pattern

For each new workflow, keep a small reproducible test asset:

- a MuseScore score with a short melody and chord symbols;
- a REAPER project with chord MIDI, drums, bass, and a few instrument tracks.

Smoke test each workflow against these assets before using it on real work.
