---
title: EU-Legal-MCP
description: EU VAT validation, GDPR articles, EUR-Lex regulations, and VAT rates for AI agents
category: Specialized Services
features:
- Business and Commerce
- Research Tools
- Documentation Search
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/eu-legal-mcp
license: MIT
free: true
---

## Overview

MCP server for EU legal and compliance data: validate VAT numbers via official VIES API, look up GDPR articles, search 45 major EU regulations (GDPR, AI Act, MiCA, DSA, DMA, NIS2, DORA, PSD2, etc.), and get VAT rates for all 27 EU member states. 5 tools, free, no API key.

## Use Cases

- **VAT Validation:** Validate EU VAT numbers against the official VIES registry.
- **GDPR Compliance:** Look up specific GDPR articles or search by keyword.
- **Regulation Search:** Find EU regulations by topic with CELEX numbers and EUR-Lex links.
- **VAT Rates:** Get standard and reduced rates for any EU country.

## Example

```bash
claude mcp add eu-legal-mcp -- npx eu-legal-mcp
```
