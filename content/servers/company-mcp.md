---
title: Company-MCP
description: Company lookup, LEI search, SEC filings, and financials for AI agents
category: Specialized Services
features:
- Business and Commerce
- Research Tools
- Data Summarization and Analysis
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/company-mcp
license: MIT
free: true
---

## Overview

MCP server for company data: search the GLEIF global LEI database, look up SEC EDGAR filings, and retrieve XBRL financials. 6 tools, free, no API key needed.

## Use Cases

- **Company Search:** Search 200+ jurisdictions via GLEIF LEI database.
- **SEC Filings:** Search 10-K, 10-Q, 8-K, S-1 filings for US companies.
- **Financial Data:** Revenue, net income, assets, liabilities from XBRL.
- **Due Diligence:** Quick company status checks with red flags.

## Example

```bash
claude mcp add company-mcp -- npx company-mcp
```
