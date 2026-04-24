# Reflection

Personal notes, observations, and learning moments from setting up this AI agent development environment.

---

## Setup Experience

**Date:** April 23, 2026

### What I learned
- MCP (Model Context Protocol) allows Claude to connect to external tools and data sources through a standardized interface
- Each MCP server runs as a local process that Claude Desktop communicates with
- The `claude_desktop_config.json` file controls which servers are available to Claude

### What was straightforward
- The config file structure is clean and easy to read
- Using `npx` means no global package installs are needed

### What was challenging
- Finding the correct config file location (`%APPDATA%\Claude\`)
- Remembering to fully restart Claude Desktop after config changes

---

## Questions to Explore

- [ ] How do I build a custom MCP server?
- [ ] Can MCP servers communicate with each other?
- [ ] What are the security implications of filesystem access?
- [ ] How do I limit filesystem server scope to specific directories?

---

## Ideas for Future Agents

- A personal journaling agent with memory + filesystem access
- A code review agent with GitHub integration
- A research assistant with web search + memory

---

*Update this file as you continue learning.*
