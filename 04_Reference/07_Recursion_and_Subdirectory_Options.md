# Recursion and Subdirectory Options

## 1. Overview

Dirsearch supports recursive web path discovery.

When recursive scanning is enabled, Dirsearch can continue discovering paths inside directories found during the initial scan.

For example, if Dirsearch discovers:

```text
/admin/
```

It can continue scanning paths under that directory:

```text
/admin/
/admin/login
/admin/dashboard
/admin/config
```

Recursive scanning helps discover nested application resources that may not be visible during a scan of the target's root directory.

This reference covers:

- Enabling recursion.
- Maximum recursion depth.
- Recursion status codes.
- Forced recursion.
- Deep recursion.
- Including specific subdirectories.
- Excluding subdirectories.
- Practical recursive scanning workflows.

## 2. Quick Reference

| Option | Description |
|---|---|
| `-r` | Enable recursive scanning |
| `--recursive` | Long form of `-r` |
| `--max-recursion-depth` | Set the maximum recursion depth |
| `--recursion-status` | Specify status codes that trigger recursive scanning |
| `--force-recursive` | Recursively scan all discovered paths, not only paths ending with `/` |
| `--deep-recursive` | Recursively scan every depth of a discovered path |
| `--subdirs` | Scan specified subdirectories of a URL |
| `--exclude-subdirs` | Exclude specified subdirectories from recursive scanning |

## 3. Enabling Recursive Scanning

### 3.1 Enable Recursion

Use `-r` or `--recursive` to enable recursive brute-force scanning.

Syntax:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r
```

Long form:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --recursive
```

### 3.2 How It Works

Consider a target that contains the following structure:

```text
https://example.com/
├── admin/
├── assets/
├── api/
└── uploads/
```

A non-recursive scan focuses on candidate paths under the initial target.

With recursion enabled, discovered directories can become new scanning locations.

Example:

```text
Initial scan:
    /
    ├── admin/
    ├── assets/
    └── api/

Recursive scan:
    /admin/
    ├── login
    ├── dashboard
    └── settings

    /api/
    ├── v1/
    └── v2/
```

The exact results depend on the target, wordlist, response classification, and recursion settings.

## 4. Maximum Recursion Depth

Recursive scanning can generate a large number of requests.

Use `--max-recursion-depth` to limit how deeply Dirsearch follows discovered paths.

### Option

```text
--max-recursion-depth DEPTH
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --max-recursion-depth 3
```

This limits recursive scanning to a maximum depth of three.

### Understanding Depth

A simplified directory structure:

```text
/
└── admin/                 Depth 1
    └── panel/             Depth 2
        └── settings/      Depth 3
            └── backup/    Depth 4
```

With a maximum depth of three, Dirsearch does not continue recursive scanning beyond the configured limit.

### Practical Guidance

| Depth | Typical Use |
|---|---|
| `1` | Limited discovery inside first-level directories |
| `2` | Shallow application discovery |
| `3` | Moderate recursive discovery |
| `4+` | Deeper exploration with potentially more requests |

These are planning examples, not fixed performance guarantees.

Choose a depth based on the authorized scope and the expected application structure.

## 5. Recursion Status Codes

Not every discovered response should necessarily trigger another recursive scan.

Use `--recursion-status` to specify which HTTP status codes qualify for recursive scanning.

### Option

```text
--recursion-status CODES
```

### Example: Selected Status Code

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --recursion-status 200
```

### Example: Status Code Range

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --recursion-status 200-399
```

### Example: Multiple Codes and Ranges

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --recursion-status 200,301,302,400-403
```

### Why This Matters

HTTP status codes provide information about how the server handled a request.

For example:

| Status | Meaning | Recursive Decision |
|---|---|---|
| `200` | OK | Can be included |
| `301` | Moved Permanently | Can be included |
| `302` | Found | Can be included |
| `403` | Forbidden | Can be included |
| `404` | Not Found | Usually not useful for recursion |

The table illustrates possible choices. Dirsearch uses the status codes explicitly configured for recursion.

A response being eligible for recursion does not guarantee that the discovered path contains useful resources.

## 6. Forced Recursive Scanning

By default, recursion focuses on discovered paths that end with `/`.

The `--force-recursive` option changes this behavior.

### Option

```text
--force-recursive
```

### Default Behavior

Example discovered paths:

```text
/admin/
/login.php
/api/
/dashboard.html
```

Without forced recursion, normal recursive processing focuses on directory-style paths.

### Forced Recursion

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --force-recursive
```

With this option, Dirsearch recursively brute-forces all found paths, not only paths ending with `/`.

### Example

```text
Discovered path:
    /admin.php

Potential recursive location:
    /admin.php/
```

The server determines whether such paths are meaningful or accessible.

### When to Use

Consider forced recursion when:

- The application uses unusual routing conventions.
- File-like paths may also serve as route prefixes.
- The authorized test scope permits exploring these paths.

It can increase the number of generated requests.

## 7. Deep Recursive Scanning

The `--deep-recursive` option enables recursive scanning at every depth of a discovered path.

### Option

```text
--deep-recursive
```

### Example

Suppose Dirsearch discovers:

```text
/a/b/c
```

Normal recursive behavior focuses on the discovered directory path.

Deep recursion can also add parent-level scanning locations:

```text
/a/
/a/b/
/a/b/c/
```

### Command

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --deep-recursive
```

### Difference Between Recursive Options

| Option | Behavior |
|---|---|
| `-r` | Enables recursive scanning |
| `--force-recursive` | Recursively scans all found paths, including paths not ending with `/` |
| `--deep-recursive` | Recursively scans every depth of a discovered path |
| `--max-recursion-depth` | Limits recursive depth |

These options control different aspects of recursive scanning and can be combined when appropriate.

## 8. Scanning Specific Subdirectories

Use `--subdirs` to scan specified subdirectories of a URL.

### Option

```text
--subdirs SUBDIRS
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --subdirs /,admin/,api/
```

This configures scanning for the specified locations:

```text
https://example.com/
https://example.com/admin/
https://example.com/api/
```

### Multiple Subdirectories

Separate entries with commas:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --subdirs admin/,api/,dashboard/,uploads/
```

### When to Use

Use `--subdirs` when:

- You already know which application areas are in scope.
- You want to scan selected paths without relying entirely on recursive discovery.
- You need a focused scan of known directories.

### Important Distinction

`--subdirs` specifies locations to scan.

`-r` enables recursive discovery inside discovered directories.

They are related but serve different purposes.

## 9. Excluding Subdirectories

Some directories should not be included in recursive scanning.

Use `--exclude-subdirs` to exclude specified subdirectories.

### Option

```text
--exclude-subdirs SUBDIRS
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --exclude-subdirs image/,media/,css/
```

### Multiple Exclusions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --exclude-subdirs image/,media/,css/,fonts/,static/
```

### Example Application Structure

```text
/
├── admin/
├── api/
├── image/
├── media/
├── css/
└── uploads/
```

With the exclusions above, the specified directories are excluded from recursive scanning.

When crawling is enabled, discovered paths inside excluded subdirectories are also excluded from the dynamic scan queue.

### When to Use

Exclusions are useful when:

- Static asset directories are not relevant.
- A directory contains large amounts of unimportant content.
- Certain paths are explicitly outside the testing scope.
- Request volume needs to be controlled.

## 10. Combining Recursion Options

Dirsearch allows multiple recursion-related options to be used together.

### Example: Controlled Recursion

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2
```

### Example: Recursion with Status Codes

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js \
  -r \
  --recursion-status 200-399
```

### Example: Deep Recursive Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --deep-recursive \
  --max-recursion-depth 3
```

### Example: Forced Recursion with Exclusions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --force-recursive \
  --exclude-subdirs image/,media/,css/
```

### Example: Selected Subdirectories

```bash
python3 dirsearch.py \
  -u https://example.com \
  --subdirs admin/,api/,dashboard/
```

## 11. Recursive Scanning Workflow

A practical recursive scanning workflow can be organized into several stages.

### Stage 1: Initial Discovery

Start with a normal scan to identify accessible paths.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js
```

### Stage 2: Review Discovered Directories

Identify useful directories from the results.

Example:

```text
/admin/
/api/
/dashboard/
/uploads/
```

### Stage 3: Enable Recursion

Run a recursive scan with a limited depth.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2
```

### Stage 4: Refine Recursive Status Codes

If necessary, define which response codes should trigger recursive scanning.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --recursion-status 200,301,302
```

### Stage 5: Exclude Irrelevant Directories

Reduce unnecessary recursive work.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --exclude-subdirs image/,media/,css/
```

### Stage 6: Review Results

Check:

- Discovered directory paths.
- Nested resources.
- Redirect behavior.
- Response status codes.
- Duplicate or unexpected paths.
- Whether the scan remained within the authorized scope.

## 12. Common Mistakes

### Mistake 1: Forgetting to Enable Recursion

Setting a recursion depth does not replace enabling recursive scanning.

**Correction:**

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --max-recursion-depth 3
```

### Mistake 2: Setting an Excessive Recursion Depth

Deep recursive scans can generate a large number of requests.

**Correction:** Start with a low depth and increase it only when necessary.

### Mistake 3: Confusing `--subdirs` with `-r`

These options have different purposes.

- `--subdirs` specifies locations to scan.
- `-r` enables recursive discovery.

### Mistake 4: Forgetting Trailing Slashes in Exclusions

Use clear directory-style entries:

```bash
--exclude-subdirs image/,media/,css/
```

### Mistake 5: Assuming Every Discovered Path Is a Directory

A path may look like a file but still be processed recursively when `--force-recursive` is enabled.

### Mistake 6: Ignoring the Request Volume

Combining deep recursion, forced recursion, and a large wordlist can produce many requests.

**Correction:** Use controlled depth, relevant exclusions, and appropriate rate limits.

### Mistake 7: Treating Recursion Status Codes as Result Filters

`--recursion-status` controls which responses trigger recursive scanning.

It is not a replacement for `--include-status` or `--exclude-status`.

## 13. Option Comparison

| Requirement | Option |
|---|---|
| Enable recursive scanning | `-r`, `--recursive` |
| Set maximum depth | `--max-recursion-depth` |
| Select recursion-triggering status codes | `--recursion-status` |
| Scan all found paths recursively | `--force-recursive` |
| Scan every depth of a path | `--deep-recursive` |
| Scan selected subdirectories | `--subdirs` |
| Exclude selected subdirectories | `--exclude-subdirs` |

## 14. Quick Reference

```bash
# Enable recursion
python3 dirsearch.py -u https://example.com -r

# Set maximum depth
python3 dirsearch.py -u https://example.com -r \
  --max-recursion-depth 3

# Set recursion status codes
python3 dirsearch.py -u https://example.com -r \
  --recursion-status 200-399

# Force recursion on all discovered paths
python3 dirsearch.py -u https://example.com -r \
  --force-recursive

# Enable deep recursion
python3 dirsearch.py -u https://example.com -r \
  --deep-recursive

# Scan selected subdirectories
python3 dirsearch.py -u https://example.com \
  --subdirs admin/,api/,dashboard/

# Exclude subdirectories
python3 dirsearch.py -u https://example.com -r \
  --exclude-subdirs image/,media/,css/

# Combine recursion controls
python3 dirsearch.py -u https://example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200-399 \
  --exclude-subdirs image/,media/,css/
```

## 15. Important Notes

- Recursive scanning is enabled with `-r` or `--recursive`.
- Maximum depth limits how deeply recursive discovery continues.
- Recursion status codes determine which responses qualify for further scanning.
- Forced recursion includes paths that do not end with `/`.
- Deep recursion considers every depth of a discovered path.
- `--subdirs` specifies directories to scan.
- `--exclude-subdirs` excludes directories from recursive scanning.
- Recursive scans can substantially increase request volume.
- Use recursion only within explicitly authorized testing scope.

## 16. Official References

- [Dirsearch Usage Guide — Recursion](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>