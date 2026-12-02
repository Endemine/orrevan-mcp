# Orrevan MCP Server

Public, read-only [MCP](https://modelcontextprotocol.io) server for [Orrevan](https://orrevan.com/?utm_source=github_mcp), an uncensored AI platform with an OpenAI-compatible API.

- **Endpoint:** `https://orrevan.com/api/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none
- **Server card:** [`/.well-known/mcp/server-card.json`](https://orrevan.com/.well-known/mcp/server-card.json)

This repository only documents the hosted server. The server itself runs on orrevan.com.

## Tools

| Tool | What it does |
|---|---|
| `list_models` | Orrevan's chat models with id, name, image input, reasoning levels, availability and price in USD per 1M tokens. Optional `vision` filter. |
| `get_site_info` | Short summary of Orrevan, the operating company and contact info, and links to key pages (`en` or `de`). |
| `get_llms_txt` | Returns [orrevan.com/llms.txt](https://orrevan.com/llms.txt), a Markdown overview for AI agents. |

All tools are read-only and need no login.

## Connect

**Claude Desktop / Cursor / any MCP client with remote support**

```json
{
  "mcpServers": {
    "orrevan": {
      "url": "https://orrevan.com/api/mcp"
    }
  }
}
```

**Clients that only support stdio** (via [mcp-remote](https://www.npmjs.com/package/mcp-remote)):

```json
{
  "mcpServers": {
    "orrevan": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://orrevan.com/api/mcp"]
    }
  }
}
```

**Quick test**

```bash
curl -s -X POST https://orrevan.com/api/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_models","arguments":{}}}'
```

## Using the models

For actual model calls use the OpenAI-compatible API at `https://orrevan.com/api/v1` with a key from [orrevan.com/developers](https://orrevan.com/developers?utm_source=github_mcp). Pay per token from 2 USD, no subscription, no training on user data.

## License

MIT
