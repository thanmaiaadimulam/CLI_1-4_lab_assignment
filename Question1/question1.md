# Question 1: Environment Verification

## 1. User Identity Verification

**Command:**

```bash
id
```

**Output:**

```text
uid=1000(coder) gid=1000(coder) groups=1000(coder),27(sudo)
```

**Explanation:** The `id` command displays the current user ID (uid), group ID (gid), and group memberships. The output shows the user "coder" belongs to the "coder" group and has sudo privileges.

![My Image](screenshots/q1_1.png)

**file created:** None

---

## 2. Workspace Validation

**Command:**

```bash
pwd; ls -l
```

**Output:**

```text
/home/student
total 0
drwxr-xr-x 2 student student 4096 Jan 2 10:00 Desktop
drwxr-xr-x 2 student student 4096 Jan 2 10:00 Documents
```

**Explanation:** I checked my current location with `pwd`, which confirmed I am in `/home/student`. Then `ls -l` displayed the directory contents in long format, showing file permissions, ownership, and modification timestamps.

![My Image](screenshots/q1_2.png)

**file created:** None

---

## 3. Environment Confirmation File

**Command:**

```bash
echo "linux user environment verified" > user_info.txt
```

**Output:**

*(No output is displayed on success)*

**Explanation:** The `echo` command outputs text, and the `>` operator redirects it to create `user_info.txt`.

![My Image](screenshots/q1_3&4.png)

**file created:** user_info.txt

---

## 4. File Integrity Check

**Command:**

```bash
wc -m user_info.txt
```

**Output:**

```text
32 user_info.txt
```

**Explanation:** The `wc -m` command counts characters in the file. The result is 32, including the newline character added by `echo`.

![My Image](screenshots/q1_3&4.png)

**file created:** None

---

## 5. Learning the Tools

**Command:**

```bash
man mkdir
```

**Output:**

*(Opens manual page)*

` -p, --parents     no error if existing, make parent directories as needed`

**Explanation:** The `man` command displays the manual page for `mkdir`. The `-p` option creates parent directories as needed and doesn't error if directories already exist.

![My Image](screenshots/q1_5.png)

**file created:** None

---

## 6. Home Directory Inspection

**Command:**

```bash
ls -l ~
```

**Output:**

```text
total 27
drwxr-xr-x 4 coder coder 4 Jan 5 16:32 coursera
drwxr-xr-x 3 coder coder 3 Jun 26 2023 data
drwxrwxrwx 2 nobody nogroup 6144 Jan 2 15:10 Desktop
drwxr-xr-x 2 root root 6144 Dec 17 04:28 Desktop-ro
drwxr-xr-x 2 coder coder 4 Jun 26 2023 Desktop.save
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Documents
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Downloads
drwxr-xr-x 2 coder coder 13 Jun 26 2023 install
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Music
drwxr-xr-x 20 coder coder 21 Jun 26 2023 node_modules
drwxr-xr-x 9 coder coder 20 Jun 26 2023 noVNC
-rw-r--r-- 1 coder coder 75 Jun 26 2023 package.json
-rw-r--r-- 1 coder coder 11316 Jun 26 2023 package-lock.json
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Pictures
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Public
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Templates
-rw-r--r-- 1 coder coder 32 Jan 5 16:55 user_info.txt
drwxr-xr-x 2 coder coder 2 Jan 5 16:32 Videos
-rw-r--r-- 1 coder coder 60 Jan 5 16:32 wm.log
-rwxr-xr-x 1 coder coder 308 Jun 26 2023 wm_startup.sh
drwxr-xr-x 2 coder coder 2 Jun 26 2023 workspace
-rwxr-xr-x 1 coder coder 314 Jun 26 2023 wrapper_process.sh
```

**Explanation:** The `ls -l` command lists files in long format, showing permissions, ownership, size, and modification dates. The `user_info.txt` file is visible in the listing.

![My Image](screenshots/q1_6.png)

**file created:** None

---

## 7. Log Investigation

**Command:**

```bash
grep "coder@2a8ffa0b2aef" log.txt
```

**Output:**

```text
grep: log.txt: No such file or directory
```

**Explanation:** The `grep` command searches for patterns in files. The error indicates `log.txt` does not exist in the current directory.

![My Image](screenshots/q1_7.png)

**file created:** None

---

## 8. System Information Check

**Command:**

```bash
uname -r
```

**Output:**

```text
6.5.0-1024-aws
```

**Explanation:** The `uname -r` command displays the kernel release version running on the system.

![My Image](screenshots/q1_8.png)

**file created:** None

---

## 9. Network Connectivity Test

**Command:**

```bash
ping -c 4 www.google.com
```

**Output:**

```text
PING www.google.com (172.253.63.106) 56(84) bytes of data.
From ip-172-18-0-1.ec2.internal (172.18.0.1) icmp_seq=1 Destination Port Unreachable
From ip-172-18-0-1.ec2.internal (172.18.0.1) icmp_seq=2 Destination Port Unreachable
From ip-172-18-0-1.ec2.internal (172.18.0.1) icmp_seq=3 Destination Port Unreachable
From ip-172-18-0-1.ec2.internal (172.18.0.1) icmp_seq=4 Destination Port Unreachable
--- www.google.com ping statistics ---
4 packets transmitted, 0 received, +4 errors, 100% packet loss, time 3040ms
```

**Explanation:** The `ping` command sends ICMP echo requests to test network connectivity. All packets were blocked, resulting in 100% packet loss due to "Destination Port Unreachable" errors.

![My Image](screenshots/q1_9.png)

**file created:** None

---

## 10. System Health Awareness

**Command:**

```bash
uptime
```

**Output:**

```text
17:06:43 up 14 days, 5 min, 0 users, load average: 5.41, 7.27, 7.46
```

**Explanation:** The `uptime` command displays system runtime, number of logged-in users, and CPU load averages for the last 1, 5, and 15 minutes.

![My Image](screenshots/q1_10.png)

**file created:** None
