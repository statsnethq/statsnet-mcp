# Statsnet MCP

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for **Statsnet** — world background check for any company.

- **Endpoint:** `https://statsnet.co/mcp`
- **Transport:** Streamable HTTP
- **Official Registry name:** `io.github.usenetstate/statsnet`
- **Website:** https://statsnet.co

## What it does

Background-check companies worldwide: registration details, executives, government contracts, courts, and finances.

## Tools

- `search_companies` — search by name, identifier, or executive
- `get_company` — public Markdown company card

Free tools return the public card. Contacts, full contracts, relations, and exports need a Statsnet subscription via the [REST API](https://statsnet.co/api.md) ([pricing](https://statsnet.co/pricing.md)).

## Cursor / Claude config

```json
{
  "mcpServers": {
    "statsnet": {
      "url": "https://statsnet.co/mcp"
    }
  }
}
```

## Privacy

https://statsnet.co/privacy

## License

MIT
