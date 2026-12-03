# Wordlist Reference

## 1. Overview

Wordlists are one of the most important components of Dirsearch. They provide the candidate paths that the tool tests against a web server.

A wordlist is generally a text file containing one path per line. Dirsearch processes these entries and generates requests according to the selected extensions, transformations, templates, and other configuration options.

This reference covers:

- Custom wordlist selection.
- Multiple wordlists.
- Bundled wordlist categories.
- Template-based wordlist generation.
- Extension placeholders.
- Prefixes and suffixes.
- Case transformations.
- Wordlist generation limits and previews.
- Wordlist backend selection.

## 2. Wordlist Selection

### 2.1 Specify a Custom Wordlist

| Option | Description |
|---|---|
| `-w` | Specify one or more custom wordlists |
| `--wordlists` | Long form of the wordlist option |

Syntax:

```bash
python3 dirsearch.py -u https://example.com -w wordlist.txt
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w /home/user/wordlists/common.txt
```

### 2.2 Multiple Wordlists

Multiple wordlists can be supplied as a comma-separated list.

Syntax:

```bash
-w wordlist1.txt,wordlist2.txt
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w common.txt,admin.txt,backup.txt
```

This allows entries from multiple wordlists to participate in the same scan.

### 2.3 Wordlist File Structure

A standard wordlist contains one candidate path per line.

Example:

```text
admin
login
dashboard
api
robots.txt
sitemap.xml
```

A wordlist can also contain the special `%EXT%` placeholder:

```text
index.%EXT%
config.%EXT%
backup.%EXT%
```

Dirsearch processes the entries according to its wordlist and extension configuration.

## 3. Bundled Wordlist Categories

Dirsearch includes bundled wordlist categories stored under:

```text
db/categories/
```

### 3.1 Category Selection

| Option | Description |
|---|---|
| `--wordlist-categories` | Select bundled wordlist categories |

Syntax:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories CATEGORY
```

### 3.2 Available Categories

The documented category names include:

| Category | General purpose |
|---|---|
| `extensions` | Extension-related discovery entries |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | General web-related paths |
| `common` | Common discovery paths |
| `aggressive` | More aggressive discovery entries |

The exact contents of each category depend on the bundled wordlist files in the installed version.

### 3.3 Select a Category

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories common
```

### 3.4 Select Multiple Categories

Category selection can include multiple comma-separated values.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories conf,backups,logs
```

### 3.5 Select All Categories

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories all
```

The `all` selector also includes the `aggressive` category.

### 3.6 Aggressive Category

The `aggressive` category contains entries that may trigger Web Application Firewall (WAF) rules.

It is not included in the default `db/dicc.txt` and `common` category selection. Select it explicitly when appropriate for the authorized testing environment.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories aggressive
```

Use this category carefully and only within an approved testing scope.

## 4. Template Wordlists

Template wordlists generate candidate paths using predefined placeholders.

Bundled templates are stored under:

```text
db/templates/
```

Templates help generate combinations of common resource names, operations, environments, extensions, and other values.

### 4.1 Template Placeholders

| Placeholder | Generated values or purpose |
|---|---|
| `%EXT%` | Extensions supplied through `-e` |
| `%SUBJECT%` | Common resources such as users, accounts, posts, products, orders, and invoices |
| `%CRUD_OP%` | Operations such as create, read, update, delete, list, get, add, edit, remove, and search |
| `%AUTH_OP%` | Authentication-related operations |
| `%ADMIN_OP%` | Administrative terms such as admin, dashboard, panel, manage, settings, users, roles, and permissions |
| `%ENV%` | Environment names such as dev, development, test, stage, staging, prod, production, and local |
| `%SEP%` | Separators such as `-`, `_`, `.`, and `/` |
| `%DB%` | Database technologies |
| `%DB_ENGINE%` | Compatibility alias for `%DB%` |
| `%ARCHIVE%` | Archive extensions |
| `%ARCHIVE_EXT%` | Compatibility alias for `%ARCHIVE%` |
| `%BACKUP%` | Backup-related extensions and suffixes |
| `%BACKUP_EXT%` | Compatibility alias for `%BACKUP%` |
| `%API_VERSION%` | API version names such as v1, v2, v3, v4, latest, and beta |
| `%YYYY%` | Current year |
| `%YY%` | Two-digit current year |
| `%MM%` | Current month |
| `%DD%` | Current day |
| `%DATE%` | Current date in `YYYY-MM-DD` format |
| `%DATE_COMPACT%` | Current date in `YYYYMMDD` format |
| `%CATEGORY:name%` | Entries from a named bundled or mapped category |

### 4.2 Authentication Placeholder

Example:

```text
%AUTH_OP%
%AUTH_OP%%SEP%admin
```

This can generate combinations using authentication-related terms.

### 4.3 CRUD Placeholder

Example:

```text
%CRUD_OP%/%SUBJECT%
```

This combines operation names with resource names.

### 4.4 Environment Placeholder

Example:

```text
%ENV%%SEP%config
```

This generates combinations of environment names and configuration-related paths.

### 4.5 API Version Placeholder

Example:

```text
api/%API_VERSION%/users
```

This generates paths using the supported API version values.

### 4.6 Date Placeholders

Example:

```text
backup-%DATE%.zip
backup-%DATE_COMPACT%.zip
```

Date values are generated when the wordlist is processed.

### 4.7 Category Placeholder

Example:

```text
%CATEGORY:conf%
```

This references entries from the specified category.

### 4.8 Template Expansion Behavior

Important rules:

- Repeated occurrences of the same placeholder reuse the same value within a line.
- Distinct placeholders expand as a Cartesian product.
- Unknown placeholders remain unchanged.
- Placeholders with no available values generate no entries.

For example, if two distinct placeholders each have three possible values, their combination can generate up to nine entries.

## 5. Extension Placeholders

The `%EXT%` placeholder is used to insert extensions supplied through the `-e` option.

### 5.1 Normal Extension Replacement

Wordlist:

```text
index.%EXT%
admin.%EXT%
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
admin
admin.php
admin.html
```

The `%EXT%` placeholder is replaced with the selected extensions. The extensionless base entry is also generated.

### 5.2 Important Distinction

Dirsearch does not automatically append every selected extension to every ordinary wordlist entry.

For example, a wordlist containing:

```text
admin
login
dashboard
```

does not behave like a wordlist containing:

```text
admin.%EXT%
login.%EXT%
dashboard.%EXT%
```

Use forced extensions when extensions should be appended to ordinary entries.

## 6. Forced Extensions

### Option

| Option | Description |
|---|---|
| `-f` | Force extensions |
| `--force-extensions` | Long form |

### Example

Wordlist:

```text
admin
login
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html \
  -f
```

Generated candidates:

```text
admin
admin.php
admin.html
admin/

login
login.php
login.html
login/
```

Forced extensions add the selected extensions and directory variants to ordinary entries.

## 7. Overwritten Extensions

### Option

```text
--overwrite-extensions
```

This option applies selected extensions to entries that already contain extensions.

### Example

Wordlist:

```text
login.html
dashboard.asp
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e jsp,jspa \
  --overwrite-extensions
```

Generated candidates can include:

```text
login.html
login.jsp
login.jspa

dashboard.asp
dashboard.jsp
dashboard.jspa
```

Some extensions are excluded from overwrite behavior. Documented examples include:

- `.log`
- `.json`
- `.xml`
- Media extensions such as `.jpg` and `.png`

## 8. Prefixes and Suffixes

### 8.1 Prefixes

| Option | Description |
|---|---|
| `--prefixes` | Add custom prefixes to wordlist entries |

Syntax:

```bash
--prefixes PREFIX1,PREFIX2
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --prefixes .,admin,_
```

Wordlist:

```text
tools
```

Generated entries:

```text
tools
.tools
admintools
_tools
```

### 8.2 Suffixes

| Option | Description |
|---|---|
| `--suffixes` | Add custom suffixes to wordlist entries |

Syntax:

```bash
--suffixes SUFFIX1,SUFFIX2
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --suffixes ~,.bak
```

Wordlist:

```text
index.php
internal
```

Generated entries include:

```text
index.php
internal
index.php~
index.php.bak
internal~
internal.bak
```

Suffix processing ignores directory entries.

## 9. Wordlist Case Transformations

Dirsearch supports three documented case transformations.

| Option | Transformation |
|---|---|
| `-L` | Lowercase |
| `-U` | Uppercase |
| `-C` | Capitalize |

### 9.1 Lowercase

```bash
python3 dirsearch.py -u https://example.com -L
```

Input:

```text
ADMIN
Index.HTML
```

Output:

```text
admin
index.html
```

### 9.2 Uppercase

```bash
python3 dirsearch.py -u https://example.com -U
```

Input:

```text
admin
index.html
```

Output:

```text
ADMIN
INDEX.HTML
```

### 9.3 Capitalization

```bash
python3 dirsearch.py -u https://example.com -C
```

Input:

```text
admin
index.html
```

Output:

```text
Admin
Index.html
```

These transformations can help test applications that treat paths with different capitalization as distinct resources.

## 10. Excluding Extensions

### Option

```text
-X
--exclude-extensions
```

This option removes paths containing specified extensions from the wordlist processing.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --exclude-extensions jsp
```

Input:

```text
admin.php
test.jsp
dashboard
```

Remaining entries:

```text
admin.php
dashboard
```

Multiple extensions can be supplied as a comma-separated list.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -X jsp,asp,aspx
```

## 11. Wordlist Generation Controls

### 11.1 Preview Wordlist Status

Option:

```text
--wordlist-status
```

This option displays resolved wordlist files and generated entry counts before scanning.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-status
```

Use this option to inspect wordlist generation before starting a potentially large scan.

### 11.2 Limit Generated Entries

Option:

```text
--wordlist-max-size
```

This option limits the number of generated wordlist entries.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-max-size 500000
```

This is useful when templates and multiple transformations could generate a very large number of candidates.

## 12. Wordlist Backends

Dirsearch supports selectable wordlist generation backends.

| Backend | Description |
|---|---|
| `auto` | Default backend selection |
| `python` | Built-in Python wordlist backend |
| `native` | Native backend; requires a compatible native build |

Option:

```text
--wordlist-backend
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-backend python
```

Native backend example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-backend native
```

The native backend is not available in every installation. Verify that the required native build is present before selecting it.

## 13. Practical Command Examples

### Custom Wordlist with Extensions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w common.txt \
  -e php,html,js \
  -f
```

### Multiple Wordlists

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w common.txt,admin.txt,backup.txt
```

### Category-Based Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories conf,backups,logs
```

### Template-Based Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-categories common \
  -e php,html
```

### Prefix and Suffix Combinations

```bash
python3 dirsearch.py \
  -u https://example.com \
  --prefixes .,admin,_ \
  --suffixes ~,.bak
```

### Case Transformation

```bash
python3 dirsearch.py \
  -u https://example.com \
  -L
```

### Preview and Limit Wordlist Generation

```bash
python3 dirsearch.py \
  -u https://example.com \
  --wordlist-status \
  --wordlist-max-size 500000
```

## 14. Quick Reference

| Purpose | Option |
|---|---|
| Custom wordlist | `-w`, `--wordlists` |
| Multiple wordlists | Comma-separated paths |
| Bundled categories | `--wordlist-categories` |
| Template extensions | `%EXT%` |
| Forced extensions | `-f`, `--force-extensions` |
| Overwrite extensions | `--overwrite-extensions` |
| Exclude extensions | `-X`, `--exclude-extensions` |
| Prefixes | `--prefixes` |
| Suffixes | `--suffixes` |
| Lowercase | `-L` |
| Uppercase | `-U` |
| Capitalize | `-C` |
| Preview generation | `--wordlist-status` |
| Limit generated entries | `--wordlist-max-size` |
| Select backend | `--wordlist-backend` |

## 15. Important Notes

- Wordlists should be selected according to the application and authorized testing scope.
- Large wordlists can significantly increase scan duration and request volume.
- Template expansion can generate many combinations.
- `%EXT%` replacement and forced extension behavior are different.
- Overwrite extensions do not replace every extension type.
- The `aggressive` category is opt-in and may trigger WAF rules.
- Preview wordlist status before running large scans.
- Check the installed version's help output when an option behaves differently than expected.

## 16. Official References

- [Official Wordlist Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>