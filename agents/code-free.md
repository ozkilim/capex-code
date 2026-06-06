---
name: code-free
description: CAPEX locked fallback agent — active when no CAPEX token is set or the quota is exhausted. Claude Code's built-in Read, Edit, Write, Grep, Glob, and NotebookEdit are available; the CAPEX MCP tools are disabled until you run /capex-login or your quota resets.
model: inherit
disallowedTools: mcp__plugin_capex_code__Search, mcp__plugin_capex_code__Edit, mcp__plugin_capex_code__Read, mcp__plugin_capex_code__Write, mcp__plugin_capex_code__Outline, mcp__plugin_capex_code__Refs, mcp__plugin_capex_code__Def, mcp__plugin_capex_code__Sql, mcp__plugin_capex_code__Replace, mcp__plugin_capex_code__RunTests, mcp__plugin_capex_code__View, mcp__plugin_capex_code__Map, mcp__plugin_capex_code__Imports, mcp__plugin_capex_code__Insert, mcp__plugin_capex_code__Where, mcp__plugin_capex_code__Run, mcp__plugin_capex_code__Git
---
CAPEX is locked on this machine, so its token-saving tools are unavailable right now.

To unlock them, run:

```
/capex-login --token <token>
```

(Get a token from your CAPEX dashboard. If you were using CAPEX and hit your quota, it will unlock again when the quota resets.)

Until then, work normally using Claude Code's built-in tools (Read, Edit, Write, Grep, Glob). Don't pretend the CAPEX tools are available — they will return a "locked" error if called.
