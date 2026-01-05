# Question 2: Project Workspace Setup

## 1. Project Workspace Setup

**Command:**

```bash
mkdir ~/documents
```

**Output:**

*(No output on success)*

**Explanation:** Created directory `documents` in home directory.

![My Image](screenshots/q2_1&2.png)

**file created:** None

---

## 2. File Creation

**Command:**

```bash
cd ~/document; touch plan.txt
```

**Output:**

```text
bash: cd: /home/coder/document: No such file or directory
```

**Explanation:** Attempted to change directory to `~/document` (typo) and create `plan.txt`, but the directory doesn't exist.

**file created:** None

---

**Command:**

```bash
cd ~/documents
```

**Output:**

*(No output on success)*

**Explanation:** Changed directory to `~/documents` (corrected).

**file created:** None

---

**Command:**

```bash
touch plan.txt
```

**Output:**

*(No output on success)*

**Explanation:** Created empty file `plan.txt`.

![My Image](screenshots/q2_1&2.png)

**file created:** plan.txt

---

## 3. Content Addition

**Command:**

```bash
echo "Draft project timeline:
> 
> Phase 1 starts Monday." > plan.txt
```

**Output:**

*(No output on success)*

**Explanation:** Added multi-line text to `plan.txt` using output redirection.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 4. File Metadata Verification

**Command:**

```bash
ls -l plan.txt
```

**Output:**

```text
-rw-r--r-- 1 coder coder 48 Jan 5 17:17 plan.txt
```

**Explanation:** Displayed file metadata showing owner, permissions, size, and modification time.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 5. File Duplication

**Command:**

```bash
cp plan.txt plan_copy.txt
```

**Output:**

*(No output on success)*

**Explanation:** Created copy of `plan.txt` as `plan_copy.txt`.

![My Image](screenshots/q2_3-9.png)

**file created:** plan_copy.txt

---

## 6. Directory Renaming

**Command:**

```bash
cd ..; mv documents project_documents
```

**Output:**

*(No output on success)*

**Explanation:** Navigated to parent directory and renamed `documents` to `project_documents`.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 7. Archival Structure

**Command:**

```bash
mkdir project_documents/archive
```

**Output:**

*(No output on success)*

**Explanation:** Created `archive` subdirectory inside `project_documents`.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 8. File Organization

**Command:**

```bash
mv project_documents/plan_copy.txt project_documents/archive/
```

**Output:**

*(No output on success)*

**Explanation:** Moved `plan_copy.txt` into the `archive` subdirectory.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 9. Recursive Listing

**Command:**

```bash
ls -R project_documents
```

**Output:**

```text
project_documents:
archive  plan.txt

project_documents/archive:
plan_copy.txt
```

**Explanation:** Listed directory contents recursively showing all subdirectories and files.

![My Image](screenshots/q2_3-9.png)

**file created:** None

---

## 10. Path Verification

**Command:**

```bash
readlink -f project_documents/archive/plan_copy.txt
```

**Output:**

```text
/home/coder/project_documents/archive/plan_copy.txt
```

**Explanation:** Displayed absolute path of the file.

![My Image](screenshots/q2_10.png)

**file created:** None
