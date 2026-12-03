# Lab 09 — Prefixes, Suffixes and Case

## 1. Lab Overview

In this lab, you will learn how to generate additional wordlist variations using Dirsearch.

Applications may use different naming conventions. A resource might be accessible through a lowercase name, an uppercase name, or a path with a prefix or suffix.

Instead of manually adding every variation to a wordlist, Dirsearch provides options to transform entries during wordlist generation.

You will practice:

- Adding custom prefixes.
- Adding custom suffixes.
- Understanding how suffixes affect files and directories.
- Converting entries to lowercase.
- Converting entries to uppercase.
- Capitalizing entries.
- Previewing transformed wordlists.
- Comparing the generated candidates.

**Difficulty:** Intermediate

**Estimated Time:** 30–40 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 05 — Basic Wordlist Usage
- Lab 06 — Custom Wordlists
- Lab 07 — Extension Discovery
- Lab 08 — EXT Token and Force Extensions

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Use `--prefixes` to add prefixes to wordlist entries.
2. Use `--suffixes` to add suffixes to wordlist entries.
3. Understand how directory entries are handled during suffix generation.
4. Use `-L` to generate lowercase entries.
5. Use `-U` to generate uppercase entries.
6. Use `-C` to generate capitalized entries.
7. Preview and compare transformed wordlists.

---

## 3. Prepare the Training Wordlist

Create a dedicated wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/case-test.txt <<'EOF'
admin
login
dashboard
index.html
api
EOF
```

Inspect the file:

```bash
cat ~/dirsearch-labs/wordlists/case-test.txt
```

The original entries are:

```text
admin
login
dashboard
index.html
api
```

We will use this same wordlist throughout the lab to understand how each transformation works.

---

## 4. Prefixes

A prefix is text added to the beginning of a wordlist entry.

Dirsearch provides:

```text
--prefixes
```

You can specify multiple prefixes separated by commas.

### 4.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --prefixes PREFIX1,PREFIX2
```

### 4.2 Example

Run:

```bash
cd ~/dirsearch
```

Then preview:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  --prefixes .,admin,_ \
  --wordlist-status
```

For an entry such as:

```text
tools
```

The generated variations include:

```text
tools
.tools
admintools
_tools
```

The original entry is retained.

### 4.3 Practical Example

Consider an application that may use prefixed resource names.

Original wordlist:

```text
admin
login
dashboard
```

Possible prefixes:

```text
_
.
internal_
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  --prefixes _,.,internal_ \
  --wordlist-status
```

Inspect the generated entry count.

**Important:** Prefixes are added to the beginning of entries. They are not directory names automatically inserted between path components.

---

## 5. Suffixes

A suffix is text added to the end of a wordlist entry.

Dirsearch provides:

```text
--suffixes
```

You can specify multiple suffixes separated by commas.

### 5.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --suffixes SUFFIX1,SUFFIX2
```

### 5.2 Example

Preview suffix generation:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  --suffixes ~,.bak,_old \
  --wordlist-status
```

For an entry such as:

```text
index.php
```

The generated variations include:

```text
index.php
index.php~
index.php.bak
index.php_old
```

### 5.3 Important: Directory Entries

Dirsearch's suffix handling ignores directory entries.

For example, a wordlist entry ending with `/` is not treated like a regular file entry when suffixes are generated.

This helps avoid generating unnecessary directory variations such as:

```text
admin/~/
```

### 5.4 Practical Example

Create a dedicated suffix wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/suffix-test.txt <<'EOF'
config.php
database
backup.zip
settings.json
EOF
```

Preview the generated entries:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/suffix-test.txt \
  --suffixes ~,.bak,.old \
  --wordlist-status
```

Observe how each eligible entry is expanded.

---

## 6. Lowercase Transformation (`-L`)

Some applications or servers may expose paths using lowercase naming conventions.

Dirsearch provides:

```text
-L
```

The long form is:

```text
--lowercase
```

This option converts wordlist entries to lowercase.

### 6.1 Example

Original entries:

```text
Admin
Dashboard
API
Config.JSON
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  -L \
  --wordlist-status
```

Conceptual transformation:

```text
ADMIN       -> admin
Dashboard   -> dashboard
API         -> api
Config.JSON -> config.json
```

The transformation changes the letter case of the entries.

It does not automatically generate every possible capitalization variation.

---

## 7. Uppercase Transformation (`-U`)

Some applications may expose paths using uppercase names.

Dirsearch provides:

```text
-U
```

The long form is:

```text
--uppercase
```

This option converts wordlist entries to uppercase.

### 7.1 Example

Create a test wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/uppercase-test.txt <<'EOF'
admin
dashboard
api
index.html
EOF
```

Preview:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/uppercase-test.txt \
  -U \
  --wordlist-status
```

Conceptual transformation:

```text
admin       -> ADMIN
dashboard   -> DASHBOARD
api         -> API
index.html  -> INDEX.HTML
```

---

## 8. Capitalization Transformation (`-C`)

Dirsearch also provides:

```text
-C
```

The long form is:

```text
--capital
```

This option capitalizes wordlist entries.

### 8.1 Example

Original entries:

```text
admin
dashboard
index.html
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  -C \
  --wordlist-status
```

Conceptual transformation:

```text
admin       -> Admin
dashboard   -> Dashboard
index.html  -> Index.html
```

This is different from uppercase conversion.

| Option | Example Input | Example Output |
|---|---|---|
| `-L` | `Admin` | `admin` |
| `-U` | `Admin` | `ADMIN` |
| `-C` | `admin` | `Admin` |

---

## 9. Compare Case Transformations

Create a dedicated test file:

```bash
cat > ~/dirsearch-labs/wordlists/case-comparison.txt <<'EOF'
admin
Dashboard
API
index.html
EOF
```

Run the following previews separately.

### Lowercase

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-comparison.txt \
  -L \
  --wordlist-status
```

### Uppercase

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-comparison.txt \
  -U \
  --wordlist-status
```

### Capitalized

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-comparison.txt \
  -C \
  --wordlist-status
```

Compare the generated entry counts.

### Why Does Case Matter?

Path handling depends on the web server, filesystem, routing framework, and application configuration.

For example, a Linux-based server may treat these paths as different:

```text
/admin
/Admin
/ADMIN
```

A case-sensitive application can therefore expose different resources under different capitalization.

However, not every server behaves this way.

---

## 10. Combine Prefixes and Suffixes

You can use prefixes and suffixes in the same command.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  --prefixes .,internal_ \
  --suffixes ~,.bak \
  --wordlist-status
```

This allows Dirsearch to generate additional candidate variations using both transformations.

### Important Consideration

Combining multiple prefixes and suffixes can significantly increase the number of generated entries.

For example, a wordlist containing 100 entries with several prefixes and suffixes may generate many more candidates than the original list.

Always preview the generated wordlist before scanning.

---

## 11. Practical Scan

Now perform a real scan against your local training application.

First, ensure the local HTTP server is running:

```bash
cd ~/dirsearch-labs/lab-webroot
python3 -m http.server 8000 --bind 127.0.0.1
```

Open another terminal.

Navigate to Dirsearch:

```bash
cd ~/dirsearch
```

Run a scan with custom prefixes:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  --prefixes .,_
```

Now run another scan with lowercase transformation:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/case-test.txt \
  -L
```

Compare the results.

Do not expect every generated candidate to exist. The purpose is to understand how Dirsearch transforms wordlist entries and how those candidates affect discovery.

---

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Using spaces instead of commas | Multiple prefixes or suffixes are comma-separated |
| Assuming suffixes apply to directories | Directory entries are ignored by suffix generation |
| Confusing `-U` with `-C` | Uppercase and capitalization are different transformations |
| Assuming all servers are case-sensitive | Case behavior depends on the server and application |
| Combining too many transformations | Can generate unnecessary candidates |
| Skipping wordlist previews | Makes it harder to understand candidate expansion |
| Assuming transformations confirm file existence | They only generate additional candidate paths |

---

## 13. Practical Tasks

### Task 1 — Prefix Generation

- [ ] Create `prefix-test.txt`.
- [ ] Add at least five entries.
- [ ] Test `--prefixes` with three different values.
- [ ] Preview the generated wordlist.
- [ ] Record the original and generated entries.

### Task 2 — Suffix Generation

- [ ] Create `suffix-test.txt`.
- [ ] Include files and directory entries.
- [ ] Test `--suffixes`.
- [ ] Identify which entries receive suffix variations.
- [ ] Explain why directory entries are treated differently.

### Task 3 — Case Transformations

- [ ] Run a preview with `-L`.
- [ ] Run a preview with `-U`.
- [ ] Run a preview with `-C`.
- [ ] Compare the transformations.

### Task 4 — Combine Transformations

- [ ] Combine `--prefixes` and `--suffixes`.
- [ ] Preview the generated wordlist.
- [ ] Compare the generated entry count with the original.
- [ ] Explain why candidate expansion matters.

### Task 5 — Perform a Local Scan

- [ ] Run a scan using a transformed wordlist.
- [ ] Review the discovered paths.
- [ ] Identify candidates that did not produce useful results.
- [ ] Explain how server case sensitivity affects discovery.

---

## 14. Knowledge Check

1. What is a prefix?
2. What is a suffix?
3. Which option adds prefixes to wordlist entries?
4. Which option adds suffixes?
5. Are suffixes applied to directory entries?
6. What does `-L` do?
7. What does `-U` do?
8. What does `-C` do?
9. What is the difference between uppercase and capitalization?
10. Why can combining prefixes and suffixes increase request volume?
11. Why does case sensitivity matter during web path discovery?
12. Why should you preview transformed wordlists?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand prefix and suffix generation.
- You have used `--prefixes`.
- You have used `--suffixes`.
- You understand how directory entries are handled.
- You have tested `-L`, `-U`, and `-C`.
- You have combined prefix and suffix transformations.
- You have compared generated wordlists.
- You can explain how these transformations affect candidate coverage.

**Expected Result:** You can generate additional wordlist variations using Dirsearch prefix, suffix, and case transformation features.

---

## 16. Next Lab

**Lab 10 — Multiple Wordlists**

In the next lab, you will learn how to provide multiple wordlists to Dirsearch.

You will explore:

- Selecting multiple wordlist files.
- Combining dictionaries.
- Organizing wordlists by category.
- Understanding duplicate candidates.
- Previewing combined wordlist generation.
- Building a reusable wordlist collection.

---

## 17. Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>