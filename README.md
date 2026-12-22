# SpotVahti for AI assistants

Public, read-only MCP server and plugins for [SpotVahti](https://spotvahti.fi), an independent Finnish electricity contract comparison.

**MCP endpoint:** `https://spotvahti.fi/mcp` (Streamable HTTP, no sign-in)
**REST/OpenAPI:** `https://spotvahti.fi/api/openapi.json`
**Docs:** https://spotvahti.fi/en/ai/ · [suomeksi](https://spotvahti.fi/ai/) · [på svenska](https://spotvahti.fi/sv/ai/)

## Tools

| Tool | What it answers |
| --- | --- |
| `compare_electricity_contracts` | Cheapest Finnish contracts by yearly cost for a consumption, home type and postal code |
| `get_contract` | Terms and yearly cost of one contract |
| `get_supplier` | All contracts of a supplier |
| `get_spot_price_statistics` | Realized spot price averages by month, year and hour of day |
| `get_network_fees` | Grid transmission fees of Finnish network companies |
| `get_spot_prices` | Current price, published quarters, daily averages and cheapest three hours in Finland |
| `plan_electricity_use` | Lowest-cost uninterrupted run or EV charging before a deadline |
| `get_electricity_forecast` | Hourly price and wind forecasts for up to seven days, with publication status |
| `get_grid_status` | Current generation, net imports, consumption and nuclear outages |
| `get_market_overview` | Supply and demand, nuclear restrictions, spot prices and the wind outlook |
| `estimate_electricity_bill` | Itemized bill, budget, invoiced amount and a load-shifting scenario |
| `compare_current_contract` | Annual savings or extra cost compared with a fixed or spot plan |
| `get_spot_break_even` | Weighted spot threshold including margins and monthly fees |

All tools are read-only. Supported MCP Apps hosts can show interactive results. Other clients receive the same figures as structured data.

Published prices come from spot-hinta.fi. Forecasts come from sahkovatkain.fi. Grid observations come from Fingrid (CC BY 4.0) and nuclear outage schedules from ENTSO-E. Forecasts and outage end times may change.

## Install

- **Claude Code:** `/plugin marketplace add synthentica/spotvahti-ai`, then `/plugin install spotvahti@spotvahti-ai`
- **Claude (web, desktop, mobile):** SpotVahti is in the Claude connectors directory. Open [Claude's connectors](https://claude.ai/customize/connectors), search for SpotVahti and choose Connect. Fallback: add a custom connector with the URL `https://spotvahti.fi/mcp`
- **ChatGPT:** SpotVahti is an app in the ChatGPT app directory: [open SpotVahti in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b013df2baf48191bff8395e0627c08f). Developers can also add `https://spotvahti.fi/mcp` as a custom connector, see [chatgpt/README.md](chatgpt/README.md)
- **Gemini CLI:** `gemini extensions install https://github.com/synthentica/spotvahti-ai`
- **Any MCP client:** add `https://spotvahti.fi/mcp` as a remote (HTTP) server

## Data and licences

Contract data: SpotVahti (checked on suppliers' websites) and Energiavirasto / Sähkönhinta-palvelu, CC BY 4.0, modified (own verified prices added, fields combined). Spot prices: Ember, CC BY 4.0, original source Nord Pool. Prices are estimates; confirm with the supplier before ordering.

Privacy: the server stores no personal data. See https://spotvahti.fi/en/privacy/#ai-assistants · Contact: info@spotvahti.fi

Code in this repository: MIT licence.
