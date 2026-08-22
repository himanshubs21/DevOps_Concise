# Linux Command Practice Lab

A self-contained practice dataset for DevOps/Linux command-line work.

## How to use

Copy this directory into your Linux container, or clone the repo:

```bash
git clone https://github.com/himanshubs21/DevOps_Concise.git
cd DevOps_Concise/linux-practice
```

Recommended order:

1. `01-access.log`
2. `02-users.csv`
3. `03-app.log`
4. `04-services.csv`
5. `05-system.csv`
6. `06-k8s-pods.csv`
7. `07-nginx.conf`
8. `08-app.json`
9. `09-disk-usage.txt`

Do not look for expected answers in the datasets. The goal is to derive the answers using Linux commands.

Main practice areas:

- `cat`, `less`, `head`, `tail`
- `grep`, regex, `grep -E`, `grep -v`
- `awk`, fields, `-F`, conditions, `BEGIN`, `END`, `NR`, `NF`, `$NF`
- `sed`, substitution, ranges, deletion, in-place editing
- `cut`, `sort`, `uniq`, `wc`, `tr`, `tee`, `xargs`
- `find`, `file`, `stat`
- pipes and redirection
- permissions: `chmod`, `chown`, `umask`
- processes: `ps`, `pgrep`, `pkill`, `kill`
- services/logs: `systemctl`, `journalctl`
- networking: `ip`, `ss`, `curl`, `dig`, `host`, `nc`
- storage: `df`, `du`, `lsblk`, `mount`
- Bash variables, loops, conditions and exit codes
- `jq` against JSON data

See `PRACTICE.md` for exercises and `NOTES.md` for concise command notes.
