# Question 3: File Links and Inodes

## 1. File Creation

**Command:**

```bash
echo "Original Data" > ~/sample_data.txt
```

**Output:**

*(No output on success)*

**Explanation:** Created `sample_data.txt` in the home directory with text content as the source file for linking tests.

![My Image](screenshots/q3_1-7.png)

**file created:** sample_data.txt

---

## 2. Hard Link Creation

**Command:**

```bash
ln ~/sample_data.txt ~/sample_hard.txt
```

**Output:**

*(No output on success)*

**Explanation:** Created a hard link `sample_hard.txt` that points to the same physical data block as the original file.

![My Image](screenshots/q3_1-7.png)

**file created:** sample_hard.txt

---

## 3. Symbolic Link Creation

**Command:**

```bash
ln -s ~/sample_data.txt ~/sample_soft.txt
```

**Output:**

*(No output on success)*

**Explanation:** Created a symbolic link `sample_soft.txt` that contains a path pointer to the original file, not the data itself.

![My Image](screenshots/q3_1-7.png)

**file created:** sample_soft.txt

---

## 4. Inode Verification

**Command:**

```bash
ls -i ~/sample_*.txt
```

**Output:**

```text
232840 /home/coder/sample_data.txt
230035 /home/coder/sample_soft.txt
232840 /home/coder/sample_hard.txt
```

**Explanation:** Displayed inode numbers for all three files. The original file and hard link share the same inode (232840), while the symbolic link has a different inode (230035).

![My Image](screenshots/q3_1-7.png)

**file created:** None

---

## 5. Inode Analysis

**Command:**

*(No command, analysis step)*

**Output:**

*(Analysis of previous output)*

**Explanation:** `sample_data.txt` and `sample_hard.txt` share the same inode number (232840) because they point to the same physical data. The soft link has a unique inode because it is a distinct file pointing to a path.

![My Image](screenshots/q3_1-7.png)

**file created:** None

---

## 6. File Metadata Inspection

**Command:**

```bash
stat ~/sample_data.txt
```

**Output:**

```text
  File: /home/coder/sample_data.txt
  Size: 14               Blocks: 2          IO Block: 512   regular file
Device: 67h/103d      Inode: 232840       Links: 2
Access: (0644/-rw-r--r--)  Uid: ( 1000/ coder)   Gid: ( 1000/ coder)
Access: 2026-01-05 17:40:16.773289210 +0000
Modify: 2026-01-05 17:40:16.773289210 +0000
Change: 2026-01-05 17:41:32.749704382 +0000
 Birth: -
```

**Explanation:** Used `stat` to view detailed metadata. The "Links: 2" field confirms there are two hard links pointing to this data (the original file and the hard link).

![My Image](screenshots/q3_6.png)

**file created:** None

---

## 7. Disk Usage Check

**Command:**

```bash
du -sh ~
```

**Output:**

```text
39M /home/coder
```

**Explanation:** Checked total disk usage of the home directory using `du` with human-readable (`-h`) and summary (`-s`) flags.

![My Image](screenshots/q3_1-7.png)

**file created:** None

---

## 8. File Size Overview

**Command:**

```bash
ls -lh ~
```

**Output:**

```text
-rw-r--r-- 2 coder coder 14 Jan 5 17:40 sample_data.txt
-rw-r--r-- 2 coder coder 14 Jan 5 17:40 sample_hard.txt
lrwxrwxrwx 1 coder coder 28 Jan 5 17:24 sample_soft.txt -> /home/coder/sample_data.txt
```

**Explanation:** Listed files with human-readable sizes. The soft link is small (bytes matching the path length) compared to the actual data files.

![My Image](screenshots/q3_8.png)

**file created:** None

---

## 9. Link Deletion Test

**Command:**

```bash
rm ~/sample_soft.txt; ls -l ~/sample_data.txt
```

**Output:**

```text
-rw-r--r-- 2 coder coder 14 Jan 5 17:40 /home/coder/sample_data.txt
```

**Explanation:** Deleted the symbolic link and checked the original file. The original file remains untouched because deleting a soft link only removes the pointer, not the actual data.

![My Image](screenshots/q3_9-10.png)

**file created:** None

---

## 10. Disk Utility Demonstration

**Command:**

```bash
df -h
```

**Output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
dockerPool/44e7c7cb37921273f11663ef5be94a59761cce7b43f16e5a9d4a191eadccc9ad
                13G  3.7G  9.3G  29% /
tmpfs           64M     0   64M   0% /dev
shm             64M     0   64M   0% /dev/shm
dockerPool     249G  6.8G  242G   3% /etc/hosts
fs-096477e837a108781.efs.us-east-1.amazonaws.com:/workspaces/fkmbpecglzbo/volumes/DByYRL0a/files
               8.0E   77T  8.0E   1% /home/coder/Desktop
fs-096477e837a108781.efs.us-east-1.amazonaws.com:/templates/iTq0PTcr/v1/files
               8.0E   77T  8.0E   1% /home/coder/Desktop-ro
devtmpfs       125G     0  125G   0% /dev/tty
tmpfs          125G     0  125G   0% /proc/acpi
tmpfs          125G     0  125G   0% /proc/scsi
tmpfs          125G     0  125G   0% /sys/firmware
```

**Explanation:** Used `df -h` to show available storage space on mounted file systems, providing a high-level view of disk capacity.

![My Image](screenshots/q3_9-10.png)

**file created:** None
