# Trading Research and Cloud Automation

A personal, research-first project for exploring cryptocurrency market data, historical replay, and simulated trading. This repository presents an architecture overview, not a ready-to-run trading application.

## What the project covers

- Collecting and reviewing Bitcoin and Ether market data.
- Analyzing historical trade CSV files and evaluating Python-based strategies with historical replay and forward paper accounts.
- Operating Ubuntu-based research services on AWS Lightsail, with logs and monitoring.
- Separating strategy ideas from risk checks, account records, and venue-specific integrations.
- Researching testnet mechanics and recovery controls before considering any separate live system.

The current integration is Hyperliquid; other venues are future possibilities. The generic research harness does not have an enabled mainnet executor. Paper results are simulations, not verified profits or live performance.

[Read the system architecture](ARCHITECTURE.md) for implemented components, proposed work, and their limitations. [Explore the trade-analysis workflow](TRADE-ANALYSIS.md) for CSV review, strategy grading, and examples of inconclusive or adverse tests.

## My role

Personal project involving cloud setup, command-line operations, monitoring, troubleshooting, and research with AI-assisted development. Specific code authorship and implementation details should be reviewed before making claims about them.

## Scope

This portfolio overview deliberately excludes credentials, account information, private access details, source code, and operational logs. It documents work in progress; it is not a deployment guide or financial advice.
