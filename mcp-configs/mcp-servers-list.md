# MCP Servers List — Week 1

**Participant:** Engiemar S. Balanay  
**GitHub:** [engiebalanay-prog](https://github.com/engiebalanay-prog)  
**Date:** April 2026

---

## Overview

This document lists all 4 MCP (Model Context Protocol) servers configured and connected during Week 1 of the AI Agent Developer Workshop. These servers extend Claude Desktop's capabilities by giving it access to external tools and APIs.

---

## 1. Rolldice

| Field | Details |
|---|---|
| **Purpose** | Demo MCP server that simulates rolling dice. Used to verify MCP server connectivity and understand the basic request/response flow of the MCP protocol. |
| **Package** | `@modelcontextprotocol/server-rolldice` |
| **Command** | `npx -y @modelcontextprotocol/server-rolldice` |
| **Transport** | stdio |
| **Use Case** | Learning/verification — confirms Claude Desktop can communicate with an MCP server and invoke tools |

---

## 2. Bootcamp AI Agent

| Field | Details |
|---|---|
| **Purpose** | Workshop-provided MCP server that connects Claude Desktop to the AusBiz Consulting Bootcamp ecosystem. Enables AI-powered interactions with bootcamp content and resources. |
| **Package** | `@ausbizconsulting/bootcamp-ai-agent-mcp` |
| **Command** | `npx -y @ausbizconsulting/bootcamp-ai-agent-mcp` |
| **Transport** | stdio |
| **Use Case** | Accessing bootcamp materials, exercises, and AI agent workflows through Claude Desktop |

---

## 3. Calendar Booking

| Field | Details |
|---|---|
| **Purpose** | MCP server that enables Claude Desktop to interact with calendar and booking systems. Demonstrates real-world MCP integration for scheduling tasks. |
| **Package** | `@ausbizconsulting/calendar-booking-mcp` |
| **Command** | `npx -y @ausbizconsulting/calendar-booking-mcp` |
| **Transport** | stdio |
| **Use Case** | Creating, reading, and managing calendar bookings through natural language via Claude Desktop |

---

## 4. GitHub

| Field | Details |
|---|---|
| **Purpose** | Official MCP server that gives Claude Desktop full access to GitHub repositories, issues, pull requests, and code. Enables AI-assisted repository management. |
| **Package** | `@modelcontextprotocol/server-github` |
| **Command** | `npx -y @modelcontextprotocol/server-github` |
| **Transport** | stdio |
| **Authentication** | GitHub Personal Access Token (PAT) via `GITHUB_PERSONAL_ACCESS_TOKEN` env variable |
| **Use Case** | Managing repos, reading code, creating issues, and interacting with GitHub via Claude Desktop |

---

## MCP Protocol Architecture Summary

MCP (Model Context Protocol) is an open standard that allows LLMs like Claude to securely communicate with external tools and data sources. Each server:

1. Runs as a local process (stdio transport) or remote service (HTTP/SSE transport)
2. Exposes a set of **tools** that Claude can call
3. Receives structured requests from the LLM host (Claude Desktop)
4. Returns structured responses that the LLM can reason about

This architecture enables Claude to go beyond text generation and take real actions in the world — reading files, booking calendars, querying databases, and managing code repositories.
