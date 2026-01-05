# Question 2: Project Workspace Setup

## 1. Project Workspace Setup

**Command:**

```bash
mkdir ~/documents
```

**Output:**

*(No output on success)*

**Explanation:** I created a new directory named `documents` inside my home directory (`~`). This establishes the dedicated workspace for the project files.

**file created:** None

---

## 2. File Creation

**Command:**

```bash
cd ~/documents; touch plan.txt
```

**Output:**

*(No output on success)*

**Explanation:** I changed my working directory into `documents` and used `touch` to create an empty file named `plan.txt`. This prepares the file for future editing.

**file created:** plan.txt

---

## 3. Content Addition

**Command:**

```bash
echo "Draft project timeline: Phase 1 starts Monday." > plan.txt
```

**Output:**

*(No output on success)*

**Explanation:** I added sample text to `plan.txt` using output redirection. This populates the file with initial content without opening a text editor.

**file created:** None

---

## 4. File Metadata Verification

**Command:**

```bash
ls -l plan.txt
```

**Output:**

```text
-rw-r--r-- 1 student student 45 Jan 2 10:20 plan.txt
```

**Explanation:** I inspected the file's metadata. The output confirms that the user "student" is the owner and has read/write permissions (`rw-`).

**file created:** None

---

## 5. File Duplication

**Command:**

```bash
cp plan.txt plan_copy.txt
```

**Output:**

*(No output on success)*

**Explanation:** I created a duplicate of the file named `plan_copy.txt`. This serves as a backup before moving files around.

**file created:** plan_copy.txt

---

## 6. Directory Renaming

**Command:**

```bash
cd ..; mv documents project_documents
```

**Output:**

*(No output on success)*

**Explanation:** I navigated back to the parent directory and renamed the `documents` folder to `project_documents`. The `mv` command handles both moving and renaming functions in Linux.

**file created:** None

---

## 7. Archival Structure

**Command:**

```bash
mkdir project_documents/archive
```

**Output:**

*(No output on success)*

**Explanation:** I created a new subdirectory named `archive` inside the `project_documents` folder. This helps organize older files separate from active ones.

**file created:** None

---

## 8. File Organization

**Command:**

```bash
mv project_documents/plan_copy.txt project_documents/archive/
```

**Output:**

*(No output on success)*

**Explanation:** I moved `plan_copy.txt` into the new `archive` subdirectory. This declutters the main project folder while preserving the backup.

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

**Explanation:** I listed the directory contents recursively with `-R`. This displayed the contents of the main folder and the contents of the `archive` subdirectory in a single view.

**file created:** None

---

## 10. Path Verification

**Command:**

```bash
readlink -f project_documents/archive/plan_copy.txt
```

**Output:**

```text
/home/student/project_documents/archive/plan_copy.txt
```

**Explanation:** I displayed the absolute path of the moved file. This confirms exactly where the file resides in the system's full directory tree.

**file created:** None
