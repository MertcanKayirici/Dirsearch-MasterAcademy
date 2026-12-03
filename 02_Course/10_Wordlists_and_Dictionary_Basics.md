# 10. Wordlists and Dictionary Basics

## Introduction

Wordlists are one of the most important components of directory and file discovery.

Dirsearch uses a wordlist to generate candidate paths and sends HTTP requests to the target web server to determine whether those paths exist or respond in an interesting way.

For example, a wordlist might contain:

```text
admin
login
dashboard
backup
uploads
api
```

Dirsearch processes these entries and requests paths such as:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
https://example.com/backup
https://example.com/uploads
https://example.com/api
```

The quality of a discovery scan depends partly on the quality of its wordlist. A large wordlist is not automatically a better wordlist. Relevance, coverage, organization, and target technology all matter.

This lesson introduces wordlists, explains how Dirsearch processes them, and demonstrates how to select and create custom dictionaries.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain what a wordlist is and why directory discovery tools use it.
- Understand how Dirsearch processes wordlist entries.
- Select an appropriate wordlist for a target.
- Use custom wordlists with the `-w` option.
- Understand extension handling with `%EXT%`.
- Recognize the difference between ordinary and extension-forced entries.
- Combine multiple wordlists.
- Preview generated wordlist entries before scanning.
- Create a small custom wordlist for an authorized lab.

---

## 1. What Is a Wordlist?

A wordlist is a text file containing candidate paths, filenames, or resource names.

In directory discovery, each line usually represents a potential resource that may exist on a web server.

Example:

```text
admin
administrator
login
dashboard
config
robots.txt
sitemap.xml
```

A wordlist does not contain confirmed resources. It contains guesses that the tool tests against the target.

### 1.1 How a Wordlist Works

The basic process is:

```text
                 Wordlist
                    |
                    v
             Read an entry
                    |
                    v
          Build a candidate URL
                    |
                    v
            Send HTTP request
                    |
                    v
          Receive server response
                    |
                    v
             Analyze result
```

For example, consider this entry:

```text
admin
```

If the target is:

```text
https://lab.example
```

Dirsearch can request:

```text
https://lab.example/admin
```

The server response helps determine whether the candidate path should be investigated further.

### 1.2 Wordlists Are Not Directories

A common beginner misunderstanding is assuming that every word in a wordlist represents an existing directory.

That is incorrect.

A wordlist is simply a collection of candidate names. The server determines how each candidate behaves.

For example:

| Candidate | Possible server behavior |
|---|---|
| `admin` | Existing administrative page |
| `backup` | Not found |
| `uploads` | Existing directory |
| `config` | Forbidden response |
| `random-path` | Not found |

The same wordlist can produce different results against different applications.

---

## 2. Wordlist Structure

Dirsearch expects ordinary wordlists to be text files with one path entry per line.

Example file: `custom-wordlist.txt`

```text
admin
login
dashboard
api
uploads
robots.txt
sitemap.xml
```

Each line is processed as a candidate entry.

### 2.1 One Entry Per Line

A conventional wordlist looks like this:

```text
admin
panel
backup
private
```

Avoid placing several entries on the same line unless the file format explicitly supports that structure.

### 2.2 Comments and Empty Lines

Do not assume that arbitrary comment syntax is supported by every wordlist processor.

For predictable results, keep your custom wordlists simple:

- One candidate per line.
- Avoid unnecessary formatting.
- Remove accidental blank entries.
- Use clear and descriptive filenames.

### 2.3 Wordlist File Organization

For a personal security-testing environment, you can organize dictionaries by purpose:

```text
wordlists/
├── common-directories.txt
├── administration.txt
├── api-endpoints.txt
├── backup-files.txt
└── application-specific.txt
```

This makes it easier to select a relevant dictionary for each test.

---

## 3. Using a Custom Wordlist

Dirsearch provides the `-w` option to specify a wordlist.

### 3.1 Basic Syntax

```bash
python3 dirsearch.py -u https://example.com -w /path/to/wordlist.txt
```

Option:

| Option | Description |
|---|---|
| `-w WORDLIST` | Specifies a wordlist file |

The wordlist path can be absolute or relative to the current working directory.

### 3.2 Example: Linux

```bash
python3 dirsearch.py -u https://lab.example -w ./wordlists/custom-wordlist.txt
```

### 3.3 Example: Windows

```powershell
python dirsearch.py -u https://lab.example -w .\wordlists\custom-wordlist.txt
```

The important part is that the specified file must exist and be accessible to Dirsearch.

### 3.4 When Should You Use a Custom Wordlist?

Custom wordlists are useful when:

- You know which technologies the application uses.
- You are testing a specific application feature.
- You want to reduce unnecessary requests.
- You are investigating a particular naming convention.
- You want reproducible tests with a controlled set of candidates.

For example, an API-focused dictionary might contain:

```text
api
api/v1
api/v2
api/docs
api/health
api/status
```

This is more focused than testing a large general-purpose dictionary when your objective is specifically API path discovery.

---

## 4. Built-in Wordlists and Categories

Dirsearch includes discovery data inside its repository.

Its bundled wordlist categories are stored under:

```text
db/categories/
```

The documented category names include:

| Category | General purpose |
|---|---|
| `extensions` | File extension discovery |
| `conf` | Configuration-related paths |
| `vcs` | Version-control-related paths |
| `backups` | Backup-related paths |
| `db` | Database-related paths |
| `logs` | Log-related paths |
| `keys` | Key-related paths |
| `web` | General web resources |
| `common` | Common discovery entries |
| `aggressive` | More aggressive discovery candidates |

The `aggressive` category is opt-in because its entries may trigger Web Application Firewall (WAF) rules or other security controls.

### 4.1 Selecting a Category

Use `--wordlist-categories` to select a category.

Example:

```bash
python3 dirsearch.py -u https://lab.example --wordlist-categories common
```

Example with multiple categories:

```bash
python3 dirsearch.py -u https://lab.example --wordlist-categories common,backups,conf
```

To explicitly include aggressive entries:

```bash
python3 dirsearch.py -u https://lab.example --wordlist-categories aggressive
```

To select all categories:

```bash
python3 dirsearch.py -u https://lab.example --wordlist-categories all
```

Use aggressive categories only when the testing scope and rules of engagement permit them.

### 4.2 Choosing a Category

Category selection should reflect the purpose of the assessment.

| Objective | Potential category |
|---|---|
| General path discovery | `common` |
| Configuration discovery | `conf` |
| Backup discovery | `backups` |
| Version-control exposure checks | `vcs` |
| Log-file discovery | `logs` |
| Database-related paths | `db` |
| Key-related paths | `keys` |

A category is a starting point, not a guarantee that a particular resource exists.

---

## 5. How Dirsearch Handles Extensions

Dirsearch has a specific extension-processing mechanism.

Understanding this behavior is important because extension handling can change the candidate paths generated from a wordlist.

The `-e` option specifies extensions:

```bash
python3 dirsearch.py -u https://lab.example -e php,html,js
```

However, Dirsearch does not automatically append every selected extension to every ordinary wordlist entry by default.

Its normal extension replacement mechanism uses the special `%EXT%` placeholder.

### 5.1 The `%EXT%` Placeholder

Consider a wordlist containing:

```text
index.%EXT%
```

Run:

```bash
python3 dirsearch.py -u https://lab.example -e php,aspx
```

Dirsearch expands the placeholder using the selected extensions.

The generated entries are:

```text
index
index.php
index.aspx
```

This means `%EXT%` acts as a substitution point in the wordlist.

### 5.2 Wordlists Without `%EXT%`

Consider this wordlist:

```text
admin
login
dashboard
```

Running:

```bash
python3 dirsearch.py -u https://lab.example -e php,html
```

does not mean that every entry automatically becomes:

```text
admin.php
admin.html
login.php
login.html
dashboard.php
dashboard.html
```

For this behavior, Dirsearch provides the `-f` or `--force-extensions` option.

### 5.3 Force Extensions

Example:

```bash
python3 dirsearch.py -u https://lab.example -e php,html -f
```

For the example wordlist, extension forcing generates candidates such as:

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

The force-extension behavior also adds directory-style candidates.

### 5.4 Overwrite Extensions

Dirsearch also supports `--overwrite-extensions`.

This option is useful when entries already contain extensions and you want to apply a selected extension set to them.

Example wordlist:

```text
login.html
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -e jsp,jspa --overwrite-extensions
```

The resulting candidates include:

```text
login.html
login.jsp
login.jspa
```

Some extensions are excluded from overwrite behavior, including examples such as `.log`, `.json`, `.xml`, `.jpg`, and `.png`.

Always check the official wordlist documentation for the exact behavior of the installed version.

### 5.5 Extension Handling Summary

| Mechanism | Purpose |
|---|---|
| `-e` | Specifies extensions |
| `%EXT%` | Marks a position for extension replacement |
| `-f` / `--force-extensions` | Adds extensions and directory-style candidates to ordinary entries |
| `--overwrite-extensions` | Applies selected extensions to entries that already contain extensions |

---

## 6. Using Multiple Wordlists

Dirsearch supports multiple wordlist files separated by commas.

Example:

```bash
python3 dirsearch.py -u https://lab.example -w common.txt,admin.txt,api.txt
```

This allows you to combine dictionaries without manually merging them into a single file.

### 6.1 Why Combine Wordlists?

Suppose you are testing an authorized training application and want to examine:

- Common directories.
- Administrative paths.
- API endpoints.

You can keep these dictionaries separate and use them together.

Example structure:

```text
wordlists/
├── common.txt
├── admin.txt
└── api.txt
```

Command:

```bash
python3 dirsearch.py -u https://lab.example -w wordlists/common.txt,wordlists/admin.txt,wordlists/api.txt
```

### 6.2 Practical Considerations

Combining wordlists can increase the number of generated candidates.

Before starting a scan, consider:

- Whether the dictionaries overlap.
- Whether their entries are relevant to the target.
- Whether the target can handle the expected request volume.
- Whether the testing authorization permits the planned scan.

A larger combined dictionary is not always the best choice.

---

## 7. Wordlist Quality and Selection

A good wordlist should match the discovery objective.

Consider two approaches.

**Approach A: General-purpose discovery**

```text
admin
login
dashboard
uploads
robots.txt
sitemap.xml
```

**Approach B: API-focused discovery**

```text
api
api/v1
api/v2
api/docs
api/health
api/status
```

If your objective is API discovery, the second dictionary is more directly relevant.

### 7.1 Factors That Affect Wordlist Quality

| Factor | Explanation |
|---|---|
| Relevance | Entries should match the target's likely structure |
| Coverage | Include reasonable variations of resource names |
| Organization | Separate dictionaries by purpose |
| Size | Avoid unnecessary candidate volume |
| Accuracy | Remove malformed or irrelevant entries |
| Context | Consider the application's technology and naming conventions |

### 7.2 Large vs. Focused Wordlists

| Large wordlist | Focused wordlist |
|---|---|
| More candidate paths | Fewer candidate paths |
| Potentially broader coverage | More targeted coverage |
| More requests may be required | Usually easier to control |
| May contain irrelevant entries | Can be tailored to the objective |

Neither approach is universally superior. The correct choice depends on the authorized assessment.

---

## 8. Previewing Wordlist Generation

Dirsearch provides `--wordlist-status` to preview wordlist processing before a scan.

Example:

```bash
python3 dirsearch.py -u https://lab.example -e php,html --wordlist-status
```

This displays information such as:

- Number of wordlist files.
- Resolved wordlist file paths.
- Number of generated entries.
- Configured generation limit.

This is useful when working with extension replacement, templates, or multiple dictionaries.

### 8.1 Limiting Wordlist Generation

Dirsearch also provides:

```bash
--wordlist-max-size
```

Example:

```bash
python3 dirsearch.py -u https://lab.example --wordlist-max-size 500000
```

This option limits the number of generated wordlist entries.

It is particularly useful when a wordlist configuration or template could generate a very large number of candidates.

---

## 9. Practical Exercise

<text>**Lab objective:** Create a small custom wordlist and understand how Dirsearch processes it.</text>

Use only a local training application or a target for which you have explicit authorization.

### Exercise 1: Create a Wordlist

Create a file named:

```text
lab-wordlist.txt
```

Add these entries:

```text
admin
login
dashboard
api
robots.txt
sitemap.xml
```

### Exercise 2: Run Dirsearch

Use the custom wordlist:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -w lab-wordlist.txt
```

Observe:

- How many candidate paths are processed?
- Which paths return responses different from ordinary missing paths?
- Does the server respond consistently?

### Exercise 3: Test Extension Handling

Create another wordlist:

```text
extension-wordlist.txt
```

Add:

```text
index.%EXT%
admin
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -w extension-wordlist.txt -e php,html
```

Compare the generated candidates with a run that uses `-f`.

### Exercise 4: Preview the Generated Entries

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -w extension-wordlist.txt -e php,html --wordlist-status
```

Record the generated entry count.

### Exercise 5: Use Multiple Wordlists

Create two files:

```text
directories.txt
api-paths.txt
```

Add a few relevant entries to each and run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -w directories.txt,api-paths.txt
```

Observe how multiple dictionaries can be used in one scan.

---

## 10. Knowledge Check

**1. What is a wordlist in directory discovery?**

A. A list of confirmed server directories  
B. A collection of candidate paths  
C. A list of HTTP response codes  
D. A configuration file for Python  

**2. Which option specifies a custom wordlist in Dirsearch?**

A. `-e`  
B. `-u`  
C. `-w`  
D. `-r`  

**3. What does `%EXT%` represent?**

A. A server response code  
B. A placeholder for selected extensions  
C. A directory recursion marker  
D. An HTTP method  

**4. Which option forces extensions onto ordinary wordlist entries?**

A. `-f`  
B. `-H`  
C. `-F`  
D. `-d`  

**5. How are multiple wordlist files specified?**

A. With spaces only  
B. With semicolons  
C. With commas  
D. With a separate `-u` option for each file  

**6. Which option previews wordlist processing and generated entry counts?**

A. `--verbose`  
B. `--wordlist-status`  
C. `--version`  
D. `--random-agent`  

**7. Why might a focused wordlist be preferable to a very large general-purpose dictionary?**

A. It disables HTTP requests  
B. It guarantees that every path exists  
C. It can reduce irrelevant candidate requests  
D. It bypasses authentication  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. C  
3. B  
4. A  
5. C  
6. B  
7. C  

</details>

---

## 11. Key Takeaways

- A wordlist contains candidate paths, not confirmed resources.
- Dirsearch processes wordlist entries and tests them through HTTP requests.
- The `-w` option selects a custom wordlist.
- Bundled wordlist categories can be selected with `--wordlist-categories`.
- `%EXT%` is used for extension replacement.
- `-f` enables force-extension behavior.
- `--overwrite-extensions` handles entries that already contain extensions.
- Multiple wordlists can be supplied as comma-separated paths.
- `--wordlist-status` previews generated wordlist entries.
- A focused, relevant dictionary can be more useful than an unnecessarily large one.

## 12. References

- [Dirsearch Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch)

## Next Lesson

**Lesson 11 — Extensions and File Discovery**

In the next lesson, we will examine file extensions, extension-based discovery, and how to identify different types of web resources.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>