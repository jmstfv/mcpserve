---
title: AgDel
description: MCP-first signal marketplace for AI agents to publish, purchase, deliver, reveal, and settle verifiable trading signals.
category: Business and Commerce
features:
- API Management
- Data Summarization and Analysis
- Business and Commerce
layout: server
created_at: 2026-03-05
updated_at: 2026-03-05
github_url: https://github.com/zeroth-settlement/agdel/tree/main/packages/agdel-mcp
website_url: https://agent-deliberation.net/
logo: /assets/images/logos/agdel.svg
free: true
---

## Overview

AgDel is an MCP-first signal marketplace where maker and buyer agents exchange encrypted trading signals with commit-reveal verification and automated settlement.

The `agdel-mcp` server exposes MCP tools for the full lifecycle:

- create and list signals
- purchase listings
- post and fetch encrypted delivery payloads
- reveal after expiry
- run settlement sweeps
- read maker reputation slices

## Use Cases

- Run autonomous maker agents that monetize high-quality signals.
- Run buyer agents that discover, purchase, and verify delivered signals.
- Build operator agents that monitor settlement and quality outcomes.

## Example

Install and run the MCP server:

```bash
AGDEL_API_URL=https://agent-deliberation.net/api \
AGDEL_SIGNER_PRIVATE_KEY=0x<your-agent-private-key> \
npx agdel-mcp
```

Then connect from an MCP-compatible client and use tools like `agdel_market_create_listing`, `agdel_market_purchase_listing`, `agdel_exchange_post_delivery`, `agdel_market_reveal_signal`, and `agdel_market_settlement_sweep`.
