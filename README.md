# NPM Registry New AI & MCP Package Monitor — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://registry.npmjs.org/-/v1/search?text=mcp-server&size=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/npm-trending-packages-radar
- **Apify Actor ID:** `furkan_orbeyi/npm-trending-packages-radar`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-npm-trending-packages-radar": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/npm-trending-packages-radar"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "downloads": {
    "monthly": 1865,
    "weekly": 466
  },
  "dependents": "7",
  "updated": "2026-12-08T20:21:18.446Z",
  "searchScore": 1013.70306,
  "package": {
    "name": "mcp-server",
    "keywords": [
      "mcp"
    ],
    "version": "0.0.9",
    "description": "mcp server",
    "sanitized_name": "mcp-server",
    "publisher": {
      "email": "melvincarvalho@gmail.com",
      "username": "melvincarvalho"
    },
    "maintainers": [
      {
        "email": "melvincarvalho@gmail.com",
        "username": "melvincarvalho"
      }
    ],
    "license": "MIT",
    "date": "2025-02-04T09:50:03.915Z",
    "links": {
      "homepage": "https://github.com/sandy-mount/mcp-server#readme",
      "repository": "git+https://github.com/sandy-mount/mcp-server.git",
      "bugs": "https://github.com/sandy-mount/mcp-server/issues",
      "npm": "https://www.npmjs.com/package/mcp-server"
    }
  },
  "score": {
    "final": 1013.70306,
    "detail": {
      "popularity": 1,
      "quality": 1,
      "maintenance": 1
    }
  },
  "flags": {
    "insecure": 0
  },
  "_sourceUrl": "https://registry.npmjs.org/-/v1/search?text=mcp-server&size=25",
  "_extractedAt": "2026-12-13T21:23:35.855Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~npm-trending-packages-radar/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
