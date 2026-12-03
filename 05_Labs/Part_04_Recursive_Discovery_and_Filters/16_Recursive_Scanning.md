# Lab 16 — Recursive Scanning

## 1. Lab Overview

In this lab, you will learn how to use Dirsearch's recursive scanning feature to discover resources inside directories identified during an initial scan.

A normal directory scan tests candidate paths against the specified target. Recursive scanning takes this process further by continuing enumeration inside discovered directories.

For example, if Dirsearch discovers:

```text
/admin/
```

It can continue testing paths such as:

```text
/admin/login/
/admin/dashboard/
/admin/config/
```

You will practice:

- Understanding recursive scanning.
- Enabling recursion with `-r`.
- Comparing normal and recursive scans.
- Observing how discovered directories expand scan coverage.
- Understanding recursive request behavior.
- Identifying the benefits and risks of recursive enumeration.

**Difficulty:** Intermediate

**Estimated Time:** 30–45 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 04 — Target URL and Base Path
- Lab 10 — Multiple Wordlists

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain recursive directory discovery.
2. Enable recursion using `-r` or `--recursive`.
3. Compare recursive and non-recursive scans.
4. Identify how discovered directories become new scan locations.
5. Understand why recursive scans generate more requests.
6. Recognize when recursion is useful.
7. Perform a controlled recursive scan against a local application.

---

## 3. Understanding Recursive Scanning

A normal Dirsearch scan tests wordlist entries against a target.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt
```

Suppose the wordlist contains:

```text
admin/
api/
backup/
assets/
```

Dirsearch tests these paths:

```text
/
/admin/
/api/
/backup/
/assets/
```

However, discovering `/admin/` does not automatically mean that Dirsearch will enumerate every resource inside it.

Recursive scanning enables additional enumeration.

### 3.1 Normal Scanning

```text
Target: /

├── admin/
├── api/
├── backup/
└── assets/
```

The initial wordlist is tested against the root target.

### 3.2 Recursive Scanning

```text
Target: /

├── admin/
│   ├── login/
│   ├── dashboard/
│   └── config/
│
├── api/
│   ├── users/
│   └── status/
│
├── backup/
│   └── archive/
│
└── assets/
    ├── css/
    └── images/
```

When eligible directories are discovered, Dirsearch can continue testing the wordlist inside them.

The exact results depend on the target, wordlist, response behavior, and recursion configuration.

---

## 4. Understand the `-r` Option

Dirsearch provides two equivalent options for enabling recursive scanning:

```text
-r
--recursive
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -r
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r
```

The `-r` option enables recursive brute-force scanning.

### Important

Recursive scanning does not mean that Dirsearch downloads every discovered page and follows every link like a traditional web crawler.

It continues dictionary-based path enumeration inside eligible discovered directories.

The wordlist remains the source of candidate names.

---

## 5. Prepare a Nested Training Web Application

We will create a local directory structure with several nested paths.

Create the following structure:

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

### 5.1 Create the Directories

```bash
mkdir -p ~/dirsearch-labs/recursive-webroot/admin/login

mkdir -p ~/dirsearch-labs/recursive-webroot/admin/dashboard

mkdir -p ~/dirsearch-labs/recursive-webroot/api/users

mkdir -p ~/dirsearch-labs/recursive-webroot/api/status

mkdir -p ~/dirsearch-labs/recursive-webroot/backup

mkdir -p ~/dirsearch-labs/recursive-webroot/assets/images
```

### 5.2 Create Sample Files

```bash
ROOT=~/dirsearch-labs/recursive-webroot

echo "Root Page" > "$ROOT/index.html"

echo "Admin Page" > "$ROOT/admin/index.html"

echo "Admin Login" > "$ROOT/admin/login/index.html"

echo "Admin Dashboard" > "$ROOT/admin/dashboard/index.html"

echo "API Page" > "$ROOT/api/index.html"

echo "API Users" > "$ROOT/api/users/index.html"

echo "API Status" > "$ROOT/api/status/index.html"

echo "Backup Page" > "$ROOT/backup/index.html"

echo "Assets Page" > "$ROOT/assets/index.html"

echo "Images Page" > "$ROOT/assets/images/index.html"
```

### 5.3 Inspect the Structure

```bash
find ~/dirsearch-labs/recursive-webroot -type f
```

Verify that the nested directories and files exist.

---

## 6. Start the Local Web Server

Move into the webroot:

```bash
cd ~/dirsearch-labs/recursive-webroot
```

Start the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Target:

```text
http://127.0.0.1:8000/
```

Keep the server running.

Open another terminal for the remaining exercises.

---

## 7. Create a Recursive Wordlist

Create:

```text
~/dirsearch-labs/recursive-wordlist.txt
```

Add:

```text
admin/
api/
backup/
assets/
login/
dashboard/
users/
status/
images/
config/
test/
```

This wordlist contains:

- Known directory names.
- Nested directory names.
- A few nonexistent candidates.

It is intentionally small so that the recursive behavior is easier to observe.

---

## 8. Exercise 1 — Run a Normal Scan

Before enabling recursion, run a standard scan.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt
```

Observe the results.

You should discover paths such as:

```text
/admin/
/api/
/backup/
/assets/
```

The exact output may vary depending on the Dirsearch version and HTTP response behavior.

### Questions

1. Which directories were discovered?
2. Did the scan automatically enumerate `/admin/login/`?
3. Did it automatically enumerate `/api/users/`?
4. Why is a normal scan limited by its target path and wordlist?

Record your observations.

---

## 9. Exercise 2 — Enable Recursive Scanning

Now run the same scan with `-r`.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r
```

Observe the output.

When eligible directories are discovered, Dirsearch can continue enumeration inside them.

For example:

```text
/admin/
    /admin/login/
    /admin/dashboard/

/api/
    /api/users/
    /api/status/
```

The actual results depend on which paths are discovered and which responses qualify for recursion.

### Questions

1. Did the recursive scan discover more paths?
2. Which paths were found inside `/admin/`?
3. Which paths were found inside `/api/`?
4. Did the number of requests increase?
5. What is the main difference between the two scans?

---

## 10. Exercise 3 — Use the Long Option

The long form of the recursive option is:

```text
--recursive
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  --recursive
```

Compare the behavior with the previous command.

Both commands enable recursive scanning.

```bash
-r
```

```bash
--recursive
```

They are alternative forms of the same option.

---

## 11. Understanding Recursive Scan Growth

Recursive scanning can significantly increase the number of HTTP requests.

Consider a wordlist containing 100 entries.

A normal scan starts with approximately 100 candidate checks.

If several directories are discovered, additional scans may be scheduled inside those directories.

For example:

```text
Root scan
    |
    ├── admin/
    |     └── Additional scan
    |
    ├── api/
    |     └── Additional scan
    |
    └── backup/
          └── Additional scan
```

The total request count depends on:

- Wordlist size.
- Number of discovered directories.
- Recursion depth.
- Recursion status configuration.
- Response filtering.
- Target behavior.

### Why Does This Matter?

Recursive scanning can uncover resources that a root-only scan would not discover.

However, it can also:

- Increase network traffic.
- Extend scan duration.
- Generate more server logs.
- Trigger rate limits.
- Put unnecessary load on a target.

Always use recursion carefully and within the authorized assessment scope.

---

## 12. Practical Tasks

### Task 1 — Normal Scan

- [ ] Start the local web server.
- [ ] Create the recursive wordlist.
- [ ] Run a normal Dirsearch scan.
- [ ] Record the discovered directories.
- [ ] Identify which nested resources were not discovered.

### Task 2 — Recursive Scan

- [ ] Run the same scan with `-r`.
- [ ] Record newly discovered paths.
- [ ] Compare the results with the normal scan.
- [ ] Identify directories that triggered additional enumeration.

### Task 3 — Long Option

- [ ] Run the scan using `--recursive`.
- [ ] Compare it with the `-r` command.
- [ ] Confirm that both options enable recursion.

### Task 4 — Analyze Request Growth

- [ ] Compare the duration of both scans.
- [ ] Compare the number of discovered results.
- [ ] Explain why recursion can generate more requests.
- [ ] Identify one situation where recursion should be limited.

---

## 13. Knowledge Check

1. What is recursive scanning?
2. Which option enables recursive scanning in Dirsearch?
3. What is the difference between normal and recursive scanning?
4. Does recursive scanning depend on a wordlist?
5. If Dirsearch discovers `/admin/`, what can happen next?
6. Why can recursive scanning increase the number of HTTP requests?
7. Does recursive scanning behave exactly like a traditional link crawler?
8. Name two situations where recursive scanning is useful.
9. Why should recursion be used carefully?
10. What is the difference between `-r` and `--recursive`?

---

## 14. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No nested paths discovered | Recursion is disabled | Add `-r` |
| Only root-level results appear | No eligible directories were discovered | Check the initial scan results |
| Scan takes longer | Additional recursive requests | Use a smaller wordlist during training |
| Expected directory is missing | Candidate is not in the wordlist | Add the directory name |
| Too many requests | Large wordlist and many discovered directories | Study recursion depth and rate controls in later labs |
| Results are inconsistent | Different HTTP responses or target behavior | Inspect the target with curl |

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand recursive scanning.
- You can enable recursion with `-r`.
- You can use `--recursive`.
- You can compare normal and recursive scans.
- You can identify nested paths discovered through recursion.
- You understand why recursive scans generate additional requests.
- You can explain when recursion is useful and when it should be limited.

**Expected Result:** You can perform recursive content discovery against a local web application and explain how Dirsearch expands its scanning scope through discovered directories.

---

## 16. Next Lab

**Lab 17 — Recursion Depth and Status**

In the next lab, you will learn how to control recursive scanning more precisely.

Topics include:

- `--max-recursion-depth`
- `--recursion-status`
- Limiting recursive scan depth.
- Selecting response status codes that trigger recursion.
- Comparing shallow and deep recursive scans.

---

## 17. Official References

- [Dirsearch — Usage Guide: Recursion](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>