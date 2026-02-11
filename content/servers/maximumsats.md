---
title: MaximumSats
description: Lightning-paid (L402) APIs + Nostr Web-of-Trust scoring, exposed as an MCP server.
category: Developer Tools
features:
- API Management
- Security Audit
- Data Summarization and Analysis
layout: server
created_at: 2026-02-11
updated_at: 2026-02-11
github_url: https://github.com/joelklabo/satsmax
website_url: https://maximumsats.com/
license: MIT
free: true
---

## Overview

MaximumSats exposes a remote MCP server at `https://maximumsats.com/mcp` with tools for Bitcoin/Lightning and Nostr Web-of-Trust (WoT) scoring.
Paid calls use L402 (HTTP 402 -> invoice -> pay -> retry) with a small free tier.

## Use Cases

- Query Nostr WoT scores and network health metrics (sybil/anomaly signals, trust circles, etc.).
- Run paid text generation (DVM) and image generation endpoints from the same toolset.
- Test and integrate L402 pay-per-request flows in an agent or client.

## Example

If your MCP client supports HTTP transports, point it at:

    https://maximumsats.com/mcp

When the free tier is exhausted, the server responds with `HTTP 402` and an L402 invoice. Pay the invoice and retry the request with the provided payment hash (commonly `Authorization: L402 <payment_hash>` or `X-Payment-Hash: <payment_hash>`).

