---
title: BGPT
description: Search scientific papers with structured experimental data extracted from full-text studies. Returns 25+ fields per paper including methods, results, sample sizes, limitations, and quality scores.
category: Knowledge and Memory
features:
- Search and Information Retrieval
- Research Tools
layout: server
created_at: 2026-02-19
updated_at: 2026-02-19
github_url: https://github.com/connerlambden/bgpt-mcp
website_url: https://bgpt.pro/mcp
free: true
---

## Overview

BGPT MCP is a hosted MCP server that searches a database of scientific papers built from raw experimental data extracted from full-text studies. Each paper returns 25+ structured fields including methods, results, sample sizes, limitations, and quality scores.

## Use Cases

- **Scientific Literature Search**: Search for papers by topic, method, or outcome with structured experimental data rather than just abstracts.
- **Research Synthesis**: Quickly compare methods, sample sizes, and results across multiple studies.
- **Evidence-Based Analysis**: Access quality scores and limitations for each paper to assess study reliability.

## Example

BGPT MCP is a remote server using SSE transport. Configure your MCP client with the SSE endpoint:

    {
      "mcpServers": {
        "bgpt": {
          "url": "https://bgpt.pro/mcp/sse"
        }
      }
    }

Then ask your AI assistant to search for scientific papers:

```
Search for papers about the effect of vitamin D on immune response.
```

```
Find studies comparing CRISPR and TALENs for gene editing efficiency.
```

50 free searches per network, then $0.01 per result with an API key. Get an API key at [bgpt.pro/mcp](https://bgpt.pro/mcp).
