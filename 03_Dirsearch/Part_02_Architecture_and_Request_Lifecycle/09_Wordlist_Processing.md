# 09 — Wordlist Processing

## 1. Overview

A wordlist is one of the primary inputs used by Dirsearch.

It is a text file containing potential web paths. Each line represents an entry that can be processed into one or more candidate paths.

However, Dirsearch does not necessarily send every line exactly as it appears in the file. Depending on the selected options and wordlist format, entries can be transformed, expanded, or excluded before requests are generated.

This lesson focuses on how wordlist entries are processed and prepared for discovery.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain the role of a wordlist in Dirsearch.
- Understand how entries become candidate paths.
- Explain the `%EXT%` placeholder.
- Distinguish normal extension replacement from forced and overwritten extensions.
- Understand wordlist templates and categories.
- Recognize how prefixes, suffixes, and case transformations affect entries.
- Preview generated wordlist entries before scanning.

---

## 2. What Is a Wordlist?

A wordlist is a text file containing possible resource paths.

Example: `wordlist.txt`

```text
admin
login
dashboard
backup
config
uploads
```

Each line represents a potential endpoint.

When Dirsearch processes this file, it can generate requests for paths such as:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
https://example.com/backup
```

A wordlist does not contain confirmed resources. It contains candidates that must be tested against the target.

### Why Wordlists Matter

The quality of a discovery scan depends partly on the candidates being tested.

A small, relevant wordlist can be more useful than an unnecessarily large collection of unrelated entries.

For example:

- A PHP application may benefit from PHP-related filenames.
- A web API may benefit from API-related endpoint names.
- A source-code repository may benefit from version-control-related paths.
- A backup discovery assessment may benefit from backup-related filenames.

The objective is to select candidates that make sense for the authorized target.

---

## 3. Basic Wordlist Processing

Consider this wordlist:

```text
admin
api
backup
config
```

A basic scan:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt
```

Conceptually, the entries become:

```text
/admin
/api
/backup
/config
```

The target URL is combined with each candidate during the request-generation process.

The complete processing behavior depends on the selected wordlist options.

---

## 4. Extension Placeholders

One of Dirsearch's important wordlist features is the `%EXT%` placeholder.

It allows a wordlist entry to be expanded using extensions supplied through the `-e` option.

Example wordlist:

```text
index.%EXT%
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e asp,aspx
```

Conceptual generated entries:

```text
index
index.asp
index.aspx
```

The `%EXT%` placeholder is replaced with the configured extensions.

### Multiple Entries

Wordlist:

```text
index.%EXT%
login.%EXT%
config.%EXT%
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html
```

Generated entries:

```text
index
index.php
index.html
login
login.php
login.html
config
config.php
config.html
```

This is useful when testing the same resource name with several possible file extensions.

---

## 5. Forced Extensions

Some wordlists do not contain `%EXT%`.

For these wordlists, Dirsearch provides:

```bash
-f
```

or:

```bash
--force-extensions
```

Example wordlist:

```text
admin
login
dashboard
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html \
  -f
```

Conceptually generated entries:

```text
admin
admin.php
admin.html
admin/

login
login.php
login.html
login/

dashboard
dashboard.php
dashboard.html
dashboard/
```

This allows extensions and directory-style candidates to be generated from ordinary wordlist entries.

### When Should You Use It?

Use forced extensions when your wordlist does not already contain extension placeholders and you want to test additional file and directory variations.

Do not enable it automatically for every wordlist. It can substantially increase the number of candidates.

---

## 6. Overwriting Extensions

Sometimes a wordlist already contains extensions.

Example:

```text
login.html
admin.php
dashboard.jsp
```

You may want to test alternative extensions for these entries.

Dirsearch provides:

```bash
--overwrite-extensions
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e jsp,jspx \
  --overwrite-extensions
```

Conceptually:

```text
login.html
login.jsp
login.jspx

admin.php
admin.jsp
admin.jspx

dashboard.jsp
dashboard.jspx
```

The original extension is retained as a candidate while selected alternatives are generated.

Some extensions are excluded from overwrite behavior, including examples such as `.log`, `.json`, `.xml`, and common media extensions.

Consult the official wordlist documentation for the current behavior.

### Comparison

| Feature | Purpose |
|---|---|
| `%EXT%` | Replaces a placeholder with configured extensions |
| `-f` | Forces extension and directory variations |
| `--overwrite-extensions` | Generates alternatives for entries that already have extensions |

These options solve different problems. Choose the one that matches your wordlist.

---

## 7. Wordlist Categories

Dirsearch includes categorized wordlist data in its `db/categories/` directory.

Categories allow you to select groups of paths based on their purpose.

Examples include:

| Category | General purpose |
|---|---|
| `extensions` | Extension-related entries |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | Web-related paths |
| `common` | Common discovery paths |
| `aggressive` | Opt-in entries likely to trigger WAF rules |

### Selecting a Category

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories conf
```

Multiple categories can be selected:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories conf,backups,logs
```

To include all categories:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories all
```

The `aggressive` category is opt-in. It is not included in the default `common` category.

Only use aggressive entries when they are appropriate for the authorized testing environment.

---

## 8. Template Wordlists

Template wordlists allow Dirsearch to generate candidates from placeholders representing common application concepts.

Template files are stored in:

```text
db/templates/
```

Examples of supported placeholders include:

| Placeholder | Example values |
|---|---|
| `%SUBJECT%` | users, accounts, posts, products |
| `%CRUD_OP%` | create, read, update, delete |
| `%AUTH_OP%` | login, logout, register, reset |
| `%ADMIN_OP%` | admin, dashboard, settings |
| `%ENV%` | dev, test, staging, production |
| `%SEP%` | `-`, `_`, `.`, `/` |
| `%DB%` | mysql, postgres, sqlite |
| `%ARCHIVE%` | zip, tar, gz, 7z |
| `%BACKUP%` | bak, bkp, old, swp |
| `%API_VERSION%` | v1, v2, v3, latest |
| `%YYYY%` | Current year |
| `%DATE%` | Current date |

Additional placeholders include `%DB_ENGINE%`, `%ARCHIVE_EXT%`, `%BACKUP_EXT%`, `%YY%`, `%MM%`, `%DD%`, and `%DATE_COMPACT%`.

### Example

A template line:

```text
%AUTH_OP%
```

may generate candidates such as:

```text
login
logout
signin
signout
signup
register
reset
forgot
```

A more complex template might contain:

```text
%ENV%%SEP%%SUBJECT%
```

Different placeholders can expand into combinations.

### Cartesian Product Expansion

When a line contains different placeholders, their values can produce a Cartesian product.

For example, imagine two simplified placeholder sets:

```text
ENV:
dev
test

SUBJECT:
users
accounts
```

A template:

```text
%ENV%-%SUBJECT%
```

can generate:

```text
dev-users
dev-accounts
test-users
test-accounts
```

Repeated placeholders on the same line reuse the same value.

Unknown placeholders remain unchanged. Placeholders without available values do not produce entries.

Template expansion can create a large number of candidates, so review the expected size before running a scan.

---

## 9. Prefixes

Prefixes are strings added to wordlist entries.

Dirsearch supports:

```bash
--prefixes
```

Example wordlist:

```text
tools
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --prefixes .,admin,_
```

Conceptually generated entries:

```text
tools
.tools
admintools
_tools
```

Prefixes can help discover resources that follow naming conventions.

For example, an application may use filenames beginning with an underscore or a dot.

Use prefixes selectively. Every additional variation increases the candidate count.

---

## 10. Suffixes

Suffixes are strings added to wordlist entries.

Dirsearch supports:

```bash
--suffixes
```

Example wordlist:

```text
index.php
internal
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --suffixes ~
```

Conceptually generated entries:

```text
index.php
internal
index.php~
internal~
```

Suffixes can be useful when testing common backup naming conventions.

The documented suffix behavior ignores directories.

### Prefix vs. Suffix

| Transformation | Example |
|---|---|
| Prefix | `admin` → `_admin` |
| Suffix | `admin` → `admin~` |

---

## 11. Case Transformations

Some web servers and applications treat paths with different capitalization as separate resources.

Dirsearch supports case transformations.

### Lowercase

```bash
-L
```

or:

```bash
--lowercase
```

Example:

```text
ADMIN
Index.HTML
```

Becomes:

```text
admin
index.html
```

### Uppercase

```bash
-U
```

or:

```bash
--uppercase
```

Example:

```text
admin
index.html
```

Becomes:

```text
ADMIN
INDEX.HTML
```

### Capitalization

```bash
-C
```

or:

```bash
--capital
```

Example:

```text
admin
index.html
```

Becomes:

```text
Admin
Index.html
```

### When Are These Useful?

Case transformations can help when:

- The target uses case-sensitive paths.
- Legacy applications follow inconsistent naming conventions.
- A wordlist uses a different capitalization style from the target.

Do not assume that every server treats paths as case-sensitive or case-insensitive. Behavior depends on the server and application.

---

## 12. Excluding Extensions

Dirsearch can exclude paths containing selected extensions.

Use:

```bash
-X
```

or:

```bash
--exclude-extensions
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --exclude-extensions jsp
```

Suppose the wordlist contains:

```text
admin.php
test.jsp
dashboard
```

The `test.jsp` entry is excluded by the selected extension rule.

This can help reduce irrelevant candidates when certain file types are outside the assessment scope.

---

## 13. Previewing Wordlist Processing

Before starting a scan, you can inspect the resolved wordlists and generated entry count.

Use:

```bash
--wordlist-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html \
  --wordlist-status
```

This helps you understand which wordlist files are selected and how many entries are generated.

### Limiting Generated Entries

Template expansion and transformations can produce a large number of candidates.

Use:

```bash
--wordlist-max-size
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories common \
  --wordlist-max-size 500000
```

This sets a maximum size for wordlist generation.

Always review the generated size when combining templates, extensions, prefixes, and suffixes.

---

## 14. Wordlist Backends

Dirsearch supports selectable wordlist-generation backends.

The documented choices include:

| Backend | Description |
|---|---|
| `auto` | Automatically selects the appropriate backend |
| `python` | Uses the built-in Python implementation |
| `native` | Uses the native implementation when available |

The default selection is:

```text
auto
```

The native backend requires a compatible native build.

The wordlist backend is separate from the request backend. One controls wordlist generation; the other controls request execution.

Do not confuse these two configuration areas.

---

## 15. Practical Exercises

Use a local lab or a target for which you have explicit authorization.

### Exercise 1 — Basic Wordlist

Create `wordlist.txt`:

```text
admin
login
dashboard
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Identify the candidate paths generated from the three entries.

### Exercise 2 — Extension Replacement

Create `extensions.txt`:

```text
index.%EXT%
config.%EXT%
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w extensions.txt \
  -e php,html \
  --wordlist-status
```

Write down the expected generated entries.

### Exercise 3 — Forced Extensions

Use:

```text
admin
api
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html \
  -f \
  --wordlist-status
```

Compare the generated candidates with the basic wordlist.

### Exercise 4 — Prefixes and Suffixes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --prefixes _,. \
  --suffixes ~ \
  --wordlist-status
```

Explain how prefixes and suffixes change the candidate set.

### Exercise 5 — Case Transformations

Test these options separately:

```bash
-L
```

```bash
-U
```

```bash
-C
```

Compare the generated entries.

---

## 16. Knowledge Check

**Question 1**

What does each line of an ordinary Dirsearch wordlist represent?

**Question 2**

What is the purpose of `%EXT%`?

**Question 3**

Which option forces extensions onto ordinary wordlist entries?

**Question 4**

Which option generates alternative extensions for entries that already have extensions?

**Question 5**

What is the difference between a prefix and a suffix?

**Question 6**

What does `--wordlist-categories` control?

**Question 7**

What is the purpose of `--wordlist-status`?

**Question 8**

What can happen when multiple different placeholders appear in a template line?

**Question 9**

What is the difference between the wordlist backend and the request backend?

### Answer Key

1. A potential web path or endpoint.
2. It is replaced by extensions supplied through `-e`.
3. `-f` or `--force-extensions`.
4. `--overwrite-extensions`.
5. A prefix is added before an entry; a suffix is added after it.
6. It selects bundled wordlist categories.
7. It previews resolved wordlists and generated entry counts.
8. Their values can expand into a Cartesian product of combinations.
9. The wordlist backend generates candidate entries; the request backend handles request execution.

---

## 17. Key Takeaways

- A wordlist is a collection of candidate paths, not a list of confirmed resources.
- Dirsearch can transform entries before generating requests.
- `%EXT%` supports extension replacement.
- `-f` forces extension and directory variations.
- `--overwrite-extensions` generates alternative extensions for existing filenames.
- Categories and templates provide structured candidate generation.
- Prefixes, suffixes, and case transformations expand or modify candidates.
- `--wordlist-status` helps preview wordlist processing.
- `--wordlist-max-size` limits generated wordlist size.
- Wordlist generation and request execution are separate operations.

---

## 18. References

- [Dirsearch — Official Wordlists Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>