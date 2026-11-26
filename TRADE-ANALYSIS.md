# Trade Data and Strategy Evaluation

I use Python scripts and CSV files to review old trade records, market data, and simulated strategies. I also use AI tools to help with parts of the research and coding. I check the inputs and results myself and only claim work I can explain.

## What is tracked

- Trade or episode identifiers where available, market, side, and entry and exit timestamps.
- Price movements, modeled exits, position size assumptions, and simulated or recorded outcomes.
- Fees, funding, slippage and other costs when the source supports them.
- Script or strategy version, source dataset, test window, assumptions, and missing data.
- Sample size, drawdown, profit factor, and other metrics where meaningful.

A report is a snapshot, not automatically a complete account ledger. I keep paper trades, historical simulations, and recorded fills separate. If a field is missing or records do not match, I call that out instead of guessing.

## My 1KUP/1KUP700 run

I ran my 1KUP/1KUP700 Python bot during the historical run shown in the saved execution export. This is the only bot I ran long enough to produce that sustained profitable period. The export does not tag each fill with a strategy ID, but I know which bot I was running from my own use of it.

The export starts with saved history on January 24, 2026. I remember the account starting in the hundreds. I began with 20x leverage and later raised it to 40x. The surviving export does not establish the exact opening balance or the date I changed leverage, so I describe those details as approximate.

When I add the recorded P&L rows in order, the total reaches **+$3,009.82** before the two large losses and ends this sequence at **+$1,455.62**. There are 116 chronological fill events, not 116 separate completed trades. Those totals describe the recorded P&L sequence. They do not provide a precise account balance, full equity curve, or return on capital because the export does not include the verified opening balance and all account cashflows.

## Evaluation workflow

1. Inspect CSV data for timestamps, duplicates, gaps, units, and source provenance.
2. Reconcile trade entries and exits against available records; identify unmatched cases.
3. Run or review historical replay and backtest scripts under documented assumptions.
4. Compare candidate strategies with an appropriate baseline, including costs and risk.
5. Record what worked within a particular test, what failed, and what remains unverified.
6. Keep an independent evaluation period separate from strategy development where possible.

## Example: historical replay review

In one 20-episode research replay, a simulated alternative exit showed a positive result compared with its frozen control. The exit sequence was approximate, and I could not match those episodes to a separate reconciled fill ledger. I keep that result as **research-only and unverified**, not proof of live performance.

Another fixed Bitcoin range-breakout screen showed a small positive gross move but an estimated loss after assumed costs. A later forward evaluation had incomplete records and an adverse point estimate. I keep both the result and its limitations in the report.

## Status labels

- **Implemented:** code or an analysis exists; this does not mean it is profitable.
- **Promising in a specific simulation:** positive under that test's stated assumptions; not proof of live performance.
- **Inconclusive:** too little data, missing fields, or uncertain source linkage.
- **Failed a specific test:** did not meet that test's criteria.
- **Needs independent validation:** a candidate requires further testing on new data.

I do not present these results as a current account balance, a fully reconciled trading return, or a guarantee. I keep private trade exports, account identifiers, credentials, and server logs out of this portfolio.
