# AI Agent Developer Workshop — Week 1
## Development Environment Setup

**Participant:** Engiemar S. Balanay  
**GitHub:** [engiebalanay-prog](https://github.com/engiebalanay-prog)  
**Workshop:** AI Agent Developer Workshop — Weeks 1–4 Development Foundations  
**Week:** 1 — AI Agent Development Environment & Role Understanding  
**Date:** April 2026

---

## About This Repository

This repository documents the complete development environment setup for Week 1 of the AI Agent Developer Workshop. It serves as proof of environment readiness and demonstrates understanding of MCP server architecture and AI-powered development workflows.

---

## Development Environment Checklist

### Core Tools

| Tool | Status | Version/Notes |
|---|---|---|
| Node.js | ✅ Installed | _(add version from `node --version`)_ |
| Git | ✅ Installed | _(add version from `git --version`)_ |
| VS Code (standard) | ✅ Running | With GitHub Copilot enabled |
| GitHub Copilot | ✅ Active | Standard VS Code edition |
| Claude Desktop | ✅ Installed | With MCP server integration |

### Screenshots

> **Node.js Installation Verification**  
> _[Add screenshot of terminal running `node --version`]_

> **Git Installation Verification**  
> _[Add screenshot of terminal running `git --version`]_

> **VS Code with GitHub Copilot Enabled**  
> _[Add screenshot of VS Code with Copilot panel visible]_

> **Claude Desktop with All 4 MCP Servers Connected**  
> _[Add screenshot of Claude Desktop MCP servers panel showing all 4 connected]_

---

## MCP Servers

All 4 MCP servers have been configured in Claude Desktop. See `/mcp-configs/` for full documentation.

| # | Server | Purpose |
|---|---|---|
| 1 | **Rolldice** | Demo server — verifies basic MCP connectivity and tool invocation |
| 2 | **Bootcamp AI Agent** | Connects Claude to AusBiz Consulting bootcamp content and resources |
| 3 | **Calendar Booking** | Enables natural language scheduling and calendar management |
| 4 | **GitHub** | Full GitHub repository management via Claude Desktop |

### Configuration

The Claude Desktop MCP configuration file is located at:
- `/mcp-configs/claude-desktop-config.json`

To use on your machine, copy it to your Claude Desktop config directory:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

> **Note:** Replace `YOUR_GITHUB_PAT_HERE` in the config with a real GitHub Personal Access Token (Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens).

---

## Repository Structure

```
ai-agent-dev-setup-engiebalanay-prog/
├── mcp-configs/
│   ├── claude-desktop-config.json   # Claude Desktop MCP configuration
│   ├── mcp-servers-list.md          # Documentation of all 4 MCP servers
│   └── connection-test.md           # Evidence of each server working
├── README.md                        # This file
├── reflection.md                    # 500-word reflection on AI Agent Developer mindset
└── VERIFICATION.md                  # Screenshots and proof of functionality
```

---

## Troubleshooting Notes

> _Document any issues encountered during setup and how you resolved them._

_(To be filled in as setup progresses)_

---

## Key Learnings

- MCP (Model Context Protocol) is an open standard enabling LLMs to communicate with external tools
- Claude Desktop acts as an MCP host — it manages connections to multiple MCP servers simultaneously
- Each MCP server exposes a set of **tools** that Claude can invoke via natural language
- The GitHub MCP server requires a Personal Access Token for authentication — this should never be committed publicly
- Using VS Code (standard edition) with GitHub Copilot provides a powerful AI-assisted coding workflow without requiring Insider builds
