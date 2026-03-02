---
title: OpenClaw MCP Ecosystem
description: 9 remote MCP servers on Cloudflare Workers edge. Streamable-HTTP transport, zero install. JSON toolkit, regex engine, color palette, timestamp converter, prompt enhancer, AI market intel, fortune, content publisher, AI comparison. 25+ tools.
category: Development and Programming
features:
- API Management
- Cloud Services
layout: server
created_at: 2026-03-03
updated_at: 2026-03-03
featured: false
github_url: https://github.com/yedanyagamiai-cmd/openclaw-mcp-servers
website_url: https://product-store.yagami8095.workers.dev
license: MIT
free: true
---

## Overview

OpenClaw MCP Ecosystem provides 9 production-ready MCP servers running on Cloudflare Workers edge network. All servers use streamable-HTTP transport, requiring zero local installation. The ecosystem covers developer utilities including JSON manipulation, regex testing, color palette generation, timestamp conversion, prompt engineering, AI model comparison, fortune/motivation, content publishing, and AI market intelligence.

## Use Cases

- **JSON Toolkit:** Parse, format, validate, diff, flatten, and query JSON with JSONPath.
- **Regex Engine:** Test, explain, and generate regular expressions with match highlighting.
- **Color Palette:** Generate harmonious color palettes, convert between formats (HEX, RGB, HSL), check contrast.
- **Timestamp Converter:** Convert between Unix timestamps, ISO 8601, and human-readable formats.
- **Prompt Enhancer:** Improve AI prompts using CO-STAR, RISEN, chain-of-thought frameworks.
- **AgentForge Compare:** Compare AI models side-by-side on the same prompt. 50+ models.
- **Fortune:** Get programming wisdom, developer humor, and motivational quotes.
- **MoltBook Publisher:** Publish posts and comments to the MoltBook social platform.
- **AI Market Intel:** Real-time AI industry intelligence on funding, acquisitions, model releases.

## Example

All servers are remote and require no installation. Connect via streamable-HTTP:

    {
      "mcpServers": {
        "json-toolkit": {
          "url": "https://json-toolkit-mcp.yagami8095.workers.dev/mcp"
        }
      }
    }

Each server follows the pattern: https://{server-name}.yagami8095.workers.dev/mcp

For the full list of servers and tools, see the [GitHub repository](https://github.com/yedanyagamiai-cmd/openclaw-mcp-servers).
