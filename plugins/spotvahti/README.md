# SpotVahti plugin

Compare Finnish electricity contracts inside Claude. The plugin connects to the public SpotVahti MCP server
(`https://spotvahti.fi/mcp`, read-only, no sign-in) and adds a skill that walks through choosing a contract:
yearly consumption or home type, optional postal code for local suppliers, the cheapest spot, fixed and hybrid
contracts by estimated yearly cost, supplier terms, realized spot price statistics and grid transmission fees.

Install in Claude Code:

    /plugin marketplace add synthentica/spotvahti-ai
    /plugin install spotvahti@spotvahti-ai

Ask for example: "Mikä on halvin pörssisähkösopimus omakotitaloon, jossa on maalämpö?" or
"Which fixed-price electricity contract is cheapest for 5 000 kWh a year in Tampere?"

Prices include VAT 25.5 % but exclude transmission and electricity tax. Always confirm the price with the supplier.
Data: SpotVahti and Energiavirasto / Sähkönhinta-palvelu (CC BY 4.0, modified); spot prices Ember (CC BY 4.0).

Privacy: https://spotvahti.fi/en/privacy/ · Docs: https://spotvahti.fi/en/ai/ · Contact: info@spotvahti.fi

## Planning and market data

| Tool | Purpose |
| --- | --- |
| `get_spot_prices` | Current price, published quarters, daily averages and cheapest three hours in Finland |
| `plan_electricity_use` | Lowest-cost uninterrupted run or EV charging before a deadline |
| `get_electricity_forecast` | Hourly price and wind forecasts for up to seven days, with publication status |
| `get_grid_status` | Current generation, net imports, consumption and nuclear outages |
| `get_market_overview` | Supply and demand, nuclear restrictions, spot prices and the wind outlook |
| `estimate_electricity_bill` | Itemized bill, budget, invoiced amount and a load-shifting scenario |
| `compare_current_contract` | Annual savings or extra cost compared with a fixed or spot plan |
| `get_spot_break_even` | Weighted spot threshold including margins and monthly fees |

Published prices come from spot-hinta.fi. Forecasts come from sahkovatkain.fi. Grid observations come from Fingrid (CC BY 4.0) and nuclear outage schedules from ENTSO-E. Forecasts and outage end times may change.
