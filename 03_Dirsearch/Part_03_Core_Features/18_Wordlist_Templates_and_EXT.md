# 18 — Wordlist Templates and EXT

## 1. Overview

Dirsearch supports template-based wordlists that generate candidate paths from reusable placeholders.

Instead of manually writing every possible path, a template can combine predefined values to create multiple candidates.

For example:

```text
%SUBJECT%/%CRUD_OP%
```

This template can generate combinations such as:

```text
users/create
users/read
users/update
users/delete
products/create
products/read
products/update
products/delete
```

Dirsearch also supports the special `%EXT%` placeholder, which is used to generate paths with selected file extensions.

This lesson focuses on:

- The `%EXT%` placeholder.
- Template wordlists.
- Built-in template placeholders.
- Placeholder expansion.
- Combining templates with extensions.
- Previewing generated entries.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain how `%EXT%` works.
- Create a simple template wordlist.
- Identify Dirsearch's built-in placeholders.
- Understand how multiple placeholders expand.
- Explain repeated-placeholder behavior.
- Preview generated wordlist entries before scanning.

---

## 2. Understanding `%EXT%`

`%EXT%` is a special placeholder used in Dirsearch wordlists.

It represents extensions supplied through:

```bash
-e
```

or:

```bash
--extensions
```

For example, consider this wordlist:

```text
admin
index.%EXT%
login.%EXT%
```

Run Dirsearch with:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html
```

The `%EXT%` placeholder is replaced with the selected extensions.

The generated entries include:

```text
admin
index
index.php
index.html
login
login.php
login.html
```

Notice that `admin` does not automatically receive extensions.

Only entries containing `%EXT%` use the extension expansion behavior by default.

This is an important difference between Dirsearch and tools that automatically append extensions to every word.

---

## 3. Understanding Extension Expansion

Consider:

```text
index.%EXT%
```

With:

```bash
-e php,aspx
```

Dirsearch generates:

```text
index
index.php
index.aspx
```

The original extension placeholder produces:

- The base path without an extension.
- One candidate for each selected extension.

### Example

Wordlist:

```text
admin.%EXT%
config.%EXT%
backup
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html
```

Conceptual generated entries:

```text
admin
admin.php
admin.html
config
config.php
config.html
backup
```

The `backup` entry remains unchanged because it does not contain `%EXT%`.

---

## 4. Creating a Custom Template Wordlist

A template wordlist is a text file that contains placeholders.

Dirsearch includes bundled template wordlists under:

```text
db/templates/
```

You can inspect this directory to understand how the project organizes its templates.

You can also create your own template file.

For example:

`custom-template.txt`

```text
%SUBJECT%/%CRUD_OP%
%AUTH_OP%
%ADMIN_OP%
```

The placeholders are replaced with their corresponding values during wordlist generation.

The exact generated entries depend on the values available for each placeholder.

### Why Use Templates?

Templates can help when:

- Testing applications with predictable resource names.
- Discovering common API paths.
- Generating CRUD-related endpoints.
- Testing authentication-related routes.
- Exploring environment-specific naming patterns.

Templates reduce repetitive manual wordlist creation.

---

## 5. Built-in Template Placeholders

Dirsearch supports several built-in placeholders.

The following reference describes the documented placeholder groups.

### 5.1 Resource and Operation Placeholders

| Placeholder | Example Values |
|---|---|
| `%SUBJECT%` | users, accounts, posts, products, orders, invoices |
| `%CRUD_OP%` | create, read, update, delete, list, get, add, edit, remove, search |
| `%AUTH_OP%` | login, logout, signin, signout, signup, register, reset, forgot, password, oauth, sso |
| `%ADMIN_OP%` | admin, dashboard, panel, manage, settings, users, roles, permissions |

These placeholders are useful for generating application-oriented paths.

Example:

```text
%SUBJECT%/%CRUD_OP%
```

Possible combinations:

```text
users/create
users/update
products/delete
orders/search
```

### 5.2 Environment Placeholder

`%ENV%` represents common deployment environments.

Documented values include:

```text
dev
development
test
stage
staging
prod
production
local
```

Example template:

```text
config/%ENV%
```

Possible results:

```text
config/dev
config/development
config/test
config/stage
config/staging
config/prod
config/production
config/local
```

### 5.3 Separator Placeholder

`%SEP%` represents common separators:

```text
-
_
.
/
```

Example:

```text
admin%SEP%panel
```

Possible results:

```text
admin-panel
admin_panel
admin.panel
admin/panel
```

### 5.4 Database Placeholder

Dirsearch supports:

```text
%DB%
```

and its compatibility alias:

```text
%DB_ENGINE%
```

Documented values include:

```text
mysql
postgres
postgresql
sqlite
mariadb
mongodb
redis
```

Example:

```text
backup%SEP%%DB%
```

This can generate combinations such as:

```text
backup-mysql
backup_postgres
backup.sqlite
```

### 5.5 Archive Placeholder

The archive placeholder is:

```text
%ARCHIVE%
```

Its compatibility alias is:

```text
%ARCHIVE_EXT%
```

Documented values include:

```text
zip
tar
tar.gz
tgz
gz
7z
rar
bak
```

Example:

```text
site.%ARCHIVE%
```

Possible results:

```text
site.zip
site.tar
site.tar.gz
site.tgz
site.gz
site.7z
site.rar
site.bak
```

### 5.6 Backup Placeholder

The backup placeholder is:

```text
%BACKUP%
```

Its compatibility alias is:

```text
%BACKUP_EXT%
```

It includes archive values and additional backup-related values:

```text
bkp
bkup
old
swn
swp
```

Example:

```text
database.%BACKUP%
```

Possible results include:

```text
database.zip
database.tar
database.bak
database.old
database.swp
```

### 5.7 API Version Placeholder

`%API_VERSION%` represents common API version labels.

Documented values:

```text
v1
v2
v3
v4
latest
beta
```

Example:

```text
api/%API_VERSION%/users
```

Possible results:

```text
api/v1/users
api/v2/users
api/v3/users
api/v4/users
api/latest/users
api/beta/users
```

### 5.8 Date Placeholders

Dirsearch supports these date-related placeholders:

| Placeholder | Meaning |
|---|---|
| `%YYYY%` | Four-digit year |
| `%YY%` | Two-digit year |
| `%MM%` | Month |
| `%DD%` | Day |
| `%DATE%` | Current date in `YYYY-MM-DD` format |
| `%DATE_COMPACT%` | Current date in `YYYYMMDD` format |

These values are generated using the current date when the wordlist is generated.

Example:

```text
backup-%DATE%
```

A generated entry could look like:

```text
backup-2026-12-03
```

The actual value depends on the date when the wordlist is generated.

---

## 6. Category Placeholder

Dirsearch also supports category-based placeholders:

```text
%CATEGORY:name%
```

The placeholder references entries from a category wordlist.

For example:

```text
%CATEGORY:common%
```

This uses entries from the corresponding bundled category data.

The documented category lookup uses files under:

```text
db/categories/
```

This allows templates to reuse existing category entries.

Example:

```text
admin/%CATEGORY:common%
```

The resulting paths depend on the contents of the selected category.

Category names must correspond to available category data or supported mappings.

---

## 7. Combining Multiple Placeholders

A template can contain more than one placeholder.

Example:

```text
%SUBJECT%/%CRUD_OP%
```

Assume the following simplified value sets:

```text
SUBJECT:
users
products
```

```text
CRUD_OP:
create
read
update
```

The generated combinations are:

```text
users/create
users/read
users/update
products/create
products/read
products/update
```

This is a Cartesian product.

The number of combinations is calculated by multiplying the number of available values for each distinct placeholder.

For example:

\[
2 \times 3 = 6
\]

Therefore, two subject values and three operation values generate six combinations.

### More Complex Example

Template:

```text
%ENV%/%SUBJECT%/%CRUD_OP%
```

Assume:

- 2 environment values.
- 3 subject values.
- 4 operation values.

The potential number of combinations is:

\[
2 \times 3 \times 4 = 24
\]

The number of generated entries can grow quickly when multiple placeholders are combined.

---

## 8. Repeated Placeholders

Repeated placeholders reuse the same value within a line.

Consider:

```text
%SUBJECT%/%SUBJECT%
```

The repeated placeholder does not independently select two unrelated values.

Instead, the same selected value is reused in both positions.

For example:

```text
users/users
products/products
orders/orders
```

This differs from:

```text
%SUBJECT%/%CRUD_OP%
```

In the second example, two distinct placeholders expand as a Cartesian product.

Understanding this behavior helps predict the size and structure of generated wordlists.

---

## 9. Unknown and Empty Placeholders

Dirsearch documents two additional behaviors.

### Unknown Placeholders

Unknown placeholders remain unchanged.

For example:

```text
custom/%UNKNOWN%
```

The unknown placeholder is not automatically replaced with a generated value.

### Placeholders Without Values

If a placeholder has no available values, that template line emits no entries.

This matters when creating custom templates that depend on categories or placeholder data.

Do not assume that every placeholder-looking string will generate a result.

---

## 10. Template Generation and Wordlist Size

Template expansion can create many entries.

Consider:

```text
%SUBJECT%/%CRUD_OP%/%ENV%
```

Each placeholder contributes a set of values.

The generated size depends on the number of values in each set.

Large expansions can increase:

- Wordlist processing time.
- Memory requirements.
- Potential HTTP request volume.
- Result-processing workload.

Dirsearch provides:

```bash
--wordlist-status
```

to preview resolved wordlist files and generated entry counts without starting a scan.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-status
```

Dirsearch also provides:

```bash
--wordlist-max-size
```

to limit generated entries.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-max-size 500000
```

The documented default maximum is 500,000 generated entries.

Use these options to understand and control the generated workload.

---

## 11. Practical Examples

All examples below are intended for local labs or explicitly authorized targets.

### Example 1 — Basic Extension Template

Create:

`extensions.txt`

```text
index.%EXT%
admin.%EXT%
config.%EXT%
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w extensions.txt \
  -e php,html
```

Observe how `%EXT%` is replaced.

### Example 2 — API Template

Create:

`api-template.txt`

```text
api/%API_VERSION%/users
api/%API_VERSION%/products
```

This template generates paths for the available API version values.

### Example 3 — CRUD Template

Create:

`crud-template.txt`

```text
%SUBJECT%/%CRUD_OP%
```

This generates resource and operation combinations.

### Example 4 — Environment Template

Create:

`environment-template.txt`

```text
config/%ENV%
```

This generates environment-related candidates.

### Example 5 — Preview Generated Entries

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-status
```

Review the generated entry count before starting a scan.

### Example 6 — Limit Wordlist Generation

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-max-size 10000 \
  --wordlist-status
```

Observe how the maximum generation limit affects the processing preview.

---

## 12. Common Mistakes

### Mistake 1 — Assuming Every Word Gets an Extension

Given:

```text
admin
index.%EXT%
```

and:

```bash
-e php,html
```

The `admin` entry does not automatically become `admin.php` and `admin.html`.

Only `%EXT%` triggers the normal extension replacement behavior.

### Mistake 2 — Confusing `%EXT%` with a Template Category

`%EXT%` is an extension placeholder.

`%CATEGORY:name%` references category data.

They serve different purposes.

### Mistake 3 — Assuming Repeated Placeholders Are Independent

Repeated placeholders reuse the same value within a line.

They do not create an independent Cartesian product for each occurrence.

### Mistake 4 — Ignoring Expansion Size

Combining several placeholders can generate a large number of entries.

Preview the wordlist before scanning.

### Mistake 5 — Expecting Unknown Placeholders to Be Replaced

Unknown placeholders remain unchanged.

Use documented placeholders or verify that the category data exists.

### Mistake 6 — Confusing Templates with Ordinary Wordlists

A normal wordlist contains direct candidate paths.

A template wordlist contains placeholders that Dirsearch expands into candidates.

---

## 13. Practical Exercises

Use a local lab or an explicitly authorized target.

### Exercise 1 — Understand `%EXT%`

Create:

```text
extensions.txt
```

Contents:

```text
admin.%EXT%
index.%EXT%
backup
```

Run with:

```bash
-e php,html
```

Write down the expected generated entries.

### Exercise 2 — Create an API Template

Create:

```text
api.txt
```

Contents:

```text
api/%API_VERSION%/users
```

Identify the available API version values.

### Exercise 3 — Create a CRUD Template

Create:

```text
crud.txt
```

Contents:

```text
%SUBJECT%/%CRUD_OP%
```

Explain why this produces combinations instead of a single path.

### Exercise 4 — Explore Date Placeholders

Create:

```text
date.txt
```

Contents:

```text
backup-%DATE%
backup-%DATE_COMPACT%
```

Explain the difference between the two date formats.

### Exercise 5 — Explore Repeated Placeholders

Create:

```text
repeated.txt
```

Contents:

```text
%SUBJECT%/%SUBJECT%
```

Explain why repeated placeholders reuse the same selected value.

### Exercise 6 — Inspect Generation

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --wordlist-status
```

Identify the generated entry count.

Explain why inspecting the count is useful before a large scan.

---

## 14. Knowledge Check

**Question 1**

What does `%EXT%` represent?

**Question 2**

Which command-line option supplies the extensions used by `%EXT%`?

**Question 3**

Does a normal wordlist entry without `%EXT%` automatically receive extensions?

**Question 4**

Where are bundled template wordlists stored?

**Question 5**

What does `%SUBJECT%` represent?

**Question 6**

What is the purpose of `%CRUD_OP%`?

**Question 7**

What does `%API_VERSION%` generate?

**Question 8**

What happens when two distinct placeholders appear in the same template?

**Question 9**

How are repeated placeholders handled within one line?

**Question 10**

What happens to an unknown placeholder?

**Question 11**

What happens when a placeholder has no available values?

**Question 12**

Which option previews the generated wordlist count without scanning?

### Answer Key

1. A placeholder for extensions supplied through `-e` or `--extensions`.
2. `-e` or `--extensions`.
3. No. Only entries containing `%EXT%` use normal extension replacement.
4. `db/templates/`.
5. Common resource names such as users, accounts, posts, products, orders, and invoices.
6. It represents common create, read, update, delete, and related operations.
7. API version labels such as `v1`, `v2`, `v3`, `v4`, `latest`, and `beta`.
8. They expand as a Cartesian product.
9. They reuse the same value within that line.
10. It remains unchanged.
11. The template line emits no entries.
12. `--wordlist-status`.

---

## 15. Key Takeaways

- `%EXT%` is replaced using extensions supplied through `-e`.
- Entries without `%EXT%` do not automatically receive extensions.
- Dirsearch template wordlists are stored in `db/templates/`.
- Templates support resource, operation, environment, database, archive, backup, API version, date, separator, and category placeholders.
- Distinct placeholders expand as a Cartesian product.
- Repeated placeholders reuse the same value within a line.
- Unknown placeholders remain unchanged.
- Placeholders without available values produce no entries.
- Template expansion can significantly increase wordlist size.
- Use `--wordlist-status` to preview generated entries.

---

## 16. References

- [Dirsearch — Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>