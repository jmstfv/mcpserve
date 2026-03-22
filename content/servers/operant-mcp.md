---
title: Operant MCP
description: Security testing MCP server with 51 tools for penetration testing, network forensics, memory analysis, and vulnerability assessment
category: Security
features:
- Threat Intelligence
- Vulnerability Scanning
- Security Audit
layout: server
created_at: 2025-03-22
updated_at: 2025-03-22
featured: false
github_url: https://github.com/operantlabs/operant-mcp
website_url: https://www.npmjs.com/package/operant-mcp
license: ISC
free: true
---

## Overview

Operant MCP is a comprehensive security testing MCP server that provides 51 tools for penetration testing, network forensics, memory analysis, and vulnerability assessment. It enables AI agents to perform security testing operations through the Model Context Protocol.

## Use Cases

Operant MCP enables AI agents to:

- **SQL Injection Testing:** Test for SQL injection vulnerabilities including WHERE clause bypass, login bypass, UNION-based extraction, blind boolean, blind time-based, and file read attacks.
- **XSS Testing:** Generate and test reflected XSS payloads against target applications.
- **Command Injection:** Test for OS command injection vulnerabilities with both active and blind detection methods.
- **Path Traversal:** Test for directory traversal vulnerabilities to access restricted files.
- **SSRF Testing:** Test for Server-Side Request Forgery including cloud metadata endpoint access.
- **Network Forensics:** Analyze PCAP files for credentials, DNS activity, HTTP objects, port scans, TCP stream following, TLS analysis, and LLMNR/NTLM attacks.
- **Memory Forensics:** Analyze memory dumps using Volatility for both Linux and Windows systems, including rootkit detection.
- **Malicious Document Analysis:** Analyze suspicious documents and extract embedded macros.
- **CloudTrail Forensics:** Analyze AWS CloudTrail logs for security events and anomalies.
- **Authentication Testing:** Test CSRF protections, brute force login, and cookie tampering attacks.
- **Access Control Testing:** Test for IDOR vulnerabilities, role escalation, price manipulation, and coupon abuse.
- **API Security:** Test GraphQL endpoints via introspection and hidden field discovery.
- **Reconnaissance:** Perform DNS enumeration, virtual host discovery, TLS SAN extraction, directory brute forcing, Git secret scanning, and S3 bucket enumeration.

## Installation

Install and run Operant MCP using npx:

    npx operant-mcp

Configure Claude Desktop by adding to `claude_desktop_config.json`:

    {
      "mcpServers": {
        "operant-mcp": {
          "command": "npx",
          "args": ["operant-mcp"]
        }
      }
    }
