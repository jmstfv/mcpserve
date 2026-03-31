---
title: Open-Meteo-MCP
description: Weather forecasts, air quality, UV index, historical data, and alerts for AI agents
category: Specialized Services
features:
- Weather and Environmental Data
- Data Summarization and Analysis
- Search and Information Retrieval
layout: server
created_at: 2026-03-31
updated_at: 2026-03-31
github_url: https://github.com/lamcearber-spec/weather-mcp
license: MIT
free: true
---

## Overview

MCP server for weather data powered by Open-Meteo (free, unlimited, no API key): current conditions, 7-day forecasts, air quality (European AQI), historical weather for any date range, multi-city comparison, and automated weather alerts. 5 tools.

## Use Cases

- **Weather Forecasts:** Current conditions and 7-day forecast for any city worldwide.
- **Air Quality:** European AQI, PM2.5, PM10, NO2 with health advisories.
- **Historical Data:** Temperature and precipitation archives for any date range.
- **Weather Alerts:** Automated UV, heat, cold, rain, and wind warnings.

## Example

```bash
claude mcp add open-meteo-mcp -- npx open-meteo-mcp
```
