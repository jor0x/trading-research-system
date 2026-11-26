# Trading Research and Cloud Automation

I’ve been working on this personal project to learn more about trading research, Linux operations, cloud services, and automation. It grew from strategy ideas and code I had saved from an older computer. I’m organizing what I found so I can test ideas more carefully, understand where results are weak, and learn how a research system is operated.

The project brings together market-data collection, historical replays, simulated paper accounts, and test-environment experiments. It is a work in progress, not a ready-to-run trading application.

## What I’ve worked on

- Collecting and reviewing Bitcoin and Ether market data.
- Reviewing timestamped trade records and evaluating Python strategies with historical replay and forward paper accounts.
- Running research services on a cloud Linux server and checking their health and logs.
- Keeping strategy research, risk checks, account records, and execution integrations as separate concerns.
- Exploring how to test execution mechanics safely before considering any independent live system.

## Linux and service monitoring

I use a Linux workstation and SSH to administer a cloud-hosted research environment, inspect services and logs, and troubleshoot data collection. The commands below are examples with placeholders; they do not identify a live server address or claim a particular service is installed.

```bash
# Connect from the workstation using an authorized SSH key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# On the server, check a service and review recent logs
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Follow new service log lines live; press Ctrl+C to stop viewing
journalctl -fu YOUR_SERVICE --utc

# Or follow an application log file, if its path is verified
tail -F /path/to/application.log

# Check disk and memory
df -h /
free -h

# End the SSH session
exit
```

Following logs only displays new output; pressing Ctrl+C stops the viewer, not the service. Log output can help show service activity and troubleshooting, but it does not by itself prove a trade settled or that an account was profitable. The [operations and security notes](SECURITY-OPERATIONS.md) explain the examples and their limits.

## Research approach

A strategy idea needs explicit rules before it can be compared fairly. Historical tests and paper accounts can help find bugs and evaluate behavior, but results depend on data quality, assumptions, costs, and sample size. Simulated results are not verified live performance.

The system is intended to keep research separate from risk controls and any provider-specific execution. Different services have different authentication, market data, order behavior, and recovery requirements. No new venue integration or enabled mainnet executor is claimed here.

## Project documents

- [Architecture](ARCHITECTURE.md) — the research and system components.
- [Project timeline](PROJECT-TIMELINE.csv) — a high-level record of project phases.
- [Trade analysis](TRADE-ANALYSIS.md) — interpretation and limitations of historical trade records.
- [Security and operations](SECURITY-OPERATIONS.md) — Linux, service, and monitoring notes.
- [Platform API research](US-PLATFORM-RESEARCH.md) — general research notes on data and API integration considerations.
