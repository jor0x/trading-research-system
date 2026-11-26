# How I Review Trade Data and Strategy Tests

I’ve been using Python scripts and CSV files to make sense of old trade records, market data, and simulated strategies. I use AI tools to help with some research and coding, but I check the inputs and results before treating them as evidence. I don’t present a script as independently written unless I can explain what I personally did.

## What I look for

- Trade or episode IDs, market, side, and entry/exit timestamps when those fields exist.
- Price movement, position-size assumptions, and whether the outcome is simulated or recorded.
- Fees, funding, and slippage where the source includes them.
- The script or strategy version, data window, assumptions, and missing fields.
- Sample size, drawdown, and other metrics that fit the evidence.

A report or export isn’t automatically a complete account ledger. I keep paper trades, backtests, and recorded fills separate. If a field is missing or records don’t match, I call that out rather than filling in a guess.

## How I review a dataset

1. I check timestamps, duplicate rows, gaps, units, and where the data came from.
2. I match entries and exits against the records available and mark anything unmatched.
3. I review the replay or backtest assumptions, including fees and other costs.
4. I compare a strategy with a baseline and keep development data separate from later evaluation data when possible.
5. I write down both what the result shows and what it cannot establish.

## What I learned from an older execution export

I reviewed a saved sequence of **116 fill events**. Those are fill records, not 116 separate completed trades. When I added the recorded P&L rows in order, the running total reached **+$3,009.82**, then dropped to **+$1,455.62** after two large losing closes and the entry fees between them.

I started that calculation at zero on the first row because the export does **not** establish a reliable starting account balance. The running total is cumulative recorded P&L, not account equity, balance, or return on capital. The export also doesn’t provide a full equity curve, complete funding history, or a strategy ID for every fill. I remember this period as associated with an earlier bot, but the file itself can’t prove which system produced each event.

I show the run-up and the two losses together. The result is an interesting historical record to investigate, but it is not enough to claim that the strategy was reliably profitable.

## Other tests I’ve reviewed

A 20-episode replay showed a positive modeled result for an alternative exit compared with its frozen control. But the exit sequence was approximate, and I couldn’t match the episodes to a separate reconciled fill ledger. I marked it **research-only and unverified**.

A fixed Bitcoin range-breakout screen showed a small positive gross move but an estimated loss after costs. A later forward evaluation had incomplete records and an adverse point estimate. These are reminders that a promising chart or gross result can look different after costs and better accounting.

## How I describe results

- **Implemented:** I have code or an analysis for it; that doesn’t mean it works well.
- **Promising in one simulation:** the result was positive under that test’s assumptions; it doesn’t prove live performance.
- **Inconclusive:** there isn’t enough data, or important fields or source links are missing.
- **Failed a specific test:** it didn’t meet that test’s criteria.
- **Needs independent validation:** I would need to try it on new data under a fixed protocol.

I don’t use these results as a current account balance, a verified trading return, or a promise of future performance. I keep private exports, account identifiers, credentials, and server logs out of this repository.
