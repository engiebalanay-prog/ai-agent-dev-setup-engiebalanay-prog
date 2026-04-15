---
title: "AI Agent Developer Workshop — Week 1 Report"
subtitle: "AI Agent Development Environment & Role Understanding"
author: "Engiemar S. Balanay"
date: "April 2026"
geometry: margin=2.5cm
fontsize: 11pt
---

# AI Agent Developer Workshop
## Weekly Report — Week 1

---

| Field | Details |
|---|---|
| **Participant** | Engiemar S. Balanay |
| **GitHub** | engiebalanay-prog |
| **Week** | 1 of 4 (Development Foundations) |
| **Topic** | AI Agent Development Environment & Role Understanding |
| **Date** | April 2026 |

---

## 1. Week Overview

Week 1 of the AI Agent Developer Workshop focused on establishing a professional-grade AI development environment and understanding the evolving role of the developer in an AI-driven world. The core theme was: **the developer's role is shifting from writing code to orchestrating intelligent agents**.

Key areas covered this week:

- Understanding the AI Agent Developer mindset
- Full development environment setup (Node.js, Git, VS Code, GitHub Copilot)
- Claude Desktop installation and configuration
- Connecting and testing 4 MCP servers
- Understanding MCP protocol architecture
- Git version control workflow

---

## 2. Learning Objectives Achieved

| # | Objective | Status |
|---|---|---|
| 1 | Master the AI Agent Developer mindset | ✅ Complete |
| 2 | Set up Node.js, VS Code, and GitHub Copilot | ✅ Complete |
| 3 | Master Git version control and GitHub workflow | ✅ Complete |
| 4 | Connect to 3+ existing MCP servers through Claude Desktop | ✅ Complete |
| 5 | Configure GitHub MCP server in VS Code | ✅ Complete |
| 6 | Understand Claude Desktop vs ChatGPT Developer Mode for MCP | ✅ Complete |
| 7 | Configure AI productivity tools and MCP integration | ✅ Complete |
| 8 | Understand MCP protocol architecture and connection patterns | ✅ Complete |

---

## 3. Development Environment Setup

### 3.1 Tools Installed and Verified

| Tool | Version | Verification Method |
|---|---|---|
| Node.js | _(add version)_ | `node --version` |
| npm | _(add version)_ | `npm --version` |
| Git | _(add version)_ | `git --version` |
| VS Code (Standard) | _(add version)_ | About menu |
| GitHub Copilot | Active | VS Code extension panel |
| Claude Desktop | _(add version)_ | About menu |

### 3.2 VS Code Configuration

Using **VS Code Standard Edition** (not Insider) with GitHub Copilot enabled. Key extensions and settings configured:

- GitHub Copilot (AI code completion and chat)
- GitHub MCP server integration
- Git source control integration

---

## 4. MCP Server Configuration

### 4.1 What is MCP?

The Model Context Protocol (MCP) is an open standard that allows Large Language Models like Claude to securely communicate with external tools, APIs, and data sources. Claude Desktop acts as an **MCP host**, managing connections to multiple servers simultaneously. Each server exposes **tools** that Claude can invoke through natural language.

### 4.2 Connected MCP Servers

**Server 1 — Rolldice**

- **Purpose:** Demo server for verifying basic MCP connectivity
- **What it does:** Simulates dice rolls; demonstrates tool invocation and structured response handling
- **Key learning:** Confirmed Claude can successfully call an external tool and incorporate the result into a conversation

**Server 2 — Bootcamp AI Agent**

- **Purpose:** Connects Claude to AusBiz Consulting workshop content
- **What it does:** Provides access to bootcamp materials, exercises, and workshop resources
- **Key learning:** Real-world MCP integration for an educational platform use case

**Server 3 — Calendar Booking**

- **Purpose:** Natural language calendar and scheduling management
- **What it does:** Enables creating, reading, and managing bookings through Claude
- **Key learning:** Demonstrated how MCP transforms conversational AI into an actionable scheduling assistant

**Server 4 — GitHub**

- **Purpose:** Full GitHub repository management through Claude Desktop
- **What it does:** Access repositories, issues, pull requests, and code via natural language
- **Key learning:** Requires a GitHub Personal Access Token; showed how authentication is handled securely via environment variables in MCP config

### 4.3 Claude Desktop vs ChatGPT Developer Mode

| Feature | Claude Desktop | ChatGPT Developer Mode |
|---|---|---|
| Cost | Free | Requires Pro/Plus subscription |
| MCP Support | Full, native | Beta (web only) |
| Local MCP servers | Yes (stdio transport) | Limited |
| Best for | Workshop use, development | Comparison/exploration |

**Conclusion:** Claude Desktop was chosen as the primary MCP client for this program due to its free developer mode and full MCP support.

---

## 5. Git Workflow Documentation

Repository: `ai-agent-dev-setup-engiebalanay-prog`  
URL: `https://github.com/engiebalanay-prog/ai-agent-dev-setup-engiebalanay-prog`

**Commit History:**

> _[Add screenshot or paste of `git log --oneline` output showing 5+ commits]_

**Branch strategy:** `main` branch used for all Week 1 deliverables.

---

## 6. Key Insights & Reflections

### The Shift in Developer Identity

The most significant learning from Week 1 was conceptual: the developer role is evolving from **code writer** to **agent orchestrator**. Tools like GitHub Copilot and Claude Desktop with MCP servers mean that a developer's primary skill is increasingly about defining intent clearly and directing AI systems to execute — then verifying and refining the output.

### MCP as the Foundation of Agentic AI

MCP servers are not just integrations — they are the mechanism by which AI transitions from *reactive* (answering questions) to *agentic* (taking actions). Understanding this architecture is fundamental to everything that follows in this program.

### Practical Takeaway

Setting up the GitHub MCP server and using it to interact with this repository in real-time was a defining moment. It demonstrated that the tools covered this week are not theoretical — they are immediately applicable and production-capable.

---

## 7. Challenges & Solutions

| Challenge | Impact | Solution |
|---|---|---|
| _(add any issues encountered)_ | | |

---

## 8. Week 1 Deliverable Checklist

| Deliverable | Status |
|---|---|
| GitHub repo `ai-agent-dev-setup-engiebalanay-prog` created (public) | [ ] |
| `/mcp-configs/claude-desktop-config.json` | ✅ |
| `/mcp-configs/mcp-servers-list.md` | ✅ |
| `/mcp-configs/connection-test.md` | [ ] _(screenshots needed)_ |
| `README.md` with screenshot checklist | [ ] _(screenshots needed)_ |
| `reflection.md` (500+ words) | ✅ |
| `VERIFICATION.md` with proof | [ ] _(screenshots needed)_ |
| 5+ meaningful Git commits | [ ] |

---

## 9. Looking Ahead — Week 2 Preview

**Week 2: Next.js Foundations & Modern Web Development**

Next week shifts from environment setup to full-stack web development using:

- Next.js 15 and React 19
- v0.dev for AI-generated UI ("vibe coding")
- Building a CV/portfolio website with AI assistance
- Deploying to Vercel

The skills established this week — GitHub workflow, AI-assisted coding with Copilot — will be used daily in Week 2.

---

*Report prepared for AI Agent Developer Workshop — Development Foundations (Weeks 1–4)*  
*Participant: Engiemar S. Balanay | GitHub: engiebalanay-prog | April 2026*
