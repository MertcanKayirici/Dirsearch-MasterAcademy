

# 22. Forced and Overwritten Extensions

## Overview

Dirsearch provides two options for controlling how extensions are applied to wordlist entries:

- `-f` / `--force-extensions`
- `--overwrite-extensions`

These options are useful when working with wordlists that do not contain the `%EXT%` placeholder or when existing file extensions need to be tested with alternative extensions.

This lesson covers:

- How forced extension generation works.
- How extension overwriting works.
- The differences between the two options.
- How to choose the appropriate option.
- How to inspect generated wordlist entries before scanning.

> **Lab safety:** Run the examples only against systems you own or have explicit permission to test.

## 1. Forced Extensions

### 1.1 What Does Force Extensions Do?

Normally, Dirsearch replaces `%EXT%` placeholders with the extensions selected through `-e`.

However, many external wordlists contain ordinary entries without this placeholder.

For example:

```text
admin
login
dashboard
```

Using `-e php,html` alone does not automatically append those extensions to every entry.

The `-f` option changes this behavior.

**Syntax:**

```bash
-f
```

or:

```bash
--force-extensions
```

### 1.2 Basic Example

Consider this wordlist:

```text
admin
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt -e php,html -f
```

Dirsearch generates the following entries:

```text
admin
admin.php
admin.html
admin/
```

The generated candidates include:

- The original entry.
- A version with `.php`.
- A version with `.html`.
- A directory version ending with `/`.

### 1.3 When Should You Use It?

Forced extensions are particularly useful when:

- Your wordlist contains ordinary path names.
- You are using an external wordlist.
- The wordlist does not contain `%EXT%`.
- You want to test both file and directory candidates.

Remember that generating more candidates increases the number of potential HTTP requests.

## 2. Overwriting Existing Extensions

### 2.1 What Does Overwrite Extensions Do?

Sometimes a wordlist already contains file extensions.

For example:

```text
login.html
admin.php
dashboard.asp
```

You may want to test these names using a different extension set.

Dirsearch provides:

```bash
--overwrite-extensions
```

This option applies the selected extensions to eligible wordlist entries that already have extensions.

### 2.2 Basic Example

Consider this wordlist:

```text
login.html
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt -e jsp,jspa --overwrite-extensions
```

The generated entries include:

```text
login.html
login.jsp
login.jspa
```

Notice that the original entry remains in the generated output.

The selected extensions are added as alternative candidates.

### 2.3 Important Exceptions

Not every existing extension is overwritten.

According to the official Dirsearch documentation, some extensions are excluded from overwrite behavior.

Examples include:

- `.log`
- `.json`
- `.xml`
- `.jpg`
- `.png`

These exclusions help avoid blindly treating every file type as an interchangeable application extension.

Do not assume that every extension in a wordlist will be overwritten.

## 3. Comparing Both Options

The two options solve different problems.

| Feature | `-f` | `--overwrite-extensions` |
|---|---|---|
| Primary purpose | Force extension generation | Apply alternative extensions to existing extensions |
| Ordinary entries | Supported | Not the primary use |
| Entries with extensions | Generates candidates according to force behavior | Generates alternative extension candidates when eligible |
| Adds directory variants | Yes, `/` is generated | Not its documented purpose |
| Requires `-e` for selected extensions | Yes | Yes |

### Example comparison

Original wordlist:

```text
admin
login.html
config.json
```

With forced extensions:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt -e php,html -f
```

The force behavior generates extension and directory candidates for ordinary entries. Existing entries are also processed according to the force-generation rules.

With overwrite extensions:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt -e jsp,jspa --overwrite-extensions
```

Eligible entries with existing extensions receive alternative extension candidates. Excluded extension types such as `.json` are not treated as ordinary overwrite targets.

## 4. Choosing the Right Option

Use the following decision process:

| Your wordlist situation | Recommended option |
|---|---|
| Contains `%EXT%` | Normal `-e` behavior |
| Contains ordinary names without extensions | `-f` |
| Contains existing extensions that need alternatives | `--overwrite-extensions` |
| Contains a mixture of extension types | Inspect the wordlist and select the appropriate behavior |

### Practical considerations

Before running a large scan:

1. Inspect the wordlist.
2. Identify entries with and without extensions.
3. Decide whether you need forced or overwritten extensions.
4. Select only relevant extensions.
5. Preview the generated wordlist.
6. Start the scan only after reviewing its scope.

## 5. Previewing Wordlist Generation

Dirsearch provides:

```bash
--wordlist-status
```

This option previews resolved wordlist information and the generated entry count before scanning.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt -e php,html -f --wordlist-status
```

You can use the same approach when reviewing other wordlist configurations.

For large wordlists, you can also limit generation with:

```bash
--wordlist-max-size 500000
```

This sets a maximum generated wordlist size.

Previewing the generated wordlist helps you identify unexpectedly large scans before sending requests.

## 6. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Create a file named `force.txt`:

```text
admin
login
dashboard
```

Create another file named `overwrite.txt`:

```text
login.html
admin.php
config.json
```

### Exercise 1 — Forced extensions

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w force.txt -e php,html -f
```

Tasks:

1. Identify the original entries.
2. List the generated PHP candidates.
3. List the generated HTML candidates.
4. Identify the directory variants.
5. Explain why `-f` is useful for ordinary wordlists.

### Exercise 2 — Overwritten extensions

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w overwrite.txt -e jsp,jspa --overwrite-extensions
```

Tasks:

1. Identify the original entries.
2. Determine the alternative extensions for `login.html`.
3. Determine the alternative extensions for `admin.php`.
4. Explain why `config.json` should not be assumed to behave like the other entries.

### Exercise 3 — Select the correct option

For each situation, choose the most appropriate approach.

**Scenario A**

Your wordlist contains:

```text
admin
backup
dashboard
```

You want to generate PHP and HTML candidates.

**Scenario B**

Your wordlist contains:

```text
login.html
portal.asp
```

You want to test alternative JSP extensions.

**Scenario C**

Your wordlist contains:

```text
index.%EXT%
```

You want to test PHP and HTML.

## 7. Knowledge Check

**Question 1**

Which option forces extensions to be generated for ordinary wordlist entries?

A. `--overwrite-extensions`

B. `-f`

C. `--exclude-extensions`

D. `--wordlist-status`

**Question 2**

What does `-f` additionally generate for an ordinary entry such as `admin`?

A. Only HTTP headers.

B. Only a JSON response.

C. Extension candidates and a directory candidate.

D. Only the original entry.

**Question 3**

Which option applies alternative extensions to eligible entries that already have extensions?

A. `--overwrite-extensions`

B. `--force-extensions`

C. `--exclude-extensions`

D. `--prefixes`

**Question 4**

Which of the following is an example of an extension excluded from overwrite behavior?

A. `.php`

B. `.aspx`

C. `.json`

D. `.jsp`

**Question 5**

What is the purpose of `--wordlist-status`?

A. It filters HTTP status codes.

B. It previews wordlist information and generated entry count.

C. It disables extension processing.

D. It changes the target URL.

## 8. Answer Key

1. **B** — `-f` / `--force-extensions` forces extension generation.
2. **C** — It generates extension candidates and a directory candidate.
3. **A** — `--overwrite-extensions` applies alternative extensions to eligible existing entries.
4. **C** — `.json` is among the documented overwrite exclusions.
5. **B** — It previews resolved wordlist information and generated entry count.

## 9. Key Takeaways

- `-f` and `--overwrite-extensions` serve different purposes.
- Forced extension generation is useful for ordinary wordlist entries.
- Forced generation includes the original path, selected extensions, and a directory candidate.
- Overwriting applies alternative extensions to eligible entries that already have extensions.
- Some extensions are excluded from overwrite behavior.
- `--wordlist-status` helps inspect generated wordlist information before scanning.
- Always consider the impact of generated candidates on request volume.

## 10. References

- [Official Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

