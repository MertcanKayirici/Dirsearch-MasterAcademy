# Lab 18 — Subdirectory Scanning

## 1. Lab Overview

In this lab, you will learn how to scan explicitly specified subdirectories using Dirsearch's `--subdirs` option.

Sometimes you already know which directories are important and want to enumerate their contents without relying entirely on automatic recursive discovery.

For example, you may want to scan:

```text
/
├── admin/
├── api/
└── backup/
```

Instead of depending on discovered directories to trigger recursion, you can explicitly provide the subdirectories you want Dirsearch to scan.

You will practice:

- Understanding subdirectory scanning.
- Using `--subdirs`.
- Specifying multiple subdirectories.
- Scanning selected paths with a custom wordlist.
- Comparing subdirectory scanning with recursive scanning.
- Understanding how explicit scan scope affects results.

**Difficulty:** Intermediate

**Estimated Time:** 30–45 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 04 — Target URL and Base Path
- Lab 16 — Recursive Scanning
- Lab 17 — Recursion Depth and Status

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain the purpose of subdirectory scanning.
2. Use the `--subdirs` option.
3. Specify multiple subdirectories in one command.
4. Scan selected directories without relying on automatic discovery.
5. Compare `--subdirs` with `-r`.
6. Understand how the target URL and subdirectory list determine scan scope.

---

## 3. Understanding Subdirectory Scanning

A standard Dirsearch scan uses a target URL and a wordlist.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt
```

This tests wordlist entries against the target.

However, you may want to test the same wordlist against several specific locations.

For example:

```text
/
/admin/
/api/
/backup/
```

Dirsearch provides:

```text
--subdirs
```

This option allows you to specify a list of subdirectories of the target URL.

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --subdirs /,admin/,api/,backup/
```

The specified subdirectories become additional scan locations.

Conceptually, Dirsearch tests candidates under:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/api/
http://127.0.0.1:8000/backup/
```

The wordlist is used to enumerate paths within those locations.

---

## 4. The `--subdirs` Option

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --subdirs DIR1/,DIR2/,DIR3/
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  --subdirs admin/,api/
```

### Important Details

- Separate multiple subdirectories with commas.
- Use paths relative to the target URL.
- Include `/` when you also want to scan the target root.
- Use `--subdirs` to define explicit scan locations.
- The wordlist supplies the candidate names tested at those locations.

Example:

```bash
--subdirs /,admin/,api/,backup/
```

This includes the root and three explicitly selected subdirectories.

---

## 5. Prepare the Training Environment

This lab reuses the local web application from Lab 16.

Expected structure:

```text
~/dirsearch-labs/recursive-webroot/
│
├── index.html
│
├── admin/
│   ├── index.html
│   ├── login/
│   │   └── index.html
│   └── dashboard/
│       └── index.html
│
├── api/
│   ├── index.html
│   ├── users/
│   │   └── index.html
│   └── status/
│       └── index.html
│
├── backup/
│   └── index.html
│
└── assets/
    ├── index.html
    └── images/
        └── index.html
```

If you completed Lab 16, you can reuse the existing directories and files.

### 5.1 Start the Local Server

```bash
cd ~/dirsearch-labs/recursive-webroot
```

Run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Target:

```text
http://127.0.0.1:8000/
```

Keep the server running.

### 5.2 Verify the Directories

Open another terminal:

```bash
curl -I http://127.0.0.1:8000/admin/
```

```bash
curl -I http://127.0.0.1:8000/api/
```

```bash
curl -I http://127.0.0.1:8000/backup/
```

The local server should return successful responses for existing directories.

---

## 6. Prepare a Wordlist

Create:

```text
~/dirsearch-labs/subdir-wordlist.txt
```

Add:

```text
index.html
login/
dashboard/
users/
status/
images/
config/
test/
```

This wordlist contains:

- Existing files.
- Existing directory names.
- Nonexistent candidates.

Inspect the file:

```bash
cat ~/dirsearch-labs/subdir-wordlist.txt
```

Remember: the wordlist provides candidate paths. `--subdirs` determines the locations where those candidates are tested.

---

## 7. Exercise 1 — Scan the Root Directory

First, perform a standard scan against the root.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt
```

Observe the results.

You should find root-level resources that match the wordlist.

### Questions

1. Which files were discovered?
2. Which directory names were discovered?
3. Did the scan automatically enumerate all nested directories?
4. What determines the candidate paths in this scan?

Record your observations.

---

## 8. Exercise 2 — Scan One Explicit Subdirectory

Now use `--subdirs` to scan only the `admin/` subdirectory.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs admin/
```

The selected location is:

```text
http://127.0.0.1:8000/admin/
```

Dirsearch uses the supplied wordlist to test candidate paths under this location.

For example:

```text
/admin/index.html
/admin/login/
/admin/dashboard/
/admin/users/
/admin/config/
```

The exact results depend on the files and directories present.

### Questions

1. Which paths were discovered under `/admin/`?
2. Did the scan test the same wordlist entries?
3. How did the target location change?
4. Why might scanning one specific directory be useful?

---

## 9. Exercise 3 — Scan Multiple Subdirectories

You can specify several directories in one `--subdirs` argument.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs admin/,api/,backup/
```

The scan scope includes:

```text
/admin/
/api/
/backup/
```

Compare the results from each location.

### Record Your Findings

| Subdirectory | Discovered Resources |
|---|---|
| `/admin/` | |
| `/api/` | |
| `/backup/` | |

### Questions

1. Which subdirectory contained the most matching resources?
2. Did all specified directories return successful responses?
3. Did Dirsearch use the same wordlist for each location?
4. What advantage does specifying multiple subdirectories provide?

---

## 10. Exercise 4 — Include the Root Directory

You can include the root directory alongside selected subdirectories.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs /,admin/,api/
```

The scan locations include:

```text
/
├── admin/
└── api/
```

This is useful when you want to examine the root and selected application areas in the same scan.

### Your Task

- [ ] Include the root directory.
- [ ] Include `admin/`.
- [ ] Include `api/`.
- [ ] Run the scan.
- [ ] Compare the results by location.

---

## 11. Exercise 5 — Compare `--subdirs` with Recursive Scanning

These options have different purposes.

### Subdirectory Scanning

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs admin/,api/
```

You explicitly define the locations to scan.

### Recursive Scanning

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  -r
```

Dirsearch uses discovered eligible directories to continue enumeration.

### Comparison

| Feature | `--subdirs` | `-r` |
|---|---|---|
| Defines scan locations explicitly | Yes | No |
| Depends on discovered directories to select locations | No | Yes |
| Uses a wordlist | Yes | Yes |
| Can scan nested application areas | Yes | Yes |
| Automatically continues from discovered directories | Not by itself | Yes |
| Main purpose | Selected-location scanning | Automatic recursive discovery |

### Questions

1. Which option is better when you already know the important directories?
2. Which option is designed to continue enumeration after discovering directories?
3. Can `--subdirs` help avoid relying on initial directory discovery?
4. Why are these options not interchangeable?

---

## 12. Exercise 6 — Build a Targeted Scan

Imagine you are assessing a local training application with these known locations:

```text
/
/admin/
/api/
/backup/
/assets/
```

You want to focus on the administrative interface and API.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs admin/,api/
```

Now change the scope:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/subdir-wordlist.txt \
  --subdirs admin/,api/,backup/
```

Compare the results.

### Analysis

Explain:

- Why you selected these directories.
- How the scan scope changed.
- Which locations produced useful results.
- Why explicit target selection can make an assessment more focused.

---

## 13. Practical Tasks

### Task 1 — Single Subdirectory

- [ ] Scan `admin/`.
- [ ] Record discovered resources.
- [ ] Identify which wordlist entries matched.
- [ ] Explain how the target location changed.

### Task 2 — Multiple Subdirectories

- [ ] Scan `admin/` and `api/`.
- [ ] Add `backup/`.
- [ ] Compare the results.
- [ ] Record discoveries separately for each location.

### Task 3 — Root and Subdirectories

- [ ] Include `/` in the subdirectory list.
- [ ] Include `admin/`.
- [ ] Include `api/`.
- [ ] Compare root-level and nested results.

### Task 4 — Compare Scanning Modes

- [ ] Run a normal scan.
- [ ] Run a scan using `--subdirs`.
- [ ] Run a recursive scan using `-r`.
- [ ] Explain how each scan determines its target locations.

### Task 5 — Targeted Assessment

- [ ] Select two important application directories.
- [ ] Run a targeted scan against them.
- [ ] Record the discovered resources.
- [ ] Explain why you selected those directories.

---

## 14. Knowledge Check

1. What is the purpose of `--subdirs`?
2. How do you specify multiple subdirectories?
3. What does `--subdirs /,admin/,api/` mean?
4. Does `--subdirs` require Dirsearch to discover those directories first?
5. What is the difference between `--subdirs` and `-r`?
6. Why might explicit subdirectory scanning be useful?
7. What role does the wordlist play when using `--subdirs`?
8. Can you include the root directory in the subdirectory list?
9. Why should you verify the target paths before scanning?
10. When would you prefer a targeted scan over unrestricted recursive scanning?

---

## 15. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results under a selected directory | Directory does not exist or wordlist entries do not match | Verify the directory and wordlist |
| Only root-level results appear | Subdirectory argument is missing or incorrectly formatted | Check `--subdirs` |
| One directory is not scanned | Incorrect path or comma-separated list | Review the supplied paths |
| Unexpected paths are tested | Target URL and subdirectory combination is incorrect | Inspect the complete target URLs |
| Too many requests | Too many selected directories or large wordlist | Reduce the scope |
| Results are difficult to interpret | Multiple directories are scanned together | Repeat the scan against individual directories |

---

## 16. Lab Completion Criteria

This lab is complete when:

- You understand the purpose of `--subdirs`.
- You can scan one explicit subdirectory.
- You can specify multiple subdirectories.
- You can include the root directory.
- You can use a custom wordlist with selected locations.
- You understand the difference between `--subdirs` and recursive scanning.
- You can define a focused scan scope.

**Expected Result:** You can use Dirsearch to enumerate explicitly selected subdirectories and distinguish targeted subdirectory scanning from automatic recursive discovery.

---

## 17. Next Lab

**Lab 19 — Status Code Filtering**

In the next lab, you will learn how to control which HTTP status codes appear in Dirsearch results.

Topics include:

- `-i` / `--include-status`
- `-x` / `--exclude-status`
- Including individual status codes.
- Including status code ranges.
- Excluding unwanted responses.
- Comparing result filtering configurations.

---

## 18. Official References

- [Dirsearch — Usage Guide: Scan Sub-Directories](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>