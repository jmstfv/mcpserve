---
title: Site-Audit-MCP
description: PageSpeed, WHOIS, DNS, SSL checks, and site health analysis for AI agents
category: Development and Programming
features:
- UI Testing
- Search and Information Retrieval
- API Management
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/seo-mcp
license: MIT
free: true
---

## Overview

MCP server for website analysis: Google PageSpeed scores, WHOIS domain lookup, DNS records, SSL certificate checks, HTTP security headers, and combined site health reports. 6 tools, free, no API key.

## Use Cases

- **Performance Audit:** Get Lighthouse scores, Core Web Vitals, and improvement suggestions.
- **Domain Research:** WHOIS registration, expiry dates, nameservers.
- **Security Check:** SSL validity, security headers, tech stack detection.
- **Site Health:** Combined pass/fail report across all checks.

## Example

```bash
claude mcp add site-audit-mcp -- npx site-audit-mcp
```
