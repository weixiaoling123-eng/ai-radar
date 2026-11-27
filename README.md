# MCPTalk AI Radar

Daily data on 100K+ MCP servers, Claude connectors and agent skills: who's new, which ones actually have users, and which niches are rising or already crowded.

Website: https://www.mcptalk.vip/en/ · 中文: https://www.mcptalk.vip/

This is a **read-only remote MCP server**. Nothing to install.

## Connect

Endpoint (Streamable HTTP):

```
https://www.mcptalk.vip/mcp/trial
```

`trial` works without sign-up (20 calls per IP per day). For more, get your own token at https://www.mcptalk.vip/en/connect.html and use `https://www.mcptalk.vip/mcp/<your-token>`.

Claude Code:

```bash
claude mcp add --transport http ai-radar https://www.mcptalk.vip/mcp/trial
```

Cursor / other clients (`mcp.json`):

```json
{
  "mcpServers": {
    "ai-radar": { "url": "https://www.mcptalk.vip/mcp/trial" }
  }
}
```

Official MCP Registry name: `vip.mcptalk/ai-radar`

## Tools

| Tool | What it does |
|---|---|
| `overview` | How many products and niches are tracked, and how fresh each data source is |
| `list_tracks` | List niches ("tracks"), filter by verdict (rising / crowded / official exists), category or keyword |
| `get_track` | One niche in full: who builds what, usage per product, who is official, daily changes |
| `search_products` | Search MCP servers, skills and connectors by name or description |
| `get_product` | One product across sources: links, usage, niche, breakouts, competitors |
| `growth` | How a tracked MCP product grew: ads, download jumps, launches, revenue estimates |
| `breakouts` | What crossed a line on a given day: new in the Claude directory, npm downloads doubled, GitHub star surges |

## Example questions

- "Is the Postgres MCP niche crowded? Who has real users?"
- "Which MCP niches are rising this month?"
- "Is anyone already building an MCP for Xiaohongshu? Do they have users?"
- "What crossed a breakout line yesterday?"

## Data

Pulled every day at 06:00 (UTC+8) from the official MCP Registry, the Claude connector directory, npm, PyPI, GitHub and other public sources. Duplicates are merged and products are grouped into ~1,200 niches. Every number links back to its source and date. What the numbers can and can't tell you: https://www.mcptalk.vip/en/about.html
