# U.S. platform API research

Updated November 25, 2026. These are possible future integrations, not connected adapters. Platform availability varies by state, product, account, and time. Confirm the provider's current terms and eligibility before opening an account or connecting an API. This list is not a statement that every product is legal or available to every U.S. resident.

| Platform | API and potential use | Current project status and considerations |
|---|---|---|
| Coinbase Advanced Trade | [Advanced Trade API documentation](https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/overview) for crypto market data and trading. | Future research; no adapter verified. Product and account eligibility vary. Derivatives have separate conditions. |
| Kraken | [Kraken API documentation](https://docs.kraken.com/api/) for market data and orders. | Future research; no adapter verified. [Kraken says it does not currently offer services to New York and Maine residents](https://support.kraken.com/articles/where-is-kraken-licensed-or-regulated). |
| Gemini | [Gemini API documentation](https://docs.gemini.com/) for market and trading services. | Future research; no adapter verified. [Gemini says it supports all 50 U.S. states](https://support.gemini.com/hc/en-us/articles/204072799-Which-countries-and-U-S-states-does-Gemini-support); specific products and accounts may differ. |
| Binance.US | [Binance.US API documentation](https://docs.binance.us/) for exchange APIs. | Future research; no adapter verified. Check its current [state availability](https://support.binance.us/en/articles/9842889-list-of-supported-states-and-territories) before considering any product. |
| Alpaca | [Trading API](https://docs.alpaca.markets/us/docs/trading-api) for supported stocks and crypto, with a paper environment. | Future research; no adapter verified. Alpaca says paper trading is available to its users. Market, state and product eligibility still need checking. |
| Interactive Brokers | [TWS API documentation](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/) and paper accounts. | Future research; no adapter verified. IBKR says its paper account requires an approved and funded regular account; product permissions and setup vary. [Paper account details](https://www.interactivebrokers.com/support/faq/content/paper-account-60341604). |
| Tradovate | [Tradovate API documentation](https://api.tradovate.com/) for futures trading. | Future research; no adapter verified. Check account, API access, exchange data, and subscription requirements. |
| Polymarket US | [Polymarket US data documentation](https://docs.polymarket.us/data-guide/overview) and separate authenticated trading interfaces. | Archive research or discussion only; no current trading adapter verified. Event contracts and settlement differ from equities and cryptocurrency. Confirm eligibility and product availability. |

## Existing project history

Hyperliquid market research and testnet experiments exist in the historical project records. A web page loading without a warning does not establish that its testnet or API is permitted for a U.S. resident. The terms applicable to a particular interface and testnet require confirmation with the provider. Do not infer U.S. permission from technical access.

The local strategy-neutral harness is not a universal live execution system. Adding a venue means building and testing its own adapter, authentication, market data, order semantics, account reconciliation, risk limits, and recovery behavior. Test and paper environments can behave differently from live markets.
