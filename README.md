# KDPTop MCP server

[![KDPTop MCP connector](https://glama.ai/mcp/connectors/com.kdptop/kdptop/badges/score.svg)](https://glama.ai/mcp/connectors/com.kdptop/kdptop)


Amazon KDP book market data for AI assistants. Ask Claude, ChatGPT, Cursor or any MCP client which book niches have
room, what sells in a category, how a book's rank and price moved, and what a sales rank means in copies a day.

- **Endpoint:** `https://kdptop.com/api/mcp` (remote, Streamable HTTP; nothing to install)
- **Sign-in:** OAuth 2.1 with dynamic client registration, or an API key as `Authorization: Bearer kdp_...`
- **32 tools, 9 prompts**, all read-only except `follow`
- **Data:** Amazon.com Books and Kindle Store, about 11,000 categories with daily Best Sellers, New Releases and
  Top 100 Free lists, more than 15 million books, authors merged by Amazon Author ID, keyword search volume
- **Free plan:** 10 calls a day, no card. [Get a key](https://kdptop.com/developer?utm_source=github&utm_medium=readme&utm_campaign=kdptop-mcp)

Sales, revenue and royalty figures are estimates from Amazon sales rank, not reported earnings.

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector, URL `https://kdptop.com/api/mcp`. Click Connect and approve with your
KDPTop account. No key to copy.

### ChatGPT

Settings → Apps & Connectors → Advanced settings → turn on Developer mode → Create connector. MCP server URL
`https://kdptop.com/api/mcp`, authentication OAuth. The server has the `search` and `fetch` tools ChatGPT needs for
deep research.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "kdptop": {
      "url": "https://kdptop.com/api/mcp",
      "headers": { "Authorization": "Bearer kdp_your_key" }
    }
  }
}
```

Leave `headers` out to sign in with OAuth instead.

### Claude Code

```bash
claude mcp add --transport http kdptop https://kdptop.com/api/mcp --header "Authorization: Bearer kdp_your_key"
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "kdptop": { "type": "http", "url": "https://kdptop.com/api/mcp" }
  }
}
```

### Grok (xAI)

```bash
grok mcp add --transport http kdptop https://kdptop.com/api/mcp --header "Authorization: Bearer kdp_your_key"
```

With the xAI Responses API, pass the server as a remote MCP tool with `server_url` `https://kdptop.com/api/mcp` and
`authorization` `Bearer kdp_your_key`.

### Clients that take a command only

```json
{
  "mcpServers": {
    "kdptop": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://kdptop.com/api/mcp", "--header", "Authorization: Bearer kdp_your_key"]
    }
  }
}
```

A client that takes a URL and nothing else can use `https://kdptop.com/api/mcp?key=kdp_your_key`.

## What to ask

- "Is cozy mystery worth writing in right now? Show the decision card and the top 10."
- "Find coloring book categories where the median book has under 300 reviews."
- "Which new releases broke into a Best Sellers list this month, and who wrote them?"
- "This book is ranked 4,200 in Books at $9.99. How many copies is that a month?"
- "Show B0CRQHRDK1's sales rank for the last 90 days and tell me when it peaked."
- "Compare Freida McFadden and Colleen Hoover: release pace, hit rate, days to Best Sellers."
- "Give me the 7 KDP keyword slots for a large print word search book for seniors."

## Tools

The full list with every tool's description is in [TOOLS.md](TOOLS.md) (written from the server itself).

| Area | Tools |
| --- | --- |
| Categories and lists | `search_categories`, `get_category`, `get_bestseller_list`, `browse_list`, `get_extended_ranks`, `get_category_profile` |
| Should I write here | `get_decision_card`, `list_directions`, `find_opportunities`, `find_segments`, `find_niches`, `get_niche` |
| Books | `search_books`, `get_book`, `get_book_history`, `estimate_sales` |
| What is moving | `get_breakouts`, `get_movers` |
| Authors | `find_authors`, `get_author`, `get_author_timeline`, `compare_authors` |
| Keywords | `find_keywords`, `get_keyword` |
| KDP listing | `resolve_kdp_category`, `recommend_categories` |
| Your account | `get_feed`, `follow`, `get_usage`, `get_stats` |
| Deep research | `search`, `fetch` |

Prompts: `analyze_author`, `evaluate_direction`, `breakout_authors`, `place_book`, `weekly_brief`, `analyze_book`,
`compare_two_authors`, `keyword_research`, `rising_niches`.

## Limits and plans

Every tool call counts as one API call against the account's daily allowance.

| Plan | Calls a day | History | Price |
| --- | --- | --- | --- |
| Free | 10 | 3 days | $0 |
| Creator | 50 | 90 days | $7.99 a month |
| Pro | 3,000 | 365 days | $19 a month |
| Team | 30,000 | 730 days | $49 a month |

Current prices: [kdptop.com/pricing](https://kdptop.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=kdptop-mcp).

## REST API and other ways in

- REST API with the same data: [docs](https://kdptop.com/docs/api?utm_source=github&utm_medium=readme&utm_campaign=kdptop-mcp),
  [OpenAPI 3.1](https://kdptop.com/api/v1/openapi.json)
- JavaScript and Python clients and a command line tool: [KDPTOP/kdptop-api](https://github.com/KDPTOP/kdptop-api)
- Agent Skills for niche research and competitor analysis: [KDPTOP/kdptop-skills](https://github.com/KDPTOP/kdptop-skills)
- Free widgets for your own site: [kdptop.com/widgets](https://kdptop.com/widgets?utm_source=github&utm_medium=readme&utm_campaign=kdptop-mcp)

## About this repository

The server runs at kdptop.com; this repository holds its public description (`server.json` for the
[MCP Registry](https://registry.modelcontextprotocol.io), the tool list and setup notes). Questions and problems:
open an issue here or write to support@kdptop.com.

[Privacy](https://kdptop.com/privacy) · [Terms](https://kdptop.com/terms). KDPTop is not affiliated with Amazon.
Amazon and Kindle are trademarks of Amazon.com, Inc.
