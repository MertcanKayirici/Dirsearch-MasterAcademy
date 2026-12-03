# 14. Recursive Discovery

## Introduction

Directory discovery usually begins by testing candidate paths against a target web application.

However, discovering a directory does not necessarily mean that the investigation is complete.

A directory may contain additional directories, files, application components, or resources that are not visible from the website's root path.

Recursive discovery addresses this problem by continuing the discovery process inside paths that Dirsearch has already identified.

For example, suppose Dirsearch discovers:

```text
/admin/
```

A recursive scan can continue by testing candidates under:

```text
/admin/login
/admin/dashboard
/admin/config
/admin/uploads
```

The same process can continue inside other discovered directories.

This lesson explains recursive discovery, recursion depth, status-code rules, forced recursion, deep recursion, and practical ways to control recursive scans.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain recursive directory discovery.
- Understand how Dirsearch builds recursive scan paths.
- Enable recursion with `-r`.
- Control recursion depth.
- Configure recursion status codes.
- Distinguish normal recursion from deep recursion.
- Understand forced recursive scanning.
- Include and exclude specific subdirectories.
- Recognize the impact of recursion on request volume.
- Build a controlled recursive discovery workflow.

---

## 1. What Is Recursive Discovery?

Recursive discovery is the process of continuing directory and file discovery inside previously discovered paths.

A normal scan starts from a target URL:

```text
https://lab.example/
```

It tests candidate paths such as:

```text
/admin/
/login/
/dashboard/
/uploads/
```

When recursion is enabled and Dirsearch discovers a qualifying directory, it can start another discovery process inside that directory.

For example:

```text
https://lab.example/admin/
```

The next scan can test:

```text
https://lab.example/admin/login
https://lab.example/admin/dashboard
https://lab.example/admin/config
```

This process can continue for additional directory levels.

### 1.1 Normal Discovery vs. Recursive Discovery

**Normal discovery:**

```text
/
├── admin/
├── login/
├── dashboard/
└── uploads/
```

The scan investigates paths from the root.

**Recursive discovery:**

```text
/
├── admin/
│   ├── login/
│   ├── dashboard/
│   └── config/
├── uploads/
│   ├── images/
│   └── documents/
└── dashboard/
    └── reports/
```

The scan continues inside qualifying discovered directories.

### 1.2 Why Is Recursion Useful?

Applications often organize resources into nested structures.

Examples:

- Administrative interfaces.
- API versions and endpoints.
- Document directories.
- Upload directories.
- Application modules.
- Static resources.

Without recursion, a scan may identify a parent directory but miss resources located deeper inside it.

---

## 2. Enabling Recursive Scanning

Dirsearch provides `-r` or `--recursive` to enable recursive discovery.

### 2.1 Basic Syntax

```bash
python3 dirsearch.py -u https://lab.example -r
```

Equivalent long form:

```bash
python3 dirsearch.py -u https://lab.example --recursive
```

You can also combine recursion with extensions and a custom wordlist:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -e php,html,js \
  -r
```

### 2.2 How It Works

Assume the wordlist contains:

```text
admin/
login
dashboard/
uploads/
```

The initial scan starts from:

```text
https://lab.example/
```

Suppose Dirsearch identifies:

```text
/admin/
/dashboard/
```

The recursive process can then investigate:

```text
https://lab.example/admin/
https://lab.example/dashboard/
```

It uses the configured wordlist and scan settings to discover additional paths.

### 2.3 Important Concept

Recursion does not mean that Dirsearch downloads an entire website or follows every hyperlink.

It continues wordlist-based discovery inside qualifying paths.

This distinction is important:

| Technique | Main behavior |
|---|---|
| Recursive discovery | Tests wordlist candidates inside discovered paths |
| Web crawling | Extracts links or paths from application responses |
| Manual browsing | A user navigates through the application |

These techniques can complement each other, but they are not the same operation.

---

## 3. Understanding Recursion Depth

A recursive scan can discover several directory levels.

Without a depth limit, a deeply nested application may generate a large amount of work.

Dirsearch provides `--max-recursion-depth` to control how deep recursion can continue.

### 3.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --max-recursion-depth 3
```

This sets the maximum recursion depth to three levels.

### 3.2 Understanding Depth

Consider this directory structure:

```text
/
└── admin/
    └── reports/
        └── monthly/
            └── archive/
```

The levels can be represented as:

| Level | Path |
|---:|---|
| 0 | `/` |
| 1 | `/admin/` |
| 2 | `/admin/reports/` |
| 3 | `/admin/reports/monthly/` |
| 4 | `/admin/reports/monthly/archive/` |

A maximum depth of three limits how far recursive discovery can continue.

The root scan is the starting point; the depth limit controls subsequent recursive levels.

### 3.3 Why Set a Depth Limit?

Depth limits help:

- Reduce unnecessary requests.
- Keep scans within a defined scope.
- Avoid exploring deeply nested application structures.
- Make results easier to review.
- Control scan duration.

### 3.4 Choosing a Depth

| Depth | Typical use |
|---:|---|
| 1 | Basic nested-directory discovery |
| 2 | Shallow application exploration |
| 3 | Moderate recursive discovery |
| 4+ | Deeper exploration when explicitly justified |

These are practical examples, not universal recommendations.

Choose a depth according to the assessment scope and target behavior.

---

## 4. Controlling Recursion with Status Codes

Not every discovered response should necessarily trigger another recursive scan.

Dirsearch provides `--recursion-status` to specify which HTTP status codes qualify for recursive discovery.

### 4.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --recursion-status 200,301,302
```

You can also specify ranges:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --recursion-status 200-399
```

### 4.2 Why Use Status-Code Rules?

Consider these responses:

| Path | Status | Possible interpretation |
|---|---:|---|
| `/admin/` | 200 | Successful response |
| `/dashboard/` | 301 | Redirect |
| `/private/` | 403 | Access denied |
| `/missing/` | 404 | Not found |
| `/service/` | 500 | Server error |

You may want recursion to continue only for selected response types.

For example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --recursion-status 200,301,302
```

This restricts recursive discovery to the configured status codes.

### 4.3 Including 403 Responses

A `403 Forbidden` response can sometimes indicate a restricted directory.

If your authorized assessment requires investigating such paths, you can explicitly include `403`:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --recursion-status 200,301,302,403
```

A `403` response does not prove that the resource exists, and recursion should not be treated as a method of bypassing access controls.

### 4.4 Status-Code Ranges

Dirsearch supports ranges separated by commas.

Examples:

```text
200-299
300-399
200-399
```

This makes it easier to select groups of response codes.

---

## 5. Deep Recursive Discovery

Dirsearch provides `--deep-recursive` for recursive scanning at every directory depth of a discovered path.

This is useful when paths contain multiple nested components.

### 5.1 Normal Recursive Behavior

Suppose the application exposes:

```text
/api/users/
```

A normal recursive scan may investigate the discovered directory:

```text
/api/users/
```

### 5.2 Deep Recursive Behavior

With deep recursion enabled, Dirsearch can also recursively investigate the intermediate directory levels:

```text
/api/
```

For a path such as:

```text
/api/users/profile/
```

the scan can consider:

```text
/api/
/api/users/
```

This allows discovery to explore intermediate levels rather than only the deepest discovered path.

### 5.3 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --deep-recursive
```

### 5.4 When Is Deep Recursion Useful?

It may be useful when:

- Applications have deeply nested routes.
- Intermediate directories may contain independent resources.
- API structures use multiple path components.
- The assessment explicitly requires deeper path exploration.

### 5.5 Considerations

Deep recursion can expand the number of candidate paths.

Use it carefully and combine it with a reasonable recursion-depth limit.

---

## 6. Forced Recursive Discovery

By default, recursive discovery focuses on qualifying paths that end with `/`.

However, some applications expose resources that look like files but may still contain discoverable paths.

Dirsearch provides `--force-recursive` to recursively brute-force all found paths, not only paths ending with a slash.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --force-recursive
```

### 6.2 Example

Suppose the scan discovers:

```text
/admin/
/api/
/index.php
```

With normal recursion, directory-style paths are the primary recursive candidates.

With forced recursion, Dirsearch can also attempt recursive discovery under other found paths, including file-like paths.

For example:

```text
/index.php/admin
/index.php/login
```

Whether these paths are meaningful depends entirely on the target application's routing behavior.

### 6.3 When Should You Use It?

Consider forced recursion when:

- The application uses unusual routing.
- File-like endpoints may accept nested paths.
- The authorized assessment requires broad path exploration.
- Normal recursive discovery is insufficient.

Forced recursion can generate many additional requests. Use it only when the extra coverage is justified.

---

## 7. Including and Excluding Subdirectories

Not every directory needs to be recursively investigated.

For example, an application may contain:

```text
/static/
/images/
/css/
/js/
```

These paths may not be relevant to the current discovery objective.

Dirsearch provides options to control which subdirectories are scanned.

### 7.1 Specifying Subdirectories

Use `--subdirs` to scan specified subdirectories from a URL.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --subdirs /,admin/,api/
```

This is useful when you want to target selected locations rather than relying only on automatically discovered directories.

### 7.2 Excluding Subdirectories

Use `--exclude-subdirs` to exclude specified subdirectories from recursive scans.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -r \
  --exclude-subdirs images/,css/,js/
```

Multiple paths can be separated by commas.

### 7.3 Why Exclude Subdirectories?

Exclusion can help:

- Avoid irrelevant static-resource directories.
- Reduce unnecessary requests.
- Keep the scan focused on application functionality.
- Avoid repeatedly investigating known uninteresting paths.

### 7.4 Important Distinction

| Option | Purpose |
|---|---|
| `--subdirs` | Specifies subdirectories to scan |
| `--exclude-subdirs` | Excludes specified subdirectories from recursive scanning |

Do not confuse these options with the `-w` wordlist option.

---

## 8. Managing Recursive Scan Scope

Recursive discovery can increase the number of requests significantly.

Consider a simple example:

- 1,000 wordlist entries.
- 5 discovered directories.
- 3 recursion levels.

The scan may generate many thousands of candidate requests depending on the directory structure and recursion rules.

This is why recursive scans should be planned rather than enabled without consideration.

### 8.1 Factors That Affect Request Volume

| Factor | Effect |
|---|---|
| Wordlist size | More entries create more candidates |
| Recursion depth | More levels create additional scans |
| Number of discovered directories | More paths can enter the recursive queue |
| Extensions | Additional filename candidates may be generated |
| Forced recursion | More discovered paths can be recursively investigated |
| Deep recursion | Intermediate directory levels may be explored |
| Status-code rules | Determine which responses qualify for recursion |

### 8.2 A Controlled Configuration

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -e php,html \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200,301,302
```

This configuration:

- Uses a custom wordlist.
- Tests selected extensions.
- Enables recursive discovery.
- Limits recursive depth.
- Restricts recursion to selected response codes.

### 8.3 Avoid Unnecessary Recursion

A recursive scan is not automatically better than a normal scan.

If the target is small or the discovery objective is limited, a normal scan may be sufficient.

Use recursion when nested discovery is relevant to the assessment.

---

## 9. Recursive Discovery Workflow

A structured workflow makes recursive discovery easier to control and analyze.

### Step 1: Understand the Target

Identify the authorized target and define the paths that are within scope.

### Step 2: Perform an Initial Scan

Start without recursion:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Record the discovered paths.

### Step 3: Identify Relevant Directories

Review the results and identify directories that may contain additional resources.

Example:

```text
/admin/
/api/
/uploads/
```

### Step 4: Enable Recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r
```

### Step 5: Set a Maximum Depth

For controlled exploration:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --max-recursion-depth 2
```

### Step 6: Select Recursion Status Codes

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200,301,302
```

### Step 7: Review the Results

Check:

- Which directories were discovered?
- Which paths were recursively investigated?
- How deep did the scan go?
- Did the application return generic responses?
- Were any unnecessary paths included?

### Step 8: Adjust the Configuration

Only increase depth or enable forced/deep recursion when the results justify it.

---

## 10. Practical Exercise

**Lab objective:** Understand recursive discovery and control its depth and scope.

Use a local training application or another target for which you have explicit authorization.

### Exercise 1: Initial Scan

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Record the directories discovered.

### Exercise 2: Enable Recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r
```

Compare the results with the initial scan.

### Exercise 3: Limit Recursion Depth

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --max-recursion-depth 1
```

Then test:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --max-recursion-depth 2
```

Compare the additional paths discovered.

### Exercise 4: Configure Recursion Status

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --recursion-status 200,301,302
```

Observe which responses qualify for recursive discovery.

### Exercise 5: Test Deep Recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --deep-recursive \
  --max-recursion-depth 2
```

Compare the discovered intermediate paths with normal recursion.

### Exercise 6: Test Forced Recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --force-recursive \
  --max-recursion-depth 2
```

Observe whether additional file-like paths enter recursive discovery.

### Exercise 7: Exclude Subdirectories

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -r \
  --exclude-subdirs images/,css/,js/
```

Compare the recursive scan with and without exclusions.

### Exercise 8: Document Your Findings

Complete the table:

| Test | Recursion enabled | Maximum depth | Observation |
|---|---|---:|---|
| Initial scan | No | — | |
| Basic recursion | Yes | Default | |
| Limited recursion | Yes | 1 | |
| Deeper recursion | Yes | 2 | |
| Deep recursion | Yes | 2 | |
| Forced recursion | Yes | 2 | |

Explain how each configuration changed the discovery process.

---

## 11. Knowledge Check

**1. What is recursive discovery?**

A. Repeating the same HTTP request indefinitely  
B. Continuing wordlist-based discovery inside discovered paths  
C. Downloading every file from a website  
D. Following only external links  

**2. Which option enables recursive discovery?**

A. `-w`  
B. `-r`  
C. `-e`  
D. `-H`  

**3. Which option controls the maximum recursion depth?**

A. `--max-recursion-depth`  
B. `--recursion-status`  
C. `--exclude-subdirs`  
D. `--force-extensions`  

**4. What does `--recursion-status` control?**

A. Which status codes are included in reports  
B. Which status codes qualify for recursive scanning  
C. Which HTTP methods are supported  
D. Which extensions are tested  

**5. What does `--deep-recursive` do?**

A. Downloads entire directories  
B. Recursively investigates intermediate directory levels of discovered paths  
C. Changes the HTTP protocol  
D. Disables recursion depth limits  

**6. What does `--force-recursive` allow?**

A. Recursive discovery for all found paths, not only paths ending in `/`  
B. Forced authentication  
C. Forced HTTP redirects  
D. Forced extension replacement  

**7. Which option excludes selected subdirectories from recursive scans?**

A. `--subdirs`  
B. `--exclude-subdirs`  
C. `--exclude-extensions`  
D. `--exclude-status`  

**8. Why should recursion depth be controlled?**

A. To disable HTTP responses  
B. To reduce unnecessary requests and keep scanning within scope  
C. To change response status codes  
D. To bypass access controls  

**9. Is recursive discovery the same as web crawling?**

A. Yes, they are identical  
B. No, recursion uses wordlist-based discovery inside paths, while crawling extracts paths from responses  
C. Yes, both only follow external links  
D. No, recursion does not send HTTP requests  

**10. What should you do before enabling deep or forced recursion?**

A. Increase the thread count immediately  
B. Define the assessment scope and evaluate whether additional discovery is justified  
C. Disable all response filters  
D. Use the largest available wordlist  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. A  
4. B  
5. B  
6. A  
7. B  
8. B  
9. B  
10. B  

</details>

---

## 12. Key Takeaways

- Recursive discovery continues wordlist-based scanning inside discovered paths.
- `-r` or `--recursive` enables recursive scanning.
- `--max-recursion-depth` limits how deep recursion can continue.
- `--recursion-status` controls which response codes qualify for recursive discovery.
- `--deep-recursive` explores intermediate directory levels.
- `--force-recursive` allows recursive scanning of all found paths, including paths that do not end in `/`.
- `--subdirs` specifies subdirectories to scan.
- `--exclude-subdirs` excludes selected subdirectories from recursive scanning.
- Recursive discovery can significantly increase request volume.
- Depth, status-code rules, and exclusions help keep scans controlled.
- Recursion should be used only when it supports the authorized assessment objective.

## 13. References

- [Dirsearch Official Usage Guide — Recursion](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)

## Next Lesson

**Lesson 15 — Authentication and Sessions**

In the next lesson, we will examine how authentication affects web path discovery, how Dirsearch handles authentication credentials, and how session cookies can be used during authorized testing.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>