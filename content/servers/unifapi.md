---
title: UnifAPI
description: Hosted public-data MCP server for social, search, scrape, news, creator research, and KOL pricing workflows.
category: Search
features:
- Search and Information Retrieval
- Web Scraping and Automation
- Research Tools
layout: server
created_at: 2026-05-31
updated_at: 2026-05-31
github_url: https://github.com/unifapi-agent/unifapi-mcp-server
website_url: https://unifapi.com/
documentation_url: https://docs.unifapi.com/mcp
free: true
---

## Overview

The UnifAPI MCP server is a hosted remote MCP endpoint that gives AI agents live public-data access across social, search, scraping, news, creator research, and KOL pricing workflows. It is published in the official MCP Registry as `com.unifapi/mcp` and exposes a Streamable HTTP endpoint at `https://mcp.unifapi.com`.

## Use Cases

- **Live public-data research**: Search and retrieve current public data for market, brand, and creator research.
- **Social and creator workflows**: Analyze public creator profiles, social signals, and campaign-fit data.
- **News and web intelligence**: Combine search, scraping, and news data in agent workflows.
- **KOL pricing**: Support influencer and creator pricing research using public data.

## Example

Connect an OAuth-capable MCP client to the remote endpoint:

```text
https://mcp.unifapi.com
```

UnifAPI supports OAuth MCP clients by default. See the [UnifAPI MCP documentation](https://docs.unifapi.com/mcp) for setup details.
