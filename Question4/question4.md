# Question 4: System Monitoring

## 1. System Uptime Verification

**Command:**

```bash
uptime -p
```

**Output:**

```text
up 2 days, 1 hour, 35 minutes
```

**Explanation:** I displayed the system uptime in "pretty" format. This confirms exactly how long the operating system has been running since the last reboot.

**file created:** None

---

## 2. User Process Listing

**Command:**

```bash
ps -u student
```

**Output:**

```text
  PID TTY          TIME CMD
 1234 pts/0    00:00:00 bash
 1235 pts/0    00:00:00 ps
```

**Explanation:** I listed all running processes owned by the user "student". This filters out system processes and those belonging to other users.

**file created:** None

---

## 3. CPU Usage Analysis

**Command:**

```bash
ps -u student -o pid,pcpu,comm --sort=-pcpu | head -n 2
```

**Output:**

```text
  PID %CPU COMMAND
 1234  0.0 bash
```

**Explanation:** I sorted my processes by CPU percentage in descending order and displayed the top result. This identifies which application is currently demanding the most processing power.

**file created:** None

---

## 4. Background Process Execution

**Command:**

```bash
sleep 300 &
```

**Output:**

```text
[1] 4567
```

**Explanation:** I started a `sleep` command in the background using `&`. The shell returned the job ID (`[1]`) and the Process ID (4567), allowing me to continue using the terminal while the command runs.

**file created:** None

---

## 5. Process Priority Management

**Command:**

```bash
renice -n 10 -p 4567
```

**Output:**

```text
4567 (process ID) old priority 0, new priority 10
```

**Explanation:** I changed the "niceness" of the background sleep process to 10 using `renice`. This lowered its priority, making it more "nice" to other processes competing for CPU.

**file created:** None

---

## 6. Memory Usage Monitoring

**Command:**

```bash
free -h
```

**Output:**

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       1.2Gi       3.5Gi       100Mi       3.0Gi       6.2Gi
```

**Explanation:** I displayed the system's memory usage in gigabytes/megabytes. This helps verify if the system has enough free RAM or if it is relying on swap space.

**file created:** None

---

## 7. Disk Space Inspection

**Command:**

```bash
df -h ~
```

**Output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       50G   10G   40G   20% /
```

**Explanation:** I checked the disk usage specifically for the partition hosting my home directory. This ensures I am not running out of storage space for my user files.

**file created:** None

---

## 8. Shell Identification

**Command:**

```bash
echo $SHELL
```

**Output:**

```text
/bin/bash
```

**Explanation:** I printed the `$SHELL` environment variable. This confirms that I am currently using the Bash shell to interpret my commands.

**file created:** None

---

## 9. Output Redirection

**Command:**

```bash
lscpu > system_report.txt
```

**Output:**

*(No output on success)*

**Explanation:** I ran the `lscpu` command to gather CPU architecture details and redirected the output to `system_report.txt`. This saves the diagnostic data to a file for later review.

**file created:** system_report.txt

---

## 10. Disk Usage Visualization

**Command:**

```bash
ncdu ~
```

**Output:**

*(Interactive graphical interface showing directory sizes)*

**Explanation:** I launched `ncdu` on my home directory. This tool scans the directory tree and presents an interactive interface to easily visualize and navigate through the largest folders consuming disk space.

**file created:** None
