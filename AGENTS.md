# AGENTS.md

A Claude Code plugin marketplace with one plugin, `jinglebox`, which plays sounds from the user's Jinglebox workspace on session events. README.md documents the events, commands and settings for users.

## Commands

```bash
claude plugin validate .                    # checks the marketplace manifest and the hooks module
claude --plugin-dir ./plugins/jinglebox     # try the plugin without installing it
```

There is no build step, `package.json`, test suite or CI. In a session, `/jinglebox debug` checks the MCP call, the playback and the cache, and `/jinglebox test <event>` plays one event.

## Architecture

- All the code is in `plugins/jinglebox/hooks/register.ts`, a function-hooks module (early-access Claude Code API) loaded by `hooks/hooks.json`. Its only import is the type-only `claude-code`; everything else goes through the `$` engine (`$.mcp`, `$.store`, `$.audio`, `$.ui`, `$.fs`, `$.clock`).
- Claude Code generates the editor types and `tsconfig.json`; they are gitignored.
- `plugin.json` declares the MCP server. `serverName()` connects it with `$.mcp.connect` before the first call and falls back to the `mcp_server` setting.
- `$.store` keeps the workspace, the choices per workspace, the daily sound pools and an audio cache capped at `CACHE_LIMIT`. Exported setups are pasted between users, so `/jinglebox import` must keep reading the existing line format.

## Conventions and pitfalls

- Hooks must never delay or break a session: start sounds with `void play(...)`, return `next(e)` or its result (except in `command.run`, which answers), and report failures with `toastError()`, which shows the same message at most once every 10 minutes.
- Turn and `Bash` hooks ignore subagents (`e.agentId`); keep that check in new ones, or every subagent plays a sound.
- Ship no audio files: each user downloads sounds with their own account.
- Bump `version` in `plugins/jinglebox/.claude-plugin/plugin.json` with every behaviour change.
- A new event goes in the `Jingle` type and `DESCRIPTIONS`, plus the README table. A new command goes in `USAGE` and the README. A new MCP tool goes in `READ_TOOLS` and the README's permissions list.
- The plugin description is duplicated in `marketplace.json` and `plugin.json`; change both.
