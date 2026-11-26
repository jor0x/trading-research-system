# Linux operations and cybersecurity fundamentals

This project uses a personal Fedora workstation and an Ubuntu-based AWS Lightsail environment for research and paper trading. The examples are learning references, not a verified current service inventory. SSH means Secure Shell. API means Application Programming Interface. SOC means Security Operations Center. IAM means Identity and Access Management.

## What this demonstrates

- **Remote access and authentication:** Use an SSH private key to authenticate to an authorized Linux account. Verify the server host key separately; it identifies the server, not the user.
- **Access control:** Keep SSH, AWS, and exchange/API credentials separate. Limit permissions and keep secrets out of code, logs, and GitHub. These are practices and design goals; individual settings require independent verification.
- **Monitoring and investigation:** Review service status and UTC logs, check process ownership and current network connections, and compare observations against expected behavior.
- **Integrity:** Use SHA-256 file hashes to compare an approved local file with its transferred copy. Matching hashes show matching content, not that the code is safe.
- **Incident response:** Preserve evidence, investigate unexpected changes, contain affected access where appropriate, and document what is known and unknown.

## Example connection and read-only checks

Replace placeholders with values you are authorized to use. Do not publish host addresses or private key contents. Commands run on your Fedora laptop until SSH connects; the other checks run inside the remote shell.

```bash
# Fedora: connect
ssh -i ~/.ssh/YOUR_KEY USER@YOUR_HOST

# Remote Linux: identify the account and inspect a known service
whoami
systemctl status YOUR_SERVICE --no-pager
systemctl cat YOUR_SERVICE
journalctl -u YOUR_SERVICE -n 50 --utc --no-pager

# Inspect resources, processes, and present TCP connections
df -h /
free -h
ps -eo user,pid,ppid,comm
ss -tn state established

# Compare the approved local file with the copied remote file
sha256sum YOUR_FILE

# Disconnect
exit
```

`ss` is a snapshot of current sockets, not historical traffic. Logs may require appropriate permissions and are not complete evidence by themselves. The exact service name and supervisor must be verified; the research environment has used both systemd and PM2.

## Starting and stopping a harmless lab worker

The field guide describes a separate hypothetical `bot-demo` heartbeat service. Only use these commands if you have created that demo service on your own lab machine and have verified its unit file. Starting it changes system state.

```bash
systemctl status bot-demo.service --no-pager
sudo systemctl start bot-demo.service
sudo systemctl stop bot-demo.service
```

These are not commands for the live trading system. Stopping any worker does not automatically cancel open orders, close positions, stop other services, or shut down the cloud instance. Check the documented ownership and current account state before any operational change. The guides propose a lab worker and incident exercise; they do not establish that either has been completed.

## Resume and interview draft

**Cloud-hosted research and security fundamentals | Personal project**

- Managed a personal Ubuntu research environment on AWS Lightsail using SSH key-based access and Linux command-line tools.
- Reviewed service status and logs while troubleshooting data collection and Python-based research tools.
- Practiced keeping remote-access and API credentials separate from public project documentation.

Use only the bullets that accurately reflect your personal contribution. The planned SOC incident simulation can be added after completing it and saving its evidence. This project is personal experience, not a claim of paid SOC employment, a completed security certification, or verified trading performance.
