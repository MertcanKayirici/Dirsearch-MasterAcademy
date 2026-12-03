# 48. Result Validation and Deduplication

## 1. Overview

A Dirsearch scan can produce many results, but not every result represents a genuinely accessible resource.

Web applications may return:

- Custom error pages with HTTP 200 responses.
- Redirects for nonexistent paths.
- Identical response bodies for different URLs.
- Access-denied pages.
- Generic application fallback pages.
- Repeated findings caused by overlapping wordlists or scan configurations.

This creates two important tasks:

1. **Result validation:** Determine whether a finding represents a real resource or an expected application response.
2. **Deduplication:** Identify and consolidate repeated findings without accidentally removing distinct resources.

Dirsearch provides filtering and wildcard/soft-404 calibration features. However, validation remains an important part of the analyst's workflow.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain false positives in web path discovery.
- Understand why HTTP status codes alone are insufficient.
- Compare response size, content, and redirects.
- Use Dirsearch's response filters.
- Validate interesting paths manually.
- Identify duplicate results.
- Build a basic Python deduplication workflow.
- Preserve meaningful differences between findings.

---

## 2. Understanding False Positives

A false positive occurs when a tool reports something as a discovery even though the observed response does not represent the expected resource.

Consider this example:

```text
[200] /admin
[200] /dashboard
[200] /backup
[200] /random-invalid-path
```

At first glance, all four paths appear accessible.

However, the application may return the same homepage for every request.

This behavior is sometimes caused by:

- Single-page application routing.
- Custom error handling.
- URL rewriting.
- Reverse proxy configuration.
- Web application firewall behavior.
- Generic fallback responses.

The status code alone does not establish that a resource exists.

### 2.1 Example: Generic HTTP 200 Responses

Imagine requesting two paths:

```http
GET /admin HTTP/1.1
Host: localhost
```

```http
GET /this-path-does-not-exist HTTP/1.1
Host: localhost
```

The application responds to both requests:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Both responses contain the same generic page.

This is a strong indication that the application may be handling unknown paths through a fallback route.

It does not prove that `/admin` is nonexistent, but it means the finding needs further investigation.

---

## 3. HTTP Status Codes Are Not Enough

HTTP status codes provide useful information, but they do not independently prove resource existence.

| Status | General meaning | Validation consideration |
|---|---|---|
| 200 | OK | Check whether the content is a real resource or fallback page. |
| 301 | Moved Permanently | Inspect the redirect destination. |
| 302 | Found | Determine whether the redirect is expected. |
| 401 | Unauthorized | May indicate an authentication requirement. |
| 403 | Forbidden | May indicate access restrictions, but does not prove the exact resource exists. |
| 404 | Not Found | Usually indicates the resource was not found. |
| 429 | Too Many Requests | Indicates rate limiting; results may be incomplete. |
| 500 | Internal Server Error | Investigate application behavior before drawing conclusions. |

### Important distinction

A `403 Forbidden` response can be interesting, but it is not definitive evidence that a protected file or directory exists.

Similarly, a `200 OK` response may contain an error page.

Always evaluate the response in context.

---

## 4. Response Comparison Techniques

A reliable validation process compares several response characteristics.

### 4.1 Response Size

Response size is one of the simplest signals.

Example:

| Requested path | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 4.2 KB |
| `/dashboard` | 200 | 4.2 KB |
| `/backup` | 200 | 4.2 KB |
| `/random-path` | 200 | 4.2 KB |

Identical sizes may suggest that the application returns a generic response.

However, equal size does not necessarily mean equal content.

Two different pages can have the same length.

### 4.2 Response Body

Compare the actual response bodies.

For example:

```html
<h1>Welcome</h1>
<p>Application homepage</p>
```

If the same content appears for multiple nonexistent paths, those responses may be fallback pages.

Useful comparison signals include:

- Page title.
- Main headings.
- Error messages.
- HTML structure.
- Important text fragments.
- Content hashes.

Do not rely on one signal alone.

### 4.3 Redirect Destination

A redirect may reveal application behavior.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

If multiple paths redirect to `/login`, the application may require authentication before displaying protected content.

This is different from a resource that directly returns its content.

### 4.4 Response Headers

Headers can provide additional context.

Examples:

```http
Content-Type: text/html
Server: nginx
Location: /login
Content-Length: 1200
```

Useful properties include:

- `Content-Type`
- `Content-Length`
- `Location`
- `Server`
- Application-specific headers

Headers are supporting evidence, not proof of resource existence.

---

## 5. Dirsearch Filtering Features

Dirsearch includes several filters that help reduce irrelevant results.

These filters can improve output quality, but filtering is not the same as validation.

### 5.1 Include Status Codes

Use:

```bash
-i 200,301,403
```

Or:

```bash
--include-status 200,301,403
```

This selects the status codes to include.

### 5.2 Exclude Status Codes

Use:

```bash
-x 404,500
```

Or:

```bash
--exclude-status 404,500
```

This excludes responses with the specified status codes.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    -x 404
```

Do not automatically exclude every unusual status code. A response that looks unexpected may still be relevant.

### 5.3 Exclude Response Sizes

Use:

```bash
--exclude-sizes 1200B,4KB
```

This excludes responses matching the specified sizes.

You can also set minimum and maximum response sizes:

```bash
--min-response-size 100B \
--max-response-size 50KB
```

These options are useful when a target returns a consistent generic response.

However, different resources can legitimately have identical sizes.

### 5.4 Exclude Response Text

Use:

```bash
--exclude-text "Page not found"
```

This excludes responses containing the specified text.

It can help remove a repeated application error message.

### 5.5 Exclude Response Patterns

Use:

```bash
--exclude-regex "^Error$"
```

This excludes responses matching the supplied regular expression.

Choose patterns carefully. A broad expression can accidentally remove valid findings.

### 5.6 Exclude Redirects

Use:

```bash
--exclude-redirect "https://example.com/login"
```

This helps exclude responses that redirect to an unwanted destination.

### 5.7 Exclude a Reference Response

Dirsearch also supports:

```bash
--exclude-response /error.html
```

This can be used to exclude responses matching a supplied reference response.

It is useful when a target consistently returns a known error page.

### 5.8 Automatic Calibration

Dirsearch automatically performs wildcard and soft-404 calibration.

For especially noisy targets, you can request additional calibration samples from the beginning:

```bash
--auto-calibration
```

Automatic calibration helps identify generic response behavior.

It does not guarantee that every false positive will be removed.

---

## 6. Building a Validation Strategy

A reliable validation workflow should use several independent signals.

Consider this example:

```text
[200] /admin
[200] /dashboard
[200] /random-invalid-path
[403] /private
[302] /account
```

A reasonable investigation process is:

### Step 1 — Identify Suspicious Patterns

Look for:

- Many paths with identical response sizes.
- Repeated status codes.
- Identical redirect destinations.
- Repeated error messages.
- Unexpectedly large numbers of HTTP 200 results.

### Step 2 — Establish a Baseline

Request a path that should not exist:

```text
/random-invalid-path-12345
```

Record:

- Status code.
- Response size.
- Redirect destination.
- Content type.
- Response body.

This provides a reference for comparison.

### Step 3 — Compare Interesting Results

Compare each interesting finding against the baseline.

For example:

| Path | Status | Size | Redirect | Initial assessment |
|---|---:|---:|---|---|
| `/admin` | 200 | 4.2 KB | None | Needs comparison |
| `/dashboard` | 200 | 4.2 KB | None | Needs comparison |
| `/private` | 403 | 0.8 KB | None | Investigate |
| `/account` | 302 | 0.5 KB | `/login` | Authentication redirect |
| Random path | 200 | 4.2 KB | None | Baseline |

The matching response size of `/admin`, `/dashboard`, and the random path suggests that they may share a generic response.

### Step 4 — Inspect the Actual Content

Use an HTTP client or an intercepting proxy to inspect the response.

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Compare it with:

```bash
curl -i http://127.0.0.1:8000/random-invalid-path-12345
```

Use the same request conditions when comparing responses.

Differences in authentication, cookies, headers, or HTTP methods can affect the result.

### Step 5 — Assign a Validation State

A useful classification system is:

| State | Meaning |
|---|---|
| Confirmed | Evidence supports that the resource exists. |
| Likely | Several signals suggest a valid resource, but more verification is needed. |
| Uncertain | Available evidence is insufficient. |
| False positive | The result matches known generic or fallback behavior. |
| Inaccessible | The response indicates that access is restricted or unavailable. |

Do not label a result as confirmed simply because Dirsearch reported it.

---

## 7. Understanding Deduplication

Deduplication means identifying repeated records and consolidating them.

A scan may contain duplicates for several reasons:

- Overlapping wordlists.
- Multiple extension combinations.
- Repeated targets.
- Repeated scan executions.
- Different input sources containing the same path.
- Multiple reports merged into one dataset.

Example:

```text
200 /admin
200 /login
200 /admin
403 /private
200 /login
```

After exact deduplication:

```text
200 /admin
200 /login
403 /private
```

However, deduplication must preserve meaningful differences.

### 7.1 Exact Duplicate

Two records have the same target, path, method, and relevant response attributes.

These can often be consolidated.

### 7.2 Similar but Distinct Results

Consider:

```text
200 GET /admin
403 GET /admin
```

These records have the same path but different status codes.

They should not automatically be treated as identical.

The difference may indicate:

- Different authentication states.
- Different sessions.
- Different scan times.
- Different request headers.
- Different application behavior.

### 7.3 Choosing a Deduplication Key

A deduplication key defines what makes two records equivalent.

A simple key might contain:

```text
target + HTTP method + path
```

A more detailed key might contain:

```text
target + HTTP method + path + status + response size
```

The correct choice depends on the analysis objective.

If you want one record per discovered path, the first key may be appropriate.

If you want to preserve response differences, use a more detailed key.

Never remove records merely because their URLs look similar.

---

## 8. Deduplication with Python

Python's built-in data structures make simple deduplication straightforward.

### 8.1 Exact String Deduplication

```python
paths = [
    "/admin",
    "/login",
    "/admin",
    "/dashboard",
    "/login"
]

unique_paths = list(dict.fromkeys(paths))

for path in unique_paths:
    print(path)
```

Using `dict.fromkeys()` preserves the original order while removing repeated values.

### 8.2 Deduplicating Structured Records

Consider a normalized dataset:

```python
results = [
    {
        "target": "http://127.0.0.1:8000",
        "method": "GET",
        "path": "/admin",
        "status": 200
    },
    {
        "target": "http://127.0.0.1:8000",
        "method": "GET",
        "path": "/login",
        "status": 200
    },
    {
        "target": "http://127.0.0.1:8000",
        "method": "GET",
        "path": "/admin",
        "status": 200
    }
]
```

We can remove exact duplicates using a tuple key:

```python
unique_results = []
seen = set()

for result in results:
    key = (
        result["target"],
        result["method"],
        result["path"],
        result["status"]
    )

    if key not in seen:
        seen.add(key)
        unique_results.append(result)

print(unique_results)
```

This preserves records with different status codes.

### 8.3 Creating a Reusable Function

```python
def deduplicate_results(results):
    unique_results = []
    seen = set()

    for result in results:
        key = (
            result["target"],
            result["method"],
            result["path"],
            result["status"]
        )

        if key not in seen:
            seen.add(key)
            unique_results.append(result)

    return unique_results
```

This function expects normalized dictionaries containing the specified fields.

It is not a drop-in parser for every Dirsearch JSON report.

First inspect the actual report and map its fields into your chosen internal structure.

---

## 9. Comparing Response Bodies with Hashes

Sometimes response sizes are identical, but the actual content differs.

A cryptographic hash can help compare response bodies.

Python provides SHA-256 through `hashlib`.

```python
import hashlib

body_a = b"<html><body>Welcome</body></html>"
body_b = b"<html><body>Welcome</body></html>"
body_c = b"<html><body>Admin</body></html>"


def calculate_hash(body):
    return hashlib.sha256(body).hexdigest()


print(calculate_hash(body_a))
print(calculate_hash(body_b))
print(calculate_hash(body_c))
```

The first two bodies produce the same hash because their bytes are identical.

The third body produces a different hash.

### 9.1 When Is Hash-Based Comparison Useful?

It can help identify:

- Identical generic error pages.
- Repeated application fallback responses.
- Duplicate captured response bodies.
- Identical content returned through different paths.

### 9.2 Important Limitations

Different hashes do not necessarily mean that the pages are meaningfully different.

For example, pages may contain:

- Timestamps.
- Random request identifiers.
- CSRF tokens.
- Session-specific values.
- Dynamic navigation elements.

These values can change the hash even when the underlying page is functionally identical.

Hash comparison is therefore a useful signal, not a complete semantic comparison.

---

## 10. Combining Validation and Deduplication

Validation and deduplication solve different problems.

| Process | Main question |
|---|---|
| Validation | Does this result represent a meaningful resource? |
| Deduplication | Have we already recorded this result? |

A good pipeline performs both operations while preserving the original evidence.

Recommended workflow:

```text
Dirsearch Scan
      |
      v
Export Results
      |
      v
Parse Report
      |
      v
Normalize Records
      |
      v
Compare Responses
      |
      v
Validate Findings
      |
      v
Deduplicate Records
      |
      v
Generate Final Report
```

Do not discard the original scan report.

Keep the original evidence so that you can review decisions later.

A final report should ideally preserve:

- Original target.
- Original path.
- HTTP method.
- Status code.
- Response size.
- Redirect information.
- Scan timestamp, if available.
- Validation state.
- Deduplication decision or reference.

Only include fields that are actually available or that your own processing pipeline records.

---

## 11. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Identify Generic Responses

**Objective:** Recognize a possible fallback response.

Use an authorized local web application.

Request:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then request a path that should not exist:

```bash
curl -i http://127.0.0.1:8000/random-invalid-path-12345
```

Tasks:

1. Compare status codes.
2. Compare response sizes.
3. Compare response headers.
4. Compare response bodies.
5. Decide whether `/admin` needs further investigation.

### Lab 02 — Apply Dirsearch Filters

Run:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --auto-calibration \
    -x 404 \
    -O json \
    -o filtered-report.json
```

Tasks:

1. Examine the output.
2. Identify which status codes were excluded.
3. Compare the filtered report with an unfiltered report.
4. Determine whether filtering removed any potentially useful findings.

### Lab 03 — Remove Duplicate Records

Use this dataset:

```python
results = [
    {
        "path": "/admin",
        "status": 200
    },
    {
        "path": "/login",
        "status": 200
    },
    {
        "path": "/admin",
        "status": 200
    },
    {
        "path": "/admin",
        "status": 403
    },
    {
        "path": "/login",
        "status": 200
    }
]
```

Tasks:

1. Remove exact duplicates.
2. Preserve records with different status codes.
3. Count the original records.
4. Count the unique records.
5. Explain your deduplication key.

### Lab 04 — Compare Response Hashes

Create three sample response bodies.

Tasks:

1. Calculate their SHA-256 hashes.
2. Compare identical bodies.
3. Compare bodies with different content.
4. Explain why dynamic content can produce different hashes.

---

## 12. Knowledge Check

**Question 1:** Why is an HTTP 200 response not sufficient proof that a resource exists?

A. HTTP 200 always indicates an error.  
B. Applications may return generic fallback pages for nonexistent paths.  
C. HTTP 200 is only used for images.  
D. Dirsearch ignores HTTP status codes.

**Question 2:** What is a soft-404 response?

A. A response that always returns HTTP 500.  
B. A nonexistent resource that appears to return a normal response, often HTTP 200.  
C. A response with an empty body.  
D. A request that times out.

**Question 3:** Which Dirsearch option requests additional wildcard and soft-404 calibration samples?

A. `--auto-calibration`  
B. `--random-agent`  
C. `--save-response`  
D. `--max-rate`

**Question 4:** Why should two records with the same path but different status codes not automatically be deduplicated?

A. Different status codes may represent different application behavior.  
B. Python cannot compare status codes.  
C. URLs cannot be duplicated.  
D. Status codes are not part of HTTP.

**Question 5:** What is a limitation of hash-based response comparison?

A. Hashes cannot compare binary data.  
B. Identical bodies always produce different hashes.  
C. Dynamic content can produce different hashes for otherwise similar pages.  
D. Hashing requires an internet connection.

---

## 13. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Generic fallback responses can return HTTP 200. |
| 2 | B | A soft-404 can look like a successful response. |
| 3 | A | This option forces extra calibration samples. |
| 4 | A | Different status codes can represent meaningful differences. |
| 5 | C | Dynamic values can change the response hash. |

---

## 14. Key Takeaways

- A Dirsearch finding is not automatically a confirmed resource.
- HTTP status codes must be interpreted alongside response content and behavior.
- Generic fallback pages can create false positives.
- Response size, body content, headers, and redirects are useful validation signals.
- Dirsearch supports status, size, text, regex, redirect, and reference-response filters.
- Automatic wildcard and soft-404 calibration helps reduce noisy results.
- Deduplication requires a clearly defined equivalence key.
- Records with meaningful differences must be preserved.
- Hashes can identify identical response bodies but cannot establish semantic equivalence.
- Keep original scan evidence for later review.

---

## 15. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Python — Set Types](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)
- [Python — hashlib](https://docs.python.org/3/library/hashlib.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>