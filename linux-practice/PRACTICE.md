# Linux Practice Questions

## Rules

- Do not use `awk` for every problem. First decide which tool is appropriate.
- Try to solve each task in one pipeline before writing a script.
- Do not search for the exact answer. Search documentation only for syntax you genuinely don't know.
- After solving, explain in one sentence why your command works.
- For destructive commands such as `rm`, `sed -i`, `kill`, or `chown`, practice on copies.

---

# Level 1 — Navigation and file inspection

Using the practice directory itself:

1. Print your current working directory.
2. List all files, including hidden files, with human-readable sizes.
3. Display the first 5 lines of `01-access.log`.
4. Display the last 5 lines of `01-access.log`.
5. Follow a copy of `03-app.log` with `tail -f`, then append a new log line from another shell.
6. Identify the file types of all datasets.
7. Display detailed metadata for `08-app.json` using `stat`.
8. Find every `.log` file below the current directory.
9. Find files larger than 1 KB.
10. Find all files modified within the last day.

---

# Level 2 — grep

Using `01-access.log`:

11. Show all HTTP 500 responses.
12. Show all 4xx responses.
13. Show all 5xx responses.
14. Show all `/products` requests.
15. Show all requests from IP `10.10.1.25`.
16. Count how many 500 responses exist.
17. Show matching lines with line numbers.
18. Exclude all successful `200` responses.
19. Match both `500` and `503` using one command.
20. Show 2 lines of context around every 500 response.

Using `03-app.log`:

21. Show only ERROR entries.
22. Show WARN and ERROR entries.
23. Find every occurrence of `timeout` regardless of case.
24. Count ERROR lines.
25. Show only lines containing `database_timeout`.
26. Show lines where the request status is `429`.

---

# Level 3 — cut, sort, uniq, wc, tr

Using `02-users.csv`:

27. Print only usernames.
28. Print usernames and departments.
29. Count total users excluding the header.
30. List all departments in alphabetical order.
31. Count users per department.
32. List unique roles.
33. Count users per role.
34. Convert usernames to uppercase.
35. Count active vs inactive vs locked users.
36. Sort users by username.
37. Sort by the failed-logins column numerically.

Using `01-access.log`:

38. Extract only client IPs.
39. Count requests per client IP.
40. Count requests per HTTP status code.
41. List status codes in numeric order.
42. Extract requested paths and count the most frequent paths.

---

# Level 4 — awk

Using `01-access.log`:

43. Print timestamp, IP and status code only.
44. Print the client IP and request path.
45. Print only requests with status >= 500.
46. Count the number of 200 responses.
47. Count requests by HTTP status code.
48. Calculate the average response size.
49. Find the largest response size.
50. Print the IPs that generated a 500 response.
51. Count requests per IP.

Using `02-users.csv`:

52. Print username and role, skipping the header.
53. Print only active users.
54. Print usernames of users with more than 2 failed logins.
55. Count users by department.
56. Count users by status.
57. Find the user with the highest failed-login count.
58. Print all platform department users.
59. Calculate the average failed-login count.

Using `03-app.log`:

60. Print username and latency for every request.
61. Print requests with latency greater than 700 ms.
62. Find the maximum latency.
63. Calculate the average latency.
64. Count requests by status code.
65. Count ERROR requests by error type.

---

# Level 5 — sed

Make a copy of `07-nginx.conf` before modifying it.

66. Print only lines containing `server`.
67. Print only lines from the first `location` block range.
68. Replace `example.internal` with `shop.internal` in output only.
69. Replace every occurrence of `8080` with `9090` in output only.
70. Delete blank lines from output.
71. Delete lines containing comments if you add comments to a copy.
72. Print only the upstream block.
73. Replace `api_backend` with `shop_backend` in a copy.
74. Perform a substitution in-place, then verify with `grep`.
75. Explain why testing a `sed` command without `-i` first is safer.

---

# Level 6 — pipes and command composition

76. Find all ERROR lines and count them.
77. Find all ERROR users and count each user.
78. Extract all 5xx status codes and count them.
79. Find the top 3 client IPs by request count.
80. Find the top 3 requested paths.
81. Find all active users in the platform department and print only their usernames.
82. Find services using more than 1000 MB memory.
83. Find services with more than 1 restart.
84. Find Kubernetes pods that are not `Running`.
85. Find Kubernetes pods with more than 0 restarts.

---

# Level 7 — xargs and find

86. Find every `.log` file and print its line count.
87. Find every CSV file and print its filename.
88. Find files named `*.conf` and display their first 3 lines.
89. Find all `.log` files and search them for `ERROR`.
90. Use `xargs` to run a command once for each filename.
91. Explain why `find ... -exec` can sometimes be safer than a simple `xargs` pipeline.

---

# Level 8 — JSON with jq

Using `08-app.json`:

92. Print the application name.
93. Print the version.
94. Print the number of replicas.
95. Print every dependency name.
96. Print dependency name and port.
97. Print only healthy dependencies.
98. Print the host of Redis.
99. Print the CPU limit.
100. Determine whether Redis caching is enabled.

---

# Level 9 — processes and services

Use your Linux container or a disposable test process.

101. List all running processes.
102. Find processes belonging to a specific command.
103. Find the PID of a process.
104. Start a long-running process in the background.
105. Find its PID.
106. Send SIGTERM and verify that it exited.
107. Start it again and compare SIGTERM with SIGKILL conceptually.
108. If your container uses systemd, inspect a service with `systemctl status`.
109. Use `journalctl` to inspect a service's recent logs.
110. Explain the difference between `systemctl` and `journalctl`.

---

# Level 10 — networking

111. Display all local IP addresses.
112. Display the routing table.
113. Show listening TCP ports.
114. Identify which process owns a listening port.
115. Use `curl -v` against a reachable HTTP/HTTPS endpoint and identify DNS, TCP, TLS and HTTP information.
116. Resolve a domain using `dig`.
117. Check whether a TCP port is reachable with `nc`.
118. Explain the difference between DNS resolution failure and TCP connection failure.
119. Explain the difference between `ping` failure and HTTP failure.

---

# Level 11 — storage and troubleshooting

Using `09-disk-usage.txt`:

120. Find the filesystem above 90% usage.
121. Find all filesystems above 80% usage.
122. Print only mount points above 80% usage.
123. Sort the filesystems by usage percentage.
124. Explain why `df` and `du` answer different questions.

On your Linux container:

125. Check filesystem usage.
126. Find the largest top-level directory.
127. Check block devices with `lsblk`.
128. Identify mounted filesystems.

---

# Level 12 — permissions

Create a temporary directory called `permission-lab`.

129. Create a file readable/writable only by its owner.
130. Create a script that is executable by the owner but not writable by group/others.
131. Set permissions using numeric notation.
132. Set the same permissions using symbolic notation.
133. Change file ownership if your container allows it.
134. Explain `755` and `644` without looking at notes.
135. Explain what `umask 022` does.
136. Investigate the meaning of setuid, setgid and sticky bit.

---

# Level 13 — Bash

137. Write a script that prints all `.log` files.
138. Write a script that accepts a filename as `$1` and reports whether it exists.
139. Write a script that checks whether a service/process is running.
140. Write a script that loops over the IPs in `01-access.log` and counts them.
141. Write a script that exits with code 1 if `03-app.log` contains an ERROR.
142. Use `$?` to inspect the exit status of a command.
143. Use `&&` and `||` to create a simple success/failure check.
144. Write a script with a function that prints disk usage.
145. Write a script that accepts multiple filenames using `$@`.

---

# Level 14 — DevOps troubleshooting challenges

## Challenge A — API errors

You are told: "The API is intermittently failing."

Use `03-app.log` to determine:

- how many failures exist
- which error types occur
- which users experienced failures
- the worst latency
- whether the failures are 5xx or 4xx

Do not manually count them.

## Challenge B — suspicious client

Using `01-access.log`:

- find the client generating 500/503 responses
- count its failed requests
- identify which endpoints it hit

## Challenge C — Kubernetes incident

Using `06-k8s-pods.csv`:

- find unhealthy pods
- find pods with restarts
- identify the image version used by each API pod
- identify the node hosting the failing API pod
- identify pods without an IP

## Challenge D — service health

Using `04-services.csv`:

- find services with high CPU
- find services with high memory
- find services with restarts
- group services by owner

## Challenge E — production disk alert

Using `09-disk-usage.txt`:

> "Production is alerting for disk usage."

Identify the mount point requiring immediate attention and explain what you would investigate next on a real server.

---

# Final test — no hints

Without opening `NOTES.md`, solve these from memory:

1. Find all ERROR lines in `03-app.log`.
2. Extract the usernames from those errors.
3. Count errors per username.
4. Find the average latency of all requests.
5. Find the top two client IPs in `01-access.log`.
6. Find all Kubernetes pods that are not healthy.
7. Extract their pod names and nodes.
8. Find active platform users from `02-users.csv`.
9. Print their usernames alphabetically.
10. Find every file in the lab and produce a one-line report containing filename and line count.

If you can solve these without repeatedly checking syntax, you're moving from **command memorization → Linux operational skill**.
