# Lab 06 — Custom Wordlists

## 1. Lab Overview

In this lab, you will learn how to build custom wordlists for targeted web content discovery with Dirsearch.

A custom wordlist allows you to focus on paths that are relevant to a particular application instead of relying entirely on generic dictionaries.

You will practice:

- Analyzing an application's structure.
- Identifying likely directories and files.
- Building application-specific wordlists.
- Organizing candidates by category.
- Removing duplicate entries.
- Comparing generic and targeted wordlists.
- Understanding wordlist coverage and limitations.

**Difficulty:** Beginner to Intermediate

**Estimated Time:** 30–45 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 05 — Basic Wordlist Usage

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why custom wordlists are useful.
2. Analyze an application's visible structure.
3. Identify relevant path candidates.
4. Build categorized wordlists.
5. Remove duplicate entries.
6. Compare generic and targeted wordlists.
7. Evaluate whether a wordlist is appropriate for a target.

---

## 3. Why Use Custom Wordlists?

Generic wordlists contain common directory and file names.

However, different applications expose different structures.

For example, consider two applications:

**Application A — Static Website**

```text
/
├── index.html
├── about.html
├── assets/
├── images/
└── contact.html
```

**Application B — Web Application**

```text
/
├── login
├── dashboard/
├── api/
├── uploads/
├── reports/
└── admin/
```

Using the same wordlist against both applications may produce unnecessary requests.

A custom wordlist helps you focus on paths that make sense for the application being assessed.

### Key Principle

A good wordlist is not necessarily the largest one.

It is a list of relevant candidates selected using available information about the target.

---

## 4. Analyze the Target Before Building a Wordlist

Before creating a custom dictionary, gather information about the application.

For this lab, use the local training application from Part 01.

Target:

```text
http://127.0.0.1:8000/
```

Start by examining the known application structure.

You can inspect your local training webroot:

```bash
find ~/dirsearch-labs/lab-webroot -maxdepth 3 -type f -o -type d
```

Review the files and directories you created in Lab 01.

Example structure:

```text
lab-webroot/
├── index.html
├── about.html
├── robots.txt
├── admin/
│   └── index.html
├── assets/
│   └── style.css
├── api/
│   └── status.json
└── backup/
    └── notes.txt
```

Use this structure to identify candidate paths.

### 4.1 Identify Candidate Categories

You can organize candidates into logical groups.

| Category | Example Candidates |
|---|---|
| General pages | `index.html`, `about.html` |
| Administrative paths | `admin/`, `administrator/` |
| API paths | `api/`, `api/status.json` |
| Static resources | `assets/`, `images/` |
| Backup-related paths | `backup/`, `backup.zip` |
| Configuration-related paths | `config.php`, `config.json` |

These are candidate names, not proof that the paths exist.

---

## 5. Build Your First Custom Wordlist

Create a dedicated directory for your custom dictionaries:

```bash
mkdir -p ~/dirsearch-labs/wordlists
```

Create a general-purpose custom wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/general.txt <<'EOF'
index.html
about.html
contact.html
robots.txt
sitemap.xml
admin/
administrator/
login
dashboard/
api/
assets/
images/
uploads/
backup/
docs/
EOF
```

Inspect the list:

```bash
cat ~/dirsearch-labs/wordlists/general.txt
```

Count its entries:

```bash
wc -l ~/dirsearch-labs/wordlists/general.txt
```

This dictionary contains candidates from several common application categories.

### 5.1 Understand Your Choices

For each entry, consider why it belongs in the list.

For example:

- `robots.txt` is a common website resource.
- `sitemap.xml` may describe publicly listed website paths.
- `admin/` is a common administrative path candidate.
- `api/` may identify an API entry point.
- `uploads/` may be used to store uploaded content.

The goal is to understand the reasoning behind each candidate rather than blindly copying a large dictionary.

---

## 6. Build Category-Specific Wordlists

Instead of maintaining one large file, you can create separate dictionaries for different purposes.

This makes it easier to select only the candidates relevant to a particular assessment.

### 6.1 Administrative Wordlist

Create:

```bash
cat > ~/dirsearch-labs/wordlists/admin.txt <<'EOF'
admin/
administrator/
dashboard/
control/
manage/
management/
login
logout
EOF
```

### 6.2 API Wordlist

Create:

```bash
cat > ~/dirsearch-labs/wordlists/api.txt <<'EOF'
api/
api/v1/
api/v2/
api/status
api/status.json
api/health
api/users
api/docs
EOF
```

### 6.3 Backup Wordlist

Create:

```bash
cat > ~/dirsearch-labs/wordlists/backup.txt <<'EOF'
backup/
backups/
archive/
backup.zip
backup.tar
backup.tar.gz
database.sql
dump.sql
EOF
```

### 6.4 Static Resource Wordlist

Create:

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

### Why Categorize Wordlists?

Categorization helps you:

- Run focused scans.
- Maintain dictionaries more easily.
- Reuse relevant candidates.
- Compare discovery results.
- Avoid unnecessary candidates.

**Important:** These categories are organizational choices for your custom files. They are not Dirsearch's built-in wordlist categories.

---

## 7. Remove Duplicate Entries

As wordlists grow, duplicate entries can appear.

For example:

```text
admin/
api/
login
admin/
backup/
api/
```

You can identify duplicates with:

```bash
sort ~/dirsearch-labs/wordlists/general.txt | uniq -d
```

To create a sorted wordlist without duplicates:

```bash
sort -u \
  ~/dirsearch-labs/wordlists/general.txt \
  -o ~/dirsearch-labs/wordlists/general-clean.txt
```

Inspect the result:

```bash
cat ~/dirsearch-labs/wordlists/general-clean.txt
```

Count the entries:

```bash
wc -l ~/dirsearch-labs/wordlists/general-clean.txt
```

### Important Difference

- `sort` sorts entries.
- `uniq` removes adjacent duplicate lines.
- `sort -u` sorts entries and removes duplicates.

Using `uniq` alone does not remove every duplicate unless identical entries are adjacent.

---

## 8. Build a Wordlist from Application Information

A targeted wordlist should reflect information you have legitimately gathered about the application.

Consider the following fictional application:

```text
Application: Training Portal
Technology: PHP
Visible Features:
- User login
- Dashboard
- Reports
- File uploads
- API
```

You can derive candidate paths from these features.

Example:

```text
login.php
dashboard.php
reports/
reports.php
uploads/
api/
api.php
```

Create the corresponding wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/training-portal.txt <<'EOF'
login.php
dashboard.php
reports/
reports.php
uploads/
api/
api.php
EOF
```

This approach is useful because candidates are based on application context.

However, technology identification does not guarantee that a particular file extension or path exists.

A PHP application may use extensionless routes, while another application may use a completely different routing structure.

---

## 9. Run a Scan with a Custom Wordlist

Return to your Dirsearch repository:

```bash
cd ~/dirsearch
```

Run a scan using your general custom wordlist:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/general.txt
```

Now run a focused scan using the API dictionary:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/api.txt
```

Compare the output.

Consider:

- Which candidates were discovered?
- Which candidates were not found?
- Did the focused dictionary produce fewer requests?
- Were the results more relevant to the selected category?

Remember that the local training application may not contain every candidate in these dictionaries.

---

## 10. Compare Generic and Custom Wordlists

A generic dictionary is designed to cover a broad range of common paths.

A custom dictionary is designed around a particular target or application type.

| Characteristic | Generic Wordlist | Custom Wordlist |
|---|---|---|
| Coverage | Broad | Target-focused |
| Preparation | Usually ready to use | Requires analysis |
| Relevance | Varies | Can be highly relevant |
| Maintenance | Depends on source | Maintained by the tester |
| Reusability | Across many targets | Depends on its purpose |
| Size | Often larger | Can be smaller |

Neither approach replaces the other.

A practical assessment may use a generic dictionary for initial discovery and custom dictionaries for more focused follow-up testing.

---

## 11. Wordlist Quality Checklist

Before using a custom dictionary, review it.

| Check | Question |
|---|---|
| Relevance | Are the candidates related to the target? |
| Coverage | Are important application areas represented? |
| Formatting | Is there one candidate per line? |
| Duplicates | Have duplicate entries been removed? |
| Encoding | Is the file readable by Dirsearch? |
| Maintenance | Is the dictionary updated when new information appears? |
| Scope | Are all tests limited to authorized targets? |

A well-maintained wordlist is easier to reuse and analyze.

---

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Copying huge dictionaries without reviewing them | Many candidates may be irrelevant |
| Ignoring application context | Important target-specific paths may be missed |
| Keeping duplicate entries | Can create unnecessary repeated candidates |
| Mixing unrelated categories | Makes focused testing harder |
| Assuming a technology guarantees a path | Frameworks and routing configurations differ |
| Using invalid file formatting | Entries may not be interpreted as intended |
| Treating unsuccessful candidates as proof of absence | Filtering, routing, authentication, and server behavior can affect responses |

---

## 13. Practical Tasks

### Task 1 — Create a Wordlist Directory

- [ ] Create `~/dirsearch-labs/wordlists/`.
- [ ] Create `general.txt`.
- [ ] Add at least fifteen candidate paths.
- [ ] Inspect the file and count its entries.

### Task 2 — Create Category-Specific Dictionaries

- [ ] Create `admin.txt`.
- [ ] Create `api.txt`.
- [ ] Create `backup.txt`.
- [ ] Create `static.txt`.
- [ ] Explain why each candidate belongs to its category.

### Task 3 — Clean Your Dictionaries

- [ ] Add a duplicate entry to one dictionary.
- [ ] Identify duplicates with `sort` and `uniq`.
- [ ] Generate a clean version with `sort -u`.
- [ ] Compare the original and cleaned files.

### Task 4 — Perform Focused Scans

- [ ] Scan with `general.txt`.
- [ ] Scan with `api.txt`.
- [ ] Scan with `static.txt`.
- [ ] Compare the results.
- [ ] Record the number of candidate entries in each dictionary.

### Task 5 — Design Your Own Dictionary

Create a wordlist for a fictional application.

Choose one application type:

- Content management system.
- E-commerce application.
- Student management system.
- Developer API platform.

Include at least fifteen relevant candidate paths.

Write a short explanation of how you selected the entries.

---

## 14. Knowledge Check

1. Why would you create a custom wordlist?
2. What information can help you select candidate paths?
3. Why is categorizing wordlists useful?
4. What is the difference between a generic and a custom wordlist?
5. What does `sort -u` do?
6. Why does `uniq` alone sometimes fail to remove all duplicates?
7. Does identifying PHP guarantee that a target uses `.php` paths?
8. Why should you inspect a dictionary before running a scan?
9. Can a smaller wordlist be more useful than a larger one?
10. Why should wordlist candidates be based on evidence rather than random guesses?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand the purpose of custom wordlists.
- You have created a general-purpose dictionary.
- You have created at least three category-specific dictionaries.
- You have identified and removed duplicate entries.
- You have run scans using different custom dictionaries.
- You have designed a target-specific wordlist.
- You can explain why each candidate was selected.

**Expected Result:** You can design, organize, clean, and use custom wordlists for targeted web content discovery.

---

## 16. Next Lab

**Lab 07 — Extension Discovery**

In the next lab, you will explore how file extensions affect content discovery.

You will learn how to:

- Specify extensions with `-e`.
- Test multiple extensions.
- Understand extension-based candidate generation.
- Compare extension discovery results.
- Identify common mistakes when selecting extensions.

---

## 17. Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>