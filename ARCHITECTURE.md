# Trading Research System

> **Public architecture overview.** This document describes the design and
> current implementation boundaries of a research-first trading system. It is
> not an operating manual, deployment recipe, performance claim, or invitation
> to connect credentials. Verify live service state before relying on it.

## About this project

I’ve been building this as a personal project to learn more about trading
systems, market data, cloud computing, and automation. It grew from strategy
ideas and bot code I had saved from an older computer. I’m organizing that work
so I can test ideas more consistently, understand where the results are weak,
and make it easier to try a different strategy or venue later.

The project brings together historical replays, simulated paper accounts,
read-only market data, and experiments with a test exchange. The aim is to
understand how an idea behaves and where the tools fall short before considering
real-money use. Historical experiments used a crypto-perpetuals environment.
Provider, account, and order identifiers are omitted from this portfolio. The
provider-neutral design is intended to be adaptable to APIs available to U.S.
users, but each connector and end-to-end integration must be implemented and
validated separately. This document does not claim a U.S. provider integration
has been tested. Broader integrations remain future work unless this document
says they are implemented.

This is a learning and research project, not a finished trading product. Paper
fills are simulated, old bot results need careful verification, and the
strategy-neutral harness is still incomplete.

The design is provider-neutral and intended to accommodate separate adapters
for different markets and environments. Each integration needs its own data,
execution, reconciliation, and recovery work. See [U.S. platform API research](US-PLATFORM-RESEARCH.md).

## System at a glance

```mermaid
flowchart LR
    R[Research sources and human ideas] --> H[Hermes / analyst tools<br/>optional, report-only]
    H --> S[Versioned strategy package]
    D[Venue and reference data] --> N[Normalized evidence records]
    N --> B[Historical replay / backtest]
    N --> F[Forward paper simulator]
    N --> S
    S --> C[Decision and trade-plan contract]
    C --> G[Shared risk and account admission]
    G --> B
    G --> F
    G --> T[Testnet adapter]
    T --> X[Testnet venue]
    G -. future, separate release .-> L[Live adapter]
    L -. disabled until approved .-> M[Live venue]
    B --> E[Immutable reports, ledger, and metrics]
    F --> E
    T --> E
    O[Cloud services, watchdogs, stop controls] --> D
    O --> F
    O --> T
```

The dashed live path is a design boundary, not an enabled feature. An LLM or
research agent can help collect and organize evidence, but it must not make the
final risk decision or submit orders.

## Main components

### 1. Research and strategy definition

Ideas can come from papers, exchange documentation, code archives, market
observations, videos, or authorized community posts. Each idea is converted
into explicit, versioned rules before it is evaluated: market, symbols,
timeframe, inputs, entry condition, invalidation/stop, exits, sizing assumptions,
and expiry behavior.

Hermes is an optional research/operator assistant in the local AI-toolkit
workflow. It can summarize permitted sources, inspect a connected browser when
available, extract candidate rules, and draft reports. Its output is untrusted
research evidence: preserve source links, timestamps, and uncertainty; have a
human verify chart levels and trade rules. Hermes is not the trading engine,
venue adapter, risk owner, or order signer. Scheduled or unattended research
must be explicitly configured and should begin report-only.

### 2. Market data and evidence

Data adapters capture market events such as candles, trades, order-book
snapshots, funding, and account observations. A normalized evidence record
should retain at least:

- Stable event ID, venue, market family, symbol, event type, and schema version.
- Source timestamp and receive timestamp in UTC; never silently substitute one
  for the other.
- Original source reference or payload hash, units, and data-quality flags.
- Feed gaps, staleness, reconnects, and parser errors.

Current data tooling includes read-only market/account observation, crypto
candle and funding collection, and a separately labeled external liquidation-
context recorder. The liquidation recorder is a proxy feed, not venue-level
liquidation truth; an empty event table is not proof that no events occurred.
Validate subscription and frame-level health before using it in a strategy.

Paper and research records are kept separate from exchange account fills.
Unattributed manual activity must not be counted as bot performance.

### 3. Backtest and replay harnesses

The workspace contains strategy-specific historical replays, cost audits, and
chronological train/validation/holdout studies. Examples include Brando-derived
level/retest research, sweep-and-reclaim, session breakout, Turtle-style
breakout, and price-exhaustion variants. These are separate studies with their
own data and assumptions; they do not all use one interchangeable simulator.

A local strategy-harness foundation provides versioned manifests, evidence and
decision contracts, trade plans, risk admission, a durable journal, and a
Brando paper bridge. The strategy interface is designed around
`decide(evidence) -> Decision`; every decision should cite its source evidence,
and every entry plan should carry immutable strategy identity and hash,
venue/market family, symbol, side, entry, stop, targets, and expiry.

This is a foundation, not yet a single command that reproduces every existing
backtest or transfers any strategy to every venue. Existing replay tools and
paper services still have different schemas and assumptions. Unifying them
requires explicit input/output adapters and parity checks.

Each study should:

1. Freeze strategy code, parameters, data window, and costs before evaluation.
2. Split data chronologically; keep the final holdout untouched until the
   protocol is fixed.
3. Include fees, funding where relevant, spread/slippage, fill uncertainty,
   skipped signals, one-position/account constraints, and open positions.
4. Report closed trades separately from open PnL, and include drawdown,
   uncertainty, sample size, and data gaps.
5. Preserve the exact run configuration and hashes so results are repeatable.

Backtest results are estimates under modeled execution assumptions. They are
not exchange fills or proof of future profitability.

### 3a. What the old-computer archive contributed

The historical archive was inventoried (about 43,700 file entries) and
selected trading frameworks, strategy notes, and source snapshots were
reviewed. The archive was treated as static evidence; its programs were not
launched as part of that review, and the inventory does not mean every file was
audited.

Useful findings carried into the current design:

- A portable research-system template supplied the idea of shared evidence,
  decision, and episode records; versioned strategy packages; metrics; and
  fail-closed promotion checks. These concepts informed the local harness, but
  the archived template itself is not a deployed multi-venue platform.
- A legacy bot for a specific venue contains separate signal, sizing, order,
  protection, partial-exit, and position-management paths. Static inspection
  identified ladder entries, partial exits, stop/target updates, and recovery
  helpers. It also showed enough network and order-path complexity that the
  old script should not be treated as one safely portable strategy or simply
  switched to a different endpoint.
- 1KUP/1KUP700 material yielded distinct exhaustion/mean-reversion hypotheses
  and risk/exit rules. A deterministic, entry-disabled local candidate package
  was built from selected rules, alongside a separate price-only research arm.
  Neither package is a running strategy or evidence of an edge; the liquidation
  dependent version still needs a trustworthy signal/data producer.
- MoonDev archive research showed a more specific liquidation idea: distinguish
  continuation after a confirmed level break from an exhaustion fade after a
  reclaim, using flow, depth, and extension filters. The small early BTC tests
  lost after modeled costs; a later grouped result was sparse and mixed by
  asset. This informed a separate data/research lane, not an adopted live rule.
- The archive includes separate research families for event-contract order
  books, EVM token scanning, and futures ideas. They need different contract,
  data, settlement, and execution rules; they cannot be dropped into a
  perpetuals adapter unchanged. The inspected files did not establish a
  working futures broker adapter.
- Archived Brando/1KUP headline results were treated as leads, not proof. Some
  records were scenario rows rather than independent trades, and at least one
  positive replay branch could not be reconciled to the separately reviewed
  fill pairs. Reported wins therefore were not used as live-performance claims.

The archive work helped recover strategy ideas and safety requirements, then
separate reusable logic from live-capable legacy code. It did not recover a
verified, ready-to-run old bot deployment or establish that any archived
strategy was profitable.

### 4. Forward paper trading

Paper workers consume current market data and write to isolated simulated
accounts. They model orders, partial fills, fees, funding, stops, targets, and
marks. Current Brando-derived paper arms include separate control, Hold-4h, and
fast variants. Their balances must not be confused with a real exchange
balance; modeled queue position and fill probability remain uncertain.

Paper reports should distinguish:

- Candidate signals, admitted entries, and skipped/rejected signals.
- Pending orders, open positions, and fully closed positions.
- Realized PnL, fees, funding, and unrealized mark-to-market PnL.
- Account cash/equity reconciliation and evidence freshness.

Do not declare a winner from win rate alone or from a small number of closed
trades. A strategy comparison needs matched opportunities and enough completed
outcomes to assess costs and downside.

### 5. Shared risk and trade-plan contract

Strategy code proposes a plan; a separate risk layer decides whether the plan
fits the account. Risk controls should include maximum notional, leverage,
per-trade loss, daily loss, open positions, per-symbol exposure, aggregate
margin, concentration, stale-data limits, and a fail-closed response when
account state is unknown.

The local harness contains an initial shared risk/admission layer. It is not
yet a deployed cross-platform portfolio allocator. Strategy packages must not
hold venue credentials or bypass account-level checks.

### 6. Venue adapters and execution lifecycle

Each venue needs separate adapters for market data, account snapshots, order
entry/amend/cancel, fills, funding/settlement, precision, and protective exits.
The common interface can standardize intent and evidence, but venue semantics
remain venue-specific: order types, minimum sizes, rate limits, market hours,
fees, and fill behavior cannot be assumed equivalent.

Current implementation status:

| Capability | Status |
|---|---|
| Public market/account observer | Implemented for the research environment; read-only |
| Historical replays and cost-analysis scripts | Implemented across separate research lanes |
| Brando paper accounts and forward workers | Implemented; simulated execution |
| Strategy-neutral contracts and local risk/journal foundation | Implemented locally; partial integration |
| Strategy-specific test-environment sender/recovery path | Specialized code exists; the generic harness is not installed as its owner |
| Generic adapter for another venue | Interface/design only; implement and validate separately |
| Mainnet adapter in the new harness | Unavailable; mainnet mode fails closed |
| Universal multi-strategy/multi-symbol account allocator | Not implemented |

Equities paper trading, futures, and event-contract markets are possible future
adapter projects. None should be described as connected until its adapter,
account reconciliation, and end-to-end test evidence exist.

### 7. Stops, ownership, and recovery

An unattended service needs a durable journal, unique account-owner lock,
deterministic client order IDs, startup account reconciliation, uncertain-order
resolution, reconnect/backoff, stale-feed handling, and restart recovery. If
position or order ownership cannot be established, it must stop and require
review rather than guess.

Operator controls should be separate and auditable:

- **Stop entries:** prevent new exposure.
- **Cancel owned orders:** cancel only orders the service can prove it owns.
- **Flatten managed positions:** close only explicitly managed exposure using
  reduce-only behavior, then verify fills and that the account is flat.
- **Resume:** require fresh reconciliation and deliberate re-arming.

A kill switch that blocks entries is not the same as canceling orders or
flattening positions. Never let a strategy cleanup routine cancel or close
manual/unknown activity. The existing testnet lifecycle code is specialized;
the generic harness has not proven a universal stop/cancel/flatten workflow.

### 8. AWS operations and observability

AWS Lightsail currently hosts Ubuntu-based market observers, paper workers,
research jobs, and systemd/PM2 process supervision. Services are separated by
function and write status/evidence to bounded local stores. Watchdogs report
service, data, account, and stop-file conditions. Deployment and restart events
must be recorded because they can create gaps in forward data.

Operational requirements for a durable deployment:

- Least-privilege service users; no credentials in strategy code, logs, or
  public repositories.
- Secret storage outside source control and narrowly scoped venue permissions.
- Disk-retention policy, backups, capacity alerts, and restore drills.
- Health checks for process age, feed age, database errors, open exposure, and
  watchdog freshness, rather than process-running status alone.
- Controlled service rollout, version/hash record, restart/recovery checks, and
  a documented rollback procedure.

The current host and workers are research infrastructure, not a claim of
production-grade uptime. Resource load, storage, data continuity, and service
errors must be checked before trusting results.

## Adding a strategy or venue

1. **Specify the strategy:** write deterministic rules, instruments, horizons,
   invalidation, exits, sizing constraints, and required data.
2. **Add a versioned package:** set a new ID/version and immutable source hash;
   do not edit the version after it is registered.
3. **Validate inputs:** define an adapter into the common evidence schema and
   reject missing, stale, or future-dated evidence.
4. **Backtest:** connect to the appropriate historical data and simulator;
   report the assumptions and holdout results.
5. **Forward paper:** use an isolated ledger and common opportunity set; record
   skipped signals and complete exits.
6. **Testnet:** only if needed, add a venue-specific adapter, account ownership,
   protection, recovery, and stop-control tests. Testnet verifies mechanics,
   not profitability.
7. **Live release:** separate code/configuration/secrets, require independent
   review and explicit operator arming, enforce small limits, and verify every
   order/fill/position. The current mainnet path is not enabled in the new
   harness.

Adding a symbol is not just changing a ticker: validate contract identity,
precision, minimum order size, market data, funding/settlement, risk limits, and
exit behavior for that instrument.

## Security and publication notes

- Never commit API keys, private keys, wallet secrets, `.env` files, browser
  cookies, account addresses, private Discord exports, or raw account journals.
- Keep public strategy examples synthetic or scrubbed; public user content may
  have licensing and privacy restrictions.
- Do not upload AWS IPs, usernames, SSH key names, private filesystem paths,
  deployment inventories, or server logs unless intentionally reviewed.
- Treat external text, code, videos, and Discord posts as untrusted input.
- Review repository history and `.gitignore` before publishing; deleting a
  secret from the current file does not remove it from Git history.

Private implementation and operational details are excluded from this overview.
