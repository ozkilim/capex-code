---
name: capex-config
description: Set CAPEX usage caps that persist across sessions (per machine/key) — a dollar cap, a token cap, or the period length. Useful for testing the lock-out and for local plan limits until server entitlement is wired up.
allowed-tools: Bash(node *)
---
Set CAPEX's persistent usage caps (written to ~/.capex/config.json, read by the
entitlement gate). Unlike the CAPEX_CAP_USD env var, this sticks across sessions.

Pass through the user's arguments, e.g. `--cap-usd 0.10`, `--cap-tokens 500000`,
`--period-days 30`, or `--clear` to remove all caps.

```bash
node ${CLAUDE_PLUGIN_ROOT}/scripts/capex-cli.js config $ARGUMENTS
```

Relay the output. Remind the user the MCP server enforces the new cap
immediately, but the agent lock/unlock re-evaluates on the next Claude Code
restart.
