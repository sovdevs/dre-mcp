# Daily Race Edge MCP server

A remote [Model Context Protocol](https://modelcontextprotocol.io) server for British and Irish horse racing: AI race verdicts, our settled record and our signals.

- **Server URL:** `https://dailyraceedge.com/mcp/api` (Streamable HTTP)
- **Setup instructions:** https://dailyraceedge.com/mcp
- **Access:** every tool needs an API key, given to donors. [Make a donation](https://buy.stripe.com/3cI5kC9yBe1h34Z4QvaEE03) and email devs@cogtrix.eu.

This repository holds documentation only. The server is hosted; there is nothing to install.

## Tools

| Tool | What it returns |
|---|---|
| `get_ai_reads` | AI verdict for each race (BET / SPLIT / NO BET), pick, win probabilities and fair odds |
| `get_race` | One race: runners, signal flags, AI verdict, pace shape, result once run |
| `get_meeting` | Every race on a day or at a course, with verdicts and winners |
| `get_track_record` | Settled record at starting price against backing the favourite, losing runs included |
| `list_signals` | Every signal, how to use it and whether the evidence supports it |
| `get_seal` | An AI verdict as frozen before the off, with a hash you can check |
| `get_sources` | Where the data comes from and what is not republished |
| `get_data_health` | How fresh the data is |

## Claude Code

```bash
claude mcp add --transport http --scope user daily-race-edge https://dailyraceedge.com/mcp/api \
  --header "Authorization: Bearer YOUR_KEY"
```

Racing analysis, not betting advice. Past results are no guarantee. 18+. Please gamble responsibly.

## Licence

The MIT licence covers the documentation in this repository only. It grants no rights to the hosted service, its data or its analysis, and no access without a key.
