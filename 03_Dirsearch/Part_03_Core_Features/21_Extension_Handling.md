

# 21. Extension Handling

## Overview

File extensions help identify the type of resource a web server may handle or return. During web content discovery, testing different extensions can reveal endpoints that would otherwise remain undiscovered.

Dirsearch supports extension selection through `-e` / `--extensions`. However, its normal extension behavior is different from simply appending every selected extension to every wordlist entry.

This lesson covers:

- What file extensions are.
- How to select extensions with `-e`.
- How `%EXT%` works during wordlist processing.
- How to exclude unwanted extensions.
- How extension choices affect scan scope and request volume.

> **Lab safety:** Run the examples only against systems you own or have explicit permission to test.

## 1. Understanding File Extensions

A file extension is the suffix commonly used to indicate a file's format or type.

Examples:

| Path | Extension |
|---|---|
| `index.php` | `.php` |
| `login.asp` | `.asp` |
| `default.aspx` | `.aspx` |
| `config.json` | `.json` |
| `style.css` | `.css` |
| `script.js` | `.js` |

In Dirsearch, extension values are normally provided without the leading dot.

For example:

```bash
-e php,html,js
```

This selects three extensions:

- `php`
- `html`
- `js`

### Why extensions matter

Different applications may expose resources using different file extensions.

For example:

- PHP applications may expose `.php` endpoints.
- ASP.NET applications may expose `.aspx` endpoints.
- Static websites may contain `.html`, `.css`, and `.js` resources.

However, an extension is only a discovery clue. It does not prove which technology a target uses.

## 2. Selecting Extensions

Use `-e` or its long form `--extensions` to specify extensions.

**Basic syntax:**

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -e php,html,js
```

This command:

1. Selects the local lab target.
2. Specifies three extensions.
3. Uses the selected extensions during wordlist processing.

The extension list is comma-separated.

Another example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 --extensions php,asp,aspx
```

Both `-e` and `--extensions` represent the same option.

## 3. How `%EXT%` Works

Dirsearch normally replaces the special `%EXT%` placeholder in wordlist entries with the extensions supplied through `-e`.

Consider this wordlist:

```text
index.%EXT%
admin.%EXT%
login.%EXT%
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -e php,html
```

The generated entries include:

```text
index
index.php
index.html

admin
admin.php
admin.html

login
login.php
login.html
```

Notice that the original entry without an extension is also generated.

### Important distinction

The `%EXT%` placeholder is what enables normal extension replacement.

Consider a wordlist without that placeholder:

```text
admin
login
dashboard
```

Using:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -e php,html
```

does not automatically transform those entries into:

```text
admin.php
admin.html
login.php
login.html
```

The selected extensions are not automatically appended to every ordinary wordlist entry.

The behavior for entries without `%EXT%` is covered in the next lesson: **Force and Overwritten Extensions**.

## 4. Excluding Extensions

Sometimes a wordlist contains extensions that are not relevant to the current discovery task.

Dirsearch provides:

```bash
-X
```

or:

```bash
--exclude-extensions
```

This option removes wordlist paths containing the specified extensions.

### Example wordlist

```text
admin.php
test.jsp
index.html
config.json
```

Command:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 --exclude-extensions jsp,json
```

The entries remaining after exclusion are:

```text
admin.php
index.html
```

In this example:

- `test.jsp` is excluded.
- `config.json` is excluded.
- `admin.php` remains.
- `index.html` remains.

You can specify multiple extensions separated by commas.

**Important:** This is a wordlist-processing operation, not an HTTP response filter. It removes matching paths from the wordlist before they are used for discovery.

## 5. Choosing Extensions Strategically

Selecting extensions should be based on the authorized target and the purpose of the assessment.

For example:

| Discovery objective | Possible extensions |
|---|---|
| PHP endpoint discovery | `php` |
| ASP.NET endpoint discovery | `aspx`, `ashx`, `asmx` |
| Static resource discovery | `html`, `js`, `css` |
| Configuration resource discovery | `json`, `xml` |

These are examples of possible discovery targets, not guarantees that the application uses a particular technology.

### Avoid unnecessary extension combinations

Suppose a wordlist contains 1,000 entries and your extension configuration generates three variants per entry.

The resulting wordlist may contain approximately 3,000 entries, depending on the wordlist contents and generation rules.

Adding more extensions can increase the number of generated entries and HTTP requests.

A practical approach is:

1. Identify the likely application environment.
2. Select a small, relevant extension set.
3. Review the generated wordlist when necessary.
4. Expand the extension set only when the assessment requires it.

## 6. Practical Lab

### Lab environment

Use a local web application that you own or are authorized to test.

Target:

```text
http://127.0.0.1:8080
```

Create a file named `extensions.txt`:

```text
index.%EXT%
admin.%EXT%
dashboard
```

### Exercise 1 — Select extensions

Run Dirsearch with PHP and HTML extensions:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w extensions.txt -e php,html
```

**Tasks:**

- Identify which entries contain `%EXT%`.
- Determine which generated variants are expected.
- Explain why `dashboard` is not automatically expanded in normal extension mode.

### Exercise 2 — Exclude an extension

Create another wordlist named `exclude.txt`:

```text
admin.php
login.jsp
index.html
config.json
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w exclude.txt -X jsp,json
```

**Tasks:**

- Identify the excluded entries.
- Identify the entries that remain.
- Explain the difference between excluding extensions and filtering HTTP responses.

### Exercise 3 — Analyze extension selection

Imagine that an authorized application is believed to use PHP.

You have a wordlist containing 2,000 entries.

**Tasks:**

1. Which extension would be a reasonable starting point?
2. Why might selecting many unrelated extensions be inefficient?
3. Does discovering a `.php` endpoint prove that the application is entirely written in PHP?

## 7. Knowledge Check

**Question 1**

Which option selects extensions in Dirsearch?

A. `--file-types`

B. `-e` / `--extensions`

C. `--extension-filter`

D. `-X`

**Question 2**

What does `%EXT%` represent?

A. A response status code.

B. A directory separator.

C. A placeholder replaced with selected extensions.

D. A request header.

**Question 3**

What happens when you use `-e php,html` with a wordlist entry named `admin`, without `%EXT%`?

A. Dirsearch always generates `admin.php` and `admin.html`.

B. Dirsearch ignores the entire wordlist.

C. Normal extension replacement does not automatically append those extensions to `admin`.

D. Dirsearch converts `admin` into a directory only.

**Question 4**

What does `--exclude-extensions jsp,json` do?

A. Excludes HTTP responses with status codes  JSP and JSON.

B. Removes matching extension paths from the wordlist.

C. Changes the target's file extensions.

D. Disables all extension processing.

**Question 5**

Does selecting `php` prove that the target runs PHP?

A. Yes.

B. No.

## 8. Answer Key

1. **B** — `-e` and `--extensions` select extensions.
2. **C** — `%EXT%` is a placeholder replaced by selected extensions.
3. **C** — Normal extension replacement only acts on the placeholder.
4. **B** — The option removes matching paths from the wordlist.
5. **B** — An extension is a discovery clue, not proof of the application's technology.

## 9. Key Takeaways

- `-e` / `--extensions` selects a comma-separated extension list.
- Extension values are normally written without the leading dot.
- `%EXT%` is replaced during wordlist generation.
- Normal extension replacement does not append extensions to every ordinary wordlist entry.
- `-X` / `--exclude-extensions` removes matching paths from the wordlist.
- Extension selection should be relevant to the authorized target.
- More extensions can increase wordlist size and request volume.

## 10. References

- [Official Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

