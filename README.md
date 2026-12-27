# Plan4.Money Remote MCP Server

Remote **Model Context Protocol (MCP)** server providing financial & market data, universal OHLCV charts & quant metrics, crypto market breadth, official Brazilian Central Bank (BCB) macro indicators, FX reference rates, and curated financial research directly inside **Cursor**, **Claude Code**, **Antigravity**, and **VS Code**.

- **Endpoint:** `https://mcp.plan4.money/mcp` (JSON-RPC 2.0 over HTTP)
- **Portal & API Key:** https://plan4.money/mcp
- **Pricing:** Plan4 Pro (`$9.90/mo` — 1,000 monthly calls via Stripe)

## Exposed MCP Tools

| Tool | Category | Description |
| :--- | :--- | :--- |
| `get_asset_chart_history` | Charts & Quant | Daily OHLCV history & quant metrics for S&P 500, Ibovespa, Nasdaq, US & B3 stocks (`NVDA`, `AAPL`, `PETR4`, `VALE3`), Gold, Oil, FX, Crypto, and BCB macro series. |
| `get_crypto_market` | Crypto Market | Current BTC, ETH, SOL, BNB, XRP, ADA prices in USD & BRL, 24h change, intraday amplitude, volume, and market breadth. |
| `get_market_quotes` | FX & Macro (BCB) | ECB/BCB reference FX rates (`USD/BRL`, `EUR/BRL`, `GBP/BRL`) plus official Banco Central do Brasil Selic target rate (annual, monthly & daily equivalents). |
| `search_financial_web` | Financial News | Live search restricted to financial markets, macroeconomics, central banks, earnings, and crypto headlines. |
| `fetch_financial_page` | Official & Public Reader | Extracts clean text from official/public institutional sources (`SEC`, `Fed`, `FRED`, `US Treasury`, `BLS`, `BEA`, `ECB`, `BIS`, `IMF`, `BCB`, `CVM`, `IBGE`, `ANBIMA`, `B3`, `DeFiLlama`, `Plan4.Money`). |
| `get_news` & `get_market_rates` | Portal Intelligence | Structured 24h financial news feeds and market rates from Plan4.Money (Global) and Quero.Money (Brazil). |

## Quick Setup (Cursor / Claude Code / Antigravity / VS Code)

1. Subscribe and receive your API key automatically by email at **https://plan4.money/mcp**.
2. Add the following configuration to your MCP settings:

```json
{
  "mcpServers": {
    "plan4money": {
      "url": "https://mcp.plan4.money/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_PLAN4_API_KEY"
      }
    }
  }
}
```

## Disclaimer

All data and tools provided by Plan4.Money Remote MCP are for **educational and informational purposes only** and do not constitute investment, financial, tax, or legal advice. Market quotes may be delayed.

## Support

- Portal: https://plan4.money/mcp
- Terms of Service: https://plan4.money/terms
- Privacy Policy: https://plan4.money/privacy
- Email: dev.quero.money@gmail.com
