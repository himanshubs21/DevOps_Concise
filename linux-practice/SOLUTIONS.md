# Linux Practice — Solutions

> Solutions for [`PRACTICE.md`](./PRACTICE.md).
>
> These commands are written for the datasets currently in this directory. Some commands in Levels 9–12 depend on the capabilities of your Linux container, so those answers are intentionally operational rather than tied to one exact environment.

## How to use this file

Try the question yourself first. Then compare your command with the solution. The goal is **not** to memorize these exact commands; understand why the command works and whether another standard tool would be a better fit.

---

# Level 1 — Navigation and file inspection

### 1. Current working directory

```bash
pwd
```

### 2. List all files, including hidden files, with human-readable sizes

```bash
ls -lah
```

### 3. First 5 lines of `01-access.log`

```bash
head -n 5 01-access.log
```

### 4. Last 5 lines of `01-access.log`

```bash
tail -n 5 01-access.log
```

### 5. Follow a copy of `03-app.log`

Shell 1:

```bash
cp 03-app.log 03-app-follow.log
tail -f 03-app-follow.log
```

Shell 2:

```bash
echo '2026-08-22 10:01:00 INFO api request_id=test001 user=test latency_ms=50 status=200' >> 03-app-follow.log
```

### 6. Identify file types

```bash
file *
```

### 7. Detailed metadata for `08-app.json`

```bash
stat 08-app.json
```

### 8. Find every `.log` file below the current directory

```bash
find . -type f -name '*.log'
```

### 9. Find files larger than 1 KB

```bash
find . -type f -size +1k -print
```

### 10. Files modified within the last day

```bash
find . -type f -mtime -1 -print
```

> `-mtime -1` means modified less than 24 hours ago in `find`'s day-based interpretation.

---

# Level 2 — grep

## `01-access.log`

### 11. HTTP 500 responses

```bash
grep ' 500 ' 01-access.log
```

### 12. All 4xx responses

```bash
grep -E ' 4[0-9]{2} ' 01-access.log
```

### 13. All 5xx responses

```bash
grep -E ' 5[0-9]{2} ' 01-access.log
```

### 14. `/products` requests

```bash
grep -E ' /products(\?| |$)' 01-access.log
```

### 15. Requests from `10.10.1.25`

```bash
grep '^.* 10\.10\.1\.25 ' 01-access.log
```

Simpler for this dataset:

```bash
grep '10.10.1.25' 01-access.log
```

### 16. Count 500 responses

```bash
grep -c ' 500 ' 01-access.log
```

Expected: `3`

### 17. Matching lines with line numbers

```bash
grep -n ' 500 ' 01-access.log
```

### 18. Exclude successful `200` responses

```bash
grep -v ' 200 ' 01-access.log
```

### 19. Match both 500 and 503

```bash
grep -E ' (500|503) ' 01-access.log
```

### 20. Two lines of context around every 500 response

```bash
grep -C 2 ' 500 ' 01-access.log
```

## `03-app.log`

### 21. ERROR entries

```bash
grep ' ERROR ' 03-app.log
```

### 22. WARN and ERROR entries

```bash
grep -E ' (WARN|ERROR) ' 03-app.log
```

### 23. `timeout`, case-insensitive

```bash
grep -i 'timeout' 03-app.log
```

### 24. Count ERROR lines

```bash
grep -c ' ERROR ' 03-app.log
```

Expected: `4`

### 25. Lines containing `database_timeout`

```bash
grep 'database_timeout' 03-app.log
```

### 26. Lines where request status is `429`

```bash
grep 'status=429' 03-app.log
```

---

# Level 3 — cut, sort, uniq, wc, tr

## `02-users.csv`

### 27. Usernames

```bash
cut -d',' -f2 02-users.csv | tail -n +2
```

### 28. Usernames and departments

```bash
cut -d',' -f2,3 02-users.csv | tail -n +2
```

### 29. Total users excluding header

```bash
awk 'NR > 1 {count++} END {print count}' 02-users.csv
```

Expected: `12`

### 30. Departments alphabetically

```bash
cut -d',' -f3 02-users.csv | tail -n +2 | sort -u
```

### 31. Count users per department

```bash
cut -d',' -f3 02-users.csv | tail -n +2 | sort | uniq -c | sort -k2
```

### 32. Unique roles

```bash
cut -d',' -f4 02-users.csv | tail -n +2 | sort -u
```

### 33. Count users per role

```bash
cut -d',' -f4 02-users.csv | tail -n +2 | sort | uniq -c
```

### 34. Usernames in uppercase

```bash
cut -d',' -f2 02-users.csv | tail -n +2 | tr '[:lower:]' '[:upper:]'
```

### 35. Count active vs inactive vs locked

```bash
cut -d',' -f5 02-users.csv | tail -n +2 | sort | uniq -c
```

### 36. Sort users by username

```bash
(head -n 1 02-users.csv && tail -n +2 02-users.csv | sort -t',' -k2,2) 
```

### 37. Sort by failed-logins numerically

```bash
(head -n 1 02-users.csv && tail -n +2 02-users.csv | sort -t',' -k7,7n)
```

## `01-access.log`

### 38. Extract client IPs

```bash
cut -d' ' -f2 01-access.log
```

### 39. Count requests per client IP

```bash
cut -d' ' -f2 01-access.log | sort | uniq -c | sort -nr
```

### 40. Count requests per HTTP status

```bash
cut -d' ' -f5 01-access.log | sort | uniq -c | sort -nr
```

### 41. Status codes in numeric order

```bash
cut -d' ' -f5 01-access.log | sort -n | uniq -c
```

### 42. Requested paths and their frequency

```bash
cut -d' ' -f4 01-access.log | sort | uniq -c | sort -nr
```

---

# Level 4 — awk

## `01-access.log`

Fields are: `$1=timestamp`, `$2=IP`, `$3=method`, `$4=path`, `$5=status`, `$6=size`.

### 43. Timestamp, IP and status

```bash
awk '{print $1, $2, $5}' 01-access.log
```

### 44. Client IP and request path

```bash
awk '{print $2, $4}' 01-access.log
```

### 45. Requests with status >= 500

```bash
awk '$5 >= 500' 01-access.log
```

### 46. Count 200 responses

```bash
awk '$5 == 200 {count++} END {print count}' 01-access.log
```

Expected: `11`

### 47. Count requests by status

```bash
awk '{count[$5]++} END {for (status in count) print status, count[status]}' 01-access.log | sort -n
```

### 48. Average response size

```bash
awk '{sum += $6; count++} END {printf "%.2f\n", sum/count}' 01-access.log
```

Expected: `1414.80` bytes.

### 49. Largest response size

```bash
awk 'BEGIN {max=0} $6 > max {max=$6} END {print max}' 01-access.log
```

Expected: `4321`

### 50. IPs that generated a 500 response

```bash
awk '$5 == 500 {print $2}' 01-access.log
```

### 51. Requests per IP

```bash
awk '{count[$2]++} END {for (ip in count) print ip, count[ip]}' 01-access.log | sort -k2,2nr
```

## `02-users.csv`

CSV fields are `$1=id`, `$2=username`, `$3=department`, `$4=role`, `$5=status`, `$6=last_login`, `$7=failed_logins`.

### 52. Username and role, skipping header

```bash
awk -F',' 'NR > 1 {print $2, $4}' 02-users.csv
```

### 53. Active users

```bash
awk -F',' 'NR > 1 && $5 == "active"' 02-users.csv
```

### 54. Users with more than 2 failed logins

```bash
awk -F',' 'NR > 1 && $7 > 2 {print $2}' 02-users.csv
```

### 55. Count users by department

```bash
awk -F',' 'NR > 1 {count[$3]++} END {for (d in count) print d, count[d]}' 02-users.csv | sort
```

### 56. Count users by status

```bash
awk -F',' 'NR > 1 {count[$5]++} END {for (s in count) print s, count[s]}' 02-users.csv | sort
```

### 57. User with highest failed-login count

```bash
awk -F',' 'NR == 2 || $7 > max {max=$7; user=$2} END {print user, max}' 02-users.csv
```

Expected: `neha 8`

### 58. All platform department users

```bash
awk -F',' 'NR > 1 && $3 == "platform"' 02-users.csv
```

### 59. Average failed-login count

```bash
awk -F',' 'NR > 1 {sum += $7; count++} END {printf "%.2f\n", sum/count}' 02-users.csv
```

Expected: `1.58`

## `03-app.log`

Here `user` is field 6, `latency_ms` is field 7, `status` is field 8 and `error` is field 9.

### 60. Username and latency

```bash
awk '{user=$6; sub(/^user=/,"",user); latency=$7; sub(/^latency_ms=/,"",latency); print user, latency}' 03-app.log
```

### 61. Latency greater than 700 ms

```bash
awk '{latency=$7; sub(/^latency_ms=/,"",latency); if (latency > 700) print}' 03-app.log
```

### 62. Maximum latency

```bash
awk '{latency=$7; sub(/^latency_ms=/,"",latency); if (latency > max) max=latency} END {print max}' 03-app.log
```

Expected: `1600`

### 63. Average latency

```bash
awk '{latency=$7; sub(/^latency_ms=/,"",latency); sum += latency; count++} END {printf "%.2f ms\n", sum/count}' 03-app.log
```

Expected: `510.67 ms`

### 64. Count requests by status

```bash
awk '{status=$8; sub(/^status=/,"",status); count[status]++} END {for (s in count) print s, count[s]}' 03-app.log | sort -n
```

### 65. Count ERROR requests by error type

```bash
awk '$3 == "ERROR" {error=$9; sub(/^error=/,"",error); count[error]++} END {for (e in count) print e, count[e]}' 03-app.log
```

---

# Level 5 — sed

First create a safe working copy:

```bash
cp 07-nginx.conf 07-nginx.practice.conf
```

### 66. Lines containing `server`

```bash
sed -n '/server/p' 07-nginx.conf
```

### 67. First `location` block range

```bash
sed -n '/location \/ {/,/^    }/p' 07-nginx.conf
```

### 68. Replace `example.internal` in output only

```bash
sed 's/example\.internal/shop.internal/g' 07-nginx.conf
```

### 69. Replace `8080` with `9090` in output only

```bash
sed 's/8080/9090/g' 07-nginx.conf
```

### 70. Delete blank lines from output

```bash
sed '/^[[:space:]]*$/d' 07-nginx.conf
```

### 71. Delete comment lines from output

```bash
sed '/^[[:space:]]*#/d' 07-nginx.conf
```

### 72. Print only the upstream block

```bash
sed -n '/^upstream api_backend {/,/^}/p' 07-nginx.conf
```

### 73. Replace `api_backend` with `shop_backend` in a copy

```bash
sed -i 's/api_backend/shop_backend/g' 07-nginx.practice.conf
```

### 74. In-place substitution and verification

```bash
cp 07-nginx.conf 07-nginx.practice.conf
sed -i 's/example\.internal/shop.internal/g' 07-nginx.practice.conf
grep 'server_name' 07-nginx.practice.conf
```

### 75. Why test without `-i` first?

Without `-i`, `sed` prints the transformed content but does not modify the file. This lets you inspect the result before making a potentially destructive change.

---

# Level 6 — Pipes and command composition

### 76. Find ERROR lines and count them

```bash
grep ' ERROR ' 03-app.log | wc -l
```

Expected: `4`

### 77. Find ERROR users and count each user

```bash
grep ' ERROR ' 03-app.log | sed -n 's/.*user=\([^ ]*\).*/\1/p' | sort | uniq -c | sort -nr
```

### 78. Extract all 5xx status codes and count them

From access log:

```bash
awk '$5 ~ /^5/ {print $5}' 01-access.log | sort | uniq -c
```

### 79. Top 3 client IPs by request count

```bash
awk '{count[$2]++} END {for (ip in count) print count[ip], ip}' 01-access.log | sort -nr | head -n 3
```

### 80. Top 3 requested paths

```bash
awk '{count[$4]++} END {for (path in count) print count[path], path}' 01-access.log | sort -nr | head -n 3
```

### 81. Active platform usernames

```bash
awk -F',' 'NR > 1 && $3 == "platform" && $5 == "active" {print $2}' 02-users.csv
```

### 82. Services using more than 1000 MB memory

```bash
awk -F',' 'NR > 1 && $6 > 1000 {print $1, $6 "MB"}' 04-services.csv
```

### 83. Services with more than 1 restart

```bash
awk -F',' 'NR > 1 && $7 > 1 {print $1, $7}' 04-services.csv
```

### 84. Kubernetes pods that are not Running

```bash
awk -F',' 'NR > 1 && $4 != "Running" {print}' 06-k8s-pods.csv
```

### 85. Kubernetes pods with more than 0 restarts

```bash
awk -F',' 'NR > 1 && $5 > 0 {print $2, $5}' 06-k8s-pods.csv
```

---

# Level 7 — xargs and find

### 86. Every `.log` file and its line count

```bash
find . -type f -name '*.log' -print0 | xargs -0 wc -l
```

### 87. Every CSV filename

```bash
find . -type f -name '*.csv' -print
```

### 88. `.conf` files and first 3 lines

```bash
find . -type f -name '*.conf' -exec sh -c 'echo "--- $1"; head -n 3 "$1"' _ {} \;
```

### 89. Search every `.log` file for ERROR

```bash
find . -type f -name '*.log' -exec grep -n 'ERROR' {} +
```

### 90. Use xargs once per filename

```bash
find . -type f -name '*.log' -print0 | xargs -0 -n 1 wc -l
```

### 91. Why `find ... -exec` can be safer than simple `xargs`

Use `-print0` with `xargs -0` when filenames may contain spaces, quotes, or other special characters. `find -exec` avoids the separate argument-parsing pipeline and is often easier to make safe by default.

---

# Level 8 — JSON with jq

### 92. Application name

```bash
jq -r '.application' 08-app.json
```

Expected: `shop-api`

### 93. Version

```bash
jq -r '.version' 08-app.json
```

Expected: `3.2.1`

### 94. Number of replicas

```bash
jq '.replicas' 08-app.json
```

Expected: `3`

### 95. Every dependency name

```bash
jq -r '.dependencies[].name' 08-app.json
```

### 96. Dependency name and port

```bash
jq -r '.dependencies[] | "\(.name) \(.port)"' 08-app.json
```

### 97. Only healthy dependencies

```bash
jq -r '.dependencies[] | select(.healthy == true) | .name' 08-app.json
```

### 98. Redis host

```bash
jq -r '.dependencies[] | select(.name == "redis") | .host' 08-app.json
```

Expected: `cache-01`

### 99. CPU limit

```bash
jq -r '.limits.cpu' 08-app.json
```

Expected: `500m`

### 100. Is Redis caching enabled?

```bash
jq '.features.redis_cache' 08-app.json
```

Expected: `true`

---

# Level 9 — Processes and services

> These commands are intentionally environment-dependent. A minimal Docker container may not run `systemd` or expose a normal service manager.

### 101. List running processes

```bash
ps aux
```

Or:

```bash
ps -ef
```

### 102. Find processes belonging to a command

```bash
pgrep -a <command>
```

Example:

```bash
pgrep -a sleep
```

### 103. Find PID of a process

```bash
pgrep -o -f '<pattern>'
```

### 104. Start a long-running background process

```bash
sleep 300 &
```

### 105. Find its PID

Immediately after starting it:

```bash
echo $!
```

Or:

```bash
pgrep -a sleep
```

### 106. Send SIGTERM and verify it exited

```bash
kill -TERM <PID>
ps -p <PID>
```

A missing process means it exited.

### 107. SIGTERM vs SIGKILL

```bash
kill -TERM <PID>
```

asks the process to terminate and gives it an opportunity to clean up. `SIGKILL` cannot be caught or handled:

```bash
kill -KILL <PID>
```

Use `SIGKILL` only when a process will not terminate appropriately with softer signals.

### 108. Inspect a service with systemd

```bash
systemctl status <service>
```

If the container has no systemd as PID 1, this may fail. That is expected in many containers.

### 109. Inspect recent service logs

```bash
journalctl -u <service> --since '30 minutes ago'
```

### 110. `systemctl` vs `journalctl`

`systemctl` controls and queries systemd units; `journalctl` reads logs stored by the systemd journal.

---

# Level 10 — Networking

### 111. Local IP addresses

```bash
ip addr show
```

Compact form:

```bash
ip -br addr
```

### 112. Routing table

```bash
ip route
```

### 113. Listening TCP ports

```bash
ss -ltn
```

Include processes when permitted:

```bash
ss -ltnp
```

### 114. Process owning a listening port

```bash
sudo ss -ltnp
```

Or, for a specific port:

```bash
sudo lsof -iTCP:<PORT> -sTCP:LISTEN
```

### 115. Inspect DNS, TCP, TLS and HTTP with curl

```bash
curl -v https://example.com
```

Look for hostname resolution, connection establishment, TLS handshake details, request/response headers and HTTP status.

### 116. Resolve a domain with dig

```bash
dig example.com
```

Address-only output:

```bash
dig +short example.com
```

### 117. Check TCP port reachability

```bash
nc -vz <host> <port>
```

### 118. DNS failure vs TCP failure

- **DNS resolution failure:** the hostname cannot be translated into an IP address.
- **TCP connection failure:** an IP was obtained, but the TCP connection could not be established, for example because of a firewall, closed port, route problem or unavailable service.

### 119. Ping failure vs HTTP failure

`ping` tests ICMP reachability and does not test whether an HTTP service works. HTTP testing uses TCP (normally 80/443), optional TLS, and the HTTP protocol. ICMP can be blocked while HTTP works, and HTTP can fail while ICMP works.

---

# Level 11 — Storage and troubleshooting

## `09-disk-usage.txt`

### 120. Filesystem above 90%

```bash
awk 'NR > 1 && $5+0 > 90 {print}' 09-disk-usage.txt
```

Expected mount: `/var/log` at `93%`.

### 121. Filesystems above 80%

```bash
awk 'NR > 1 && $5+0 > 80 {print}' 09-disk-usage.txt
```

### 122. Mount points above 80%

```bash
awk 'NR > 1 && $5+0 > 80 {print $6}' 09-disk-usage.txt
```

### 123. Sort filesystems by usage percentage

```bash
awk 'NR > 1 {print $5, $6}' 09-disk-usage.txt | sort -n
```

### 124. `df` vs `du`

`df` reports filesystem-level space usage; `du` measures disk usage consumed by files/directories within a filesystem. Therefore `df` answers “how full is this filesystem?” while `du` helps answer “what is consuming the space?”

## On the Linux container

### 125. Filesystem usage

```bash
df -h
```

### 126. Largest top-level directory

For the current filesystem root:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

The largest entry will be near the bottom.

### 127. Block devices

```bash
lsblk
```

More detail:

```bash
lsblk -f
```

### 128. Mounted filesystems

```bash
findmnt
```

Or:

```bash
mount
```

---

# Level 12 — Permissions

Create the lab:

```bash
mkdir -p permission-lab
cd permission-lab
```

### 129. File readable/writable only by owner

```bash
touch owner-only.txt
chmod 600 owner-only.txt
```

### 130. Script executable by owner, not writable by group/others

```bash
printf '#!/usr/bin/env bash\necho hello\n' > script.sh
chmod 700 script.sh
```

`700` also prevents group/others from reading it. If the requirement is specifically “owner executable, but group/others may read but not write”, use `755`.

### 131. Numeric notation

```bash
chmod 755 script.sh
```

### 132. Symbolic notation

```bash
chmod u=rwx,go=rx script.sh
```

### 133. Change ownership

If permitted:

```bash
sudo chown <user>:<group> script.sh
```

### 134. Explain 755 and 644

- `755` = owner `rwx`, group `r-x`, others `r-x`.
- `644` = owner `rw-`, group `r--`, others `r--`.

### 135. `umask 022`

`umask 022` removes write permission for group and others from newly created files/directories. Typical defaults become `644` for files and `755` for directories.

### 136. setuid, setgid and sticky bit

- **setuid:** executable runs with the file owner's effective UID.
- **setgid:** executable runs with the file group's effective GID; on directories it also causes new files to inherit the directory's group.
- **sticky bit:** on a directory, users normally can delete/rename only files they own (or when privileged). `/tmp` is a common example.

Inspect special bits with:

```bash
ls -ld /tmp
```

---

# Level 13 — Bash

### 137. Script that prints all `.log` files

```bash
#!/usr/bin/env bash
find . -type f -name '*.log' -print
```

### 138. Script accepting filename as `$1`

```bash
#!/usr/bin/env bash
if [[ -e "$1" ]]; then
    echo "Exists: $1"
else
    echo "Not found: $1"
    exit 1
fi
```

### 139. Script checking whether a process is running

```bash
#!/usr/bin/env bash
if pgrep -x "$1" >/dev/null; then
    echo "$1 is running"
else
    echo "$1 is not running"
    exit 1
fi
```

### 140. Loop over IPs and count them

```bash
#!/usr/bin/env bash
while read -r ip; do
    echo "$ip"
done < <(awk '{print $2}' 01-access.log | sort | uniq -c | sort -nr)
```

A simpler pipeline is preferable here:

```bash
awk '{count[$2]++} END {for (ip in count) print ip, count[ip]}' 01-access.log
```

### 141. Exit 1 if `03-app.log` contains ERROR

```bash
#!/usr/bin/env bash
grep -q ' ERROR ' 03-app.log
exit $?
```

More explicit:

```bash
#!/usr/bin/env bash
if grep -q ' ERROR ' 03-app.log; then
    exit 1
fi
exit 0
```

### 142. Inspect `$?`

```bash
ls 03-app.log
echo $?
```

`0` normally means success; a non-zero value indicates failure.

### 143. `&&` and `||`

```bash
mkdir test-dir && echo 'created successfully' || echo 'creation failed'
```

### 144. Function printing disk usage

```bash
#!/usr/bin/env bash
disk_usage() {
    df -h /
}

disk_usage
```

### 145. Multiple filenames with `$@`

```bash
#!/usr/bin/env bash
for file in "$@"; do
    if [[ -e "$file" ]]; then
        echo "$file: exists"
    else
        echo "$file: missing"
    fi
done
```

---

# Level 14 — DevOps troubleshooting challenges

## Challenge A — API errors

### Failures

```bash
grep -E ' ERROR | status=429' 03-app.log
```

For only 4xx/5xx HTTP failures:

```bash
awk '{status=$8; sub(/^status=/,"",status); if (status >= 400) print}' 03-app.log
```

### Error types

```bash
awk '$3 == "ERROR" {e=$9; sub(/^error=/,"",e); count[e]++} END {for (e in count) print e, count[e]}' 03-app.log
```

### Users experiencing ERRORs

```bash
awk '$3 == "ERROR" {u=$6; sub(/^user=/,"",u); print u}' 03-app.log | sort -u
```

### Worst latency

```bash
awk '{l=$7; sub(/^latency_ms=/,"",l); if (l > max) max=l} END {print max " ms"}' 03-app.log
```

Expected: `1600 ms`.

### 4xx vs 5xx

```bash
awk '{s=$8; sub(/^status=/,"",s); if (s >= 400 && s < 500) c4++; if (s >= 500 && s < 600) c5++} END {print "4xx:", c4; print "5xx:", c5}' 03-app.log
```

For this dataset: `4xx: 1`, `5xx: 4`.

## Challenge B — Suspicious client

### Clients generating 500/503

```bash
awk '$5 >= 500 {count[$2]++} END {for (ip in count) print count[ip], ip}' 01-access.log | sort -nr
```

The suspicious client is `10.10.1.25`, with **3** failed requests.

### Endpoints hit by that client

```bash
awk '$2 == "10.10.1.25" {print $4}' 01-access.log
```

### Failed endpoints only

```bash
awk '$2 == "10.10.1.25" && $5 >= 500 {print $4, $5}' 01-access.log
```

## Challenge C — Kubernetes incident

### Unhealthy pods

```bash
awk -F',' 'NR > 1 && ($4 != "Running" || $3 != "1/1") {print}' 06-k8s-pods.csv
```

### Pods with restarts

```bash
awk -F',' 'NR > 1 && $5 > 0 {print $2, $5}' 06-k8s-pods.csv
```

### Image version for each API pod

```bash
awk -F',' 'NR > 1 && $2 ~ /^api-/ {print $2, $9}' 06-k8s-pods.csv
```

### Node hosting the failing API pod

```bash
awk -F',' 'NR > 1 && $2 ~ /^api-/ && $4 != "Running" {print $2, $8}' 06-k8s-pods.csv
```

Expected: `api-6c7d8f9b5a-e5f6g k8s-worker-01`.

### Pods without an IP

```bash
awk -F',' 'NR > 1 && $7 == "<none>" {print $2, $8}' 06-k8s-pods.csv
```

Expected: the payment pod.

## Challenge D — Service health

### High CPU

```bash
awk -F',' 'NR > 1 && $5 > 50 {print $1, $5 "%"}' 04-services.csv
```

### High memory

```bash
awk -F',' 'NR > 1 && $6 > 1000 {print $1, $6 "MB"}' 04-services.csv
```

### Services with restarts

```bash
awk -F',' 'NR > 1 && $7 > 0 {print $1, $7}' 04-services.csv
```

### Group services by owner

```bash
awk -F',' 'NR > 1 {count[$8]++} END {for (owner in count) print owner, count[owner]}' 04-services.csv | sort
```

## Challenge E — Production disk alert

### Mount requiring immediate attention

```bash
awk 'NR > 1 && $5+0 > 90 {print $6, $5}' 09-disk-usage.txt
```

Expected: `/var/log 93%`.

### What to investigate on a real server

A reasonable next investigation is:

```bash
df -h /var/log
sudo du -xhd1 /var/log 2>/dev/null | sort -h
sudo find /var/log -type f -size +500M -ls
```

Then investigate log rotation, unexpectedly noisy services, deleted-but-open files, retention policy and whether the filesystem can safely be expanded. Do not blindly delete production logs.

---

# Final test — no hints

These are deliberately compact. Try them before reading the solutions.

### 1. Find all ERROR lines

```bash
grep ' ERROR ' 03-app.log
```

### 2. Extract usernames from those errors

```bash
grep ' ERROR ' 03-app.log | sed -n 's/.*user=\([^ ]*\).*/\1/p'
```

### 3. Count errors per username

```bash
grep ' ERROR ' 03-app.log | sed -n 's/.*user=\([^ ]*\).*/\1/p' | sort | uniq -c | sort -nr
```

### 4. Average latency

```bash
awk '{l=$7; sub(/^latency_ms=/,"",l); sum+=l; count++} END {printf "%.2f ms\n", sum/count}' 03-app.log
```

Expected: `510.67 ms`.

### 5. Top two client IPs

```bash
awk '{count[$2]++} END {for (ip in count) print count[ip], ip}' 01-access.log | sort -nr | head -n 2
```

Expected top two: `10.10.1.21` and `10.10.1.23`, each with 3 requests.

### 6. Kubernetes pods that are not healthy

```bash
awk -F',' 'NR > 1 && ($3 != "1/1" || $4 != "Running") {print}' 06-k8s-pods.csv
```

### 7. Their pod names and nodes

```bash
awk -F',' 'NR > 1 && ($3 != "1/1" || $4 != "Running") {print $2, $8}' 06-k8s-pods.csv
```

### 8. Active platform users

```bash
awk -F',' 'NR > 1 && $3 == "platform" && $5 == "active" {print $2}' 02-users.csv
```

### 9. Print them alphabetically

```bash
awk -F',' 'NR > 1 && $3 == "platform" && $5 == "active" {print $2}' 02-users.csv | sort
```

Expected:

```text
himanshu
karan
priya
sneha
```

### 10. Every file with filename and line count

```bash
find . -type f -print0 | while IFS= read -r -d '' file; do
    printf '%s: ' "$file"
    wc -l < "$file"
done
```

This version handles filenames containing spaces safely.

---

# Quick command-selection guide

| Problem | First tool to consider |
|---|---|
| Locate files | `find` |
| Read beginning/end | `head`, `tail` |
| Search text | `grep` |
| Select delimited columns | `cut` |
| Transform text | `sed` |
| Field-based processing/calculation | `awk` |
| Sort values | `sort` |
| Remove/count duplicates | `uniq` |
| Count lines/words/bytes | `wc` |
| Character translation | `tr` |
| JSON | `jq` |
| Build pipelines | `\|` |
| Run commands for many files | `find -exec`, `xargs` |
| Processes | `ps`, `pgrep`, `kill` |
| Services | `systemctl`, `journalctl` |
| Network state | `ip`, `ss` |
| DNS | `dig` |
| HTTP troubleshooting | `curl` |
| Storage/filesystem | `df`, `du`, `lsblk`, `findmnt` |
| Permissions | `chmod`, `chown`, `umask` |

## Important habit

Do not ask “How can I use `awk` here?” first. Ask:

> **What information am I trying to select, transform, aggregate, or inspect — and which Unix tool is designed for that job?**

That decision-making skill is more valuable than memorizing individual one-liners.
