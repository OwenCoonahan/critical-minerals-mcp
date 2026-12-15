# Critical Minerals MCP server

[![Critical Minerals MCP connector](https://glama.ai/mcp/connectors/io.github.OwenCoonahan/critical-minerals/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.OwenCoonahan/critical-minerals)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server for critical-minerals export controls, events and supply data, run by [Critical Minerals](https://mineralsterminal.com).

- **Endpoint:** `https://mineralsterminal.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none for the free tools
- **Registry:** [`io.github.OwenCoonahan/critical-minerals`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.OwenCoonahan/critical-minerals) in the official MCP Registry
- **Docs:** https://mineralsterminal.com/docs

This repository holds documentation only. The server is hosted; there is nothing to install.

## Tools

All tools are read-only. Every record carries its source URLs.

| Tool | Access | What it does |
|---|---|---|
| `search_restrictions` | Free | Lists export controls and other trade restrictions on minerals, filtered by mineral, country, measure type or status. |
| `get_restriction` | Free | Returns one export control or trade restriction by its id, with its source URLs. |
| `list_minerals` | Free | Lists the minerals records are tagged with, their ids and page URLs, and how many records of each kind are served. |
| `get_mineral_supply` | Free | Returns published mine production and refining share tables by country for one mineral, with source URLs. |
| `list_events` | Free | Lists dated policy, trade, legal, disruption and market events for minerals, filtered by mineral, event type or date range. |
| `get_source` | Free | Returns the title and publisher of one source, looked up by its exact URL as cited in a record. |
| `get_restriction_history` | Pro (coming soon) | Lists every dated step (announced, published, effective, expiry) of matching export restrictions, oldest first. |
| `export_restrictions` | Pro (coming soon) | Returns every export restriction cleared for bulk export with all of its public fields. |

Only records cleared for API use are served, so some results can be empty. As of December 2026 the served records are export restrictions; supply tables and events are not yet cleared, so `get_mineral_supply` and `list_events` return empty results for now. The two Pro tools will need sign-in with a Pro account.

## Connect

### Claude (web and desktop)

Settings → Connectors → Add custom connector, then paste:

```
https://mineralsterminal.com/mcp
```

No sign-in is needed. On Team and Enterprise plans an owner adds the connector first in Organization settings → Connectors.

### Claude Code

```sh
claude mcp add --transport http critical-minerals https://mineralsterminal.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "critical-minerals": {
      "url": "https://mineralsterminal.com/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "critical-minerals": {
      "type": "http",
      "url": "https://mineralsterminal.com/mcp"
    }
  }
}
```

### Other clients

Any client that supports remote MCP servers over Streamable HTTP can use the endpoint URL directly.

## Example questions

- Which export controls on graphite are in force, and what are their primary sources?
- What restrictions has China placed on rare earths?
- List the minerals this server covers and how many records each has.
- What export restrictions apply to nickel, and when did they take effect?
- Show the full record for one restriction and the publisher of each source it cites.

## Data sources and licences

- **Export controls and restrictions:** summarised from official legal texts, each record linking to its primary source: China's Ministry of Commerce (MOFCOM), the US Bureau of Industry and Security and the Federal Register, EU law on EUR-Lex, and India's Directorate General of Foreign Trade (DGFT). The legal texts remain with their publishers.
- **Mine production and refining:** U.S. Geological Survey, *Mineral Commodity Summaries 2026* (public domain).

Licence terms for the data served by the API are still pending; see https://mineralsterminal.com/docs. The text of this README is licensed under [CC BY 4.0](LICENSE).

Analytics only. Not investment advice.

## Links

- Website: https://mineralsterminal.com
- API and MCP docs: https://mineralsterminal.com/docs
- OpenAPI: https://mineralsterminal.com/openapi.json
- MCP Registry entry: https://registry.modelcontextprotocol.io/v0/servers?search=io.github.OwenCoonahan/critical-minerals
- Glama listing: https://glama.ai/mcp/connectors/io.github.OwenCoonahan/critical-minerals ([browse the tools, check the quality score, or try the server in the MCP Inspector](https://glama.ai/mcp/inspector))
- [`server.json`](server.json): a copy of the registry entry
