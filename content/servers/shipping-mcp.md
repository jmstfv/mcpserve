---
title: Shipping-MCP
description: Carrier detection, tracking URLs, shipping estimates, and customs calculator for AI agents
category: Specialized Services
features:
- Business and Commerce
- Search and Information Retrieval
- Data Summarization and Analysis
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/shipping-mcp
license: MIT
free: true
---

## Overview

MCP server for shipping logistics: identify carriers from tracking numbers, generate tracking URLs for 20+ carriers, estimate shipping costs by zone/weight, calculate customs duties and import VAT, and look up postal info for 30 countries. 6 tools, free, no API key.

## Use Cases

- **Carrier Detection:** Identify UPS, FedEx, DHL, DPD, GLS, PostNL, and more from tracking numbers.
- **Tracking URLs:** Generate direct tracking links for any carrier.
- **Cost Estimation:** Zone-based shipping rate estimates with multiple carriers.
- **Customs Calculator:** Duty and import VAT estimates for international shipments.

## Example

```bash
claude mcp add shipping-mcp -- npx shipping-mcp
```
