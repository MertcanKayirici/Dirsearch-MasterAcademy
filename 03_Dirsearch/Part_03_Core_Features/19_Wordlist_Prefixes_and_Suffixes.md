# 19 — Wordlist Prefixes and Suffixes

## 1. Overview

Dirsearch can expand wordlist entries by adding custom prefixes and suffixes.

A **prefix** is text added before a wordlist entry.

A **suffix** is text added after a wordlist entry.

For example, given:

```text
tools
```

Prefixes can generate:

```text
tools
.tools
admintools
_tools
```

Suffixes can generate:

```text
tools
tools~
tools.bak
```

Dirsearch provides two options for these transformations:

- `--prefixes`
- `--suffixes`

These options help discover paths that follow naming conventions or use common filename variations.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain prefixes and suffixes.
- Use `--prefixes` and `--suffixes`.
- Supply multiple values separated by commas.
- Understand how prefixes and suffixes expand entries.
- Estimate the impact on generated wordlist size.
- Preview the generated wordlist before scanning.

---

## 2. Understanding Prefixes

A prefix is a string placed before an existing wordlist entry.

Consider this wordlist:

```text
tools
admin
config
```

Without transformations, the entries remain:

```text
tools
admin
config
```

Now add prefixes:

```bash
--prefixes .,admin,_
```

Dirsearch generates the original entries and prefixed variations.

Conceptual result:

```text
tools
.tools
admintools
_tools

admin
.admin
adminadmin
_admin

config
.config
adminconfig
_config
```

The prefix is concatenated directly with the original entry.

Dirsearch does not automatically insert a separator between the prefix and the word.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --prefixes .,admin,_
```

The values are separated by commas.

### Important Detail

The original wordlist entries are retained.

Prefixes add additional candidates; they do not simply replace the original entries.

---

## 3. Understanding Suffixes

A suffix is a string placed after an existing wordlist entry.

Consider this wordlist:

```text
index.php
internal
backup
```

Use:

```bash
--suffixes ~,.bak,.old
```

Conceptual generated entries:

```text
index.php
index.php~
index.php.bak
index.php.old

internal
internal~
internal.bak
internal.old

backup
backup~
backup.bak
backup.old
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --suffixes ~,.bak,.old
```

Suffixes are useful when looking for files that may have been renamed, copied, or retained as backups.

### Important Detail

The original entries are retained alongside their suffix variations.

Dirsearch does not automatically insert a separator before a suffix.

For example:

```text
config + .bak = config.bak
```

---

## 4. Prefix and Suffix Options

| Option | Purpose |
|---|---|
| `--prefixes` | Adds custom prefixes to wordlist entries |
| `--suffixes` | Adds custom suffixes to wordlist entries |

Both options accept comma-separated values.

Examples:

```bash
--prefixes .,admin,_
```

```bash
--suffixes ~,.bak,.old
```

You can use these options with a custom wordlist:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --prefixes .,admin,_ \
  --suffixes ~,.bak
```

This example combines both transformations.

When using multiple transformations together, inspect the generated wordlist rather than assuming how every combination will be expanded.

---

## 5. Choosing Useful Prefixes

Prefix selection should reflect plausible naming conventions.

Examples:

| Prefix | Example Candidate | Possible Context |
|---|---|---|
| `.` | `.env` | Hidden files |
| `_` | `_config` | Underscore naming |
| `admin` | `adminpanel` | Administrative naming |
| `old_` | `old_config` | Older resource names |
| `dev_` | `dev_api` | Development naming |

These are examples of naming patterns, not evidence that such paths exist on a target.

### Example: Hidden-File Discovery

Wordlist:

```text
env
git
htaccess
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w hidden-files.txt \
  --prefixes .
```

The prefix can generate candidates such as:

```text
env
.env
git
.git
htaccess
.htaccess
```

This is useful when the assessment specifically includes hidden-file discovery.

---

## 6. Choosing Useful Suffixes

Suffixes are commonly used to generate filename variations.

Examples:

| Suffix | Example Candidate | Possible Context |
|---|---|---|
| `~` | `config.php~` | Editor backup |
| `.bak` | `config.php.bak` | Backup copy |
| `.old` | `config.php.old` | Older file |
| `.orig` | `config.php.orig` | Original copy |
| `.backup` | `config.php.backup` | Backup naming |

### Example: Backup Filename Variations

Wordlist:

```text
config.php
database.php
settings.php
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w files.txt \
  --suffixes ~,.bak,.old
```

This expands the candidate filenames with the selected suffixes.

The purpose is to test common naming variations without manually writing every possible filename.

---

## 7. Understanding Wordlist Expansion Size

Prefixes and suffixes increase the number of generated candidates.

Assume:

- The original wordlist contains \(N\) entries.
- You provide \(P\) prefixes.
- You provide \(S\) suffixes.

For prefixes alone, the documented behavior retains each original entry and adds its prefixed variations.

A useful estimate is:

\[
N(1+P)
\]

For suffixes alone:

\[
N(1+S)
\]

### Example

Suppose:

- Original wordlist: 1,000 entries.
- Prefixes: 3.
- Suffixes: 2.

Prefix-only estimate:

\[
1000(1+3)=4000
\]

Suffix-only estimate:

\[
1000(1+2)=3000
\]

These estimates describe each transformation independently.

Do not assume that combining prefixes and suffixes always produces the simple product of these totals. The final result depends on the wordlist-generation behavior and other selected options.

### Why This Matters

A larger generated wordlist can increase:

- HTTP request volume.
- Scan duration.
- Processing overhead.
- Duplicate candidates.
- Irrelevant responses.

Use transformations only when they serve a clear discovery objective.

---

## 8. Previewing Generated Entries

Before starting a scan, Dirsearch provides:

```bash
--wordlist-status
```

This option displays the resolved wordlist files and generated entry count, then exits.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --prefixes .,admin,_ \
  --suffixes ~,.bak \
  --wordlist-status
```

Review the generated entry count before running the actual scan.

You can also limit generated entries with:

```bash
--wordlist-max-size
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --prefixes .,admin,_ \
  --suffixes ~,.bak \
  --wordlist-max-size 10000 \
  --wordlist-status
```

The documented default maximum is 500,000 generated entries.

---

## 9. Practical Workflows

All examples are intended for local labs or explicitly authorized targets.

### Workflow 1 — Hidden-File Candidates

Create `hidden-files.txt`:

```text
env
git
htaccess
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w hidden-files.txt \
  --prefixes . \
  --wordlist-status
```

Review the generated entries.

### Workflow 2 — Backup Filename Candidates

Create `application-files.txt`:

```text
config.php
database.php
settings.php
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w application-files.txt \
  --suffixes ~,.bak,.old \
  --wordlist-status
```

Review the generated entry count.

### Workflow 3 — Multiple Prefixes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --prefixes .,_,dev_ \
  --wordlist-status
```

Compare the generated count with the original wordlist.

### Workflow 4 — Combined Transformations

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --prefixes .,admin \
  --suffixes ~,.bak \
  --wordlist-status
```

Observe the generated entry count and compare it with the prefix-only and suffix-only results.

---

## 10. Common Mistakes

### Mistake 1 — Forgetting Comma Separation

Correct:

```bash
--prefixes .,admin,_
```

This provides three prefix values.

### Mistake 2 — Expecting Automatic Separators

Given:

```text
Prefix: admin
Entry:  config
```

The resulting candidate is:

```text
adminconfig
```

It is not automatically:

```text
admin_config
```

If a separator is required, include it in the prefix:

```bash
--prefixes admin_
```

### Mistake 3 — Assuming Original Entries Are Removed

The original entries remain in the generated wordlist.

Prefix and suffix transformations add variations.

### Mistake 4 — Selecting Too Many Variations

A large number of prefixes and suffixes can increase the generated wordlist substantially.

Start with a small, relevant set.

### Mistake 5 — Ignoring the Generated Entry Count

Always consider using:

```bash
--wordlist-status
```

before a large scan.

### Mistake 6 — Treating Every Backup Candidate as a Finding

A generated candidate is only a request path.

It is not evidence that a backup file exists.

You must evaluate the HTTP response and validate the result.

---

## 11. Practical Exercises

Use a local lab or an explicitly authorized target.

### Exercise 1 — Basic Prefix

Create:

```text
prefix-test.txt
```

Contents:

```text
tools
admin
config
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w prefix-test.txt \
  --prefixes .
```

Write down the original entries and their prefixed variations.

### Exercise 2 — Multiple Prefixes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w prefix-test.txt \
  --prefixes .,_,dev_
```

How many prefix values did you provide?

What happens to the original entries?

### Exercise 3 — Basic Suffix

Create:

```text
suffix-test.txt
```

Contents:

```text
config.php
database.php
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w suffix-test.txt \
  --suffixes ~,.bak
```

Write down the generated filename variations.

### Exercise 4 — Combined Transformations

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w suffix-test.txt \
  --prefixes old_,backup_ \
  --suffixes ~,.bak \
  --wordlist-status
```

Record the generated entry count.

Compare it with the results of using prefixes and suffixes independently.

### Exercise 5 — Design a Focused Wordlist

Create a wordlist containing five filenames relevant to a fictional application.

Choose:

- Two useful prefixes.
- Two useful suffixes.

Run `--wordlist-status` and explain why your choices are relevant to the application.

---

## 12. Knowledge Check

**Question 1**

What is a prefix?

**Question 2**

What is a suffix?

**Question 3**

Which option adds custom prefixes?

**Question 4**

Which option adds custom suffixes?

**Question 5**

How are multiple prefix or suffix values separated?

**Question 6**

Are original wordlist entries retained after prefix expansion?

**Question 7**

Does Dirsearch automatically insert separators between a prefix and an entry?

**Question 8**

Why might `--suffixes ~,.bak,.old` be useful?

**Question 9**

Which option previews the generated wordlist entry count?

**Question 10**

Why should you avoid unnecessary prefix and suffix combinations?

### Answer Key

1. A string added before a wordlist entry.
2. A string added after a wordlist entry.
3. `--prefixes`.
4. `--suffixes`.
5. With commas.
6. Yes.
7. No. The supplied prefix is concatenated directly.
8. It generates common filename variations that may represent backup or older files.
9. `--wordlist-status`.
10. They can increase request volume, scan duration, and irrelevant results.

---

## 13. Key Takeaways

- Prefixes are added before wordlist entries.
- Suffixes are added after wordlist entries.
- Use `--prefixes` to define custom prefixes.
- Use `--suffixes` to define custom suffixes.
- Multiple values are separated by commas.
- Original entries are retained.
- Separators must be included explicitly when required.
- Prefixes and suffixes can increase wordlist size.
- Use `--wordlist-status` to inspect generated entries.
- Select transformations based on realistic naming patterns and authorized assessment scope.

---

## 14. References

- [Dirsearch — Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>