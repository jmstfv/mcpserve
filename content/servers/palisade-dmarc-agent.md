---
title: Palisade DMARC Agent
description: AI-powered DMARC, SPF, DKIM, BIMI, MTA-STS, DNS, and email-authentication management for AI agents.
category: Security
features:
- Security Audit
- API Management
layout: server
created_at: 2026-08-15
updated_at: 2026-08-15
github_url: https://github.com/palisadeemail/palisade-mcp
website_url: https://www.palisade.email/mcp
license: MIT
free: true
---

## Overview

Palisade DMARC Agent gives AI agents a secure, programmatic interface for managing email authentication. It connects to Palisade to inspect and manage DMARC, SPF, DKIM, BIMI, MTA-STS, DNS records, domains, remediation tasks, groups, and account information.

## Capabilities

- List, inspect, add, verify, and remove managed domains.
- Retrieve email-authentication DNS records and MTA-STS configuration.
- Enable MTA-STS and work through remediation tasks.
- Review account, groups, subscription, checkout, and billing-portal information.

## Setup

Install the MCP bridge with npm, then provide a Palisade API key through an environment variable:

    PALISADE_API_KEY=YOUR_PALISADE_API_KEY npx -y @palisadeemail/mcp

The hosted Streamable HTTP endpoint is `https://api.palisade.email/mcp`. See the [Palisade developer documentation](https://developer.palisade.email/docs/guide) for connection details.
