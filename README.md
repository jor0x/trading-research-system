# Trading Research and Cloud Automation

I started this personal project to organize the Python trading bot work I had done and learn more about market data, replay testing, and running research services in the cloud. I built and ran the 1KUP/1KUP700 bot, then used Python to review its saved fills and test separate strategy ideas.

I use it for historical replays, simulated paper accounts, read-only market data, and testnet experiments. Some parts are research or paper tools; this is not a ready-to-run trading application.

## My 1KUP/1KUP700 bot run

This is the only bot I ran long enough to produce a sustained profitable run. Its saved execution export shows cumulative recorded P&L reaching **+$3,009.82**, then falling to **+$1,455.62** after two large losses and the entry fees between them. Those are P&L totals, not an account balance.

I remember starting with a balance in the hundreds, using 20x leverage, and later raising it to 40x. The export does not pin down the exact opening balance or when I changed leverage. I know which bot I was running, though the export itself does not attach a strategy ID to every fill. I show the run-up and both losses together.

## Linux and security operations

I use SSH and Linux tools to check my cloud research processes, logs, and storage. The host, service, and process names below are placeholders.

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

# For a process not managed by PM2 or systemd, inspect its PID first
ps -eo pid,ppid,user,%cpu,%mem,etime,comm --sort=-%mem | head -20
ps -fp PID
pstree -sp PID

# Ask the verified process to exit cleanly, then check whether it stopped
kill -TERM PID
ps -p PID -o pid,ppid,user,stat,comm

# Or follow a verified application log file, including after log rotation
tail -F /path/to/application.log

# Check storage and memory
df -h /
free -h

# End the SSH session
exit
```

The [operations notes](SECURITY-OPERATIONS.md) explain these commands. For a PM2 or systemd process, I stop it through its manager so it does not restart automatically. For an unmanaged process, I check the PID and ask it to stop with `kill -TERM` before considering `kill -KILL PID` as a last resort. Stopping a process does not cancel exchange orders or close positions.

I used PM2 to inspect workers and stop processes that were using resources. I check service names and log paths before using them, and remove account or transaction details before sharing output.

## What the project covers

- Collecting and reviewing Bitcoin and Ether market data.
- Analyzing historical trade CSV files and evaluating Python-based strategies with historical replay and forward paper accounts.
- Operating Ubuntu-based research services on AWS Lightsail, with logs and monitoring.
- Separating strategy ideas from risk checks, account records, and venue-specific integrations.
- Researching testnet mechanics and recovery controls before considering any separate live system.

The project keeps strategy research separate from market-data and execution code. I leave provider and account names private. The generic harness has no live executor; paper results are simulations.

[Read the system architecture](ARCHITECTURE.md) for implemented components, proposed work, and their limitations. [Explore the trade-analysis workflow](TRADE-ANALYSIS.md) for CSV review, strategy grading, and examples of inconclusive or adverse tests. [Review the anonymized historical run case study](HISTORICAL-RUN-CASE-STUDY.md) for a redacted P&L run-up and drawdown from saved execution records.

[Read the platform integration notes](US-PLATFORM-RESEARCH.md) for the work a new adapter would need.

## Project timeline

[Explore the project timeline](PROJECT-TIMELINE.csv) for 11 dated milestones, from historical data review and strategy research to cloud and paper-account checks. The latest operations entry is a November 23, 2026 snapshot, not a live status report.

## Strategy research

I describe strategy candidates by their mechanics: level retests, sweep-and-reclaim, session and trend breakouts, price exhaustion, mean reversion, and liquidation-flow ideas. I use Python replays and paper studies to review selected rules. Some candidates remain entry-disabled because their signal data or validation is incomplete.

I reviewed selected Python code and research notes from an old-computer archive containing roughly 43,700 entries. I did not run archived programs during that review.

## My role

I set up and monitor the research environment, review the strategy records, and build tools to make the results easier to inspect. I can walk through what each part does and where its evidence comes from.
