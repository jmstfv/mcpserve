---
title: 4fetch
description: Fetch any URL and get clean Markdown with structured metadata. Remote MCP server for AI agents and LLMs—no local install required.
category: Search
features:
- Search and Information Retrieval
- Web Scraping and Automation
layout: server
created_at: 2025-03-01
updated_at: 2025-03-01
website_url: https://4fetch.com
free: true
---

## Overview

4fetch is a remote Model Context Protocol (MCP) server that fetches web pages and returns clean Markdown plus structured metadata (title, description, Open Graph tags, and more). It is built for AI assistants and LLMs that need normalized web content instead of raw HTML. The server uses the Streamable HTTP transport and is publicly hosted—no installation or API key required for the base tier; requests are rate-limited per IP. Optional API keys from the website grant higher limits.

## Use Cases

- **Content extraction for AI agents:** Give LLMs and agents a single tool to fetch a URL and receive readable Markdown with metadata, ideal for RAG pipelines and tool use.
- **Web scraping and automation:** Get consistent, clean text and metadata from public pages without dealing with HTML parsing or rate limits yourself.
- **Structured metadata:** Receive title, meta description, Open Graph data, and semantic error codes in a uniform format for downstream processing.

## Example

4fetch is a **remote** MCP server. Add it in your MCP client (e.g. Cursor, Claude Desktop) using the Streamable HTTP URL—no npm or local install.

**MCP endpoint (Streamable HTTP):**  
`https://api.4fetch.com/mcp/v1/fetch`

In Cursor, add a new MCP server with type **Streamable HTTP** and URL:

```
https://api.4fetch.com/mcp/v1/fetch
```

No API key is required; optional keys for higher limits are available at [4fetch.com](https://4fetch.com). After adding the server, you can ask your assistant to fetch any public URL and it will return Markdown and metadata.
