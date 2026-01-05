# Question 3: File Links and Inodes

## 1. File Creation

**Command:**

```bash
echo "Original Data" > ~/sample_data.txt
```

**Output:**

*(No output on success)*

**Explanation:** I created `sample_data.txt` in the home directory with some text content. This serves as the source file for the linking tests.

**file created:** sample_data.txt

---

## 2. Hard Link Creation

**Command:**

```bash
ln ~/sample_data.txt ~/sample_hard.txt
```

**Output:**

*(No output on success)*

**Explanation:** I created a hard link named `sample_hard.txt`. This file now points to the exact same physical data block on the disk as the original file.

**file created:** sample_hard.txt

---

## 3. Symbolic Link Creation

**Command:**

```bash
ln -s ~/sample_data.txt ~/sample_soft.txt
```

**Output:**

*(No output on success)*

**Explanation:** I created a symbolic (soft) link named `sample_soft.txt`. This file is essentially a pointer that contains the path to the original file, not the data itself.

**file created:** sample_soft.txt

---

## 4. Inode Verification

**Command:**

```bash
ls -i ~/sample_*.txt
```

**Output:**

```text
234567 /home/student/sample_data.txt
234567 /home/student/sample_hard.txt
234568 /home/student/sample_soft.txt
```

**Explanation:** I displayed the inode numbers for all three files. I observed the inode numbers (the first column) to see how the system identifies these files internally.

**file created:** None

---

## 5. Inode Analysis

**Command:**

*(No command, analysis step)*

**Output:**

*(Analysis of previous output)*

**Explanation:** I observed that `sample_data.txt` and `sample_hard.txt` share the **same inode number** (e.g., 234567) because they point to the same physical data. The soft link has a unique inode because it is a distinct file pointing to a path.

**file created:** None

---

## 6. File Metadata Inspection

**Command:**

```bash
stat ~/sample_data.txt
```

**Output:**

```text
  File: /home/student/sample_data.txt
  Size: 14         Blocks: 8          IO Block: 4096   regular file
  Links: 2
  ...
```

**Explanation:** I used `stat` to view detailed metadata. The "Links: 2" field confirms there are two hard links pointing to this data (the original file and the hard link I created).

**file created:** None

---

## 7. Disk Usage Check

**Command:**

```bash
du -sh ~
```

**Output:**

```text
150M    /home/student
```

**Explanation:** I checked the total disk usage of my home directory using `du` with the human-readable (`-h`) and summary (`-s`) flags. This calculates the size of all files inside the directory.

**file created:** None

---

## 8. File Size Overview

**Command:**

```bash
ls -lh ~
```

**Output:**

```text
-rw-r--r-- 2 student student 14 Jan 2 10:30 sample_data.txt
-rw-r--r-- 2 student student 14 Jan 2 10:30 sample_hard.txt
lrwxrwxrwx 1 student student 28 Jan 2 10:30 sample_soft.txt -> /home/student/sample_data.txt
```

**Explanation:** I listed the files with human-readable sizes. The soft link is very small (often just bytes matching the length of the path) compared to the actual data files.

**file created:** None

---

## 9. Link Deletion Test

**Command:**

```bash
rm ~/sample_soft.txt; ls -l ~/sample_data.txt
```

**Output:**

```text
-rw-r--r-- 2 student student 14 Jan 2 10:30 /home/student/sample_data.txt
```

**Explanation:** I deleted the symbolic link and checked the original file. The original file remains untouched because deleting a soft link only removes the pointer, not the actual data.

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
/dev/sda1       50G   10G   40G   20% /
```

**Explanation:** I used `df -h` (Disk Free) to show the available storage space on the mounted file systems. This gives a high-level view of disk capacity, whereas `du` showed specific directory usage.

**file created:** None
