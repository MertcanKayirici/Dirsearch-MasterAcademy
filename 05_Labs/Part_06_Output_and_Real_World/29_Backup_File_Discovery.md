# Lab 29 — Backup File Discovery

## 1. Lab Overview

During web application content discovery, you may find more than directories and application endpoints.

Web servers sometimes expose backup copies of files that were created during development, deployment, maintenance, or troubleshooting.

These files can reveal information that was not intended to be publicly accessible.

Examples include:

- Backup copies of source code.
- Old configuration files.
- Database exports.
- Temporary editor files.
- Archived application files.
- Previous versions of web pages.

In this lab, you will learn how to identify backup file naming patterns, use Dirsearch's `--find-backup` option, and verify discovered candidates.

You will perform all exercises against a local training application.

**Difficulty:** Intermediate

**Estimated Time:** 60–90 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 07 — Extension Discovery
- Lab 08 — EXT Token and Force Extensions
- Lab 26 — Save and Interpret Reports
- Basic HTTP and file extension knowledge

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why backup files matter during web content discovery.
2. Recognize common backup filename patterns.
3. Identify backup-related extensions.
4. Understand how backup candidates are generated.
5. Use Dirsearch's `--find-backup` option.
6. Understand when Dirsearch generates backup candidates.
7. Distinguish ordinary files from backup candidates.
8. Verify discovered files with HTTP requests.
9. Identify false positives.
10. Document backup discovery findings.

---

## 3. What Are Backup Files?

A backup file is a copy of an existing file that is retained for recovery, versioning, or maintenance purposes.

Developers and administrators may create backups before changing application files.

For example, before modifying:

```text
config.php
```

A developer might create:

```text
config.php.bak
```

If the original file is damaged, the backup can be used to restore it.

However, if the web server exposes the backup file publicly, visitors may be able to retrieve its contents.

### Example

Normal application file:

```text
http://127.0.0.1:8000/config.php
```

Potential backup:

```text
http://127.0.0.1:8000/config.php.bak
```

The second URL may expose an older copy of the configuration file.

Whether this is a security issue depends on the file's contents and access controls.

---

## 4. Why Are Backup Files Important?

Backup files can reveal information about an application's internal implementation.

Consider the following examples:

| Backup Type | Possible Information |
|---|---|
| Source code backup | Application logic and implementation details |
| Configuration backup | Database connection settings and application configuration |
| Database backup | Application records and stored data |
| Environment backup | Environment-specific settings |
| Log backup | Historical application activity |
| Archived application | Older application files and directory structure |
| Temporary editor file | Unsaved or previous file contents |

### Potential Security Impact

Exposed backup files may reveal:

- Database connection strings.
- Internal API endpoints.
- Application configuration.
- Old source code.
- Debugging information.
- Internal directory structures.
- Historical versions of application files.

A backup file is not automatically vulnerable.

You must verify:

1. Whether the file is accessible.
2. Whether it contains meaningful data.
3. Whether the data is sensitive.
4. Whether the exposure violates the application's security requirements.

---

## 5. Common Backup Naming Patterns

Backup files can use many naming conventions.

### 5.1 Backup Suffixes

| Pattern | Example |
|---|---|
| `.bak` | `config.php.bak` |
| `.backup` | `config.php.backup` |
| `.old` | `config.php.old` |
| `~` | `config.php~` |
| `.orig` | `config.php.orig` |
| `.save` | `config.php.save` |

### 5.2 Archive Extensions

| Extension | Description |
|---|---|
| `.zip` | ZIP archive |
| `.tar` | TAR archive |
| `.gz` | Gzip-compressed file |
| `.tgz` | Gzip-compressed TAR archive |
| `.tar.gz` | Compressed TAR archive |
| `.7z` | 7-Zip archive |
| `.rar` | RAR archive |

### 5.3 Database Backup Extensions

| Extension | Possible Purpose |
|---|---|
| `.sql` | SQL database export |
| `.sqlite` | SQLite database |
| `.db` | Database file |
| `.dump` | Database dump |
| `.bak` | Database backup |

### 5.4 Temporary and Editor Files

| Pattern | Possible Origin |
|---|---|
| `.swp` | Vim swap file |
| `.swo` | Vim temporary file |
| `.tmp` | Temporary file |
| `.temp` | Temporary file |
| `~` | Editor backup suffix |

These patterns are examples, not a guarantee that every application uses them.

---

## 6. Understanding Dirsearch Backup Discovery

Dirsearch provides:

```text
--find-backup
```

This option dynamically queues backup candidates after Dirsearch matches a file.

This behavior is important.

Dirsearch does not simply append every backup suffix to every wordlist entry.

Instead, it uses discovered files as the basis for generating additional candidates.

### Example

Suppose the wordlist contains:

```text
test.php
```

Dirsearch matches:

```text
test.php
```

With `--find-backup` enabled, Dirsearch can add candidates such as:

```text
test.php~
test.php.bak
test.bak
```

The exact generated candidates depend on the filename, supported patterns, and filtering rules.

### Why Is This Useful?

Imagine a wordlist containing 10,000 entries.

Generating every possible backup variation for every entry could produce a large number of unnecessary requests.

Dynamic backup discovery focuses additional requests on files that Dirsearch has already matched.

### Important Behavior

Current Dirsearch backup discovery follows several rules:

- Backup candidates are queued after a file match.
- Dynamic candidates honor `--exclude-extensions`.
- Media files are not expanded.
- Paths that already look like backups are not expanded again.
- Full filenames can receive backup and archive suffixes.
- Extension-stripped basenames receive archive suffixes only.

For example:

```text
test.php.swp
```

can be generated as a candidate.

However:

```text
test.swp
```

is not generated by the extension-stripped basename rule.

This distinction prevents some unnecessary candidate combinations.

---

## 7. Prepare the Local Training Environment

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/backup-lab
cd ~/dirsearch-labs/backup-lab
```

Create the following directories:

```bash
mkdir wordlists
mkdir webroot
mkdir reports
```

Your workspace should look like this:

```text
backup-lab/
├── wordlists/
├── webroot/
└── reports/
```

### Create the Training Files

Navigate to the webroot:

```bash
cd webroot
```

Create a normal PHP-like training file:

```bash
nano test.php
```

Add:

```php
<?php

echo "Normal application file";

?>
```

Create a backup copy:

```bash
cp test.php test.php.bak
```

Create another backup:

```bash
cp test.php test.php.old
```

Create a temporary file:

```bash
cp test.php test.php~
```

Create an archive candidate:

```bash
tar -czf test.php.tar.gz test.php
```

Create a second normal file:

```bash
nano config.php
```

Add:

```php
<?php

echo "Training configuration file";

?>
```

Create its backup:

```bash
cp config.php config.php.backup
```

Your webroot should contain:

```text
webroot/
├── test.php
├── test.php.bak
├── test.php.old
├── test.php~
├── test.php.tar.gz
├── config.php
└── config.php.backup
```

### Important

These are harmless training files.

Do not place real credentials, production configuration, or sensitive information in this training environment.

---

## 8. Start the Local Web Server

From the `backup-lab` directory, start a local PHP development server:

```bash
php -S 127.0.0.1:8000 -t webroot
```

Keep this terminal open.

In another terminal, verify connectivity:

```bash
curl -I http://127.0.0.1:8000/
```

Check the normal file:

```bash
curl -i http://127.0.0.1:8000/test.php
```

Check one backup file:

```bash
curl -i http://127.0.0.1:8000/test.php.bak
```

You should receive HTTP responses from the local server.

The response status and content will depend on the PHP server and file configuration.

### Why Perform Manual Verification?

Before running Dirsearch, you should understand how the local server responds to normal and backup files.

This gives you a baseline for interpreting scan results.

---

## 9. Create a Focused Wordlist

Navigate to your wordlists directory:

```bash
cd ~/dirsearch-labs/backup-lab/wordlists
```

Create:

```bash
nano backup-wordlist.txt
```

Add:

```text
test.php
config.php
admin.php
index.php
database.php
settings.php
```

Save the file.

Verify the entries:

```bash
cat backup-wordlist.txt
```

This wordlist intentionally contains known files and several nonexistent candidates.

---

## 10. Run a Baseline Scan Without Backup Discovery

Navigate to Dirsearch:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/backup-lab/wordlists/backup-wordlist.txt \
  -O simple \
  -o ~/dirsearch-labs/backup-lab/reports/baseline.txt
```

### What Should You Observe?

Dirsearch should identify files that match the wordlist.

Expected known files include:

```text
test.php
config.php
```

Backup files are not necessarily discovered in this baseline scan because they are not explicitly included in the wordlist.

### Inspect the Report

```bash
cat ~/dirsearch-labs/backup-lab/reports/baseline.txt
```

Record:

- Number of discovered files.
- Status codes.
- Response sizes.
- Whether backup files appear.

This scan provides a baseline for comparison.

---

## 11. Enable Dynamic Backup Discovery

Now run the same scan with:

```text
--find-backup
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/backup-lab/wordlists/backup-wordlist.txt \
  --find-backup \
  -O simple \
  -o ~/dirsearch-labs/backup-lab/reports/backup-discovery.txt
```

### What Happens?

Dirsearch processes the original wordlist.

When it matches a file, it queues additional backup candidates.

For example:

```text
Matched:
test.php
```

Additional candidates may include:

```text
test.php~
test.php.bak
test.php.old
test.php.backup
test.php.orig
test.php.save
test.php.zip
test.php.tar
test.php.tar.gz
```

The exact candidate set is determined by Dirsearch's current implementation.

Not every example above is guaranteed to be generated for every filename.

### Inspect the Results

```bash
cat ~/dirsearch-labs/backup-lab/reports/backup-discovery.txt
```

Compare the output with your baseline report.

Look for:

- Newly discovered backup files.
- Additional HTTP requests.
- Response status codes.
- Response sizes.
- Differences between normal files and backup candidates.

---

## 12. Understand Candidate Generation

Dirsearch distinguishes between a complete filename and its extension-stripped basename.

Consider:

```text
test.php
```

There are two relevant forms:

**Full filename:**

```text
test.php
```

**Extension-stripped basename:**

```text
test
```

These forms can produce different backup candidates.

### Full Filename Candidates

Examples:

```text
test.php~
test.php.bak
test.php.old
test.php.tar.gz
test.php.swp
```

### Extension-Stripped Archive Candidates

Examples:

```text
test.zip
test.tar.gz
test.7z
```

The extension-stripped basename is used for archive-style candidates, not every backup suffix.

### Important Example

Current Dirsearch documentation describes:

```text
test.php.swp
```

as a valid candidate.

However:

```text
test.swp
```

is not generated by the extension-stripped basename rule.

This is an implementation detail worth understanding when analyzing scan coverage.

### Exercise

For the following original file:

```text
database.php
```

Identify:

1. A full filename backup candidate.
2. An archive-style candidate.
3. A temporary editor candidate.
4. A candidate that should not be assumed to be generated by the basename rule.

---

## 13. Backup Discovery and Extension Filtering

Dirsearch supports extension filtering through:

```text
-X
```

or:

```text
--exclude-extensions
```

Dynamic backup candidates honor this filtering.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/backup-lab/wordlists/backup-wordlist.txt \
  --find-backup \
  --exclude-extensions jpg,png,gif
```

This excludes the specified extensions from the relevant discovery process.

### Why Does This Matter?

Backup discovery can generate additional candidates.

Filtering unnecessary file types helps reduce noise and avoid irrelevant requests.

### Exercise

Run two scans:

**Scan A:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/backup-lab/wordlists/backup-wordlist.txt \
  --find-backup
```

**Scan B:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/backup-lab/wordlists/backup-wordlist.txt \
  --find-backup \
  --exclude-extensions jpg,png,gif
```

Compare the results.

Explain whether the excluded extensions affected your training candidates.

---

## 14. Verify Discovered Backup Files

A Dirsearch result is a discovery candidate, not a complete security finding.

You must verify the result manually.

Suppose Dirsearch reports:

```text
200 - /test.php.bak
```

Start by requesting the file:

```bash
curl -i http://127.0.0.1:8000/test.php.bak
```

Inspect:

- HTTP status code.
- Content-Type.
- Content-Length.
- Response body.
- Whether the content is actually a backup.

### Compare the Original and Backup

Request the original:

```bash
curl -s http://127.0.0.1:8000/test.php
```

Request the backup:

```bash
curl -s http://127.0.0.1:8000/test.php.bak
```

Compare their contents.

For this training environment, the contents should be identical because the backup was created using `cp`.

### Compare File Hashes

If you have access to the local webroot:

```bash
sha256sum \
  ~/dirsearch-labs/backup-lab/webroot/test.php \
  ~/dirsearch-labs/backup-lab/webroot/test.php.bak
```

Matching hashes indicate identical file contents.

This is a local filesystem verification technique, not something available through an ordinary remote HTTP response.

### Important

A `200 OK` response does not prove that a backup file contains sensitive information.

Always inspect the response body and determine what the file actually exposes.

---

## 15. Understand False Positives

Backup discovery can produce results that appear interesting but are not genuine backup exposures.

### Common Causes

| Situation | Explanation |
|---|---|
| Soft 404 | Server returns `200` for nonexistent paths. |
| Custom error page | Missing files return a normal-looking response. |
| Rewrite rules | Multiple URLs resolve to the same application page. |
| Access control | File exists but its content is not accessible. |
| Empty response | File exists but contains no useful data. |
| Incorrect content type | Server serves files with unexpected MIME types. |
| Redirect | Candidate redirects to another location. |

### Manual Verification Workflow

```text
Dirsearch Result
      |
      v
Check HTTP Status
      |
      v
Inspect Response Headers
      |
      v
Inspect Response Body
      |
      v
Compare With Baseline
      |
      v
Confirm Actual File
      |
      v
Document Finding
```

### Exercise

Create a nonexistent URL:

```bash
curl -i http://127.0.0.1:8000/nonexistent.php.bak
```

Compare its response with:

```bash
curl -i http://127.0.0.1:8000/test.php.bak
```

Are the status codes and response bodies different?

Explain why comparing responses matters.

---

## 16. Understand the Difference Between `--find-backup` and Extension Scanning

These techniques are related, but they do not work in exactly the same way.

### Extension Scanning

You explicitly provide extensions:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -e php,txt,bak,old
```

Dirsearch uses the configured extension behavior to generate or resolve filename candidates.

### Dynamic Backup Discovery

You enable:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --find-backup
```

Dirsearch generates additional backup candidates after matching files.

### Comparison

| Feature | Extension Scanning | `--find-backup` |
|---|---|---|
| Main purpose | Discover files with selected extensions | Discover backup variants of matched files |
| Candidate source | Wordlist and extension configuration | Matched files |
| Requires a file match first | Not necessarily | Yes |
| Generates dynamic backup candidates | No, not by itself | Yes |
| Useful for | General file discovery | Backup discovery |

### Key Takeaway

`--find-backup` is not simply another way to specify extensions.

It is a dynamic discovery feature based on matched files.

---

## 17. Document Your Findings

A useful security assessment should describe what was found and why it matters.

Create a finding table:

| Field | Example |
|---|---|
| Target | `http://127.0.0.1:8000/` |
| Discovered File | `/test.php.bak` |
| HTTP Status | `200` |
| Content Type | `application/octet-stream` or server-dependent |
| File Category | Backup copy |
| Verification | HTTP response manually inspected |
| Impact | Depends on exposed content |
| Evidence | Response headers and sanitized body |

### Example Finding

**Title:** Publicly Accessible Backup File

**Description:**

A backup copy of an application file was discovered through directory and file enumeration.

The file was accessible through an HTTP request and returned its contents without authentication.

**Potential Impact:**

If the backup contains source code, configuration values, or other sensitive information, unauthorized users may obtain information about the application.

**Evidence:**

- Requested URL.
- HTTP response status.
- Response headers.
- Sanitized response body.
- Comparison with the original file, where available.

**Recommendation:**

Remove unnecessary backup files from public web directories.

Store backups outside the webroot and restrict access to files required for operational recovery.

### Important

Never include actual passwords, tokens, private keys, or personal data in a public report.

Sanitize evidence before sharing it.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Assuming `--find-backup` scans every wordlist entry for backups | It generates candidates after matching files | Understand its dynamic behavior |
| Treating every `200` result as a valid backup | Soft 404 responses may produce false positives | Inspect response content |
| Ignoring the original file | You lose the comparison baseline | Compare original and backup |
| Assuming every suffix is generated | Candidate generation follows implementation rules | Verify generated candidates |
| Using only backup extensions in a wordlist | May miss dynamically generated variants | Test `--find-backup` |
| Ignoring redirects | A candidate may redirect to an unrelated page | Inspect redirect behavior |
| Reporting a backup without inspecting it | Presence alone does not establish impact | Verify actual content |
| Publishing sensitive evidence | May expose the same data discovered during testing | Sanitize reports |

---

## 19. Practical Exercises

### Exercise 1 — Identify Backup Patterns

- [ ] Identify five common backup suffixes.
- [ ] Identify three archive extensions.
- [ ] Identify two temporary editor file patterns.
- [ ] Explain the difference between a backup suffix and an archive extension.

### Exercise 2 — Build the Training Webroot

- [ ] Create `test.php`.
- [ ] Create `test.php.bak`.
- [ ] Create `test.php.old`.
- [ ] Create `test.php~`.
- [ ] Create `test.php.tar.gz`.
- [ ] Create `config.php.backup`.

### Exercise 3 — Establish a Baseline

- [ ] Start the local web server.
- [ ] Run Dirsearch without `--find-backup`.
- [ ] Save the report.
- [ ] Record discovered files.
- [ ] Record response status codes.

### Exercise 4 — Enable Backup Discovery

- [ ] Run Dirsearch with `--find-backup`.
- [ ] Compare the report with the baseline.
- [ ] Identify newly discovered backup candidates.
- [ ] Explain why those candidates were generated.

### Exercise 5 — Verify Results

- [ ] Request a discovered backup with `curl`.
- [ ] Inspect response headers.
- [ ] Inspect the response body.
- [ ] Compare the original and backup.
- [ ] Determine whether the backup contains meaningful information.

### Exercise 6 — Analyze False Positives

- [ ] Request a nonexistent backup candidate.
- [ ] Compare its response with a real training backup.
- [ ] Identify possible soft-404 behavior.
- [ ] Explain why status codes alone are insufficient.

### Exercise 7 — Write a Finding

- [ ] Document one discovered backup.
- [ ] Include the target and URL.
- [ ] Record the response status.
- [ ] Describe the exposed content.
- [ ] Explain the potential impact.
- [ ] Provide a remediation recommendation.

---

## 20. Knowledge Check

**Q1.** What is a backup file?

**Q2.** Why can publicly accessible backup files create security risks?

**Q3.** What is the purpose of the `--find-backup` option?

**Q4.** Does `--find-backup` generate candidates for every wordlist entry immediately?

**Q5.** What must happen before Dirsearch dynamically queues backup candidates?

**Q6.** What is the difference between `test.php.bak` and `test.bak`?

**Q7.** Name three common backup suffixes.

**Q8.** Name three common archive extensions.

**Q9.** Why are temporary editor files relevant to backup discovery?

**Q10.** What does `--exclude-extensions` do?

**Q11.** Why should media files and existing backup paths not be expanded repeatedly?

**Q12.** Does an HTTP `200 OK` response prove that a backup contains sensitive information?

**Q13.** What is a soft 404 response?

**Q14.** Why should you compare a backup with its original file?

**Q15.** What information should be included in a backup discovery finding?

**Q16.** What is the difference between extension scanning and dynamic backup discovery?

**Q17.** Why should backup files be stored outside the public webroot?

**Q18.** Why should sensitive evidence be sanitized before sharing a report?

---

## 21. Lab Completion Criteria

This lab is complete when:

- You understand common backup naming patterns.
- You can identify backup and archive extensions.
- You understand Dirsearch's dynamic backup discovery behavior.
- You can use `--find-backup`.
- You can compare a baseline scan with a backup discovery scan.
- You understand how candidates are generated.
- You can verify discovered files with HTTP requests.
- You can recognize false positives.
- You can distinguish extension scanning from backup discovery.
- You can document a verified backup exposure.

**Expected Result:** You can use Dirsearch to identify backup file candidates, understand why they are generated, and manually verify whether they expose meaningful information.

---

## 22. Next Lab

**Lab 30 — Web Application Content Assessment**

In the next lab, you will combine the techniques learned throughout the academy to perform a structured web application content assessment.

You will work with:

- Target reconnaissance.
- Wordlist selection.
- Extension discovery.
- HTTP request configuration.
- Authentication.
- Recursive discovery.
- Response filtering.
- Backup file discovery.
- Result validation.
- Report generation.
- Evidence documentation.

The goal is to move from individual Dirsearch commands to a repeatable assessment workflow.

---

## 23. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>