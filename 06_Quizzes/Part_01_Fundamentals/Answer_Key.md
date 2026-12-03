

# Quiz 01 — Answer Key
## Part 01: Fundamentals

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 01 — Fundamentals  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | B | 5 |
| 03 | C | 5 |
| 04 | A | 5 |
| 05 | B | 5 |
| 06 | B | 5 |
| 07 | A | 5 |
| 08 | B | 5 |
| 09 | A | 5 |
| 10 | B | 5 |
| 11 | C | 5 |
| 12 | B | 5 |
| 13 | B | 5 |
| 14 | A | 5 |
| 15 | B | 5 |
| 16 | A | 5 |
| 17 | B | 5 |
| 18 | A | 5 |
| 19 | B | 5 |
| 20 | C | 5 |

---

## 2. Detailed Explanations

### Question 01 — Purpose of Dirsearch

**Correct Answer: B**

Dirsearch is a web path discovery tool. It sends HTTP requests using candidate paths and helps identify directories and files that may be accessible on a web server.

### Question 02 — Content Discovery

**Correct Answer: B**

Content discovery identifies potentially existing or accessible resources on a web application. These resources may include directories, configuration-related paths, backup files, and application endpoints.

### Question 03 — Programming Language

**Correct Answer: C**

Dirsearch is written in Python. A compatible Python environment is required to run the application.

### Question 04 — Basic Help Command

**Correct Answer: A**

```bash
python3 dirsearch.py -h
```

The `-h` option displays basic command-line help, including commonly used arguments.

### Question 05 — Wordlists

**Correct Answer: B**

A wordlist contains candidate paths that Dirsearch uses during discovery. Each entry can be combined with the target URL to construct an HTTP request.

### Question 06 — Repository Installation

**Correct Answer: B**

The official Git repository can be cloned with:

```bash
git clone https://github.com/maurosoria/dirsearch.git --depth 1
```

This downloads the project source code to the local environment.

### Question 07 — Dependency Installation

**Correct Answer: A**

```bash
python3 -m pip install -r requirements.txt
```

This command installs the Python packages listed in `requirements.txt`, which Dirsearch needs to run correctly.

### Question 08 — Environment Compatibility

**Correct Answer: B**

Python version and dependency compatibility can affect installation and execution. Checking the environment is an important troubleshooting step.

### Question 09 — Advanced Help

**Correct Answer: A**

```bash
python3 dirsearch.py -hh
```

The `-hh` option displays more detailed help information than the basic `-h` option.

### Question 10 — Dependencies

**Correct Answer: B**

Dependencies are external libraries or packages required by an application. Missing or incompatible dependencies can prevent Dirsearch from starting or functioning correctly.

### Question 11 — Target URL Argument

**Correct Answer: C**

```bash
-u
```

The `-u` option specifies the target URL.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

### Question 12 — Wordlist Argument

**Correct Answer: B**

```bash
-w
```

The `-w` option specifies the wordlist file.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w wordlist.txt
```

### Question 13 — Basic Scan Command

**Correct Answer: B**

A basic scan requires a target URL and a wordlist:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w wordlist.txt
```

Dirsearch uses the entries in the wordlist to test candidate paths against the target.

### Question 14 — Base Path

**Correct Answer: A**

The base path represents the directory or application path from which discovery is performed.

For example:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/admin/
```

These URLs represent different starting paths for discovery.

### Question 15 — Valid Target URL

**Correct Answer: B**

```text
http://127.0.0.1:8000/
```

This is a valid URL containing a scheme, host, port, and path.

### Question 16 — HTTP Requests

**Correct Answer: A**

Dirsearch constructs HTTP requests using candidate paths from the wordlist. It then evaluates the responses returned by the server.

### Question 17 — HTTP 200

**Correct Answer: B**

HTTP 200 generally indicates that the server successfully handled the request.

However, a 200 response does not automatically prove that the requested resource is the expected content. Applications may return custom pages or soft-404 responses with status 200.

### Question 18 — HTTP 404

**Correct Answer: A**

HTTP 404 indicates that the requested resource was not found.

It is a useful response code during content discovery, but application behavior and custom error handling should also be considered.

### Question 19 — False Positives

**Correct Answer: B**

Automated discovery tools can produce misleading results. Dynamic responses, wildcard routes, custom error pages, and soft-404 behavior can make nonexistent paths appear valid.

Results should be interpreted and verified rather than accepted automatically.

### Question 20 — Authorized Testing

**Correct Answer: C**

Dirsearch should only be used against systems you own or have explicit authorization to assess.

Authorization defines the permitted scope of a security assessment.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to Part 02 |
| 80–85 | Good | Review missed questions briefly |
| 70–75 | Pass | Review weak topics before continuing |
| 50–65 | Needs Improvement | Revisit Part 01 lessons and labs |
| 0–45 | Insufficient | Repeat the fundamentals section |

**Note:** A passing score indicates basic understanding, not professional-level mastery.

---

## 4. Recommended Review Areas

Use your incorrect answers to identify topics that need additional practice.

| Topic | Recommended Review |
|---|---|
| Dirsearch purpose and content discovery | Part 01 — Introduction |
| Installation and dependencies | Part 01 — Installation |
| Help commands | Part 01 — Command-Line Interface |
| Wordlists and target URLs | Part 01 — Basic Usage |
| HTTP response interpretation | Part 01 — Request and Response Basics |
| False positives and authorization | Part 01 — Responsible Usage |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Technical explanations have been understood.
- [ ] Weak topics have been reviewed.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 01, continue with:

**Part 02 — Wordlists and Extensions**

Next quiz:

`06_Quizzes/Part_02_Wordlists_and_Extensions/Quiz_02.md`

