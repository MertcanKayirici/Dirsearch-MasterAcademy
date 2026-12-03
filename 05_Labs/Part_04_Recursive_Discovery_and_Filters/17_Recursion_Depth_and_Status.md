# Lab 17 — Recursion Depth and Status

## 1. Lab Overview

In this lab, you will learn how to control the depth and response status codes used during recursive scanning with Dirsearch.

Enabling recursion with `-r` allows Dirsearch to continue enumerating discovered directories. However, unrestricted recursion can generate a large number of requests.

Dirsearch provides additional options to control this behavior:

- `--max-recursion-depth`
- `--recursion-status`

You will practice limiting recursive depth and selecting which HTTP response status codes qualify a discovered path for further recursive enumeration.

**Difficulty:** Intermediate

**Estimated Time:** 35–50 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 16 — Recursive Scanning
- Basic understanding of HTTP status codes
- Familiarity with Dirsearch wordlists

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain recursion depth.
2. Configure maximum recursion depth.
3. Use `--max-recursion-depth`.
4. Configure recursion status codes.
5. Use `--recursion-status`.
6. Compare scans with different recursion depths.
7. Understand the difference between recursion status codes and result filtering.
8. Control recursive scan scope more effectively.

---

## 3. Understanding Recursion Depth

Recursion depth determines how deeply Dirsearch continues enumerating discovered directories.

Consider this directory structure:

```text
/
└── admin/
    └── dashboard/
        └── settings/
            └── users/
```

Each nested directory represents another level of discovery.

A simplified depth representation:

```text
Depth 0: /
    |
    └── Depth 1: /admin/
            |
            └── Depth 2: /admin/dashboard/
                    |
                    └── Depth 3: /admin/dashboard/settings/
                            |
                            └── Depth 4: /admin/dashboard/settings/users/
```

The maximum recursion depth determines how far the recursive scan can continue.

### Why Limit Recursion?

Without a suitable depth limit, a large application can generate many additional requests.

Limiting recursion helps you:

- Control scan scope.
- Reduce unnecessary requests.
- Keep scans manageable.
- Focus on important directory levels.
- Avoid spending time enumerating deeply nested paths.

---

## 4. The `--max-recursion-depth` Option

Dirsearch provides:

```text
--max-recursion-depth
```

This option sets the maximum recursion depth.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -r \
  --max-recursion-depth DEPTH
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --max-recursion-depth 2
```

This enables recursive scanning while limiting its depth to 2.

### Important

The maximum depth is a limit on recursive enumeration, not a limit on the number of discovered results.

A scan can discover multiple directories at the same depth.

For example:

```text
/
├── admin/
├── api/
└── backup/
```

These are multiple paths at the same level.

---

## 5. Understanding Recursion Status Codes

Dirsearch also provides:

```text
--recursion-status
```

This option specifies which HTTP status codes qualify discovered paths for recursive scanning.

Example:

```bash
--recursion-status 200-399
```

This allows recursion for discovered paths returning status codes from 200 through 399.

### 5.1 Status Code Examples

| Status Code | Meaning | Typical Interpretation |
|---|---|---|
| 200 | OK | Resource successfully returned |
| 201 | Created | Resource created |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 307 | Temporary Redirect | Temporary redirect preserving method |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |

Not every status code is useful for recursive discovery.

For example, a `404` response usually indicates that the requested path does not exist. Recursing into such a path is generally unnecessary.

### 5.2 Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -r \
  --recursion-status 200-399
```

You can specify individual codes and ranges.

Examples:

```bash
--recursion-status 200
```

```bash
--recursion-status 200,301,302
```

```bash
--recursion-status 200-299
```

```bash
--recursion-status 200-399
```

### Important Distinction

`--recursion-status` controls which discovered paths are eligible for further recursive scanning.

It is not the same as:

```bash
-i 200
```

or:

```bash
-x 404
```

Those options control which HTTP status codes are included in or excluded from scan results.

---

## 6. Prepare the Training Environment

This lab continues using the local application created in Lab 16.

Expected webroot:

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

If you already completed Lab 16, you can reuse this environment.

### 6.1 Start the Server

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

### 6.2 Verify the Target

Open another terminal:

```bash
curl -I http://127.0.0.1:8000/admin/
```

Expected response:

```text
HTTP/1.0 200 OK
```

The exact response headers may vary.

---

## 7. Prepare the Wordlist

Reuse the wordlist from Lab 16 or create it again.

```bash
cat > ~/dirsearch-labs/recursive-wordlist.txt <<'EOF'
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
EOF
```

This wordlist contains:

- Existing directories.
- Nested directory names.
- Nonexistent candidates.

The nonexistent entries help you observe how unsuccessful responses differ from successful directory discoveries.

---

## 8. Exercise 1 — Run a Recursive Scan Without a Depth Limit

First, perform a recursive scan without explicitly setting a maximum depth.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r
```

Observe the results.

Look for paths such as:

```text
/admin/
/admin/login/
/admin/dashboard/

/api/
/api/users/
/api/status/
```

The exact results depend on the target responses and recursion behavior.

### Record Your Observations

| Question | Your Observation |
|---|---|
| Which root directories were discovered? | |
| Which nested paths were discovered? | |
| How many recursive levels were reached? | |
| Did nonexistent candidates produce useful recursive results? | |

---

## 9. Exercise 2 — Limit Recursion to One Level

Now restrict recursion depth to 1.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --max-recursion-depth 1
```

Observe the output.

Compare it with Exercise 1.

The purpose is to limit how far Dirsearch continues recursive enumeration.

### Questions

1. Did the scan reach the same depth as the previous exercise?
2. Which nested directories were discovered?
3. Were deeper paths omitted?
4. How did the scan scope change?

Record your findings.

---

## 10. Exercise 3 — Limit Recursion to Two Levels

Increase the maximum recursion depth to 2.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --max-recursion-depth 2
```

Compare this scan with the previous one.

A simplified representation:

```text
Maximum depth: 1

/
└── admin/
    ├── login/
    └── dashboard/
```

```text
Maximum depth: 2

/
└── admin/
    ├── login/
    └── dashboard/
```

The actual paths tested depend on the recursion depth interpretation and the directories discovered at each stage.

### Record Your Observations

| Setting | Observed Scan Scope |
|---|---|
| No explicit depth limit | |
| `--max-recursion-depth 1` | |
| `--max-recursion-depth 2` | |

Explain how changing the depth limit affected the scan.

---

## 11. Exercise 4 — Configure Recursion Status

Now control recursion using HTTP response status codes.

Start with:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --recursion-status 200
```

This configuration allows recursive enumeration for qualifying discovered paths returning HTTP 200.

Next, try:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --recursion-status 200-299
```

Finally:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --recursion-status 200-399
```

### Compare the Configurations

| Configuration | Eligible Status Codes |
|---|---|
| `200` | Only 200 |
| `200-299` | 200 through 299 |
| `200-399` | 200 through 399 |

Because the current local training server returns 200 for existing directory paths, these configurations may produce similar results.

The purpose of this exercise is to understand how to configure the eligible status codes.

---

## 12. Exercise 5 — Combine Depth and Status Controls

You can combine both options.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200-299
```

This configuration:

- Enables recursive scanning.
- Limits recursive depth to 2.
- Allows recursion for qualifying paths returning status codes from 200 through 299.

This is useful when you want to control both scan depth and which discovered paths trigger further enumeration.

### Your Task

Run the command and record:

- Number of discovered paths.
- Deepest discovered path.
- HTTP status codes observed.
- Whether the scan stayed within the intended scope.

---

## 13. Understanding Recursion Status vs Result Filtering

These options serve different purposes.

| Option | Purpose |
|---|---|
| `--recursion-status` | Controls which discovered paths qualify for further recursive scanning |
| `-i` / `--include-status` | Includes selected status codes in scan results |
| `-x` / `--exclude-status` | Excludes selected status codes from scan results |

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/recursive-wordlist.txt \
  -r \
  --recursion-status 200-399 \
  -i 200
```

Here:

- Recursive scanning can continue from qualifying paths with status codes 200–399.
- The result display is restricted to status code 200.

Do not confuse the decision to recurse with the decision to display a result.

---

## 14. Practical Tasks

### Task 1 — Depth Control

- [ ] Run a recursive scan without an explicit depth limit.
- [ ] Run a scan with depth 1.
- [ ] Run a scan with depth 2.
- [ ] Compare the results.
- [ ] Explain how the maximum depth affects scan scope.

### Task 2 — Recursion Status

- [ ] Run a scan with `--recursion-status 200`.
- [ ] Run a scan with `--recursion-status 200-299`.
- [ ] Run a scan with `--recursion-status 200-399`.
- [ ] Compare the configurations.
- [ ] Explain which paths qualify for further recursion.

### Task 3 — Combine Options

- [ ] Enable recursive scanning.
- [ ] Set maximum depth to 2.
- [ ] Set recursion status to 200–299.
- [ ] Record the discovered paths.
- [ ] Explain the purpose of each option.

### Task 4 — Result Filtering

- [ ] Run a scan using `--recursion-status`.
- [ ] Add `-i 200`.
- [ ] Compare the displayed results.
- [ ] Explain the difference between recursion control and result filtering.

---

## 15. Knowledge Check

1. What does recursion depth control?
2. Which option sets the maximum recursion depth?
3. What is the purpose of `--recursion-status`?
4. What does `--recursion-status 200-299` mean?
5. Can multiple status codes be specified?
6. What is the difference between recursion status and included status?
7. Why might you limit recursive depth during an assessment?
8. What happens when a discovered path does not meet the configured recursion status criteria?
9. Can multiple directories exist at the same recursion depth?
10. Why should recursion depth and status configuration be considered together?

---

## 16. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Scan does not continue into nested directories | Recursion is disabled | Add `-r` |
| Scan stops earlier than expected | Maximum depth is restrictive | Review `--max-recursion-depth` |
| Some discovered paths do not trigger recursion | Their status codes do not match the configured recursion status | Review `--recursion-status` |
| Similar results across status configurations | The local server returns the same status for discovered directories | Inspect responses and understand the configuration differences |
| Scan generates too many requests | Depth or wordlist scope is too large | Reduce recursion depth and use a smaller wordlist |
| Results appear missing | Result filtering may be active | Review `-i` and `-x` |

---

## 17. Lab Completion Criteria

This lab is complete when:

- You understand recursion depth.
- You can configure `--max-recursion-depth`.
- You can configure `--recursion-status`.
- You can compare different recursion depth settings.
- You can explain how response codes influence recursive enumeration.
- You understand the difference between recursion status and result filtering.
- You can combine depth and status controls in one scan.

**Expected Result:** You can control how deeply Dirsearch explores discovered directories and specify which HTTP responses qualify paths for further recursive enumeration.

---

## 18. Next Lab

**Lab 18 — Subdirectory Scanning**

In the next lab, you will learn how to scan explicitly specified subdirectories using:

```text
--subdirs
```

You will compare explicit subdirectory scanning with automatic recursive discovery and learn how to define the paths that should be tested.

---

## 19. Official References

- [Dirsearch — Usage Guide: Recursion](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>