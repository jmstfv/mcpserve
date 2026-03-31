---
title: FX-MCP
description: Real-time FX rates, crypto quotes, DeFi yields, and market data for AI agents
category: Specialized Services
features:
- Business and Commerce
- Data Summarization and Analysis
- API Management
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/fx-mcp
license: MIT
free: true
---

## Overview

MCP server providing real-time financial data for AI agents: FX rates across 166 currencies, crypto swap quotes, DeFi stablecoin yields, and market overview. 8 tools, 6 free data sources (ECB, Wise, CoinGecko, DeFi Llama, Open Exchange Rates, Alternative.me). No API keys needed.

## Use Cases

- **Currency Conversion:** Convert between 166 fiat currencies using live rates.
- **Cross-Border Payment Comparison:** Compare Wise vs bank vs crypto routes for sending money internationally.
- **Crypto Quotes:** Get swap estimates for token pairs (USDC, SOL, ETH, BTC).
- **DeFi Yields:** Find top stablecoin yields across DeFi protocols.
- **Market Overview:** Get ECB interest rate, crypto fear/greed index, ETH gas prices, and key FX rates in one call.

## Example

```bash
claude mcp add fx-mcp -- npx fx-mcp
```
