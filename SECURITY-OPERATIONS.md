# Linux and AWS operations

I use SSH and Linux command-line tools to manage my Ubuntu research environment on AWS Lightsail. I have checked PM2 and systemd services, watched logs, checked disk and memory use, and stopped specific workers when they were using resources. The host, service, and process names below are placeholders.

## Commands I used

The first command runs on my Fedora workstation. After SSH connects, the other commands run on the server.

```bash
# Connect with an authorized SSH key
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# Check the account and a systemd service
whoami
systemctl status YOUR_SERVICE --no-pager
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Follow new service log lines; Ctrl+C stops viewing, not the service
journalctl -fu YOUR_SERVICE --utc

# Check PM2-managed workers
pm2 list
pm2 show PROCESS_NAME
pm2 monit

# Stop one PM2 worker
pm2 stop PROCESS_NAME

# Check disk, memory, processes, and current TCP connections
df -h /
free -h
ps -eo pid,ppid,user,%cpu,%mem,etime,comm --sort=-%mem | head -20
ss -tn state established

# Follow an application log after confirming its path
tail -F /path/to/application.log

# Disconnect
exit
```

## Stopping a process by PID

When I needed to stop a process that was using resources, I used its PID (process ID) to target that one process. I first listed processes, then checked the candidate PID, owner, and parent so I knew what I was stopping:

```bash
ps -fp PID
pstree -sp PID
```

If the PID belongs to the worker I intend to stop, I send `TERM` and check whether it exited:

```bash
kill -TERM PID
ps -p PID -o pid,ppid,user,stat,comm
```

`TERM` asks the process to shut down cleanly. If it is still running, recheck that the PID still belongs to the same process before acting; Linux can reuse PIDs. `kill -KILL PID` (also written `kill -9 PID`) is a last resort because it stops a process immediately without cleanup.

In plain terms: `ps` shows which processes are running, the PID identifies one process, and `kill -TERM PID` asks that process to exit. I verify the PID before stopping it and check again afterward.

For PM2- or systemd-managed processes, I use the manager's stop command so it does not restart the worker. `pm2 stop PROCESS_NAME` leaves the PM2 entry in place; `pm2 delete PROCESS_NAME` removes that entry too. Stopping a process does not cancel exchange orders or close open positions.

I used `pm2 list`, `pm2 show`, and `pm2 monit` to check worker status and resource use. I used `tail -F` to follow application logs. Before sharing terminal output, I remove account IDs, wallet addresses, order IDs, and other private details.

## File integrity

I can compare file copies with SHA-256 when both files are available on the same machine:

```bash
sha256sum LOCAL_FILE COPIED_FILE
```

Matching hashes show that the copies have identical contents; they do not prove that the file is safe to run.
