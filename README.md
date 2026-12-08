# BhuSetu MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/abysdev-bhusetu-mcp-c47sjj?v=0ccdd23646ab97ea72108fb64eae4c77)](https://m8ven.ai/mcp/abysdev-bhusetu-mcp-c47sjj?s=readme)

Read-only Indian land data for AI assistants: find villages, locate the village at a GPS point, get a plot's number, area and simplified boundary, check data coverage by state, convert land-area units, and get a guide to each state's official land-record portal.

No owner or personal record data is provided. All tools are read-only.

- Server (remote, Streamable HTTP): `https://bhusetu.in/api/mcp`
- Sign-in: Google (OAuth 2.1, dynamic client registration)
- Docs, privacy and terms: https://bhusetu.in/mcp/
- Registry name: `in.bhusetu/bhusetu`
- Support: bhusetu.in@gmail.com

## Connect

- **Claude:** Settings -> Connectors -> Add custom connector -> `https://bhusetu.in/api/mcp`
- **Cursor / VS Code:** one-click links on https://bhusetu.in/mcp/
- **Any MCP client:** add the URL above as a remote Streamable HTTP server and sign in with Google.

## Tools

| Tool | What it does |
|---|---|
| `get_coverage` | States with data, units crawled, completeness label |
| `find_place` | Find a village, tehsil or district by name |
| `locate` | Village at a latitude/longitude |
| `get_plot` | Plot number, area, simplified boundary (no owner data) |
| `convert_land_area` | acre, hectare, guntha, marla, kanal, Rajasthan bigha, etc. |
| `land_record_guide` | Official portal and record names for a state |

## Example prompts

- Which states does BhuSetu have land data for, and how complete is Odisha?
- What village and plot is at 12.7927, 74.9755?
- How many square feet is one kanal in Haryana?

This repository only describes the hosted service; the server itself is run by Wizdoor Technologies Private Limited.
