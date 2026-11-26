# Trading Research and Cloud Automation

I’ve been working on this personal project to learn more about trading systems, market data, cloud computing, and automation. I used Python for my 1KUP/1KUP700 trading bot and for later research and replay tools. I’m organizing the work so I can test ideas more carefully and understand where the results are weak.

The project brings together historical replays, simulated paper accounts, read-only market data, and testnet experiments. It’s a work in progress, not a ready-to-run trading application.

## My 1KUP/1KUP700 bot run

This is the only bot I ran long enough to produce a sustained profitable run like this. The saved execution export shows cumulative recorded P&L reaching **+$3,009.82**, then dropping to **+$1,455.62** after two large losses and the entry fees between them.

I remember starting with an account balance in the hundreds. I began at 20x leverage and later raised it to 40x. The exact opening balance and the date I changed leverage are not recorded clearly enough for me to give exact figures. The export also does not show a complete account equity curve or all account cashflows, so the cumulative P&L is not the account balance or return on capital. I know this was my 1KUP/1KUP700 bot from running it, although the export does not label every fill with a strategy ID. I show the run-up and both losses together.

## Linux and security operations

I use a Linux workstation and SSH to administer a cloud-hosted research environment, inspect services and logs, and troubleshoot data collection. The commands below are examples using placeholders, not a live server address or a claim that the demonstration service is installed.

```bash
# On the workstation: connect with an authorized key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# On the server: check a known service and its recent logs
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Watch new service log lines live; Ctrl+C stops viewing, not the service
journalctl -fu YOUR_SERVICE --utc

# If the application is managed by PM2, inspect its processes and resource use
pm2 list
pm2 show PROCESS_NAME
pm2 monit

# Stop only the named PM2 process after confirming it is safe to stop
pm2 stop PROCESS_NAME

# Or follow a verified application log file, including after log rotation
tail -F /path/to/application.log

# Check storage and memory
df -h /
free -h

# End the SSH session
exit
```

The [operations and cybersecurity notes](SECURITY-OPERATIONS.md) explain these checks and the process controls I used. I used PM2 to inspect running processes and stop specific ones when they were consuming resources. `pm2 stop PROCESS_NAME` stops that process but leaves its entry in PM2. Stopping a service is not the same as canceling orders or closing positions.

Use a real service name or log path only after verifying it on the system. The saved execution export documents the profitable 1KUP/1KUP700 run described above; the PM2 and service logs helped me monitor the processes around that work. Sanitize account identifiers and transaction details before sharing output.

## What the project covers

- Collecting and reviewing Bitcoin and Ether market data.
- Analyzing historical trade CSV files and evaluating Python-based strategies with historical replay and forward paper accounts.
- Operating Ubuntu-based research services on AWS Lightsail, with logs and monitoring.
- Separating strategy ideas from risk checks, account records, and venue-specific integrations.
- Researching testnet mechanics and recovery controls before considering any separate live system.

The system separates strategy research from market-data and execution adapters. Each provider needs its own connector and end-to-end validation. I leave provider and account details out of this portfolio. The generic harness has no enabled live executor. Paper results are simulations, not verified live performance.

[Read the system architecture](ARCHITECTURE.md) for implemented components, proposed work, and their limitations. [Explore the trade-analysis workflow](TRADE-ANALYSIS.md) for CSV review, strategy grading, and examples of inconclusive or adverse tests. [Review the anonymized historical run case study](HISTORICAL-RUN-CASE-STUDY.md) for a redacted P&L run-up and drawdown from saved execution records.

[Explore the platform API research](US-PLATFORM-API-RESEARCH.md) for general adapter requirements and market categories.

## Project timeline

[Explore the project timeline](PROJECT-TIMELINE.csv) for 11 dated milestones, from historical data review and strategy research to cloud and paper-account checks. The latest operations entry is a November 23, 2026 snapshot, not a live status report.

## Archive research

Inventoried roughly 43,700 entries from an old-computer archive and reviewed selected frameworks, strategy notes, and legacy bot code as static evidence. That work informed the local research harness and separate, entry-disabled strategy candidates. The review did not audit or run every file or establish an archived strategy as profitable. See [the architecture overview](ARCHITECTURE.md#3a-what-the-old-computer-archive-contributed).

## My role

I set up and monitor the research environment, review the strategy records, and use AI-assisted development as one of my tools. I can explain the decisions and the limits of the results myself.
