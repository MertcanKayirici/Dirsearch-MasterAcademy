

# 27. Recursive and Deep Recursive Scanning

## Overview

Recursive scanning allows Dirsearch to continue discovering paths inside directories found during an initial scan.

Instead of testing only paths at the target's root, Dirsearch can use discovered directories as new scanning locations.

For example, if Dirsearch discovers:

```text
/admin/
```

It can continue searching for:

```text
/admin/login
/admin/dashboard
/admin/config
```

Dirsearch provides several options for controlling recursive discovery:

- `-r` / `--recursive`
- `--max-recursion-depth`
- `--recursion-status`
- `--deep-recursive`
- `--force-recursive`

This lesson covers:

- How recursive scanning works.
- How recursion depth is controlled.
- How response status codes influence recursion.
- The difference between deep and forced recursion.
- How to control recursive scanning scope.

> **Lab safety:** Perform recursive scans only against systems you own or have explicit permission to test. Recursive discovery can generate significantly more requests than a normal scan.

## 1. Understanding Recursive Scanning

A normal Dirsearch scan tests paths against the target URL.

For example:

```text
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/login/
http://127.0.0.1:8080/dashboard/
```

If recursion is enabled and Dirsearch discovers a directory, it can continue scanning inside that directory.

Consider this example:

```text
Target:
http://127.0.0.1:8080

Discovered:
http://127.0.0.1:8080/admin/
```

Dirsearch can then perform another discovery stage:

```text
http://127.0.0.1:8080/admin/login
http://127.0.0.1:8080/admin/dashboard
http://127.0.0.1:8080/admin/config
```

This process can continue as additional directories are discovered.

### Why is recursion useful?

Applications frequently organize their resources into nested structures.

For example:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    ├── css/
    └── js/
```

A root-level scan may discover `admin/` and `api/`, but it does not automatically reveal every resource inside them.

Recursive scanning expands discovery into these nested locations.

## 2. Enabling Recursive Scanning

Dirsearch provides:

```bash
-r
```

or:

```bash
--recursive
```

These options enable recursive scanning.

**Basic syntax:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r
```

You can combine recursion with a custom wordlist and extension list:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r
```

### How does it work?

A simplified workflow:

```text
Initial Target
     |
     v
Root-Level Discovery
     |
     v
Directory Found?
     |
     +---- No ----> Continue Root Scan
     |
     +---- Yes
           |
           v
    Queue New Directory
           |
           v
    Scan Discovered Directory
           |
           v
    Discover More Paths
           |
           v
    Continue Within Limits
```

The important concept is that discovered directories can become new scanning locations.

## 3. Controlling Recursion Depth

Recursive scanning can discover multiple directory levels.

Consider this structure:

```text
/
└── admin/
    └── users/
        └── settings/
            └── backup/
```

The recursion depth describes how far Dirsearch continues through discovered directory levels.

Dirsearch provides:

```bash
--max-recursion-depth
```

**Syntax:**

```bash
--max-recursion-depth NUMBER
```

### Example: Maximum depth of 2

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 2
```

This limits recursive discovery to the configured depth.

A simplified illustration:

```text
Depth 0: /
    |
    v
Depth 1: /admin/
    |
    v
Depth 2: /admin/users/
```

Further recursive levels are not explored beyond the configured limit.

### Unlimited recursion

A value of `0` means unlimited recursion depth:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 0
```

Unlimited depth does not mean that every possible URL will be discovered. Recursion still depends on discovered paths, response behavior, and other scan settings.

**Practical recommendation:** Use a finite depth during initial testing. Increase it only when the authorized assessment requires deeper discovery.

## 4. Controlling Recursion with HTTP Status Codes

Not every discovered path should necessarily trigger another recursive scan.

For example, a server may return different status codes:

| Status code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 403 | Forbidden |
| 404 | Not Found |
| 401 | Unauthorized |

Dirsearch provides:

```bash
--recursion-status
```

This option specifies which response status codes qualify paths for recursive scanning.

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --recursion-status 200-399
```

This configuration allows responses with status codes from 200 through 399 to qualify for recursion.

You can also specify individual codes and ranges:

```bash
--recursion-status 200,301,403
```

### Why does this matter?

Imagine the following results:

```text
/admin/       200
/api/         403
/old-panel/   404
```

Depending on your configured recursion status codes, some of these paths may qualify for further scanning while others do not.

The status code is one of the controls Dirsearch uses to decide which discovered paths should enter the recursive workflow.

## 5. Deep Recursive Scanning

Dirsearch provides:

```bash
--deep-recursive
```

This option performs recursive discovery at every directory depth within a discovered path.

Consider a discovered path:

```text
/api/v1/users/
```

Without deep recursion, Dirsearch may recursively scan the discovered directory according to its normal recursive behavior.

With deep recursion enabled, Dirsearch also considers the intermediate directory levels:

```text
/api/
/api/v1/
/api/v1/users/
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --deep-recursive
```

### Understanding the difference

Suppose the discovered path is:

```text
/api/v1/users/
```

Deep recursion expands discovery across its intermediate levels:

```text
/api/
    |
    v
/api/v1/
    |
    v
/api/v1/users/
```

This is useful when intermediate directories may contain resources that are not visible from the deepest discovered path.

**Important:** `--deep-recursive` is a recursion behavior modifier. Use it together with recursive scanning.

## 6. Forced Recursive Scanning

Dirsearch also provides:

```bash
--force-recursive
```

By default, recursive scanning focuses on paths identified as directories, commonly paths ending with `/`.

Forced recursion changes this behavior.

It recursively brute-forces all found paths, not only paths ending with a slash.

### Example

Suppose Dirsearch discovers:

```text
/admin/
/dashboard
/api/
/config.php
```

With normal recursion, directory-style paths are the primary recursive candidates.

With forced recursion:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --force-recursive
```

Dirsearch can recursively test discovered paths that do not end with `/` as well.

For example:

```text
/admin/
/dashboard/
/api/
/config.php/
```

These examples illustrate the recursive path expansion concept; actual request behavior depends on the target and Dirsearch's path handling.

### When is forced recursion useful?

It may be useful when:

- The application uses extensionless routes.
- A discovered endpoint may also act as a parent path.
- You want to explore paths that are not explicitly identified as directories.

Forced recursion can increase the number of requests considerably.

Use it only when the additional discovery scope is justified.

## 7. Comparing Recursion Options

These options control different aspects of recursive discovery.

| Option | Purpose |
|---|---|
| `-r` / `--recursive` | Enables recursive scanning |
| `--max-recursion-depth` | Limits recursive depth |
| `--recursion-status` | Controls which status codes qualify for recursion |
| `--deep-recursive` | Recursively explores every directory depth in a path |
| `--force-recursive` | Recursively scans all found paths, not only directory-style paths |

### Practical comparison

Imagine Dirsearch discovers:

```text
/api/v1/users/
/dashboard
/admin/
```

- `-r` enables recursive scanning.
- `--max-recursion-depth 2` limits how far recursion continues.
- `--recursion-status 200-399` controls which response codes qualify.
- `--deep-recursive` adds intermediate directory levels such as `/api/` and `/api/v1/`.
- `--force-recursive` expands recursion to found paths such as `/dashboard`.

Understanding these distinctions helps you choose the correct recursion strategy.

## 8. Managing Recursive Scope

Recursive scanning can quickly expand the number of requests.

Dirsearch provides additional options for controlling where scanning occurs.

### 8.1 Include specific subdirectories

Use:

```bash
--subdirs
```

This option specifies subdirectories to scan.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --subdirs /,admin/,api/
```

This is useful when you want to explicitly define a set of scanning locations.

### 8.2 Exclude specific subdirectories

Use:

```bash
--exclude-subdirs
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/,images/,css/
```

This excludes the specified subdirectories from recursive scanning.

The official usage documentation also notes that when crawling is enabled, discovered paths inside excluded subdirectories are excluded from the dynamic scan queue.

### Why exclude directories?

Some directories contain resources that are not relevant to the current assessment.

For example:

```text
/assets/
/images/
/css/
/media/
```

Excluding them can reduce unnecessary requests and keep the scan focused.

## 9. Planning a Recursive Scan

A good recursive scan should have a defined scope.

Before starting, consider:

1. Which target paths are authorized?
2. How deep should the scan go?
3. Which status codes should trigger recursion?
4. Are intermediate directory levels important?
5. Should extensionless paths be recursively explored?
6. Are there subdirectories that should be excluded?

### Example: Controlled recursive scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200-399 \
  --exclude-subdirs assets/,images/
```

This configuration:

- Uses a specific wordlist.
- Tests selected extensions.
- Enables recursive scanning.
- Limits recursion depth to two.
- Uses a defined set of status codes.
- Excludes selected subdirectories.

It is a controlled starting point for a local lab.

## 10. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local web application with nested directories.

Example application structure:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    ├── css/
    └── images/
```

### Exercise 1 — Enable recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r
```

Tasks:

1. Identify the directories discovered at the root.
2. Observe which directories receive additional scans.
3. Explain how recursive discovery differs from a normal scan.

### Exercise 2 — Limit recursion depth

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 2
```

Tasks:

1. Explain what the depth limit controls.
2. Identify the maximum configured recursive depth.
3. Explain why a finite depth can help control request volume.

### Exercise 3 — Configure recursion status codes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --recursion-status 200,301,403
```

Tasks:

1. Identify the selected status codes.
2. Explain how these codes affect recursive discovery.
3. Describe why a 403 response may still be relevant during an authorized assessment.

### Exercise 4 — Enable deep recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --deep-recursive
```

Tasks:

1. Explain what intermediate directory levels mean.
2. Identify how `/api/v1/` may lead to additional recursive locations.
3. Compare deep recursion with ordinary recursion.

### Exercise 5 — Enable forced recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --force-recursive
```

Tasks:

1. Explain the purpose of forced recursion.
2. Describe how extensionless paths may be treated differently.
3. Explain why this option may increase request volume.

### Exercise 6 — Exclude subdirectories

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/,images/,css/
```

Tasks:

1. Identify the excluded paths.
2. Explain why excluding static resource directories can be useful.
3. Describe how exclusion affects recursive scope.

## 11. Knowledge Check

**Question 1**

Which option enables recursive scanning?

A. `--deep-recursive`

B. `-r`

C. `--max-recursion-depth`

D. `--recursion-status`

**Question 2**

What does `--max-recursion-depth` control?

A. The maximum number of HTTP headers.

B. The maximum recursion depth.

C. The number of wordlist entries.

D. The number of target URLs.

**Question 3**

What does `--recursion-status` control?

A. Which response status codes qualify for recursive scanning.

B. Which extensions are selected.

C. Which HTTP method is used.

D. Which proxy is selected.

**Question 4**

What is the purpose of `--deep-recursive`?

A. Disables recursive scanning.

B. Explores every directory depth within a discovered path.

C. Scans only the root directory.

D. Changes the wordlist.

**Question 5**

What does `--force-recursive` do?

A. Recursively scans all found paths, not only directory-style paths.

B. Forces the server to return HTTP 200.

C. Forces the use of POST.

D. Disables recursion depth limits.

**Question 6**

Which option excludes specified subdirectories from recursive scanning?

A. `--subdirs`

B. `--exclude-subdirs`

C. `--recursion-status`

D. `--force-recursive`

**Question 7**

Why should recursion depth be controlled?

A. To change the target's operating system.

B. To reduce unnecessary discovery and request volume.

C. To disable HTTP responses.

D. To change the User-Agent.

## 12. Answer Key

1. **B** — `-r` / `--recursive` enables recursive scanning.
2. **B** — It limits how deep recursive discovery continues.
3. **A** — It controls the status codes that qualify paths for recursion.
4. **B** — Deep recursion explores intermediate directory depths.
5. **A** — Forced recursion applies to all found paths, not only directory-style paths.
6. **B** — `--exclude-subdirs` excludes specified subdirectories.
7. **B** — Depth limits help control scan scope and request volume.

## 13. Key Takeaways

- Recursive scanning discovers resources inside discovered directories.
- `-r` / `--recursive` enables recursion.
- `--max-recursion-depth` limits recursive depth.
- A depth value of `0` means unlimited recursion.
- `--recursion-status` controls which response codes qualify for recursion.
- `--deep-recursive` explores intermediate directory depths.
- `--force-recursive` expands recursion to all found paths, not only directory-style paths.
- `--subdirs` specifies subdirectories to scan.
- `--exclude-subdirs` excludes selected subdirectories.
- Recursive scanning can significantly increase request volume.
- Always define an authorized and controlled scanning scope.

## 14. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

