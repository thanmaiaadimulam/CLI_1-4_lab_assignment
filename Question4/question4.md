# Question 4: System Monitoring

## 1. System Uptime Verification

**Command:**

```bash
uptime -p
```

**Output:**

```text
up 2 weeks, 6 days, 48 minutes
```

**Explanation:** Displays system uptime in "pretty" format showing how long the system has been running since the last reboot.

![My Image](screenshots/q4_1.png)

**file created:** None

---

## 2. User Process Listing

**Command:**

```bash
ps -u coder
```

**Output:**

```text
  PID TTY          TIME CMD
    1 ?        00:00:00 vnc_startup.sh
   13 ?        00:00:00 bash
   27 ?        00:00:00 python
   38 ?        00:00:01 Xvnc
   45 ?        00:00:00 python
   48 ?        00:00:00 sh
   57 ?        00:00:00 sh
   74 ?        00:00:00 dbus-launch
   76 ?        00:00:00 dbus-daemon
   85 ?        00:00:00 xfwm4
   97 ?        00:00:00 dbus-launch
   98 ?        00:00:00 dbus-daemon
  106 ?        00:00:00 ssh-agent
  119 ?        00:00:00 xfconfd
  120 ?        00:00:00 xfce4-session
  123 ?        00:00:00 xfconfd
  127 ?        00:00:00 gpg-agent
  133 ?        00:00:00 xfce4-panel
  135 ?        00:00:00 Thunar
  137 ?        00:00:00 xfdesktop
  142 ?        00:00:00 xfsettingsd
  151 ?        00:00:00 pulseaudio
  160 ?        00:00:00 gvfsd
  175 ?        00:00:00 panel-2-actions
  182 ?        00:00:00 gvfs-udisks2-vo
  189 ?        00:00:00 gvfsd-metadata
  193 ?        00:00:00 gvfsd-trash
  246 ?        00:00:00 at-spi-bus-laun
  251 ?        00:00:00 dbus-daemon
  253 ?        00:00:00 at-spi2-registr
  258 ?        00:00:00 xfce4-terminal
  262 pts/0     00:00:00 bash
  274 ?        00:00:18 firefox
  387 ?        00:00:00 file:// Content
  411 ?        00:00:00 WebExtensions
  479 ?        00:00:00 Web Content
  502 ?        00:00:00 Privileged Cont
  529 ?        00:00:00 Web Content
  584 ?        00:00:00 Web Content
  666 pts/0     00:00:00 ps
```

**Explanation:** Lists all running processes owned by the user "coder", filtering out system processes and those belonging to other users.

![My Image](screenshots/q4_2.png)

**file created:** None

---

## 3. CPU Usage Analysis

**Command:**

```bash
ps -u coder -o pid,pcpu,comm --sort=-pcpu | head -n 2
```

**Output:**

```text
  PID %CPU COMMAND
  274  8.8 firefox
```

**Explanation:** Sorts processes by CPU percentage in descending order and displays the top process to identify which application is consuming the most CPU.

![My Image](screenshots/q4_3.png)

**file created:** None

---

## 4. Background Process Execution

**Command:**

```bash
sleep 300 &
```

**Output:**

```text
[1] 712
```

**Explanation:** Starts a `sleep` command in the background using `&`. The shell returns the job ID (`[1]`) and the Process ID (712), allowing continued terminal use while the command runs.

![My Image](screenshots/q4_4-9.png)

**file created:** None

---

## 5. Process Priority Management

**Command:**

```bash
renice -n 10 -p 712
```

**Output:**

```text
712 (process ID) old priority 0, new priority 10
```

**Explanation:** Changes the "niceness" of the background sleep process to 10 using `renice`, lowering its priority to be more "nice" to other processes competing for CPU.

![My Image](screenshots/q4_4-9.png)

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
Mem:           249G        130G         15G        414M        103G        116G
Swap:          8.0G        8.7M        8.0G
```

**Explanation:** Displays system memory usage in human-readable format to verify available RAM and swap space usage.

![My Image](screenshots/q4_4-9.png)

**file created:** None

---

## 7. Disk Space Inspection

**Command:**

```bash
df -h ~
```

**Output:**

```text
Filesystem                                          Size  Used Avail Use% Mounted on
dockerPool/9027eeaf4359982261c55eaba530899fa04bd49661ec0c5ce29bf7daec3e6ded  13G  3.7G  9.3G  29% /
```

**Explanation:** Checks disk usage for the partition hosting the home directory to verify available storage space.

![My Image](screenshots/q4_4-9.png)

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

**Explanation:** Prints the `$SHELL` environment variable to confirm the current shell being used to interpret commands.

![My Image](screenshots/q4_4-9.png)

**file created:** None

---

## 9. Output Redirection

**Command:**

```bash
lscpu > system_report.txt
```

**Output:**

*(No output on success)*

**Explanation:** Runs `lscpu` to gather CPU architecture details and redirects the output to `system_report.txt` for later review.

![My Image](screenshots/q4_4-9.png)

**file created:** system_report.txt

---

## 10. Disk Usage Visualization

**Command:**

```bash
du -h --max-depth=1 | sort -hr
```

**Output:**

```text
39M /home/coder
26M /home/coder/.cache
4.4M /home/coder/.mozilla
3.1M /home/coder/noVNC
2.2M /home/coder/node_modules
1.8M /home/coder/.npm
1.3M /home/coder/.local
342K /home/coder/.config
16K /home/coder/Desktop
14K /home/coder/install
13K /home/coder/Desktop.save
10K /home/coder/data
9.0K /home/coder/.vnc
4.5K /home/coder/coursera
4.0K /home/coder/.gnupg
4.0K /home/coder/Desktop-ro
2.0K /home/coder/.dbus
1.0K /home/coder/.java
512 /home/coder/workspace
512 /home/coder/Videos
512 /home/coder/Templates
512 /home/coder/Public
512 /home/coder/Pictures
512 /home/coder/Music
512 /home/coder/.gvfs
512 /home/coder/.eclipse
512 /home/coder/Downloads
512 /home/coder/Documents
```

**Explanation:** Lists disk usage of directories in the home directory, limited to one level deep, sorted by size in descending order to identify the largest folders consuming disk space.

![My Image](screenshots/q4_10.png)

**file created:** None