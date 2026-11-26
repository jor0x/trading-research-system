# Trading Research and Cloud Automation

I’ve been working on this personal project to learn more about trading research, Python, Linux, cloud services, and automation. I built and ran my 1KUP/1KUP700 Python trading bot, and I’ve used Python for later market-data and replay tools too. I’m organizing what I learned and checking the records more carefully.

## My 1KUP/1KUP700 bot run

This is the only bot I ran long enough to produce a sustained profitable run like this. The saved execution export shows cumulative recorded P&L reaching **+$3,009.82**, then dropping to **+$1,455.62** after two large losses and the entry fees between them.

I remember starting with an account balance in the hundreds. I began at 20x leverage and later raised it to 40x. The exact opening balance and the date I changed leverage are not recorded clearly enough for me to give exact figures. The export also does not show a complete account equity curve or all account cashflows, so the cumulative P&L is not the account balance or return on capital. I know this was my 1KUP/1KUP700 bot from running it, although the export does not label every fill with a strategy ID. I show the run-up and both losses together.

## What I’ve worked on since

- Collecting and reviewing Bitcoin and Ether market data.
- Reviewing timestamped trade records and testing rule-based strategies with historical replay and forward paper accounts.
- Running research services on a cloud Linux server and checking their health and logs.
- Keeping strategy research separate from risk checks, account records, and provider-specific execution work.
- Exploring how to test execution mechanics safely before considering any separate live system.

I treat backtests and paper results as modeled evidence. They depend on data quality, assumptions, costs, and sample size.

## Linux and service monitoring

I use SSH to administer the research environment, check services, and inspect logs. These commands use placeholders; they don’t reveal a server address or claim that a particular service is currently running.

```bash
# Connect from the workstation with an authorized SSH key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# On the server, check a service and its recent logs
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Watch new service log lines. Ctrl+C stops viewing, not the service
journalctl -fu YOUR_SERVICE --utc

# Or follow an application log after verifying its path
tail -F /path/to/application.log

# Check disk and memory
df -h /
free -h

# End the SSH session
exit
```

The [security and operations notes](SECURITY-OPERATIONS.md) explain these examples. Following logs shows what a process writes. It doesn’t by itself prove a transaction settled or that the account made money.

## More about the project

- [Architecture](ARCHITECTURE.md): how I think about the system and where the pieces are still incomplete.
- [Project timeline](PROJECT-TIMELINE.csv): dated milestones and historical snapshots.
- [Trade analysis](TRADE-ANALYSIS.md): how I review records, tests, and uncertainty.
- [Security and operations](SECURITY-OPERATIONS.md): Linux service and monitoring notes.
- [Platform API research](US-PLATFORM-RESEARCH.md): general adapter requirements and market categories.
