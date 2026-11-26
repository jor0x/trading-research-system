# U.S. platform API research

This page describes generic integration areas for a research system intended to be adaptable to APIs available to U.S. users. It does not identify any provider, imply a connected account, or claim that a particular product or API is available to every user.

| Market area | Work an adapter would need | Project status |
|---|---|---|
| Digital assets | Market data, order lifecycle, fees, funding, precision rules, account reconciliation, and recovery | Historical research exists; provider details are intentionally omitted |
| Equities | Market data, sessions, order types, corporate actions, paper/live separation, and account reconciliation | Candidate for future research; no U.S. provider integration is claimed as tested |
| Futures | Contract calendars, rolls, tick values, margin, sessions, market data, and order reconciliation | Candidate for future research; no U.S. provider integration is claimed as tested |
| Event contracts | Contract definitions, liquidity, settlement, and position accounting | Research category only; no provider integration is claimed as tested |

The strategy and risk layers are designed to be separate from provider-specific execution. That makes adaptation possible in principle; it does not mean an adapter already works. Each provider and product would require current eligibility review, implementation, paper testing, and end-to-end validation before any operational claim.
