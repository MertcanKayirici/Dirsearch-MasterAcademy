# Lab 10 — Multiple Wordlists

## 1. Lab Overview

In this lab, you will learn how to use multiple wordlist files in a single Dirsearch scan.

Different wordlists can contain different types of path candidates. For example, one dictionary may focus on administrative paths, while another focuses on API endpoints or backup files.

Instead of running separate scans for every dictionary, Dirsearch allows you to provide multiple wordlists using a comma-separated list.

You will practice:

- Organizing multiple wordlists.
- Combining dictionaries with `-w`.
- Understanding comma-separated wordlist input.
- Previewing combined wordlist generation.
- Comparing individual and combined scans.
- Managing duplicate candidates and wordlist size.
- Using built-in wordlist categories.

**Difficulty:** Intermediate

**Estimated Time:** 30–45 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 05 — Basic Wordlist Usage
- Lab 06 — Custom Wordlists
- Lab 07 — Extension Discovery
- Lab 08 — EXT Token and Force Extensions
- Lab 09 — Prefixes, Suffixes and Case

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why multiple wordlists are useful.
2. Provide multiple wordlists through the `-w` option.
3. Separate wordlist paths using commas.
4. Preview combined wordlist generation.
5. Compare individual and combined scans.
6. Recognize duplicate candidates.
7. Organize reusable wordlist collections.
8. Use Dirsearch's built-in wordlist categories.

---

## 3. Why Use Multiple Wordlists?

A single wordlist may not contain every candidate relevant to an application.

Consider a web application with the following areas:

```text
Web Application
├── Administration
├── API
├── Backups
├── Static Resources
└── General Pages
```

You could maintain separate dictionaries:

| Wordlist | Purpose |
|---|---|
| `admin.txt` | Administrative paths |
| `api.txt` | API endpoints |
| `backup.txt` | Backup-related paths |
| `static.txt` | Static resources |
| `general.txt` | Common website paths |

This organization makes dictionaries easier to maintain and reuse.

However, running each dictionary separately can require multiple scans.

Dirsearch supports combining wordlists into one scan.

---

## 4. Prepare Your Wordlists

Use the wordlists created in Lab 06.

Your directory should contain files similar to:

```text
~/dirsearch-labs/wordlists/
├── general.txt
├── admin.txt
├── api.txt
├── backup.txt
└── static.txt
```

If you do not have these files, create the following training dictionaries.

### 4.1 Administrative Wordlist

```bash
cat > ~/dirsearch-labs/wordlists/admin.txt <<'EOF'
admin/
administrator/
dashboard/
control/
manage/
login
logout
EOF
```

### 4.2 API Wordlist

```bash
cat > ~/dirsearch-labs/wordlists/api.txt <<'EOF'
api/
api/v1/
api/v2/
api/status
api/status.json
api/health
api/users
EOF
```

### 4.3 Backup Wordlist

```bash
cat > ~/dirsearch-labs/wordlists/backup.txt <<'EOF'
backup/
backups/
archive/
backup.zip
backup.tar
database.sql
dump.sql
EOF
```

### 4.4 Static Resource Wordlist

```bash
cat > ~/dirsearch-labs/wordlists/static.txt <<'EOF'
assets/
images/
css/
js/
fonts/
static/
media/
uploads/
EOF
```

Inspect the directory:

```bash
ls -l ~/dirsearch-labs/wordlists/
```

You should now have several independent dictionaries.

---

## 5. Understand Multiple Wordlist Syntax

Dirsearch uses the `-w` or `--wordlists` option to select wordlists.

Multiple wordlist paths are separated by commas.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST1,WORDLIST2
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt
```

Dirsearch processes entries from both dictionaries during the same scan.

### 5.1 Combine Three Wordlists

You can provide more than two wordlists:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt,~/dirsearch-labs/wordlists/backup.txt
```

This combines administrative, API, and backup-related candidates.

### Important

Use commas to separate wordlist paths.

Do not separate multiple wordlists with spaces as if they were independent positional arguments.

---

## 6. Preview Combined Wordlist Generation

Before starting a scan, use:

```text
--wordlist-status
```

This option previews the resolved wordlist files and generated entry count.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt \
  --wordlist-status
```

Review the output.

Check:

- Which wordlist files were resolved?
- How many entries were generated?
- Were the expected dictionaries included?
- Did Dirsearch report a missing or invalid file?

You can also preview all four dictionaries:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt,~/dirsearch-labs/wordlists/backup.txt,~/dirsearch-labs/wordlists/static.txt \
  --wordlist-status
```

**Important:** The generated entry count is a useful planning value. It is not necessarily the same as the number of unique paths or the number of successful discoveries.

---

## 7. Run a Combined Scan

Ensure your local HTTP server is running:

```bash
cd ~/dirsearch-labs/lab-webroot
python3 -m http.server 8000 --bind 127.0.0.1
```

Open another terminal and navigate to Dirsearch:

```bash
cd ~/dirsearch
```

Run a scan using three wordlists:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt,~/dirsearch-labs/wordlists/backup.txt
```

Dirsearch will use candidates from all three dictionaries in one scan.

Review the results.

Consider:

- Which administrative paths were discovered?
- Were any API paths found?
- Did the backup dictionary produce useful results?
- Were there candidates that did not exist?

Remember that the training application contains only a limited set of paths.

---

## 8. Combine All Custom Wordlists

Now perform a broader scan using every custom dictionary.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/general.txt,~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt,~/dirsearch-labs/wordlists/backup.txt,~/dirsearch-labs/wordlists/static.txt
```

This approach can improve candidate coverage when the dictionaries contain complementary entries.

However, combining more wordlists also increases the total number of candidates.

A larger candidate set does not automatically mean better results.

### Practical Recommendation

Choose wordlists based on the application's context.

For example:

- A static website may benefit from general and static-resource dictionaries.
- An API platform may benefit from API and general dictionaries.
- A content management system may benefit from administrative and backup-related dictionaries.

Use only dictionaries relevant to the authorized assessment.

---

## 9. Understand Duplicate Candidates

Different wordlists may contain the same path.

For example:

**admin.txt**

```text
admin/
login
dashboard/
```

**general.txt**

```text
index.html
login
admin/
robots.txt
```

Both dictionaries contain:

```text
login
admin/
```

This creates overlapping candidates.

### 9.1 Identify Duplicate Entries Between Two Files

You can compare two dictionaries with:

```bash
comm -12 \
  <(sort -u ~/dirsearch-labs/wordlists/admin.txt) \
  <(sort -u ~/dirsearch-labs/wordlists/general.txt)
```

This command displays entries shared by both files.

### 9.2 Create a Combined Clean Dictionary

If you want to create a separate combined file, use:

```bash
cat \
  ~/dirsearch-labs/wordlists/admin.txt \
  ~/dirsearch-labs/wordlists/api.txt \
  ~/dirsearch-labs/wordlists/backup.txt \
  ~/dirsearch-labs/wordlists/static.txt \
  | sort -u \
  > ~/dirsearch-labs/wordlists/combined-clean.txt
```

Inspect the result:

```bash
cat ~/dirsearch-labs/wordlists/combined-clean.txt
```

Count its entries:

```bash
wc -l ~/dirsearch-labs/wordlists/combined-clean.txt
```

### Important Difference

There are two approaches:

| Approach | Behavior |
|---|---|
| Multiple wordlists with `-w` | Dirsearch receives multiple dictionary files |
| One combined dictionary | You manually merge entries into one file |

The second approach gives you an opportunity to clean and organize the combined list before scanning.

Do not assume that supplying multiple files automatically performs the same deduplication as `sort -u`.

---

## 10. Use Built-in Wordlist Categories

Dirsearch also includes built-in wordlist categories.

These categories are stored under:

```text
db/categories/
```

You can inspect the available categories in your Dirsearch repository:

```bash
ls db/categories/
```

The current documentation lists categories including:

| Category | General Purpose |
|---|---|
| `extensions` | Extension-related candidates |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | Web-related paths |
| `common` | Common discovery candidates |
| `aggressive` | Opt-in candidates that may trigger WAF rules |

### 10.1 Select a Category

Use:

```text
--wordlist-categories
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories common
```

You can select multiple categories using comma-separated values:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories common,backups,conf
```

### 10.2 Select the Aggressive Category

The `aggressive` category is opt-in.

It contains candidates that may trigger Web Application Firewall rules.

For this local training lab, you can inspect its contents without sending requests:

```bash
cat db/categories/aggressive.txt
```

Only use such candidates when they are appropriate for the target and explicitly permitted by the assessment scope.

### 10.3 Select All Categories

Dirsearch also supports:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --wordlist-categories all
```

This includes all categories, including `aggressive`.

For ordinary assessments, selecting relevant categories is generally preferable to enabling everything without considering the target.

---

## 11. Limit Wordlist Generation

Large wordlist combinations can generate a substantial number of candidates.

Dirsearch provides:

```text
--wordlist-max-size
```

This option limits the number of generated wordlist entries.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/admin.txt,~/dirsearch-labs/wordlists/api.txt \
  --wordlist-max-size 1000 \
  --wordlist-status
```

The example sets a maximum generated wordlist size of 1,000 entries.

Use this option when working with large dictionaries or combinations of wordlists and transformations.

A limit can help control scan size, but it may also prevent some candidates from being included.

---

## 12. Build a Reusable Wordlist Collection

A useful collection should be organized and documented.

Example structure:

```text
wordlists/
├── general.txt
├── admin.txt
├── api.txt
├── backup.txt
├── static.txt
├── combined-clean.txt
└── README.md
```

Your `README.md` could contain:

```markdown
# Custom Wordlists

| File | Purpose |
|---|---|
| general.txt | Common website paths |
| admin.txt | Administrative paths |
| api.txt | API endpoints |
| backup.txt | Backup-related candidates |
| static.txt | Static resources |
| combined-clean.txt | Combined dictionary without duplicates |
```

This makes the collection easier to understand and maintain.

For a real assessment, record where each dictionary came from and when it was last reviewed.

---

## 13. Common Mistakes

| Mistake | Explanation |
|---|---|
| Separating wordlist paths with spaces | Multiple paths must be comma-separated |
| Forgetting a file path | Dirsearch cannot load a missing dictionary |
| Combining unrelated dictionaries | Can generate unnecessary candidates |
| Assuming all duplicates are removed | Do not rely on automatic deduplication |
| Ignoring wordlist size | Large combinations can increase scan duration |
| Using every built-in category automatically | Some categories may be irrelevant or aggressive |
| Skipping `--wordlist-status` | Makes it harder to inspect the resolved dictionaries and generated count |
| Treating candidate count as discovery count | Generated candidates are not confirmed resources |

---

## 14. Practical Tasks

### Task 1 — Prepare Multiple Dictionaries

- [ ] Confirm that `admin.txt` exists.
- [ ] Confirm that `api.txt` exists.
- [ ] Confirm that `backup.txt` exists.
- [ ] Confirm that `static.txt` exists.
- [ ] Inspect each dictionary.

### Task 2 — Combine Wordlists

- [ ] Run a preview using two dictionaries.
- [ ] Run a preview using three dictionaries.
- [ ] Run a preview using all four dictionaries.
- [ ] Record the generated entry counts.

### Task 3 — Perform Combined Scans

- [ ] Scan using `admin.txt` and `api.txt`.
- [ ] Scan using `backup.txt` and `static.txt`.
- [ ] Scan using all custom dictionaries.
- [ ] Compare the results.

### Task 4 — Analyze Duplicates

- [ ] Add the same candidate to two different dictionaries.
- [ ] Identify the duplicate using `comm`.
- [ ] Create `combined-clean.txt`.
- [ ] Compare the original and cleaned entry counts.

### Task 5 — Explore Built-in Categories

- [ ] Inspect `db/categories/`.
- [ ] Preview the `common` category.
- [ ] Preview a combination of `common` and `backups`.
- [ ] Inspect the `aggressive` category without scanning it.
- [ ] Explain why category selection should depend on the target.

### Task 6 — Control Wordlist Size

- [ ] Run a preview with `--wordlist-max-size`.
- [ ] Compare the generated count with an unrestricted preview.
- [ ] Explain the trade-off between limiting candidates and coverage.

---

## 15. Knowledge Check

1. How do you provide multiple wordlists to Dirsearch?
2. Which character separates wordlist paths?
3. What does `--wordlist-status` display?
4. Why might two wordlists contain duplicate entries?
5. What does `sort -u` do when creating a combined dictionary?
6. Where are Dirsearch's built-in categories stored?
7. What does `--wordlist-categories` do?
8. Why is the `aggressive` category opt-in?
9. What does `--wordlist-max-size` control?
10. Why is a larger wordlist not always better?
11. What is the difference between using multiple wordlists directly and creating one combined file?
12. Why should you document the purpose of each custom dictionary?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You understand how multiple wordlists work.
- You have combined at least two dictionaries using `-w`.
- You have previewed combined wordlist generation.
- You have performed a combined local scan.
- You have identified duplicate candidates.
- You have created a cleaned combined dictionary.
- You have explored built-in wordlist categories.
- You understand how to limit generated wordlist size.
- You can select dictionaries based on application context.

**Expected Result:** You can organize, combine, inspect, and manage multiple wordlists for efficient Dirsearch content discovery.

---

## 17. Part 02 Completion

**Part 02 — Wordlists and Extensions is complete.**

You have learned how to:

- Create custom wordlists.
- Organize dictionaries by category.
- Use file extensions during discovery.
- Work with `%EXT%` and forced extensions.
- Add prefixes and suffixes.
- Transform wordlist entries by case.
- Combine multiple wordlists.
- Preview and manage generated candidates.

These skills form the foundation for controlling which paths Dirsearch tests.

---

## 18. Next Part

**Part 03 — HTTP and Authentication**

In the next part, you will move beyond wordlist configuration and explore how Dirsearch communicates with web applications.

You will learn how to:

- Select HTTP methods.
- Configure custom request headers.
- Work with cookies.
- Perform authenticated content discovery.
- Import raw HTTP requests.

**Next Lab:** Lab 11 — HTTP Method Selection

---

## 19. Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>