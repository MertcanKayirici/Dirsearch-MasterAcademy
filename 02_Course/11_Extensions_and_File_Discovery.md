# 11. Extensions and File Discovery

## Introduction

Web applications use different file extensions to identify resources, scripts, configuration files, documents, and other content.

During web path discovery, identifying a directory is only part of the process. A resource may also exist as a file with a specific extension.

For example, a web application might contain:

```text
/admin
/admin.php
/admin.html
/admin.aspx
```

These paths may represent different resources, even though they share the same base name.

Dirsearch supports extension-based discovery, allowing testers to investigate multiple possible file types without manually creating every filename.

This lesson explains how extensions work, how Dirsearch applies them to wordlist entries, and how to use extension-related options effectively.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain the role of file extensions in web discovery.
- Understand how the `-e` option works.
- Distinguish extension replacement from extension forcing.
- Use `--overwrite-extensions` and `--exclude-extensions`.
- Apply custom prefixes and suffixes.
- Understand how extension selection affects the generated wordlist.
- Build a focused file-discovery workflow.

---

## 1. Understanding File Extensions

A file extension is the suffix that follows a filename's final period.

Examples:

| Filename | Extension |
|---|---|
| `index.php` | `.php` |
| `login.html` | `.html` |
| `app.js` | `.js` |
| `config.json` | `.json` |
| `robots.txt` | `.txt` |
| `backup.zip` | `.zip` |

Extensions can provide clues about the technology or purpose of a resource.

However, an extension alone does not prove how a server processes a file. Web servers can use routing rules, aliases, and custom handlers.

### 1.1 Common Web Extensions

| Extension | Common association |
|---|---|
| `.php` | PHP applications |
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.js` | JavaScript resources |
| `.css` | Stylesheets |
| `.aspx` | ASP.NET Web Forms |
| `.jsp` | Java Server Pages |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.txt` | Plain-text resources |
| `.bak` | Backup-related files |
| `.zip` | ZIP archives |

These are common associations, not guaranteed implementation details.

### 1.2 Why Extensions Matter

Consider the following wordlist:

```text
admin
login
config
```

If the application uses PHP, relevant files might include:

```text
admin.php
login.php
config.php
```

If the application uses ASP.NET, relevant files might instead include:

```text
admin.aspx
login.aspx
config.aspx
```

Extension selection helps align discovery candidates with the target's likely technology.

---

## 2. Specifying Extensions with `-e`

Dirsearch uses `-e` or `--extensions` to specify file extensions.

### 2.1 Basic Syntax

```bash
python3 dirsearch.py -u https://example.com -e php
```

Multiple extensions can be separated by commas:

```bash
python3 dirsearch.py -u https://example.com -e php,html,js
```

| Option | Description |
|---|---|
| `-e` | Short form for extension selection |
| `--extensions` | Long form for extension selection |

### 2.2 Example

Assume the wordlist contains:

```text
index.%EXT%
login.%EXT%
```

Run:

```bash
python3 dirsearch.py -u https://lab.example -e php,html
```

The `%EXT%` placeholder is replaced with the selected extensions.

Generated candidates:

```text
index
index.php
index.html

login
login.php
login.html
```

The original base resource is also included.

### 2.3 Selecting Common Extensions

For a PHP-oriented application:

```bash
python3 dirsearch.py -u https://lab.example -e php,html,js
```

For an ASP.NET-oriented application:

```bash
python3 dirsearch.py -u https://lab.example -e aspx,ashx,asmx
```

For a Java-oriented application:

```bash
python3 dirsearch.py -u https://lab.example -e jsp,do,action
```

These are examples of extension selection. They do not establish that the target uses any particular technology.

### 2.4 Using All Common Extensions

Dirsearch supports a quoted wildcard for common extensions:

```bash
python3 dirsearch.py -u https://lab.example -e '*'
```

This can significantly increase the number of generated candidates.

Use it only when broad extension coverage is appropriate for the authorized assessment.

---

## 3. Extension Replacement

Dirsearch's ordinary extension-processing behavior uses the `%EXT%` placeholder.

Consider this wordlist:

```text
admin.%EXT%
login.%EXT%
index.%EXT%
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -e php,html
```

The generated entries include:

```text
admin
admin.php
admin.html

login
login.php
login.html

index
index.php
index.html
```

### 3.1 Why Use `%EXT%`?

The placeholder allows a wordlist to define where extensions should be applied.

Benefits include:

- Clear extension-processing behavior.
- Reusable wordlists.
- Better control over generated candidates.
- Less need to maintain separate dictionaries for each extension.

### 3.2 Important Distinction

A wordlist containing:

```text
admin
login
```

does not automatically receive every selected extension through ordinary placeholder replacement.

For ordinary entries without `%EXT%`, use the force-extension option when that behavior is required.

---

## 4. Force Extensions with `-f`

Dirsearch provides `-f` or `--force-extensions` to add selected extensions to every ordinary wordlist entry.

### 4.1 Basic Syntax

```bash
python3 dirsearch.py -u https://lab.example -e php,html -f
```

Equivalent long form:

```bash
python3 dirsearch.py -u https://lab.example -e php,html --force-extensions
```

### 4.2 Example

Wordlist:

```text
admin
login
dashboard
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -e php,html -f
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

dashboard
dashboard.php
dashboard.html
dashboard/
```

The force-extension behavior adds both selected extensions and directory-style candidates.

### 4.3 When Should You Use It?

Use force-extension behavior when:

- Your wordlist does not contain `%EXT%`.
- You want to test multiple possible file types.
- You also want directory-style candidates.
- You are working with a conventional dictionary such as a general-purpose directory list.

Be aware that forcing extensions can increase the number of requests.

---

## 5. Overwriting Existing Extensions

Sometimes a wordlist already contains filenames with extensions.

Example:

```text
login.html
admin.php
dashboard.aspx
```

You may want to test alternative extensions for these entries.

Dirsearch provides `--overwrite-extensions` for this purpose.

### 5.1 Basic Syntax

```bash
python3 dirsearch.py -u https://lab.example -e jsp,jspa --overwrite-extensions
```

### 5.2 Example

Original entry:

```text
login.html
```

Selected extensions:

```text
jsp,jspa
```

Generated candidates:

```text
login.html
login.jsp
login.jspa
```

This allows extension alternatives to be tested without manually creating separate entries.

### 5.3 Important Exclusions

Some extensions are excluded from overwrite behavior.

Examples include:

- `.log`
- `.json`
- `.xml`
- `.jpg`
- `.png`

The exact behavior should be checked against the documentation for the installed Dirsearch version.

### 5.4 Comparing Extension Options

| Option | Main behavior |
|---|---|
| `-e` | Selects extensions |
| `%EXT%` | Defines an extension replacement position |
| `-f` | Adds selected extensions and directory-style candidates to ordinary entries |
| `--overwrite-extensions` | Applies selected extensions to entries that already have extensions |

---

## 6. Excluding Extensions

Not every file type is relevant to every assessment.

Dirsearch provides `--exclude-extensions` to exclude paths containing specified extensions from the wordlist.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py -u https://lab.example --exclude-extensions jpg,png
```

Short form:

```bash
python3 dirsearch.py -u https://lab.example -X jpg,png
```

### 6.2 Example

Original wordlist:

```text
admin.php
test.jsp
logo.jpg
image.png
```

Command:

```bash
python3 dirsearch.py -u https://lab.example --exclude-extensions jsp
```

The `test.jsp` entry is excluded from the wordlist.

Remaining entries:

```text
admin.php
logo.jpg
image.png
```

### 6.3 When Is Exclusion Useful?

Extension exclusion can help when:

- You want to avoid irrelevant file types.
- Your dictionary contains many media resources.
- You want to focus on application-specific files.
- You need to reduce generated candidate volume.

---

## 7. Prefixes and Suffixes

File discovery is not limited to extensions.

Some applications use naming conventions involving prefixes or suffixes.

Dirsearch supports custom prefixes and suffixes for wordlist entries.

### 7.1 Prefixes

A prefix is added before an existing wordlist entry.

Option:

```text
--prefixes
```

Example:

```bash
python3 dirsearch.py -u https://lab.example --prefixes .,admin,_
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

Prefixes can help test naming conventions used by particular applications.

### 7.2 Suffixes

A suffix is added after an existing wordlist entry.

Option:

```text
--suffixes
```

Example:

```bash
python3 dirsearch.py -u https://lab.example --suffixes ~
```

Wordlist:

```text
index.php
internal
```

Generated entries:

```text
index.php
internal
index.php~
internal~
```

Suffixes are useful when investigating naming patterns such as backup-related variants.

### 7.3 Combining Prefixes and Suffixes

You can use both options in one command:

```bash
python3 dirsearch.py -u https://lab.example \
  --prefixes .,admin \
  --suffixes ~,.bak
```

This expands the candidate set.

Always review the generated wordlist size before running a broad scan.

---

## 8. Wordlist Transformations

Dirsearch supports transformations that change the capitalization of wordlist entries.

These options are useful when the target application uses naming conventions that differ from the original dictionary.

| Option | Transformation |
|---|---|
| `-L` / `--lowercase` | Converts entries to lowercase |
| `-U` / `--uppercase` | Converts entries to uppercase |
| `-C` / `--capital` | Capitalizes entries |

### 8.1 Lowercase Example

Original:

```text
ADMIN
LOGIN
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -L
```

Transformed:

```text
admin
login
```

### 8.2 Uppercase Example

Original:

```text
admin
index.html
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -U
```

Transformed:

```text
ADMIN
INDEX.HTML
```

### 8.3 Capitalization Example

Original:

```text
admin
index.html
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -C
```

Transformed:

```text
Admin
Index.html
```

These transformations change candidate names. They do not guarantee that the server treats uppercase and lowercase paths differently.

---

## 9. File Discovery Strategy

A good file-discovery strategy should be based on the target's characteristics and the assessment objective.

### 9.1 Identify the Likely Technology

Before choosing extensions, gather information from authorized sources such as:

- Application documentation.
- Technology identification results.
- Response headers.
- Public application behavior.
- Existing project documentation.

For example, if an application is known to use PHP, testing PHP-related extensions may be more relevant than testing a large collection of unrelated extensions.

### 9.2 Choose Relevant Extensions

Example:

```bash
python3 dirsearch.py -u https://lab.example -e php,html,js
```

Avoid selecting dozens of extensions without a reason.

### 9.3 Choose the Correct Wordlist Behavior

| Wordlist structure | Suggested behavior |
|---|---|
| Contains `%EXT%` | Use normal extension replacement |
| Contains plain names only | Consider `-f` |
| Contains filenames with extensions | Consider `--overwrite-extensions` |
| Contains irrelevant file types | Consider `--exclude-extensions` |

### 9.4 Preview Before Scanning

Use:

```bash
python3 dirsearch.py -u https://lab.example \
  -e php,html \
  --wordlist-status
```

This helps you inspect the resolved wordlists and generated entry count before making requests.

### 9.5 Keep the Scope Controlled

A focused scan is easier to interpret and manage.

Before starting, consider:

1. Is the target explicitly authorized?
2. Are the selected extensions relevant?
3. Is the generated wordlist size reasonable?
4. Could the request volume affect the application?
5. Are the results being recorded for later analysis?

---

## 10. Practical Exercise

**Lab objective:** Understand extension selection and file discovery through controlled experiments.

Use a local training application or another explicitly authorized target.

### Exercise 1: Create a Basic Wordlist

Create:

```text
extension-lab.txt
```

Add:

```text
admin
login
dashboard
index.%EXT%
robots.txt
```

### Exercise 2: Test Extension Replacement

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  -w extension-lab.txt \
  -e php,html
```

Observe the generated candidates.

### Exercise 3: Test Force Extensions

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  -w extension-lab.txt \
  -e php,html \
  -f
```

Compare the generated entries with the previous exercise.

### Exercise 4: Test Overwrite Extensions

Create another file:

```text
existing-files.txt
```

Add:

```text
login.html
admin.php
dashboard.aspx
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  -w existing-files.txt \
  -e jsp,jspa \
  --overwrite-extensions
```

Record the generated candidates.

### Exercise 5: Exclude Extensions

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  -w existing-files.txt \
  --exclude-extensions aspx
```

Observe which entries are excluded.

### Exercise 6: Experiment with Prefixes and Suffixes

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  -w extension-lab.txt \
  --prefixes .,admin \
  --suffixes ~
```

Use `--wordlist-status` to inspect the generated entry count.

---

## 11. Knowledge Check

**1. Which option specifies extensions in Dirsearch?**

A. `-w`  
B. `-e`  
C. `-H`  
D. `-t`

**2. What is the purpose of `%EXT%`?**

A. It represents an HTTP response code.  
B. It marks a position where selected extensions are substituted.  
C. It enables recursive scanning.  
D. It specifies a target URL.

**3. Which option forces extensions onto ordinary wordlist entries?**

A. `-f`  
B. `-F`  
C. `-r`  
D. `-L`

**4. Which option applies selected extensions to entries that already contain extensions?**

A. `--exclude-extensions`  
B. `--overwrite-extensions`  
C. `--prefixes`  
D. `--suffixes`

**5. Which option excludes specified extensions?**

A. `-e`  
B. `-w`  
C. `-X`  
D. `-C`

**6. What does `--prefixes` do?**

A. Adds text before wordlist entries.  
B. Adds text after wordlist entries.  
C. Removes extensions.  
D. Changes HTTP methods.

**7. Which option converts wordlist entries to lowercase?**

A. `-U`  
B. `-C`  
C. `-L`  
D. `-f`

**8. Why should extension selection be based on the target's technology?**

A. It guarantees successful discovery.  
B. It reduces irrelevant candidate paths.  
C. It disables server filtering.  
D. It bypasses authentication.

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. A  
4. B  
5. C  
6. A  
7. C  
8. B  

</details>

---

## 12. Key Takeaways

- File extensions help identify different types of web resources.
- The `-e` option selects extensions for discovery.
- `%EXT%` is the normal extension replacement mechanism.
- `-f` adds extensions and directory-style candidates to ordinary wordlist entries.
- `--overwrite-extensions` applies selected extensions to entries that already contain extensions.
- `--exclude-extensions` removes candidates containing specified extensions.
- `--prefixes` and `--suffixes` expand naming variations.
- `-L`, `-U`, and `-C` transform wordlist capitalization.
- Extension selection should reflect the target and assessment objective.
- Preview generated candidates before starting large scans.

## 13. References

- [Dirsearch Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch)

## Next Lesson

**Lesson 12 — HTTP Status Codes**

In the next lesson, we will examine HTTP response status codes and learn how they help interpret directory and file discovery results.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>