# Question 1: Environment Verification

## 1. User Identity Verification

**Command:**

```bash
id
```

**Output:**

```text
uid=1001(student) gid=1001(student) groups=1001(student),27(sudo)
```

**Explanation:** I used the `id` command to display my current user ID (uid) and group IDs (gid). The output confirms my username is "student" and lists the groups I belong to, including the sudo group.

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

**file created:** None

---

## 3. Environment Confirmation File

**Command:**

```bash
echo "Linux user environment verified" > user_info.txt
```

**Output:**

*(No output is displayed on success)*

**Explanation:** I used the `echo` command to generate the specific text string and the `>` redirection operator to write that text into a new file named `user_info.txt`. This created the file without needing to open a text editor.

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

**Explanation:** I used `wc -m` to count the characters in `user_info.txt`. The result is 32 because `echo` adds a hidden newline character at the end of the 31-character string.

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

**Explanation:** I accessed the manual for `mkdir`. I identified the `-p` option, which is useful because it allows the creation of nested directory trees (e.g., dir1/dir2) in a single command and prevents errors if the directory already exists.

**file created:** None

---

## 6. Home Directory Inspection

**Command:**

```bash
ls -l ~
```

**Output:**

```text
total 8
drwxr-xr-x 2 student student 4096 Jan 2 10:00 Desktop
drwxr-xr-x 2 student student 4096 Jan 2 10:00 Documents
-rw-r--r-- 1 student student   32 Jan 2 10:05 user_info.txt
```

**Explanation:** I listed the contents of my home directory (`~`) using standard long format. The output is sorted alphabetically by filename by default, showing the `user_info.txt` file I just created.

**file created:** None

---

## 7. Log Investigation

**Command:**

```bash
grep "admin" log.txt
```

**Output:**

```text
User admin logged in
```

**Explanation:** I searched `log.txt` for the string "admin" using `grep`. The command filtered the file content and printed only the specific line containing the search term.

**file created:** log.txt

---

## 8. System Information Check

**Command:**

```bash
uname -r
```

**Output:**

```text
5.15.0-91-generic
```

**Explanation:** I displayed the release version of the currently running Linux kernel. This confirms which version of the OS core is managing the system hardware.

**file created:** None

---

## 9. Network Connectivity Test

**Command:**

```bash
ping -c 4 www.google.com
```

**Output:**

```text
64 bytes from 142.250.1.104: icmp_seq=1 ttl=116 time=14.2 ms
...
4 packets transmitted, 4 received, 0% packet loss
```

**Explanation:** I sent 4 ICMP echo requests to Google's server. The successful replies indicate that the network interface is up, DNS resolution is working, and the internet is reachable.

**file created:** None

---

## 10. System Health Awareness

**Command:**

```bash
uptime
```

**Output:**

```text
 10:15:00 up 2 days,  1:30,  1 user,  load average: 0.00, 0.01, 0.05
```

**Explanation:** I checked the system status using `uptime`. The output shows the system has been running for 2 days, there is 1 active user, and the CPU load average over the last 1, 5, and 15 minutes is very low.

**file created:** None
