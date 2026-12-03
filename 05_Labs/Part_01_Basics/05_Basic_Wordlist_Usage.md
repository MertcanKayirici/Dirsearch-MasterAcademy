# Lab 05 — Basic Wordlist Usage

## 1. Lab Overview

In this lab, you will learn how to select, create, and use wordlists with Dirsearch.

A wordlist is a text file containing candidate paths that Dirsearch tests against a web application.

The quality and relevance of a wordlist directly affect what a scan can discover.

You will work with:
- Built-in wordlists.
- Custom wordlists.
- Small and large wordlists.
- Wordlist selection.
- Wordlist entry formatting.
- Wordlist generation previews.

**Difficulty:** Beginner

**Estimated Time:** 25–35 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation
- Lab 03 — First Dirsearch Scan
- Lab 04 — Target URL and Base Path

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what a wordlist is.
2. Select a wordlist using `-w`.
3. Create and maintain custom wordlists.
4. Compare small and large wordlists.
5. Understand how wordlist entries become HTTP paths.
6. Preview wordlist generation before scanning.
7. Recognize common wordlist mistakes.

---

## 3. What Is a Wordlist?

A wordlist is a collection of candidate paths, usually stored as a plain-text file.

Each line represents a path that Dirsearch may test.

Example:

```text
admin/
login
dashboard
robots.txt
backup/
api/
config.json
```

When Dirsearch processes this list against:

```text
http://127.0.0.1:8000/
```

It generates requests for candidate paths such as:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/login
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/robots.txt
```

The server responds to each request.

Dirsearch then processes the responses and reports results according to its filtering and classification logic.

### Important Concept

Dirsearch does not directly inspect the target server's filesystem.

It sends HTTP requests for candidate paths and analyzes the responses.

A wordlist therefore represents possible web paths, not a list of files that Dirsearch already knows exist.

---

## 4. Understand Wordlist Files

A basic wordlist is a text file with one entry per line.

Example:

```text
admin
login
dashboard
api
robots.txt
```

### 4.1 One Entry Per Line

Use separate lines for separate candidates.

Correct:

```text
admin
login
dashboard
```

Incorrect:

```text
admin login dashboard
```

The second example is one line containing multiple words, not three independent entries.

### 4.2 File Encoding

For predictable results:
- Prefer UTF-8 text files.
- Use one candidate path per line.
- Avoid unnecessary blank lines.
- Avoid explanatory comments unless the wordlist format explicitly supports them.
- Keep entries relevant to the target application.

### 4.3 Wordlist Location

You can store custom wordlists anywhere that your current user can read.

For this academy, use:

```text
~/dirsearch-labs/
```

Example:

```text
~/dirsearch-labs/first-scan.txt
~/dirsearch-labs/portal-wordlist.txt
~/dirsearch-labs/small-wordlist.txt
```

---

## 5. Select a Wordlist with `-w`

The `-w` option specifies a custom wordlist.

Basic syntax:

```bash
python3 dirsearch.py -u TARGET -w WORDLIST
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/first-scan.txt
```

Here:

| Argument | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist file |

You can also use the long option:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlists ~/dirsearch-labs/first-scan.txt
```

Both forms select a custom wordlist.

---

## 6. Create a Small Wordlist

A small wordlist is useful when you want to test a limited number of known or likely paths.

Navigate to your lab directory:

```bash
cd ~/dirsearch-labs
```

Create a file:

```bash
cat > small-wordlist.txt <<'EOF'
index.html
about.html
robots.txt
admin/
assets/
api/
EOF
```

Inspect the file:

```bash
cat small-wordlist.txt
```

Count its lines:

```bash
wc -l small-wordlist.txt
```

You should see six lines.

### 6.1 Run the Scan

Navigate to your Dirsearch repository:

```bash
cd ~/dirsearch
```

Execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/small-wordlist.txt
```

Review the output.

Identify which candidate paths were discovered and which were not.

### Why Use Small Wordlists?

Small wordlists are useful for:
- Learning how scanning works.
- Testing a known application structure.
- Performing quick validation.
- Debugging target and configuration problems.
- Reducing unnecessary requests in controlled assessments.

---

## 7. Create a Larger Custom Wordlist

Now create a larger list containing additional candidate paths.

```bash
cat > ~/dirsearch-labs/extended-wordlist.txt <<'EOF'
index.html
about.html
robots.txt
admin/
administrator/
dashboard/
login
logout
register
api/
api/status.json
assets/
assets/style.css
backup/
backup/notes.txt
config.json
config.php
uploads/
images/
static/
docs/
EOF
```

Inspect the list:

```bash
cat ~/dirsearch-labs/extended-wordlist.txt
```

Count its entries:

```bash
wc -l ~/dirsearch-labs/extended-wordlist.txt
```

Run the scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/extended-wordlist.txt
```

Compare the results with the previous scan.

### 7.1 Compare the Wordlists

| Wordlist | Characteristics |
|---|---|
| `small-wordlist.txt` | Limited candidates and faster testing |
| `extended-wordlist.txt` | More candidates and broader coverage |

A larger wordlist does not automatically produce better results.

A useful wordlist should contain candidates relevant to the target's:
- Technology stack.
- Application type.
- Naming conventions.
- Exposed services.
- Known application features.

---

## 8. Use Dirsearch's Bundled Wordlists

Dirsearch includes wordlist resources in its repository.

The default wordlist is located in the project's database directory.

You can inspect available files:

```bash
ls ~/dirsearch/db/
```

Inspect the bundled default dictionary:

```bash
head -n 20 ~/dirsearch/db/dicc.txt
```

The exact bundled files and their contents may change between versions.

### 8.1 Use the Default Wordlist

Run Dirsearch without specifying `-w`:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

Dirsearch uses its configured default wordlist behavior.

### 8.2 Use a Bundled Wordlist Explicitly

You can also provide a specific wordlist path:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch/db/dicc.txt
```

This makes the selected dictionary explicit.

---

## 9. Explore Wordlist Categories

Current Dirsearch versions provide category-based wordlist selection.

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories common
```

Other available categories include:

| Category | General Purpose |
|---|---|
| `extensions` | Extension-related candidates |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | General web paths |
| `common` | Common discovery paths |
| `aggressive` | More intrusive or WAF-sensitive candidates |

You can select multiple categories:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories common,conf,web
```

To include all bundled categories:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories all
```

**Important:** The `aggressive` category is opt-in when using the normal default or `common` category. It can contain candidates likely to trigger security controls. Use it only when appropriate for your authorized test environment.

---

## 10. Preview Wordlist Generation

Before running a scan, you can inspect how Dirsearch resolves wordlists.

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-status
```

This displays the resolved wordlist files and generated entry count, then exits without performing the scan.

### 10.1 Limit Generated Wordlist Size

Dirsearch provides:

```bash
--wordlist-max-size
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories all \
  --wordlist-max-size 10000 \
  --wordlist-status
```

This sets a maximum generated entry count.

It is useful when working with large category combinations or template-based wordlists.

---

## 11. Windows PowerShell Alternative

If you prefer creating wordlists directly in Windows PowerShell, you can use `Set-Content`.

Example:

```powershell
$words = @(
    "index.html",
    "about.html",
    "robots.txt",
    "admin/",
    "assets/",
    "api/"
)

$words | Set-Content -Encoding utf8 "$HOME\dirsearch-labs\small-wordlist.txt"
```

Inspect the result:

```powershell
Get-Content "$HOME\dirsearch-labs\small-wordlist.txt"
```

Count the entries:

```powershell
(Get-Content "$HOME\dirsearch-labs\small-wordlist.txt").Count
```

If Dirsearch is running inside WSL, remember that Windows and Linux use different path formats.

For example, a Windows path such as:

```text
C:\Users\YourUser\dirsearch-labs\small-wordlist.txt
```

is commonly accessible from WSL as:

```text
/mnt/c/Users/YourUser/dirsearch-labs/small-wordlist.txt
```

Replace `YourUser` with your actual Windows account directory.

---

## 12. Common Wordlist Mistakes

| Mistake | Why It Matters |
|---|---|
| Incorrect wordlist path | Dirsearch cannot read the intended file |
| Empty wordlist | No useful candidate paths are available |
| Multiple words on one line | They are treated as one entry |
| Irrelevant candidates | Requests are wasted on unlikely paths |
| Assuming larger is always better | More entries do not guarantee better coverage |
| Ignoring application technology | The list may miss framework-specific paths |
| Using an outdated dictionary | Important paths may be absent |
| Ignoring generated entry counts | Templates and extensions can expand the list significantly |

---

## 13. Practical Tasks

### Task 1 — Create a Custom Wordlist

- [ ] Create `small-wordlist.txt`.
- [ ] Add at least six candidate paths.
- [ ] Count the entries.
- [ ] Inspect the file contents.

### Task 2 — Run a Small Scan

- [ ] Scan the local root application.
- [ ] Record the discovered paths.
- [ ] Identify unsuccessful candidates.

### Task 3 — Expand the Wordlist

- [ ] Create `extended-wordlist.txt`.
- [ ] Add at least fifteen candidate paths.
- [ ] Run another scan.
- [ ] Compare the results.

### Task 4 — Explore Bundled Resources

- [ ] Inspect `db/dicc.txt`.
- [ ] Run a scan using the bundled default dictionary.
- [ ] Try the `common` wordlist category.
- [ ] Preview the generated wordlist with `--wordlist-status`.

### Task 5 — Analyze Your Results

Answer these questions:

- Which wordlist discovered more paths?
- Did the larger list produce more useful results?
- Which entries were irrelevant to the local application?
- Why is wordlist selection important?
- When would you choose a small wordlist over a large one?

---

## 14. Knowledge Check

1. What is a wordlist?
2. What does the `-w` option do?
3. Why should a wordlist contain one candidate path per line?
4. What is the difference between a custom and bundled wordlist?
5. Does a larger wordlist always produce better results?
6. What does `--wordlist-categories` do?
7. What does `--wordlist-status` display?
8. Why should you inspect a wordlist before using it?
9. How can you count the entries in a Linux wordlist?
10. Why should wordlist selection depend on the target application?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand the purpose of wordlists.
- You have created at least two custom wordlists.
- You have run scans with different wordlists.
- You have inspected Dirsearch's bundled dictionary.
- You have tested a wordlist category.
- You understand how wordlist quality affects discovery.

**Expected Result:** You can select, create, inspect, and use basic Dirsearch wordlists for an authorized web application assessment.

---

## 16. Part 01 Completion

<badge>Part 01 Completed</badge>

You have completed the five introductory labs:

1. Lab Environment
2. Dirsearch Installation
3. First Dirsearch Scan
4. Target URL and Base Path
5. Basic Wordlist Usage

You should now understand the basic Dirsearch workflow:

```text
Target URL
    |
    v
Wordlist Selection
    |
    v
Candidate Path Generation
    |
    v
HTTP Requests
    |
    v
Response Analysis
    |
    v
Discovery Results
```

---

## 17. Next Part

**Part 02 — Wordlists and Extensions**

The next section explores more advanced wordlist operations.

You will work with:
- Custom wordlist design.
- File extension discovery.
- `%EXT%` token.
- Forced and overwritten extensions.
- Prefixes and suffixes.
- Case transformations.
- Multiple wordlists.

---

## 18. Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>