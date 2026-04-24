# ai-agent-dev-setup — barasi-summer

A personal development environment configured for working with AI agents using the **Model Context Protocol (MCP)** and **Claude Desktop**.

---

## Project Structure

```
ai-agent-dev-setup-barasi-summer/
├── mcp-configs/
│   ├── claude-desktop-config.json   # MCP server config for Claude Desktop
│   ├── mcp-servers-list.md          # Reference list of all configured servers
│   └── connection-test.md           # Step-by-step connection verification guide
├── README.md                        # This file
├── reflection.md                    # Personal notes and learning reflections
└── VERIFICATION.md                  # Setup completion checklist
```

---

## Quick Start

1. **Copy the config** to Claude Desktop's config directory:
   ```
   %APPDATA%\Claude\claude_desktop_config.json
   ```

2. **Add your API keys** inside `mcp-configs/claude-desktop-config.json`:
   - `BRAVE_API_KEY` — from https://brave.com/search/api/
   - `GITHUB_PERSONAL_ACCESS_TOKEN` — from https://github.com/settings/tokens

3. **Restart Claude Desktop** fully (quit and reopen).

4. **Verify connections** using the steps in [mcp-configs/connection-test.md](mcp-configs/connection-test.md).

---

## Requirements

- [Claude Desktop](https://claude.ai/download)
- [Node.js](https://nodejs.org) v18+
- A Brave Search API key (for web search)
- A GitHub personal access token (for GitHub integration)

---

## Author

Summer Jlyn — barasi-summer  
Setup date: April 23, 2026
