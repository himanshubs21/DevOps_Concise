# Linux Commands — Short DevOps Notes

## 1. Files and navigation

| Command | Core use | Important options / patterns |
|---|---|---|
| `pwd` | current directory | — |
| `ls` | list files | `-l`, `-a`, `-h`, `-R` |
| `cd` | change directory | `..`, `-`, `~` |
| `mkdir` | create directory | `-p` |
| `touch` | create/update file timestamp | — |
| `cp` | copy | `-r`, `-p` |
| `mv` | move/rename | — |
| `rm` | remove | `-r`, `-f` — use carefully |
| `ln` | links | `-s` = symbolic link |
| `find` | locate files | `-name`, `-type`, `-size`, `-mtime`, `-exec` |
| `file` | identify file type | — |
| `stat` | detailed metadata | — |

## 2. Reading files

- `cat file` — print whole file; best for small files.
- `less file` — interactive paging; use `/pattern`, `n`, `q`.
- `head -n 20 file` — first 20 lines.
- `tail -n 20 file` — last 20 lines.
- `tail -f file` — follow a changing log.

## 3. Pipes and redirection

```bash
cmd > file       # overwrite stdout
cmd >> file      # append stdout
cmd 2> error.log # stderr
cmd &> all.log   # stdout + stderr
cmd1 | cmd2      # pipe stdout into cmd2
cmd1 | tee out   # display and save
```

Think: **one command produces text; the next command filters/transforms it.**

## 4. grep — very important

```bash
grep 'ERROR' app.log
grep -i 'error' app.log
grep -n 'ERROR' app.log
grep -v 'INFO' app.log
grep -r 'timeout' /var/log
grep -E 'ERROR|WARN' app.log
```

Useful extensions:

- `-i` case-insensitive
- `-n` line number
- `-v` invert match
- `-r` recursive
- `-E` extended regex
- `-c` count matching lines
- `-o` print only matching part
- `-A N` / `-B N` / `-C N` context after/before/around

## 5. awk — very important for structured text

Default field separator is whitespace.

```bash
awk '{print $1}' file
awk '{print $1, $NF}' file
awk 'NR > 1 {print $2}' file
awk -F, '{print $2}' users.csv
awk -F, '$4 == "active" {print $2}' users.csv
awk '$5 > 500 {print $0}' app.log
awk '{sum += $5} END {print sum}' file
```

Core concepts:

- `$1`, `$2`... = fields
- `$0` = complete line
- `$NF` = last field
- `NF` = number of fields
- `NR` = current input line number
- `-F` = field separator
- `BEGIN` = before processing
- `END` = after processing
- Conditions select records; `{print ...}` performs actions.

Target depth: **intermediate**. You should be able to filter, select columns, calculate totals/averages/counts, use conditions and change delimiters.

## 6. sed — important for config/text manipulation

```bash
sed 's/old/new/' file
sed 's/old/new/g' file
sed -n '5,10p' file
sed -n '/ERROR/p' file
sed '/DEBUG/d' file
sed -i 's/old/new/g' file
```

Core extensions:

- `s/A/B/` substitute first match per line
- `g` replace all matches on a line
- `-n` suppress normal output
- `p` print selected lines
- `d` delete selected lines from output
- `-i` modify file in place

Be cautious with `-i` on production files; test without it first.

## 7. cut / sort / uniq / wc / tr / xargs / tee

```bash
cut -d, -f2 users.csv       # field 2, comma delimiter
sort users.csv              # sort lines
sort -t, -k4 users.csv      # sort by field 4
sort ... | uniq -c          # count repeated adjacent lines
wc -l file                  # line count
wc -w file                  # word count
tr '[:lower:]' '[:upper:]'  # translate characters
xargs -n1 echo              # turn input into arguments
cmd | tee output.txt        # display + save
```

Important: `uniq` only detects **adjacent** duplicates, so commonly use `sort | uniq`.

## 8. Permissions

```bash
ls -l file
chmod 755 script.sh
chmod u+x script.sh
chmod 644 config.txt
chown user:group file
umask 022
```

Know the meaning of:

```text
r = 4, w = 2, x = 1
755 = rwxr-xr-x
644 = rw-r--r--
```

Also learn conceptually: owner/group/other, setuid, setgid, sticky bit.

## 9. Processes

```bash
ps aux
ps -ef
pgrep nginx
pkill nginx
kill -15 PID
kill -9 PID
```

- `SIGTERM` (`15`) asks a process to terminate cleanly.
- `SIGKILL` (`9`) forces termination; it cannot be handled by the process.
- Prefer graceful termination before `kill -9`.

## 10. systemd and logs

```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl enable nginx
systemctl disable nginx
systemctl daemon-reload
journalctl -u nginx
journalctl -u nginx -f
journalctl --since '1 hour ago'
```

Know the difference:

- `systemctl` controls services.
- `journalctl` reads systemd journal logs.

## 11. Networking

```bash
ip addr
ip route
ip link
ss -lntp
ping host
curl -v https://example.com
dig example.com
host example.com
nc -vz host 443
tcpdump -i any port 443
```

Know what you're troubleshooting: **DNS → IP → route → TCP port → TLS → HTTP response**.

`ss -lntp` is especially useful for finding listening TCP ports and owning processes.

## 12. Storage

```bash
df -h
du -sh /var/log/*
lsblk
mount
umount /mnt/data
blkid
```

- `df` = filesystem capacity.
- `du` = directory/file usage.
- `lsblk` = block devices.
- `mount` = attach filesystem to directory.

## 13. SSH and file transfer

```bash
ssh user@host
scp file user@host:/tmp/
rsync -av ./dir/ user@host:/tmp/dir/
```

Know: private key, public key, `authorized_keys`, `known_hosts`, permissions on `~/.ssh`.

## 14. Bash essentials

Learn these deeply enough to automate routine work:

```bash
name="devops"
echo "$name"

if command -v nginx >/dev/null; then
  echo "installed"
fi

for f in *.log; do
  echo "$f"
done

if systemctl is-active --quiet nginx; then
  echo "running"
fi
```

Core concepts: variables, quoting, command substitution `$(...)`, `if`, `for`, `while`, functions, positional parameters `$1`, `$@`, exit status `$?`, `&&`, `||`, pipes and redirection.

## 15. jq — learn this for DevOps APIs/configs

```bash
jq '.application' app.json
jq '.version' app.json
jq '.dependencies[] | .name' app.json
jq '.dependencies[] | select(.healthy == true) | .name' app.json
```

`jq` is to JSON what `awk`/`grep` are often used for with text: structured querying/filtering.

## Recommended mastery level

### Must be strong
`grep`, `find`, `awk`, `tail`, `less`, pipes/redirection, permissions, `ps`, `systemctl`, `journalctl`, `ssh`, `curl`, `ss`, `ip`, `df`, `du`.

### Must be comfortable
`sed`, `cut`, `sort`, `uniq`, `wc`, `xargs`, `tee`, `lsblk`, `dig`, `nc`, `jq`.

### Know the basics
`tr`, `stat`, `blkid`, `tcpdump`, `mount`, `umount`, `rsync`.

The goal is not memorization. The goal is: **given a broken Linux service, can you gather evidence, filter it, identify the problem and verify the fix?**
