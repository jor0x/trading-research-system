# Anonymized historical trading-system case study

## Project context

I built and ran the 1KUP/1KUP700 Python bot. I matched this saved execution export to my run using my own records and memory; the export itself has no strategy-ID field. Provider, account, order, price, size, and raw export details are omitted.

## What the saved records show

In the recorded sequence from February 9 to 10, cumulative `closedPnl` from the export's first row reached **+$3,009.82**, then fell to **+$1,455.62** after two large losing closes. I calculated the cumulative recorded P&L by adding the saved P&L rows in order. The calculation begins with the first row in the export. It is not an account balance, equity curve, or return on capital.

| Event | Date (timezone not recorded) | Recorded P&L row | Cumulative recorded P&L |
|---|---|---:|---:|
| Profitable close before drawdown | 2026-02-09 | +$192.47 | +$3,009.82 |
| Large losing close 1 | 2026-02-09 | −$725.58 | +$2,252.58 |
| Large losing close 2 | 2026-02-10 | −$773.83 | +$1,455.62 |

The cumulative values include recorded entry-fee rows between events. The CSV has **116 chronological fill events**, not 116 separate trades, from the start of saved history through the second large loss. I remember starting with a balance in the hundreds, using 20x leverage, and later raising it to 40x. The export does not establish the exact opening balance or when I changed leverage, and it is missing deposits, withdrawals, complete funding, and full account equity.

## Quant lesson

The two losing closes and intervening entry fees gave back about **$1,554** of the recorded cumulative P&L. To calculate actual account equity and return on capital, I would need the verified opening balance, cashflows, complete fees and funding, and a full event-time account history. The fill sequence still shows how quickly large losses reduced the bot's recorded gains.

I use this run to study how a strong stretch can be cut down quickly by a few large losses. The export supports the recorded P&L sequence, but not a full account return or proof that the strategy's edge would persist.

## Security and privacy handling

- Keep the raw export private; publish only the minimum derived fields needed to explain the analysis.
- Remove provider, account, wallet, order, exact price, and position-size identifiers.
- Do not publish API credentials, signed requests, browser data, or server configuration.
- Keep the calculation and its limitations visible so the figures are not mistaken for account balance.

The accompanying [redacted event CSV](HISTORICAL-RUN-CASE-STUDY-EVENTS.csv) preserves the anonymized fill-event sequence. Since the raw export is not included, an outside reader cannot independently reproduce the figures from this repository alone.
