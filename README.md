# Trading Research and Cloud Automation

I’ve been working on this personal project to learn more about trading systems, market data, cloud computing, and automation. It grew from strategy ideas and bot code saved from an older computer. I’m organizing the research so I can test ideas more consistently, understand where results are weak, and explore how different systems fit together.

The project brings together historical replays, simulated paper accounts, read-only market data, and testnet experiments. It’s a work in progress, not a ready-to-run trading application.

## Linux and security operations

I use a Linux workstation and SSH to administer a cloud-hosted research environment, inspect services and logs, and troubleshoot data collection. The commands below are examples using placeholders, not a live server address or a claim that the demonstration service is installed.

```bash
# On the workstation: connect with an authorized key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# On the server: check a known service and its recent logs
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Check storage and memory
df -h /
free -h

# End the SSH session
exit
```

The [operations and cybersecurity notes](SECURITY-OPERATIONS.md) explain a safe demo service, why these commands matter, and resume-ready descriptions. Stopping a service is not the same as canceling orders or closing positions.

## What the project covers

- Collecting and reviewing Bitcoin and Ether market data.
- Analyzing historical trade CSV files and evaluating Python-based strategies with historical replay and forward paper accounts.
- Operating Ubuntu-based research services on AWS Lightsail, with logs and monitoring.
- Separating strategy ideas from risk checks, account records, and venue-specific integrations.
- Researching testnet mechanics and recovery controls before considering any separate live system.

The design aims to support venue-specific adapters, including services available to eligible U.S. users. Historical work includes Hyperliquid research and testnet experiments. No Coinbase, Gemini, Alpaca, or other new venue adapter is claimed as connected. The generic harness has no enabled mainnet executor. Paper results are simulations, not verified profits or live performance.

[Read the system architecture](ARCHITECTURE.md) for implemented components, proposed work, and their limitations. [Explore the trade-analysis workflow](TRADE-ANALYSIS.md) for CSV review, strategy grading, and examples of inconclusive or adverse tests.

[Explore potential U.S. platform APIs](US-PLATFORM-RESEARCH.md), with current integration status and New York considerations.

## Project timeline

[Explore the project timeline](PROJECT-TIMELINE.csv) for 11 dated milestones, from historical data review and strategy research to cloud and paper-account checks. The latest operations entry is a November 23, 2026 snapshot, not a live status report.

## Archive research

Inventoried roughly 43,700 entries from an old-computer archive and reviewed selected frameworks, strategy notes, and legacy bot code as static evidence. That work informed the local research harness and separate, entry-disabled strategy candidates. The review did not audit or run every file or establish an archived strategy as profitable. See [the architecture overview](ARCHITECTURE.md#3a-what-the-old-computer-archive-contributed).

## My role

Personal project involving cloud setup, command-line operations, monitoring, troubleshooting, and research with AI-assisted development.
