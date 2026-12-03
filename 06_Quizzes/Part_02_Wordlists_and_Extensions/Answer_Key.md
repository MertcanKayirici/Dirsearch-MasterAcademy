

# Quiz 02 — Answer Key
## Part 02: Wordlists and Extensions

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 02 — Wordlists and Extensions  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | C | 5 |
| 03 | B | 5 |
| 04 | A | 5 |
| 05 | B | 5 |
| 06 | B | 5 |
| 07 | A | 5 |
| 08 | A | 5 |
| 09 | B | 5 |
| 10 | A | 5 |
| 11 | A | 5 |
| 12 | B | 5 |
| 13 | C | 5 |
| 14 | A | 5 |
| 15 | B | 5 |
| 16 | A | 5 |
| 17 | B | 5 |
| 18 | B | 5 |
| 19 | A | 5 |
| 20 | A | 5 |

---

## 2. Detailed Explanations

### Question 01 — Wordlist Purpose

**Correct Answer: B**

A wordlist provides candidate paths that Dirsearch tests against a target web application.

For example:

```text
admin
login
dashboard
backup
config
```

Dirsearch uses these entries to construct HTTP requests and examine the server responses.

### Question 02 — Custom Wordlist Argument

**Correct Answer: C**

```bash
-w
```

The `-w` argument specifies the wordlist file.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt
```

### Question 03 — Custom Wordlists

**Correct Answer: B**

A custom wordlist allows testers to focus on paths relevant to a particular application.

For example, a PHP application may benefit from a wordlist containing common PHP application paths, configuration filenames, and backup-related names.

A targeted wordlist can reduce unnecessary requests and improve discovery efficiency.

### Question 04 — Custom Wordlist Command

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt
```

This command specifies both the target URL and the custom wordlist.

The `-u` argument identifies the target, while `-w` identifies the candidate path collection.

### Question 05 — Wordlist Selection

**Correct Answer: B**

Wordlist entries should be relevant to the target application.

A general-purpose wordlist can be useful, but an application-specific wordlist may provide better coverage for the technologies and naming conventions being assessed.

### Question 06 — Extension Argument

**Correct Answer: B**

The `-e` argument specifies file extensions to include in discovery.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e php,html,txt
```

This configures Dirsearch to consider the specified extensions.

### Question 07 — Multiple Extensions

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e php,html,txt
```

Multiple extensions can be supplied as a comma-separated list.

This is useful when the target may contain different types of web resources.

### Question 08 — Extension Discovery

**Correct Answer: A**

Extension discovery helps identify possible files with particular extensions.

For example, testing `.php`, `.html`, and `.txt` candidates may reveal different resources on a web application.

Finding a path does not automatically mean the resource is vulnerable. Each result requires further assessment.

### Question 09 — `%EXT%` Token

**Correct Answer: B**

`%EXT%` is a placeholder that can be expanded using the extensions configured for the scan.

It allows a wordlist to define extension-based candidates without manually writing every extension variation.

### Question 10 — Extension Token Expansion

**Correct Answer: A**

Given:

```text
index.%EXT%
```

And configured extensions:

```text
php,html
```

The expected candidates are:

```text
index.php
index.html
```

The token is replaced with the configured extension values.

### Question 11 — Forced Extensions

**Correct Answer: A**

The `-f` option enables forced extension behavior.

It controls whether configured extensions are forced onto candidate paths, including paths that may already contain an extension.

This is useful when the assessment requires testing additional extension variations.

### Question 12 — Overwrite Extensions

**Correct Answer: B**

`--overwrite-extensions` controls whether existing extensions in candidate paths are overwritten with the configured extensions.

This differs from simply adding extensions to paths. It changes how existing filename extensions are handled.

### Question 13 — Excluding Extensions

**Correct Answer: C**

```bash
-X
```

The `-X` option excludes specified extensions from discovery.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -X jpg,png,gif
```

This is useful when certain file types are outside the assessment scope.

### Question 14 — Prefixes

**Correct Answer: A**

The `--prefixes` option adds specified prefixes to candidate paths.

For example, a prefix can help test naming patterns such as:

```text
dev-admin
test-admin
old-admin
```

Prefix variations can expand the candidate path set.

### Question 15 — Suffixes

**Correct Answer: B**

The `--suffixes` option adds specified suffixes to candidate paths.

For example, suffix variations may help test names such as:

```text
admin-old
admin-backup
admin-dev
```

Prefixes and suffixes are useful when an application follows predictable naming conventions.

### Question 16 — Lowercase Variations

**Correct Answer: A**

```bash
-L
```

The `-L` option enables lowercase variations of candidate paths.

This can help discover resources when the capitalization of the original wordlist entries does not match the server's path naming.

### Question 17 — Uppercase Variations

**Correct Answer: B**

```bash
-U
```

The `-U` option enables uppercase variations of candidate paths.

This can help test paths that use uppercase naming conventions.

### Question 18 — Capitalized Variations

**Correct Answer: B**

```bash
-C
```

The `-C` option generates capitalized variations of candidate paths.

This provides another way to test case variations when discovering resources.

### Question 19 — Multiple Wordlists

**Correct Answer: A**

Multiple wordlists can provide different collections of candidate paths.

For example:

- A general directory wordlist.
- An application-specific wordlist.
- A technology-specific filename wordlist.

Combining relevant wordlists can improve discovery coverage. However, it does not guarantee that every endpoint will be found.

### Question 20 — Combined Wordlist and Extension Configuration

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt -e php,html
```

This command combines three important configuration elements:

- `-u`: Specifies the authorized target.
- `-w`: Specifies the custom wordlist.
- `-e`: Specifies the extensions to discover.

It is an appropriate configuration for the described local PHP application.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to Part 03 |
| 80–85 | Good | Review missed questions |
| 70–75 | Pass | Review weak topics |
| 50–65 | Needs Improvement | Repeat relevant lessons and labs |
| 0–45 | Insufficient | Revisit Part 02 fundamentals |

**Important:** A passing score demonstrates theoretical understanding. Practical command execution is still necessary.

---

## 4. Recommended Review Areas

| Topic | Review Focus |
|---|---|
| Wordlist fundamentals | Wordlist selection and configuration |
| Custom wordlists | Target-specific candidate paths |
| Extension discovery | `-e` |
| Extension placeholders | `%EXT%` |
| Forced extensions | `-f` |
| Extension overwriting | `--overwrite-extensions` |
| Extension exclusion | `-X` |
| Filename variations | `--prefixes` and `--suffixes` |
| Case variations | `-L`, `-U`, `-C` |
| Multiple wordlists | Combining candidate collections |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Wordlist configuration is understood.
- [ ] Extension discovery is understood.
- [ ] The `%EXT%` token is understood.
- [ ] Forced and overwritten extensions are understood.
- [ ] Prefixes and suffixes are understood.
- [ ] Case variation options are understood.
- [ ] Multiple wordlist strategies are understood.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 02, continue with:

**Part 03 — HTTP and Authentication**

Next quiz:

`06_Quizzes/Part_03_HTTP_and_Authentication/Quiz_03.md`

