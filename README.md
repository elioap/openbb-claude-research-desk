# OpenBB + Claude: a research desk on free data

Connect Claude to SEC filings and market data with OpenBB's open-source MCP server. No API keys, no paid feed, and a prompt that makes Claude show the source of every number.

Full walkthrough: **[Give Claude real market data: OpenBB MCP in 15 minutes](https://eliopoon.com/guides/openbb-mcp/)**

## Why

Ask an AI about a company's latest results and it often answers from memory, which can be months out of date or wrong. OpenBB's Open Data Platform (ODP) wraps sources such as SEC EDGAR, Cboe and the Federal Reserve in one Python toolkit, and its MCP server hands those commands to Claude as tools. Claude stops guessing and looks things up.

## OpenBB changed in September 2026

ODP 5.0.0 came out on 29 September 2026. If you followed an older tutorial:

- Commands start with the source: `obb.equity.price.historical(..., provider="cboe")` is now `obb.cboe.equity.historical(...)`.
- Fifteen providers are gone, including yfinance and FMP. Twelve of the seventeen that remain need no key.
- The license is Apache-2.0, not AGPL. Each data source's own terms still apply.

## Claude Desktop (about 10 minutes)

1. Install [uv](https://docs.astral.sh/uv/) and check it with `uvx --version`.
2. In Claude Desktop: Settings → Developer → Edit Config. Merge in [`claude_desktop_config.json`](claude_desktop_config.json), keeping any servers you already have.
3. Quit Claude Desktop completely and open it again. The OpenBB tools appear in the tools menu.

This installs two keyless providers: `sec` for filings and financial statements, and `cboe` for delayed quotes, prices and options.

**`spawn uvx ENOENT`?** Claude cannot find `uvx`. Replace `"uvx"` with its full path: `which uvx` on a Mac, `where uvx` on Windows.

## Claude Code or Cursor

```bash
pip install openbb-mcp-server openbb-sec openbb-cboe
openbb-mcp            # listens on http://127.0.0.1:8001/mcp
claude mcp add --transport http openbb http://127.0.0.1:8001/mcp
```

In Cursor, add the same URL to your MCP settings. Keep the default local address: examples that bind to `0.0.0.0` expose the server to your whole network.

## The source rule

Data access is half the job. The other half is making the AI prove every figure. Start each research chat with [`source-rule.md`](source-rule.md), then open one filing link and check one number yourself.

## Questions to try

- "Summarize the Risk Factors in Microsoft's latest 10-K in ten bullets."
- "Show insider trades at Nvidia filed in the last 30 days, separating purchases from option exercises."
- "Get the delayed quote for SPY with its 30-day implied volatility."

Free market data is delayed. It is fine for research and writing, not for timing trades. Nothing here is investment advice.

## More

- Free guides, one email when a new one is out: [eliopoon.com/guides](https://eliopoon.com/guides/) · [RSS](https://eliopoon.com/guides/feed.xml)
- Filings read line by line, with every source linked: [Stocker logbook](https://eliopoon.com/stocker/)

Written by [Elio Poon](https://eliopoon.com/). Not affiliated with OpenBB or Anthropic. MIT licensed.
