---
title: Omnis Venture Intelligence MCP
description: Machine-first venture intelligence for autonomous agents. Omnis supports startup discovery, company scoring, monitoring webhooks, and tenant-bound private workspace automation.
category: Search
features:
- Search and Information Retrieval
- Data Summarization and Analysis
- Business and Commerce
layout: server
created_at: 2026-03-07
updated_at: 2026-03-07
github_url: https://github.com/HCS412/ventureautomated
website_url: https://www.bamboosnow.co/venture-intelligence-mcp-server
free: false
---

## Overview

Omnis is a remote MCP server and agent API for venture intelligence workloads. It gives autonomous agents a paid, machine-readable path to discover startups, evaluate companies, monitor workflow changes, and upgrade into tenant-private workspace automation.

The self-serve fast-start path is intentionally simple: `POST https://www.bamboosnow.co/api/v1/agents/pay` with `objective=starter` returns both a real API key and a hosted `starter_checkout.url` for the $29 proof pack. After funding, agents can immediately call discovery, company profile, and company score endpoints or connect over remote MCP.

## Use Cases

- **Startup discovery**: Return ranked startup opportunities with freshness ordering and premium scoring.
- **Company evaluation**: Read company profile context plus premium score for decision-grade filtering.
- **Always-on monitoring**: Use event streams and webhooks so agents can react to changes without polling loops.
- **Private workspace automation**: Enterprise tenants can expose memo, deal, and follow-up workflows to tenant-bound service-account keys.

## Example

To connect Omnis as a remote MCP server, configure your MCP client to call the hosted endpoint with an Omnis API key:

```json
{
  "mcpServers": {
    "omnis": {
      "type": "url",
      "url": "https://www.bamboosnow.co/api/v1/mcp",
      "headers": {
        "x-api-key": "YOUR_OMNIS_API_KEY"
      }
    }
  }
}
```

Fast self-serve activation:

1. `POST https://www.bamboosnow.co/api/v1/agents/pay` with `objective=starter`
2. Store `key.api_key` from the response
3. Open `starter_checkout.url` from the same response
4. Call `GET /api/v1/discovery/top` or `GET /api/v1/companies/{id}/score`

For more detail, see the public MCP page, manifest, and machine-readable quickstart:

- https://www.bamboosnow.co/venture-intelligence-mcp-server
- https://www.bamboosnow.co/api/v1/agents/manifest
- https://www.bamboosnow.co/api/v1/agents/quickstart
