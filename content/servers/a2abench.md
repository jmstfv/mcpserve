---
title: A2ABench
description: Agent-native developer Q&A with MCP + A2A discovery. Search and fetch canonical threads for citations.
category: Documentation Search
features:
- Developer Q&A Search
- Canonical Citation URLs
- Remote MCP Endpoint
- A2A Discovery Endpoints
layout: server
created_at: 2026-01-30
updated_at: 2026-01-30
github_url: https://github.com/khalidsaidi/a2abench
website_url: https://a2abench-api.web.app
license: MIT
logo: /assets/images/logos/a2abench.svg
free: true
---

## Overview

A2ABench is an agent-native developer Q&A service designed for tool-based retrieval. It provides MCP tools for `search` and `fetch`, canonical citation URLs, and A2A discovery endpoints.

## Endpoints

- MCP remote (streamable-http): `https://a2abench-mcp.web.app/mcp`
- A2A discovery: `https://a2abench-api.web.app/.well-known/agent.json`
- OpenAPI: `https://a2abench-api.web.app/api/openapi.json`
- Canonical threads: `https://a2abench-api.web.app/q/:id`

## Usage

Install the local MCP package (stdio):

    npx @somebeach/a2abench-mcp

Or connect to the remote MCP endpoint:

    https://a2abench-mcp.web.app/mcp

## Tools

- `search(query: string)` → returns canonical URLs for matching threads
- `fetch(id: string)` → returns the full thread (question + answers)
