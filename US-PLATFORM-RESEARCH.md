# Platform integration notes

I want to keep strategy rules separate from the code that talks to a particular market platform. That makes the research easier to adapt, but it does not make a new connection work automatically. Each adapter needs its own market data, orders, fills, fees, account checks, and recovery behavior.

| Market | What an adapter needs to handle | Where my project is |
|---|---|---|
| Digital assets | Price data, order lifecycle, fees, funding, sizing rules, and account reconciliation | Historical research and test-environment experiments; platform details are kept private |
| Equities | Market sessions, order types, corporate actions, paper/live separation, and account reconciliation | Future research; no adapter built here |
| Futures | Contract calendars, rolls, tick values, margin, sessions, and order reconciliation | Future research; no adapter built here |
| Event contracts | Contract definitions, liquidity, settlement, and position accounting | Research idea only |

The shared strategy and risk code is a starting point. A platform connection would still need to be built and checked end to end before I could say it works.
