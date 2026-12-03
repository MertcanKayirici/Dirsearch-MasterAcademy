# Extension Handling Reference

## 1. Overview

Extension handling determines how Dirsearch generates and processes candidate paths containing file extensions.

Different web applications use different technologies and file types. For example:

- `.php` — PHP applications
- `.asp` — Classic ASP applications
- `.aspx` — ASP.NET applications
- `.jsp` — Java web applications
- `.html` — HTML documents
- `.js` — JavaScript files
- `.json` — JSON resources
- `.xml` — XML resources

Dirsearch provides several mechanisms for handling extensions:

- Selecting extensions with `-e`.
- Replacing `%EXT%` placeholders.
- Forcing extensions onto wordlist entries.
- Overwriting existing extensions.
- Excluding selected extensions.
- Discovering backup and archive variants.

This document explains these mechanisms and how they differ.

## 2. Extension-Related Options

| Option | Description |
|---|---|
| `-e`, `--extensions` | Specify extensions to use |
| `-f`, `--force-extensions` | Add extensions to every eligible wordlist entry |
| `--overwrite-extensions` | Apply selected extensions to entries that already have extensions |
| `-X`, `--exclude-extensions` | Exclude paths containing selected extensions |
| `--find-backup` | Queue backup candidates after matching a file |

## 3. Selecting Extensions

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e EXT1,EXT2,EXT3
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js
```

The selected extensions are used by Dirsearch when processing wordlist entries.

### Important

Specifying `-e` does not mean that every ordinary wordlist entry automatically receives every selected extension.

The result depends on the wordlist format and the extension-handling mode.

## 4. Normal Extension Replacement

Normal extension replacement uses the `%EXT%` placeholder.

### Wordlist

```text
index.%EXT%
admin.%EXT%
config.%EXT%
```

### Command

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html
```

### Generated Entries

```text
index
index.php
index.html

admin
admin.php
admin.html

config
config.php
config.html
```

### Behavior

- `%EXT%` is replaced with the extensions selected through `-e`.
- The extensionless base entry is also generated.
- Multiple extensions produce multiple candidates for each placeholder entry.

### When to Use

Use `%EXT%` when designing custom wordlists specifically for Dirsearch.

## 5. Forced Extensions

The `-f` or `--force-extensions` option adds selected extensions to ordinary wordlist entries.

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html \
  -f
```

### Wordlist

```text
admin
login
dashboard
```

### Generated Entries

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

### Behavior

- Selected extensions are added to wordlist entries.
- Directory variants ending in `/` are also generated.
- This is useful for wordlists that do not contain `%EXT%`.

### When to Use

Use forced extensions when working with ordinary wordlists such as SecLists.

## 6. Overwriting Existing Extensions

The `--overwrite-extensions` option applies selected extensions to entries that already contain extensions.

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e jsp,jspa \
  --overwrite-extensions
```

### Wordlist

```text
login.html
dashboard.asp
```

### Generated Entries

```text
login.html
login.jsp
login.jspa

dashboard.asp
dashboard.jsp
dashboard.jspa
```

### Behavior

- The original entry is retained.
- Selected extensions are applied to eligible entries.
- Some extensions are excluded from overwrite behavior.

Documented exclusions include:

- `.log`
- `.json`
- `.xml`
- Media extensions such as `.jpg` and `.png`

### When to Use

Use this option when the wordlist already contains filenames with extensions, but you want to test additional file types.

## 7. Excluding Extensions

The `-X` or `--exclude-extensions` option removes paths containing specified extensions from wordlist processing.

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-extensions EXT1,EXT2
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -X jsp,asp
```

### Wordlist

```text
admin.php
test.jsp
dashboard
application.asp
```

### Remaining Entries

```text
admin.php
dashboard
```

### Multiple Exclusions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -X jsp,asp,aspx
```

### When to Use

Use extension exclusion when certain file types are irrelevant to the assessment or should be omitted from the candidate list.

## 8. Backup File Discovery

Dirsearch can dynamically queue backup candidates after matching a file.

### Option

```text
--find-backup
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --find-backup
```

If Dirsearch matches a file such as:

```text
test.php
```

It can queue backup candidates including:

```text
test.php~
test.php.bak
test.bak
```

### Important Behavior

- Backup candidates are queued after a file match.
- Backup suffixes are not applied to the entire wordlist.
- Dynamic candidates honor `--exclude-extensions`.
- Media files and paths that already look like backups are not expanded again.
- Full filenames receive backup and archive suffixes.
- Extension-stripped basenames receive archive suffixes only.

For example:

```text
test.php.swp
```

is a valid candidate, while:

```text
test.swp
```

is not generated through that same backup expansion behavior.

### When to Use

Use `--find-backup` when authorized testing includes discovering exposed backup copies of identified files.

## 9. Comparing Extension Modes

| Mode | Wordlist requirement | Main behavior |
|---|---|---|
| Normal replacement | Contains `%EXT%` | Replaces placeholder with selected extensions |
| Forced extensions | Ordinary entries | Adds selected extensions and directory variants |
| Overwrite extensions | Entries already have extensions | Applies selected extensions to eligible filenames |
| Exclude extensions | Any wordlist | Removes paths containing selected extensions |
| Backup discovery | Matched files | Dynamically queues backup candidates |

### Example Comparison

Consider this wordlist:

```text
admin
login.html
index.%EXT%
```

Selected extensions:

```text
php,html
```

**Normal replacement**

The placeholder entry generates:

```text
index
index.php
index.html
```

The ordinary entries are not automatically expanded.

**Forced extensions**

The ordinary entries receive selected extensions and directory variants.

**Overwrite extensions**

Eligible existing filenames receive additional extension variants while retaining the original entries.

These modes are not interchangeable. Select the one that matches the structure of your wordlist.

## 10. Common Extension Examples

The following table provides examples of file extensions frequently encountered during web application discovery.

| Extension | Common association |
|---|---|
| `.php` | PHP |
| `.asp` | Classic ASP |
| `.aspx` | ASP.NET |
| `.jsp` | Java Server Pages |
| `.jspx` | XML-based JSP |
| `.html` | HTML |
| `.htm` | HTML |
| `.js` | JavaScript |
| `.json` | JSON |
| `.xml` | XML |
| `.txt` | Plain text |
| `.bak` | Backup file |
| `.old` | Older file copy |
| `.zip` | ZIP archive |
| `.tar` | TAR archive |
| `.gz` | Gzip archive |

An extension is only a naming convention. It does not guarantee the technology used by the server or the actual content of a resource.

## 11. Practical Command Examples

### PHP and HTML Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html
```

### Forced Extension Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w common.txt \
  -e php,html \
  -f
```

### Overwrite Existing Extensions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w files.txt \
  -e jsp,jspa \
  --overwrite-extensions
```

### Exclude Selected Extensions

```bash
python3 dirsearch.py \
  -u https://example.com \
  -X jpg,png,gif
```

### Backup Discovery

```bash
python3 dirsearch.py \
  -u https://example.com \
  --find-backup
```

### Combined Configuration

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w common.txt \
  -e php,html,js \
  -f \
  -X jpg,png,gif \
  --find-backup
```

Use combined options only when their behavior is appropriate for the selected wordlist and authorized testing scope.

## 12. Common Mistakes

### Mistake 1: Assuming `-e` Expands Every Word

Incorrect assumption:

```bash
python3 dirsearch.py -u https://example.com -e php,html
```

Every ordinary word automatically becomes a `.php` and `.html` candidate.

**Correction:** Use `%EXT%` in the wordlist or enable `-f` when appropriate.

### Mistake 2: Confusing Forced and Overwritten Extensions

- `-f` adds extensions to ordinary entries.
- `--overwrite-extensions` applies extensions to entries that already contain extensions.

### Mistake 3: Using `%EXT%` Without Selecting Extensions

A placeholder-based wordlist requires extensions to be supplied through `-e` if extension variants are expected.

### Mistake 4: Ignoring the Original Filename

Extension handling can retain the original entry while generating additional candidates.

Do not assume that selecting new extensions always replaces the original filename.

### Mistake 5: Using Excessive Extensions

Testing too many extensions can increase the number of requests and scan duration.

Choose extensions based on the application technology and assessment scope.

## 13. Quick Reference

```bash
# Select extensions
-e php,html,js

# Force extensions
-f

# Overwrite existing extensions
--overwrite-extensions

# Exclude extensions
-X jpg,png,gif

# Discover backup candidates
--find-backup
```

### Decision Guide

| Your wordlist contains... | Recommended mode |
|---|---|
| `index.%EXT%` | Normal extension replacement |
| `admin`, `login`, `dashboard` | Forced extensions |
| `login.html`, `dashboard.asp` | Overwrite extensions |
| File types you want to omit | Exclude extensions |
| Matched files that may have backup copies | Backup discovery |

## 14. Important Notes

- Extension handling changes candidate generation, not the server's actual file configuration.
- A discovered filename does not prove that the corresponding file exists on disk.
- Server routing may serve dynamic content regardless of the requested extension.
- Backup discovery is conditional on matching files.
- Some extensions are intentionally excluded from overwrite behavior.
- Review the generated wordlist before running large scans.

## 15. Official References

- [Official Wordlist Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>