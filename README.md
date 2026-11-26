# Trading Research and Cloud Automation

I’ve been working on this as a personal project to learn more about trading research, Linux, cloud services, and automation. I started with strategy ideas and bot code I had saved from an older computer. Now I’m organizing the work and trying to get better at testing ideas and being honest about what the records can prove.

I’ve collected market data, reviewed historical fills, run strategy replays, and compared simulated paper accounts. I also use a Linux workstation and a cloud server for research services and monitoring. This is still a work in progress, not a ready-to-run trading product.

## A note on an older trading record

One saved execution export shows cumulative recorded P&L rising to **+$3,009.82**, then falling to **+$1,455.62** after two large losses and intervening entry fees. I calculated the running total from zero at the first row because the export does not give me a reliable starting account balance.

That total is **not** an account balance, equity curve, or return on capital. The file also doesn’t identify the strategy behind every fill or provide a complete funding history. I show the losses with the run-up because they matter to the story. The [trade analysis](TRADE-ANALYSIS.md) explains how I reviewed the records and what is still uncertain.

## What I’ve worked on

- Collecting and reviewing Bitcoin and Ether market data.
- Reviewing timestamped trade records and testing rule-based strategies with historical replay and forward paper accounts.
- Running research services on a cloud Linux server and checking their health and logs.
- Keeping strategy research separate from risk checks, account records, and provider-specific execution work.
- Exploring how to test execution mechanics safely before considering any separate live system.

I treat backtests and paper results as modeled evidence. They depend on data quality, assumptions, costs, and sample size; they don’t establish future or live performance.

## Linux and service monitoring

I use SSH to administer the research environment, check services, and inspect logs. These commands use placeholders; they don’t reveal a server address or claim that a particular service is currently running.

```bash
# Connect from the workstation with an authorized SSH key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# On the server, check a service and its recent logs
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Watch new service log lines; Ctrl+C stops viewing, not the service
journalctl -fu YOUR_SERVICE --utc

# Or follow an application log after verifying its path
tail -F /path/to/application.log

# Check disk and memory
df -h /
free -h

# End the SSH session
exit
```

The [security and operations notes](SECURITY-OPERATIONS.md) explain these examples. Following logs shows what a process writes; it doesn’t by itself prove a transaction settled or that the account made money.

## More about the project

- [Architecture](ARCHITECTURE.md) — how I think about the system and where the pieces are still incomplete.
- [Project timeline](PROJECT-TIMELINE.csv) — dated milestones and historical snapshots.
- [Trade analysis](TRADE-ANALYSIS.md) — how I review records, tests, and uncertainty.
- [Security and operations](SECURITY-OPERATIONS.md) — Linux service and monitoring notes.
- [Platform API research](US-PLATFORM-RESEARCH.md) — general adapter requirements and market categories.
