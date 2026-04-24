# MCP Connection Test

Use this checklist to verify each MCP server is connected and responding correctly in Claude Desktop.

---

## Pre-Test Checklist

- [ ] Claude Desktop is installed and up to date
- [ ] `claude_desktop_config.json` has been copied to `%APPDATA%\Claude\`
- [ ] Claude Desktop has been fully restarted after config changes
- [ ] Node.js is installed (`node -v` returns a version)

---

## Server Connection Tests

### filesystem
- [ ] Ask Claude: *"List the files in my project folder"*
- [ ] Expected: Claude returns a directory listing

### memory
- [ ] Ask Claude: *"Remember that my project name is barasi-summer"*
- [ ] Ask Claude: *"What is my project name?"*
- [ ] Expected: Claude recalls the stored value

### brave-search
- [ ] Ask Claude: *"Search the web for Model Context Protocol"*
- [ ] Expected: Claude returns live search results
- [ ] Requires: Valid `BRAVE_API_KEY` in config

### github
- [ ] Ask Claude: *"Show me my GitHub repositories"*
- [ ] Expected: Claude lists repos from your account
- [ ] Requires: Valid `GITHUB_PERSONAL_ACCESS_TOKEN` in config

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Server not showing in Claude | Restart Claude Desktop completely |
| `npx` command not found | Install Node.js from https://nodejs.org |
| API key errors | Double-check keys in `claude-desktop-config.json` |
| Permission errors (filesystem) | Ensure the folder path exists and is accessible |
