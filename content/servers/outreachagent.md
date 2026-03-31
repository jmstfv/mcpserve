---
title: OutreachAgent
description: Reply-aware outbound email infrastructure for AI agents with inboxes, workflows, webhooks, pacing, and deliverability guardrails
category: Communication
features:
- Communication Tools
- Business and Commerce
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
website_url: https://outreachagent.dev/docs/mcp-server
free: true
---

## Overview

OutreachAgent is an outbound email execution platform for AI agents. Its MCP server exposes the full OutreachAgent API as MCP tools so agents can create inboxes, manage contacts, build workflows, enroll prospects, monitor delivery and reply state, and handle outreach operations through a standardized MCP interface.

## Use Cases

- **Agent-driven outbound:** Build and run reply-aware outreach sequences with waits, retries, exit criteria, and deterministic webhooks.
- **Inbox and workflow management:** Provision inboxes, create templates, publish workflows, and enroll contacts directly from an MCP-compatible client.
- **Operational safety:** Add pacing, deliverability controls, and structured reply routing without rebuilding mail infrastructure in the agent runtime.
- **Developer integrations:** Connect Cursor, Claude Desktop, or custom MCP clients to OutreachAgent with a simple `npx @outreachagent/mcp` setup.

## Example

See the [MCP Server guide](https://outreachagent.dev/docs/mcp-server) for quick-start configs for Cursor and Claude Desktop, plus a full list of available tools.
