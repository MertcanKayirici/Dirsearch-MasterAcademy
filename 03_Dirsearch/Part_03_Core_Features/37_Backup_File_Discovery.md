# Backup File Discovery

## 1. Overview

Web applications sometimes leave backup copies of files on their servers.

These files may be created during:

- Application updates.
- Manual maintenance.
- Deployment operations.
- Configuration changes.
- Database migrations.
- Development and debugging.

Backup files can expose information that is not available through the application's normal interface.

Dirsearch provides an optional feature called `--find-backup` to discover backup candidates associated with files it has already matched.

This lesson explains how the feature works, which candidates it generates, and how to use it responsibly.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain why backup files matter during web content discovery.
- Understand how `--find-backup` works.
- Distinguish backup discovery from ordinary wordlist enumeration.
- Identify common backup filename patterns.
- Understand which paths are eligible for expansion.
- Use backup discovery in an authorized lab.
- Interpret the limitations of backup candidate generation.

## 3. What Are Backup Files?

A backup file is an additional copy of an existing file.

Developers and administrators may create backup copies before changing or replacing important files.

For example, an application might contain:

```text
config.php
```

A developer may create a backup:

```text
config.php.bak
```

Other possible names include:

```text
config.php~
config.php.old
config.php.bkp
```

The exact naming convention depends on the software, editor, deployment process, or administrator.

### 3.1 Why Are Backup Files Interesting?

Backup files can sometimes expose information such as:

- Application configuration.
- Database connection settings.
- Source code.
- Internal application logic.
- Old versions of scripts.
- Deployment-related information.

For example, a publicly accessible backup of a configuration file could contain credentials that should never have been exposed.

A backup file is not automatically sensitive, but its contents and accessibility should be evaluated carefully.

## 4. Common Backup Filename Patterns

Some commonly encountered backup patterns include:

| Original file | Possible backup candidate |
|---|---|
| `config.php` | `config.php.bak` |
| `config.php` | `config.php~` |
| `config.php` | `config.php.old` |
| `index.html` | `index.html.bak` |
| `settings.py` | `settings.py.swp` |
| `database.sql` | `database.sql.zip` |

These are examples of naming conventions, not guarantees that a backup exists.

A server may use completely different naming patterns or store backups outside the web-accessible directory.

## 5. What Is `--find-backup`?

Dirsearch provides:

```bash
--find-backup
```

This option enables backup discovery for files that Dirsearch has already matched.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --find-backup
```

The important detail is that backup candidates are generated dynamically after a file match.

Dirsearch does not simply append every backup suffix to every wordlist entry.

### 5.1 How It Works

Consider a wordlist containing:

```text
test.php
admin.php
config.php
```

Suppose Dirsearch discovers:

```text
test.php
```

With `--find-backup` enabled, Dirsearch can add backup candidates associated with that matched file.

Examples include:

```text
test.php~
test.php.bak
test.bak
```

These additional candidates are placed into the discovery workflow.

The process can be represented as:

```text
Wordlist Entry
      |
      v
Request Generated
      |
      v
File Matched
      |
      v
Backup Candidates Generated
      |
      v
Candidates Added to Scan Queue
      |
      v
Candidate Requests Processed
      |
      v
Results Classified
```

The feature is therefore a secondary discovery mechanism triggered by a successful file match.

## 6. Backup Discovery vs. Ordinary Wordlist Enumeration

These approaches are related, but they work differently.

| Ordinary enumeration | Backup discovery |
|---|---|
| Processes entries from the configured wordlist. | Generates candidates from matched files. |
| Uses predefined wordlist entries. | Uses dynamically generated filename variations. |
| Can test directories and files. | Focuses on backup candidates associated with discovered files. |
| Runs as part of the normal scan. | Adds candidates after a file match. |

### 6.1 Why Dynamic Discovery Is Useful

Imagine a wordlist containing:

```text
config.php
admin.php
index.php
```

Without backup discovery, Dirsearch tests the entries provided by the wordlist and its configured transformations.

With `--find-backup`, a matched file can produce additional candidates.

This can reveal backup naming patterns without requiring you to add every possible backup variation to the original wordlist.

## 7. Backup Candidate Generation Rules

The current implementation applies specific rules when generating candidates.

Understanding these rules helps avoid incorrect assumptions.

### 7.1 Full Filename Candidates

For a matched filename such as:

```text
test.php
```

Dirsearch can generate candidates that retain the original filename and add backup or archive suffixes.

Examples:

```text
test.php~
test.php.bak
test.php.zip
test.php.tar
```

### 7.2 Extension-Stripped Basename Candidates

Dirsearch can also generate archive candidates from the basename without its original extension.

For example:

```text
test.php
```

May produce:

```text
test.bak
test.zip
test.tar
```

This behavior is relevant when backup archives are named after the original file without preserving its extension.

### 7.3 Existing Backup-Looking Paths

Paths that already look like backup files are not expanded again.

For example, if Dirsearch discovers:

```text
test.php.swp
```

It does not repeatedly generate another layer of backup variations from that path.

This prevents unnecessary recursive expansion of backup-like filenames.

### 7.4 Media Files

Media files are not expanded through the backup discovery process.

This avoids generating unnecessary backup candidates for file types that are excluded by the feature's current rules.

## 8. Backup Discovery and Extension Exclusions

Backup candidates honor the configured extension exclusions.

Dirsearch provides:

```bash
-X EXTENSIONS
```

Or:

```bash
--exclude-extensions EXTENSIONS
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --find-backup \
  -X jpg,png,gif
```

This configures extension exclusions for the scan, including dynamically generated backup candidates.

The exclusion rules should be considered when interpreting why a particular candidate was not tested.

## 9. Running a Backup Discovery Scan

A basic command is:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup
```

This enables backup discovery while processing the selected wordlist.

### 9.1 Combining Backup Discovery with Extensions

You can also combine the feature with extension selection:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  --find-backup
```

This configures the scan to test the selected extensions and generate backup candidates for matched files.

### 9.2 Combining with a Report

To save the results:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup \
  -O json \
  -o backup-results.json
```

A structured report makes it easier to review discovered paths after the scan.

## 10. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A local web application.
- A small wordlist.
- Permission to create test files in the application's web root.

For this lab, create a harmless test file and one or more backup copies.

Example local test structure:

```text
web-root/
├── index.html
├── test.php
├── test.php.bak
└── test.bak
```

Do not place real credentials, production configuration, or private information in these test files.

### Exercise 1 — Scan Without Backup Discovery

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Observe the discovered files.

Questions:

1. Was `test.php` discovered?
2. Was `test.php.bak` discovered?
3. What determines whether a filename is tested during ordinary enumeration?

### Exercise 2 — Enable Backup Discovery

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup
```

Compare the results with Exercise 1.

Questions:

1. Did additional candidates appear?
2. Which matched file caused the additional candidates to be generated?
3. How does dynamic discovery differ from adding suffixes to every wordlist entry?

### Exercise 3 — Examine Candidate Patterns

Use a matched file named:

```text
test.php
```

Look for candidates such as:

```text
test.php~
test.php.bak
test.bak
```

Questions:

1. Which candidates preserve the original extension?
2. Which candidates use the extension-stripped basename?
3. Why can both naming styles be useful?

### Exercise 4 — Test Extension Exclusions

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup \
  -X jpg,png,gif
```

Observe the results.

Questions:

1. What does `-X` configure?
2. Why do exclusions matter when candidates are generated dynamically?
3. Can an excluded extension affect backup discovery?

### Exercise 5 — Export Results

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup \
  -O json \
  -o backup-results.json
```

Inspect the report.

Questions:

1. How can structured output help with later analysis?
2. Why should backup candidates and confirmed discoveries be distinguished?
3. Why is a candidate filename not proof that a file exists?

## 11. Interpreting Results

Backup discovery produces additional requests, but not every generated candidate will be accessible.

Consider these possible outcomes:

| Response | Possible interpretation |
|---|---|
| `200 OK` | The candidate may be accessible. |
| `403 Forbidden` | The server may recognize the resource but deny access. |
| `404 Not Found` | The candidate was not found at that path. |
| `301` or `302` | The server redirected the request. |
| `500 Internal Server Error` | The server encountered an error while processing the request. |

Always interpret results using the application's behavior and the response filters configured for the scan.

A generated candidate is only a request target. It is not evidence that the corresponding backup file exists.

## 12. Limitations and Responsible Use

Backup discovery has several limitations:

- It only generates candidates based on files that Dirsearch has already matched.
- It cannot guarantee that every backup naming convention will be tested.
- Backup files may be stored outside the web root.
- Server-side access controls may prevent access.
- Extension exclusions can affect generated candidates.
- Media files and paths that already look like backups are not expanded again.

### Responsible Use

Only use backup discovery against systems you own or have explicit authorization to assess.

If a backup file exposes sensitive information:

1. Do not redistribute its contents.
2. Avoid collecting unnecessary sensitive data.
3. Record the affected path and relevant evidence.
4. Report the exposure through the authorized disclosure process.
5. Follow the system owner's instructions for handling the finding.

## 13. Knowledge Check

### Questions

**1. Which option enables backup discovery?**

A. `--recursive`

B. `--find-backup`

C. `--save-response`

D. `--full-url`

**2. When are backup candidates generated?**

A. Before every request.

B. Only when the wordlist is loaded.

C. After Dirsearch matches a file.

D. Only after the scan finishes.

**3. Which candidate can be generated from `test.php`?**

A. `test.php.bak`

B. `random.php.bak`

C. `unknown-folder/`

D. `unrelated.txt`

**4. Does backup discovery apply its suffixes to the entire wordlist?**

A. Yes, always.

B. No, candidates are generated dynamically from matched files.

C. Only when using CSV output.

D. Only when recursion is enabled.

**5. What happens to paths that already look like backups?**

A. They are expanded indefinitely.

B. They are not expanded again.

C. They are automatically deleted.

D. They are converted into directories.

**6. Which option configures extension exclusions?**

A. `-e`

B. `-w`

C. `-X`

D. `-r`

**7. Does generating a backup candidate prove that the file exists?**

A. Yes.

B. No, it must be tested and the response interpreted.

C. Only when the candidate ends in `.bak`.

D. Only when JSON output is enabled.

### Answer Key

1. **B** — `--find-backup` enables backup discovery.
2. **C** — Candidates are generated after a file match.
3. **A** — `test.php.bak` is a valid example.
4. **B** — Candidates are generated dynamically from matched files.
5. **B** — Backup-looking paths are not expanded again.
6. **C** — `-X` configures excluded extensions.
7. **B** — A candidate must be requested and its response evaluated.

## 14. Key Takeaways

- Backup files may expose source code, configuration, or older application versions.
- Dirsearch provides `--find-backup` for optional backup discovery.
- Backup candidates are generated after a file has been matched.
- The feature does not apply backup suffixes to the entire wordlist.
- Full filenames can receive backup and archive suffixes.
- Extension-stripped basenames can receive archive suffixes.
- Media files and paths that already look like backups are not expanded again.
- Dynamically generated candidates honor extension exclusions.
- A candidate is not proof that a resource exists.
- Always perform backup discovery within an authorized scope.

## 15. References

- [Dirsearch — Official Usage Guide: Backup Discovery](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md#backup-discovery)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>