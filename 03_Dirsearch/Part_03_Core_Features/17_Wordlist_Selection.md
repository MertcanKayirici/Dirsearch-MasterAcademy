# 17 — Wordlist Selection

## 1. Overview

A wordlist is one of the most important inputs in directory and file discovery.

Dirsearch uses wordlists to generate candidate paths and send HTTP requests to the target.

For example, a wordlist might contain:

```text
admin
login
dashboard
api
backup
config
```

Dirsearch combines these entries with the target URL and, depending on the configuration, extensions and other transformations.

The quality of a scan depends partly on selecting a wordlist that is appropriate for the target.

A larger wordlist is not automatically a better wordlist. An unnecessarily large list can increase request volume, scan duration, and irrelevant results.

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand how Dirsearch uses wordlists.
- Select a custom wordlist with `-w`.
- Use multiple wordlists.
- Understand bundled wordlist categories.
- Select a wordlist based on the target technology.
- Inspect the resolved wordlist before scanning.
- Recognize the trade-offs between small and large wordlists.

---

## 2. What Is a Wordlist?

A wordlist is a text file containing candidate paths.

In a typical wordlist, each line represents one candidate.

Example:

```text
admin
login
dashboard
api
uploads
robots.txt
```

When scanning:

```text
https://example.com
```

The candidate `admin` may result in a request to:

```text
https://example.com/admin
```

Similarly, `uploads` may result in:

```text
https://example.com/uploads
```

The target server determines how each request is handled.

A response does not necessarily mean that the candidate is a real directory or file. Response interpretation and filtering are covered in later lessons.

---

## 3. Selecting a Custom Wordlist

Dirsearch supports custom wordlists through:

```bash
-w
```

The long option is:

```bash
--wordlists
```

Basic syntax:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

The wordlist path can be relative:

```bash
-w wordlist.txt
```

Or absolute:

```bash
-w /home/student/wordlists/custom.txt
```

### Relative vs. Absolute Paths

| Path Type | Example |
|---|---|
| Relative | `wordlists/common.txt` |
| Absolute | `/home/student/wordlists/common.txt` |

A relative path is interpreted from the current working directory.

An absolute path identifies the file using its full filesystem location.

If Dirsearch cannot find the wordlist, check:

1. Whether the file exists.
2. Whether the path is correct.
3. Whether the current working directory is correct.
4. Whether the process has permission to read the file.

---

## 4. Using Multiple Wordlists

Dirsearch supports multiple wordlist files separated by commas.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w common.txt,custom.txt
```

You can also provide paths:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlists/common.txt,wordlists/application.txt
```

This allows you to combine different candidate collections.

For example:

| Wordlist | Intended Focus |
|---|---|
| `common.txt` | Common paths |
| `application.txt` | Application-specific paths |
| `custom.txt` | Candidates created for your lab |

### Why Combine Wordlists?

Different lists may contain different candidate paths.

Combining them can improve coverage when the lists have complementary content.

However, adding more wordlists also increases the number of candidates that may be generated.

Avoid combining large lists without considering the resulting request volume.

---

## 5. Bundled Wordlist Categories

Dirsearch includes categorized wordlist data inside its repository.

These categories are stored under:

```text
db/categories/
```

You can select categories using:

```bash
--wordlist-categories
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common
```

### Available Categories

The documented bundled categories include:

| Category | General Focus |
|---|---|
| `extensions` | Extension-related discovery |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | General web paths |
| `common` | Common discovery paths |
| `aggressive` | More aggressive discovery candidates |

The `aggressive` category contains entries that are more likely to trigger WAF rules.

The default wordlist and `common` category omit aggressive entries.

Use aggressive candidates only when they are appropriate for the authorized assessment.

### Selecting a Category

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories conf
```

You can select multiple categories:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf,backups
```

To include all bundled categories:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories all
```

**Important:** `all` also includes the `aggressive` category.

Do not use it automatically just because it provides broader coverage.

---

## 6. Choosing a Wordlist Based on the Target

Different applications expose different types of resources.

A wordlist suitable for one application may be less useful for another.

Consider the following examples:

| Target Type | Useful Wordlist Focus |
|---|---|
| General website | Common web paths |
| PHP application | PHP-related paths and extensions |
| Python application | Python-related paths |
| Java application | Java-related paths |
| .NET application | .NET-related paths |
| Node.js application | Node.js-related paths |
| Web infrastructure | Configuration and infrastructure paths |
| Version-controlled project | VCS-related paths |
| Application with backup artifacts | Backup-related paths |

Dirsearch provides technology-specific categories in its bundled discovery data.

The objective is not to guess every possible path. It is to choose candidates that make sense for the application being assessed.

### Example: PHP Application

For an authorized PHP lab:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,web \
  -e php
```

### Example: Configuration Discovery

For a local test application:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories conf
```

These examples demonstrate category selection. They do not imply that every candidate will exist on the target.

---

## 7. The Default Wordlist

Dirsearch includes a default wordlist:

```text
db/dicc.txt
```

When no custom wordlist is specified, Dirsearch uses its default wordlist behavior.

You can explicitly select a custom list:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w /path/to/custom.txt
```

The default wordlist is useful for getting started, but a custom list may be more appropriate when the assessment has a specific scope or technology focus.

---

## 8. Inspecting Wordlist Processing

Choosing a wordlist is only part of the process.

Dirsearch may also transform or expand entries depending on the selected options.

For example:

- Extensions can be applied.
- Prefixes can be added.
- Suffixes can be added.
- Case transformations can be applied.
- Templates can generate additional candidates.

These features are covered in the following lessons.

Before starting a scan, Dirsearch provides:

```bash
--wordlist-status
```

This option displays the resolved wordlist files and generated entry count, then exits.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlists/common.txt \
  --wordlist-status
```

This is useful for checking what Dirsearch will process before sending requests.

### Limiting Generated Entries

Dirsearch also supports:

```bash
--wordlist-max-size
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlists/common.txt \
  --wordlist-max-size 10000
```

The documented default maximum is 500,000 generated entries.

This limit helps prevent unexpectedly large wordlist generation.

---

## 9. Wordlist Size and Scan Efficiency

Wordlist size influences the potential workload.

Consider three hypothetical wordlists:

| Wordlist | Entries |
|---|---:|
| Small | 500 |
| Medium | 10,000 |
| Large | 100,000 |

Assuming each entry produces one request, the potential request counts would be:

- Small: 500 requests.
- Medium: 10,000 requests.
- Large: 100,000 requests.

Actual request counts may differ because extensions, transformations, exclusions, and other options can change the generated candidates.

### Small Wordlists

Advantages:

- Lower request volume.
- Faster initial checks.
- Easier result review.

Limitations:

- May miss less common paths.
- May not cover application-specific resources.

### Large Wordlists

Advantages:

- Broader candidate coverage.
- More opportunities to identify uncommon paths.

Limitations:

- Higher request volume.
- Longer execution time.
- More irrelevant responses.
- Greater potential impact on the target.

### Practical Principle

Start with a focused list and expand only when the assessment requires broader coverage.

A carefully selected wordlist is often more useful than an unnecessarily large one.

---

## 10. A Practical Wordlist Selection Workflow

Use this workflow when preparing an authorized discovery scan.

### Step 1 — Understand the Target

Identify available information about the application:

- Technology stack.
- Application type.
- Known URL structure.
- Assessment scope.

Do not assume a technology based only on an arbitrary response.

### Step 2 — Select a Starting Wordlist

Choose a small, relevant list or a bundled category.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common
```

### Step 3 — Add Relevant Categories

If the assessment requires configuration-path discovery:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf
```

### Step 4 — Inspect the Generated Wordlist

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf \
  --wordlist-status
```

Review the resolved files and generated entry count.

### Step 5 — Run the Scan

After checking the inputs and scope:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf
```

### Step 6 — Review Results

Evaluate the results before deciding whether additional wordlists are necessary.

Do not assume that a larger scan is automatically a more successful scan.

---

## 11. Common Mistakes

### Mistake 1 — Using an Incorrect File Path

Incorrect:

```bash
-w /wordlists/common.txt
```

If that file does not exist at the specified location, Dirsearch cannot load it.

Verify the path first.

### Mistake 2 — Selecting Every Category Automatically

Using:

```bash
--wordlist-categories all
```

includes the aggressive category.

Choose categories according to the assessment requirements.

### Mistake 3 — Ignoring Generated Entry Counts

A small source file can produce more entries after transformations.

Use:

```bash
--wordlist-status
```

to inspect the resolved input and generated count.

### Mistake 4 — Assuming a Larger List Is Always Better

A large list may generate more requests without producing more useful findings.

Prioritize relevance.

### Mistake 5 — Ignoring Duplicate Candidates

Different wordlists may contain overlapping paths.

Combining them does not necessarily provide an equivalent increase in unique coverage.

Review the generated workload and results.

---

## 12. Practical Exercises

Use a local lab or an explicitly authorized target for these exercises.

### Exercise 1 — Inspect the Default Wordlist

Locate:

```text
db/dicc.txt
```

Inspect its contents.

Answer:

- What does one line represent?
- Why does a wordlist contain candidate paths instead of complete URLs?

### Exercise 2 — Create a Custom Wordlist

Create:

```text
custom.txt
```

Contents:

```text
admin
login
dashboard
api
uploads
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt
```

### Exercise 3 — Use Multiple Wordlists

Create a second file:

```text
application.txt
```

Contents:

```text
profile
settings
reports
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt,application.txt
```

Explain why combining wordlists can improve coverage.

### Exercise 4 — Select Categories

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf
```

Identify the purpose of each selected category.

### Exercise 5 — Inspect Wordlist Status

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common,conf \
  --wordlist-status
```

Record:

- The resolved wordlist files.
- The generated entry count.

### Exercise 6 — Limit Wordlist Generation

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-categories common \
  --wordlist-max-size 10000 \
  --wordlist-status
```

Explain the purpose of the maximum entry limit.

---

## 13. Knowledge Check

**Question 1**

What does one line in an ordinary Dirsearch wordlist represent?

**Question 2**

Which option selects a custom wordlist?

**Question 3**

How can you provide multiple wordlist files?

**Question 4**

Where are Dirsearch's bundled wordlist categories stored?

**Question 5**

Which option selects bundled wordlist categories?

**Question 6**

What does the `all` category selector include?

**Question 7**

Which option previews resolved wordlist files and generated entry counts?

**Question 8**

What is the documented default maximum generated wordlist size?

**Question 9**

Why is a larger wordlist not always better?

**Question 10**

Why should you select wordlists according to the target technology?

### Answer Key

1. A candidate path.
2. `-w` or `--wordlists`.
3. Separate the file paths with commas.
4. `db/categories/`.
5. `--wordlist-categories`.
6. All bundled categories, including `aggressive`.
7. `--wordlist-status`.
8. 500,000 generated entries.
9. It can increase request volume, scan duration, and irrelevant results.
10. Different technologies and applications may expose different paths and resources.

---

## 14. Key Takeaways

- Wordlists contain candidate paths.
- Dirsearch supports custom wordlists through `-w`.
- Multiple wordlists can be separated by commas.
- Bundled categories are stored in `db/categories/`.
- `--wordlist-categories` selects bundled categories.
- The `all` selector includes aggressive entries.
- `--wordlist-status` previews resolved files and generated entry counts.
- `--wordlist-max-size` limits generated entries.
- Wordlist relevance is more important than size alone.
- Always consider request volume and assessment scope.

---

## 15. References

- [Dirsearch — Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>