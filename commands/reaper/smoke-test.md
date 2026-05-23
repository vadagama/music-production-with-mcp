---
description: Verify that Codex can talk to REAPER through MCP without changing important project data.
---

# REAPER MCP Smoke Test

Verify the REAPER MCP bridge.

Steps:

1. Check that the REAPER MCP server responds.
2. Check that REAPER bridge heartbeat/state is available.
3. Read project info, tempo, meter, selected tracks, selected items.
4. If safe, create a short test track/item only when the user explicitly allowed it in `$ARGUMENTS`.
5. Report pass/fail and the next setup action if anything is missing.

Avoid destructive edits.

User instruction: `$ARGUMENTS`
