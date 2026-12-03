

# 28. Subdirectory Inclusion and Exclusion

## Overview

Dirsearch provides options for controlling which subdirectories are included in or excluded from a scan.

These options are especially useful when an application contains many directories, but only some of them are relevant to an assessment.

The two main options are:

- `--subdirs`
- `--exclude-subdirs`

This lesson covers:

- Understanding subdirectory inclusion and exclusion.
- Using `--subdirs` to scan selected locations.
- Using `--exclude-subdirs` to exclude locations from recursive scanning.
- Understanding the difference between the two options.
- Combining subdirectory controls with recursive scanning.
- Designing a focused scanning scope.

> **Lab safety:** Use these options only within an authorized target scope. Excluding a directory from a scan does not grant permission to test other directories.

## 1. Understanding Subdirectory Scope

Consider a web application with the following structure:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
├── assets/
│   ├── css/
│   └── images/
└── uploads/
```

A scan against the root URL may discover several of these paths.

However, you may not want to investigate every directory.

For example:

- You may want to scan only `admin/` and `api/`.
- You may want to exclude `assets/` and `uploads/`.
- You may want to focus on application functionality instead of static resources.

Dirsearch provides subdirectory controls for these situations.

## 2. Including Specific Subdirectories

The option:

```bash
--subdirs
```

allows you to specify a list of subdirectories from a target URL to scan.

**Basic syntax:**

```bash
--subdirs DIRECTORY_1,DIRECTORY_2,DIRECTORY_3
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --subdirs /,admin/,api/
```

This configuration specifies three scanning locations:

```text
http://127.0.0.1:8080/
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/api/
```

### Understanding the paths

| Entry | Intended location |
|---|---|
| `/` | Target root |
| `admin/` | Admin subdirectory |
| `api/` | API subdirectory |

You can provide multiple directory entries separated by commas.

### When is `--subdirs` useful?

Use it when:

- You already know which application areas are relevant.
- You want to focus on selected subdirectories.
- You want to avoid spending requests on unrelated locations.
- You are testing a known application structure.

## 3. Excluding Specific Subdirectories

The option:

```bash
--exclude-subdirs
```

excludes specified subdirectories during recursive scanning.

**Basic syntax:**

```bash
--exclude-subdirs DIRECTORY_1,DIRECTORY_2
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/,images/,uploads/
```

In this example, the specified locations are excluded from recursive scanning.

The excluded paths are:

```text
/assets/
/images/
/uploads/
```

### Why exclude directories?

Some directories may not be relevant to the current assessment.

For example:

```text
/assets/
├── css/
├── js/
└── images/
```

If your objective is to discover application functionality, repeatedly scanning static resource directories may generate unnecessary requests.

Exclusion helps keep recursive discovery focused.

## 4. How Exclusion Affects Recursive Discovery

The behavior of `--exclude-subdirs` is particularly important when recursive scanning is enabled.

Consider this structure:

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

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/
```

Dirsearch performs recursive discovery while excluding the specified subdirectory.

The official usage documentation also explains that discovered paths inside excluded subdirectories are excluded from the dynamic scan queue when crawling is enabled.

This matters because exclusion is not simply about hiding a result from the terminal.

It affects which discovered paths are added to the dynamic recursive scanning workflow.

### Simplified illustration

```text
                 Target
                   |
          +--------+--------+
          |        |        |
        admin/    api/    assets/
          |        |        |
        Scan      Scan    Excluded
          |        |
        users/    v1/
        settings/
```

This illustration represents the intended scanning scope, not a guarantee about every server response or path-discovery result.

## 5. Combining Inclusion and Exclusion

You can use subdirectory controls as part of a broader scanning strategy.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --subdirs /,admin/,api/ \
  --exclude-subdirs assets/,images/
```

This configuration specifies selected scanning locations and excludes unwanted subdirectories during recursive scanning.

### Example application scope

Suppose the application contains:

```text
/
├── admin/
├── api/
├── assets/
├── images/
└── uploads/
```

Your assessment focuses on:

```text
/
├── admin/
└── api/
```

Static resources and uploads are not part of the intended recursive scope.

A focused configuration can make the assessment easier to manage and analyze.

**Important:** Do not assume that combining inclusion and exclusion options creates a universal allowlist. Verify the actual scan behavior against your installed Dirsearch version and inspect the generated requests.

## 6. Understanding the Difference

Although both options control scanning scope, they serve different purposes.

| Feature | `--subdirs` | `--exclude-subdirs` |
|---|---|---|
| Main purpose | Specify subdirectories to scan | Exclude specified subdirectories |
| Typical use | Focus on selected locations | Avoid unwanted locations |
| Related workflow | Subdirectory scanning | Recursive scanning |
| Example | `--subdirs /,admin/,api/` | `--exclude-subdirs assets/,images/` |

### Simple way to remember

- `--subdirs`: Where should Dirsearch scan?
- `--exclude-subdirs`: Which subdirectories should recursive scanning avoid?

## 7. Practical Scanning Strategies

### Strategy A — Focus on application directories

If the application contains:

```text
/admin/
/api/
/assets/
/images/
```

You can focus on the application directories:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --subdirs /,admin/,api/
```

### Strategy B — Exclude static resources

If you want recursive discovery but do not need static resources:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/,images/,css/,js/
```

### Strategy C — Combine recursion and depth control

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 2 \
  --exclude-subdirs assets/,images/
```

This configuration combines:

- Recursive scanning.
- A maximum recursion depth of two.
- Exclusion of selected subdirectories.

### Strategy D — Use a focused wordlist

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --exclude-subdirs assets/,images/
```

This combines wordlist selection, extension handling, recursion, depth control, and directory exclusion.

## 8. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Example application structure:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
├── assets/
│   ├── css/
│   └── images/
└── uploads/
```

Use a local application and inspect its request logs to understand which locations Dirsearch tests.

### Exercise 1 — Scan selected subdirectories

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --subdirs /,admin/,api/
```

Tasks:

1. Identify the subdirectories specified in the command.
2. Explain the purpose of the root entry `/`.
3. Inspect the requests generated by the scan.
4. Explain when selected subdirectory scanning is useful.

### Exercise 2 — Exclude static resources

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --exclude-subdirs assets/,images/
```

Tasks:

1. Identify the excluded subdirectories.
2. Explain how exclusion affects recursive discovery.
3. Inspect the server logs.
4. Explain why excluding irrelevant directories can reduce request volume.

### Exercise 3 — Combine subdirectory controls

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --subdirs /,admin/,api/ \
  --exclude-subdirs assets/,images/
```

Tasks:

1. Explain the role of each option.
2. Describe the intended scanning scope.
3. Compare the result with Exercise 1.
4. Check whether the installed Dirsearch version handles the combined configuration as expected.

### Exercise 4 — Design your own scanning scope

Given this application:

```text
/
├── admin/
├── api/
├── assets/
├── backups/
├── images/
├── uploads/
└── user/
```

Your objective is to investigate:

```text
/
├── admin/
├── api/
└── user/
```

Tasks:

1. Write a command using `--subdirs`.
2. Write a command using `--exclude-subdirs`.
3. Explain which approach is more appropriate for your intended scope.
4. Explain why the actual request scope should be verified before a larger scan.

## 9. Knowledge Check

**Question 1**

Which option specifies subdirectories to scan?

A. `--exclude-subdirs`

B. `--subdirs`

C. `--recursive`

D. `--max-recursion-depth`

**Question 2**

Which option excludes specified subdirectories during recursive scanning?

A. `--subdirs`

B. `--force-recursive`

C. `--exclude-subdirs`

D. `--deep-recursive`

**Question 3**

What is the purpose of excluding static resource directories?

A. To change the HTTP method.

B. To reduce unnecessary scanning of irrelevant locations.

C. To bypass authentication.

D. To increase the wordlist size.

**Question 4**

What does the following command specify?

```bash
--subdirs /,admin/,api/
```

A. Three HTTP methods.

B. Three file extensions.

C. The root and two selected subdirectories.

D. Three proxy servers.

**Question 5**

When crawling is enabled, what happens to discovered paths inside excluded subdirectories?

A. They are automatically authenticated.

B. They are excluded from the dynamic scan queue.

C. They are converted into file extensions.

D. They are always scanned first.

**Question 6**

Why should you inspect the actual requests generated by Dirsearch?

A. To verify the real scanning scope and behavior.

B. To change the target's configuration.

C. To disable HTTP responses.

D. To modify the server's wordlist.

## 10. Answer Key

1. **B** — `--subdirs` specifies subdirectories to scan.
2. **C** — `--exclude-subdirs` excludes specified subdirectories during recursive scanning.
3. **B** — Excluding irrelevant locations helps reduce unnecessary requests.
4. **C** — The command specifies the root and two selected subdirectories.
5. **B** — Discovered paths inside excluded subdirectories are excluded from the dynamic scan queue when crawling is enabled.
6. **A** — Inspecting requests helps verify the actual behavior and scope.

## 11. Key Takeaways

- `--subdirs` specifies subdirectories to scan.
- `--exclude-subdirs` excludes selected subdirectories during recursive scanning.
- Both options help control scanning scope.
- Excluded paths inside excluded subdirectories are also excluded from the dynamic scan queue when crawling is enabled.
- Subdirectory controls are useful for focused assessments.
- Combining scope controls requires understanding how the installed version handles the configuration.
- Always inspect actual requests to verify scanning behavior.
- Keep recursive scans within an explicitly authorized scope.

## 12. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

