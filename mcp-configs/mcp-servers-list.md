# MCP Servers List

A reference list of Model Context Protocol (MCP) servers configured for this project.

---

## Active Servers

| Server | Package | Purpose |
|--------|---------|---------|
| `filesystem` | `@modelcontextprotocol/server-filesystem` | Read/write local files |
| `memory` | `@modelcontextprotocol/server-memory` | Persistent key-value memory |
| `brave-search` | `@modelcontextprotocol/server-brave-search` | Web search via Brave API |
| `github` | `@modelcontextprotocol/server-github` | GitHub repo access |

---

## Setup Notes

- All servers are run via `npx` (no global install required)
- API keys must be set in `claude-desktop-config.json` before use
- Config file location: `%APPDATA%\Claude\claude_desktop_config.json`

---

## Additional Servers (Optional)

- `@modelcontextprotocol/server-postgres` — PostgreSQL database access
- `@modelcontextprotocol/server-slack` — Slack workspace integration
- `@modelcontextprotocol/server-puppeteer` — Browser automation
