# clean.sh — Anti-Forensics Log Wiper (Lab Only)

A Bash script that demonstrates how an attacker might clean up traces after gaining access to a Linux system. Built for red-team and SOC training labs, to understand what forensic artifacts look like — and what their absence looks like.

## What it does

After a confirmation prompt, the script:

- Clears Bash history and unsets `HISTFILE`
- Wipes key system logs: `wtmp`, `btmp`, `lastlog`, `auth.log`, `syslog`, `messages`, `user.log`
- Deletes temporary files in `/tmp` and `/var/tmp`
- Optionally lowers `ptrace_scope`
- Offers to reboot, and deletes itself either way

A short write-up (`Cleaner.pdf`) is included in the repo.

## How to run

In a lab VM only:

```bash
chmod +x clean.sh
sudo ./clean.sh
```

## Requirements

- A disposable Linux lab machine (for example, an Ubuntu VM you snapshot first)
- Root/sudo, since it writes to `/var/log`

## Disclaimer

Educational and lab use only. This destroys logs permanently. Never run it on a production system or any machine you do not own.
