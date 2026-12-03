# 12 — Result Classification and Queueing

## 1. Overview

After Dirsearch receives and processes an HTTP response, it must determine how that response should be handled.

Not every response represents a useful discovery. Some responses indicate accessible resources, while others may represent redirects, restricted resources, generic error pages, or wildcard behavior.

Dirsearch uses response characteristics, filtering options, and calibration mechanisms to determine which results should be retained and reported.

When recursive scanning is enabled, discovered directories may also lead to additional candidate paths being scheduled.

This lesson focuses on two connected concepts:

- **Result classification:** Evaluating responses and determining how they should be handled.
- **Queueing:** Managing candidate paths and scheduling additional work during a scan.

This is a conceptual explanation of observable behavior, not a literal description of internal queue classes or source-code execution order.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between a response and a discovery result.
- Understand how status codes and response filters affect result handling.
- Recognize the role of wildcard and soft-404 calibration.
- Explain how recursive discovery creates additional candidates.
- Understand the relationship between filtering and queueing.
- Interpret scan output without assuming every reported response is a valid resource.

---

## 2. Response vs. Discovery Result

An HTTP response is the information returned by a server after receiving a request.

A discovery result is information that Dirsearch retains and reports according to its processing and filtering behavior.

These concepts are not identical.

Consider:

```text
Request: /admin
Response: HTTP 200
```

This response may represent an actual administration page.

Now consider:

```text
Request: /random-path
Response: HTTP 200
```

The second response may be a generic fallback page.

Both requests received HTTP responses, but they do not necessarily represent equivalent discoveries.

### Conceptual Difference

| Concept | Meaning |
|---|---|
| Request | An HTTP operation sent to the target |
| Response | Data returned by the target |
| Candidate | A possible path being tested |
| Discovery result | A response retained as a result by the scanner |
| Confirmed resource | A resource independently verified through further investigation |

A reported result should be treated as a finding to investigate, not automatic proof of a vulnerability.

---

## 3. Result Evaluation

Dirsearch can evaluate multiple response characteristics.

Common examples include:

- HTTP status code.
- Response size.
- Response content.
- Response headers.
- Redirect destination.
- Wildcard and soft-404 behavior.

Consider this illustrative result set:

| Path | Status | Size | Interpretation |
|---|---:|---:|---|
| `/admin` | 200 | 3200 B | Potential resource |
| `/dashboard` | 200 | 5400 B | Potential resource |
| `/random-one` | 200 | 1200 B | Possible fallback |
| `/random-two` | 200 | 1200 B | Possible fallback |
| `/private` | 403 | 800 B | Access restricted |
| `/missing` | 404 | 600 B | Not found response |

The scanner can use configured filters and calibration behavior to handle these responses.

However, interpretation still requires context.

For example:

- A 403 response may indicate that a resource exists but access is restricted.
- A 200 response may be a soft 404.
- A redirect may lead to a login page or another resource.
- A 404 response may be customized by the application.

---

## 4. Status-Based Result Selection

Status-code filters determine which responses should be included or excluded.

### Include Status Codes

Use:

```bash
-i
```

or:

```bash
--include-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --include-status 200,301,403
```

This selects the specified status codes for inclusion.

### Exclude Status Codes

Use:

```bash
-x
```

or:

```bash
--exclude-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-status 404,500
```

This excludes the specified status codes.

### Match Status

Dirsearch also supports:

```bash
--match-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-status 200-299
```

This provides a status-based matching rule.

### Important Distinction

Status filtering controls which responses are retained according to the selected criteria.

It does not prove that a retained response represents a real resource.

---

## 5. Response-Based Filtering

Status codes alone may not be sufficient.

Dirsearch supports additional response filters.

### Response Size

```bash
--exclude-sizes 1200B
```

This excludes responses matching the specified size.

### Minimum Response Size

```bash
--min-response-size 100B
```

This establishes a minimum response size.

### Maximum Response Size

```bash
--max-response-size 10KB
```

This establishes a maximum response size.

### Response Text

```bash
--exclude-text "Page Not Found"
```

This excludes responses containing the specified text.

### Regular Expressions

```bash
--exclude-regex "not found"
```

This excludes responses matching the configured regular expression.

### Redirect Destination

```bash
--exclude-redirect "https://example.com/login"
```

This filters responses according to their redirect destination.

### Response Header

```bash
--filter-header "x-cache: fallback"
```

This filters responses using a header match.

These options allow Dirsearch to distinguish between responses that share the same status code but differ in other characteristics.

---

## 6. Wildcard and Soft-404 Classification

Wildcard responses can make nonexistent paths appear valid.

Example:

```text
/admin       -> 200, 1800 B
/random-one  -> 200, 1800 B
/random-two  -> 200, 1800 B
/random-three -> 200, 1800 B
```

The repeated response characteristics may indicate that the server returns a generic fallback page.

### Soft 404

A soft 404 occurs when the server indicates that a resource does not exist without returning HTTP 404.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Body:

```html
<h1>Page Not Found</h1>
```

A scanner that considers only the status code may incorrectly treat this as a discovery.

### Calibration

Dirsearch performs automatic wildcard and soft-404 calibration.

Additional calibration samples can be requested with:

```bash
--auto-calibration
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

Calibration helps identify generic response behavior so that misleading results can be handled more accurately.

It is not a guarantee of perfect classification. Application behavior can be complex, and manual validation may still be necessary.

---

## 7. Recursive Discovery

Recursive scanning allows Dirsearch to explore additional paths beneath discovered directories.

Without recursion, a scan might test:

```text
/
├── admin
├── api
└── uploads
```

With recursion enabled, a discovered directory can lead to additional candidate paths.

Example:

```text
/
├── admin
│   ├── config
│   ├── users
│   └── backup
│
├── api
│   ├── v1
│   └── v2
│
└── uploads
    ├── images
    └── documents
```

The initial discovery of `/admin` may lead to further tests such as:

```text
/admin/config
/admin/users
/admin/backup
```

These additional paths are new candidates and generate new request operations.

### Enabling Recursion

Use:

```bash
-r
```

or:

```bash
--recursive
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --recursive
```

### Maximum Recursion Depth

Use:

```bash
--max-recursion-depth
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -r \
  --max-recursion-depth 2
```

This limits how deeply recursive discovery proceeds.

### Why Depth Matters

Without a depth limit, recursive discovery can produce a much larger candidate set.

For example:

```text
Level 0: /
Level 1: /admin
Level 2: /admin/config
Level 3: /admin/config/backup
```

A depth limit helps control the scope of the scan.

---

## 8. Recursion Status Rules

Not every discovered path should necessarily trigger additional recursive work.

Dirsearch provides:

```bash
--recursion-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -r \
  --recursion-status 200,301,403
```

This configures which status codes are considered for recursion.

The purpose is to control which responses can lead to additional recursive discovery.

### Important

A path being included in the scan output and a path being eligible for recursive processing are related but separate decisions.

A result may be interesting enough to report without necessarily being appropriate for further recursion.

---

## 9. Deep Recursive Scanning

Dirsearch also supports:

```bash
--deep-recursive
```

This enables deeper recursive discovery behavior.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --deep-recursive \
  --max-recursion-depth 3
```

Deep recursion can help explore nested application structures.

However, it can also increase:

- Total request count.
- Scan duration.
- Server load.
- Output volume.
- Duplicate candidate handling requirements.

Use depth limits and conservative request settings.

---

## 10. Forced Recursive Scanning

Dirsearch provides:

```bash
--force-recursive
```

This allows recursive scanning to be forced beyond the normal directory-detection conditions.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -r \
  --force-recursive
```

This can be useful in applications where directory behavior is not represented by conventional response patterns.

Because forced recursion can create additional work even when normal directory signals are absent, it should be used deliberately.

---

## 11. Subdirectory Inclusion and Exclusion

Recursive scanning can be scoped with subdirectory controls.

### Include Subdirectories

Use:

```bash
--subdirs
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -r \
  --subdirs admin,api
```

This specifies subdirectories for recursive scanning.

### Exclude Subdirectories

Use:

```bash
--exclude-subdirs
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -r \
  --exclude-subdirs uploads,static
```

This excludes specified subdirectories from recursive scanning.

These controls are useful when only selected parts of an application are within the authorized assessment scope.

---

## 12. Conceptual Queueing Model

A queue is a useful way to understand how candidate work can be organized during scanning.

The following diagram is conceptual. It does not represent a claim about Dirsearch's exact internal data structures.

```text
             Initial Wordlist
                    |
                    v
             Candidate Paths
                    |
                    v
              Request Work
                    |
                    v
              HTTP Responses
                    |
                    v
            Response Evaluation
                    |
             +------+------+
             |             |
             v             v
        Retain Result   Ignore/Filter
             |
             v
       Eligible Directory?
             |
        +----+----+
        |         |
       Yes        No
        |         |
        v         v
  New Candidates  Finish
        |
        v
   Further Requests
```

### Example

Initial wordlist:

```text
admin
api
uploads
```

Suppose `/admin` is identified as a directory eligible for recursion.

The recursive process may generate:

```text
/admin/config
/admin/users
/admin/backup
```

These paths become additional work.

The process continues according to the configured recursion rules and depth limits.

### Why Queueing Matters

Queueing helps explain how a scan can expand beyond its initial wordlist.

It also helps explain why recursive scans can generate substantially more requests than expected.

---

## 13. Result Reporting

After results are evaluated, Dirsearch can display and save them.

For example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -o results.txt
```

The output file contains scan results in the selected or default output format.

Dirsearch supports multiple output formats, including:

- `simple`
- `plain`
- `json`
- `xml`
- `md`
- `csv`
- `html`
- `sqlite`
- `mysql`
- `postgresql`

Format selection is covered in detail in Lesson 34.

### Reporting vs. Validation

A reported result should still be investigated.

For example:

```text
200  /admin
403  /private
301  /backup
```

These entries provide useful leads, but they do not independently establish:

- Whether the resource contains sensitive information.
- Whether authentication is required.
- Whether access restrictions are effective.
- Whether the redirect reaches a valid application page.
- Whether the response is a false positive.

Result reporting is one stage of discovery, not the end of security assessment.

---

## 14. Complete Example

Consider an authorized local lab:

```text
Target: http://127.0.0.1:8080

Wordlist:
    admin
    api
    uploads
    random-one
    random-two
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200,301,403 \
  --auto-calibration \
  --timeout 10 \
  --retries 1
```

Imagine the following responses:

| Candidate | Status | Interpretation |
|---|---:|---|
| `/admin` | 200 | Potential directory |
| `/api` | 200 | Potential endpoint |
| `/uploads` | 403 | Restricted resource |
| `/random-one` | 200 | Generic fallback |
| `/random-two` | 200 | Generic fallback |

A conceptual interpretation:

1. The initial candidates are tested.
2. Responses are collected and evaluated.
3. Calibration helps identify generic fallback behavior.
4. Results are retained according to the configured rules.
5. Eligible directories may lead to additional recursive candidates.
6. Recursion stops according to the configured depth and scope.
7. Results are reported.

The example is illustrative. Actual responses and recursive behavior depend on the target application.

---

## 15. Common Misunderstandings

### Misunderstanding 1 — Every Response Becomes a Discovery

Incorrect.

Responses can be filtered, excluded, or identified as generic fallback behavior.

### Misunderstanding 2 — Every Reported Result Is a Confirmed Vulnerability

Incorrect.

A result is a discovery lead that requires investigation.

### Misunderstanding 3 — Recursion Tests Only the Original Wordlist Once

Incorrect.

Recursive scanning can generate additional candidates beneath discovered directories.

### Misunderstanding 4 — Every Discovered Path Triggers Recursion

Incorrect.

Recursion depends on configuration and eligibility conditions.

### Misunderstanding 5 — A Higher Recursion Depth Is Always Better

Incorrect.

Greater depth can increase request count and scan duration without necessarily improving useful coverage.

### Misunderstanding 6 — Filtering and Queueing Are the Same Operation

Incorrect.

Filtering determines how responses are handled. Queueing organizes additional candidate work.

### Misunderstanding 7 — Calibration Guarantees No False Positives

Incorrect.

Calibration helps identify common wildcard and soft-404 patterns, but manual validation remains important.

---

## 16. Practical Exercises

Perform these exercises only against a local lab or systems you are explicitly authorized to test.

### Exercise 1 — Compare Filtered and Unfiltered Results

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Then run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-status 404
```

Compare the results.

Explain which responses are removed by the second command.

### Exercise 2 — Enable Basic Recursion

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r
```

Observe whether additional paths are tested beneath discovered directories.

### Exercise 3 — Limit Recursion Depth

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r \
  --max-recursion-depth 1
```

Compare the behavior with the previous exercise.

### Exercise 4 — Configure Recursion Status

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r \
  --recursion-status 200,301
```

Explain how recursion status rules affect additional discovery work.

### Exercise 5 — Exclude a Subdirectory

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r \
  --exclude-subdirs uploads
```

Explain why excluding a subdirectory can help keep a scan within its intended scope.

---

## 17. Knowledge Check

**Question 1**

What is the difference between an HTTP response and a discovery result?

**Question 2**

Which options include or exclude status codes?

**Question 3**

What is the purpose of wildcard and soft-404 calibration?

**Question 4**

Which option enables recursive scanning?

**Question 5**

Which option limits recursive depth?

**Question 6**

What does `--recursion-status` control?

**Question 7**

What is the purpose of `--deep-recursive`?

**Question 8**

What does `--force-recursive` change?

**Question 9**

Which option specifies subdirectories to exclude from recursive scanning?

**Question 10**

Why should a reported result be independently investigated?

### Answer Key

1. A response is data returned by the server; a discovery result is a response retained and reported by the scanner.
2. `-i` / `--include-status` and `-x` / `--exclude-status`.
3. It helps identify generic responses that may otherwise appear to be valid discoveries.
4. `-r` or `--recursive`.
5. `--max-recursion-depth`.
6. It controls which status codes are considered for recursion.
7. It enables deeper recursive discovery behavior.
8. It forces recursive scanning beyond normal directory-detection conditions.
9. `--exclude-subdirs`.
10. Because a reported result is a lead, not proof that a resource is accessible, sensitive, or vulnerable.

---

## 18. Key Takeaways

- A response is not automatically a valid discovery.
- Status codes, response sizes, headers, and content contribute to result evaluation.
- Filtering controls which responses are retained.
- Wildcard and soft-404 calibration helps reduce misleading results.
- Recursive scanning can generate additional candidates.
- Recursion depth and status rules help control scan expansion.
- Subdirectory inclusion and exclusion help define recursive scope.
- Queueing is a useful conceptual model for understanding additional candidate work.
- Reported results require independent validation.

---

## 19. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>