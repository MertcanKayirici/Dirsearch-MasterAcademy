# 13. Response Analysis

## Introduction

Finding a path is only the first step in directory discovery. The next challenge is determining whether the server's response represents a meaningful resource.

Dirsearch sends HTTP requests and analyzes the responses returned by the target. These responses contain several useful characteristics:

- HTTP status code.
- Response size.
- Response body.
- Response headers.
- Redirect destination.
- Response behavior.

A scan may report many results, but not all of them represent real directories or files.

For example:

```text
/admin          -> 200 OK
/dashboard      -> 200 OK
/random-path    -> 200 OK
/does-not-exist -> 200 OK
```

If all four paths return the same homepage, the results may be caused by a fallback route.

This lesson focuses on analyzing HTTP responses, recognizing misleading results, and using Dirsearch filters to improve discovery accuracy.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain why response analysis is necessary.
- Analyze HTTP status codes alongside other response characteristics.
- Understand response size and content similarities.
- Identify common false-positive patterns.
- Recognize wildcard responses and soft 404 behavior.
- Use Dirsearch response filtering options.
- Understand automatic calibration.
- Compare suspicious responses with known nonexistent paths.
- Build a systematic response-analysis workflow.

---

## 1. Understanding HTTP Response Analysis

An HTTP response contains more information than its status code.

Consider this example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
Server: nginx

<html>
    <body>
        <h1>Admin Panel</h1>
    </body>
</html>
```

This response contains several characteristics that can help identify the resource.

| Characteristic | Example | What it tells us |
|---|---|---|
| Status code | `200` | The request was successfully handled |
| Content-Type | `text/html` | The response contains HTML content |
| Content-Length | `1250` | The declared response body length |
| Server | `nginx` | A server identification header |
| Response body | `Admin Panel` | The actual returned content |

A useful discovery result should be evaluated using multiple characteristics rather than relying on one value.

### 1.1 The Response Analysis Process

```text
             Dirsearch sends request
                       |
                       v
              Server returns response
                       |
                       v
              Inspect status code
                       |
                       v
              Inspect response size
                       |
                       v
              Inspect response body
                       |
                       v
              Inspect headers/redirect
                       |
                       v
             Compare with baseline
                       |
                       v
             Classify the result
```

The objective is to distinguish meaningful application behavior from generic responses.

---

## 2. Response Size Analysis

Response size is one of the simplest ways to identify similar responses.

Suppose Dirsearch produces:

```text
[22:10:01] 200 -  1.2KB - /admin
[22:10:02] 200 -  1.2KB - /dashboard
[22:10:03] 200 -  1.2KB - /random
[22:10:04] 200 -  1.2KB - /unknown
```

All four responses have the same displayed size.

This may indicate that the application returns the same page for every requested path.

However, equal response sizes do not prove that the content is identical.

Two different pages can have the same size, and two versions of the same page can have slightly different sizes because of dynamic content.

### 2.1 Comparing Response Sizes

Consider the following results:

| Path | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 4.8 KB |
| `/login` | 200 | 2.1 KB |
| `/dashboard` | 200 | 5.2 KB |
| `/random-path` | 200 | 4.8 KB |

The `/admin` and `/random-path` responses have the same size.

This is worth investigating because they may share the same fallback response.

### 2.2 Excluding Response Sizes

Dirsearch provides `--exclude-sizes` to exclude responses with specified sizes.

Example:

```bash
python3 dirsearch.py -u https://lab.example --exclude-sizes 1200
```

You can also use readable units:

```bash
python3 dirsearch.py -u https://lab.example --exclude-sizes 1.2KB,4KB
```

Supported size formats include:

| Format | Meaning |
|---|---|
| `1200` | 1200 bytes |
| `1200B` | 1200 bytes |
| `4KB` | 4 kilobytes |
| `2MB` | 2 megabytes |

### 2.3 Minimum Response Size

Use `--min-response-size` to set a minimum response length.

Example:

```bash
python3 dirsearch.py -u https://lab.example --min-response-size 100B
```

Responses smaller than the configured minimum are excluded.

### 2.4 Maximum Response Size

Use `--max-response-size` to set a maximum response length.

Example:

```bash
python3 dirsearch.py -u https://lab.example --max-response-size 10KB
```

Responses larger than the configured maximum are excluded.

### 2.5 Combining Size Filters

Example:

```bash
python3 dirsearch.py -u https://lab.example \
  --min-response-size 100B \
  --max-response-size 10KB \
  --exclude-sizes 1.2KB
```

These filters can reduce irrelevant output.

**Important:** Do not exclude a response size simply because it appears frequently. A legitimate application may serve several resources with identical sizes.

---

## 3. Response Content Analysis

Response content can provide stronger evidence than response size alone.

Consider two responses.

**Response A:**

```html
<html>
    <body>
        <h1>Admin Dashboard</h1>
        <p>Welcome to the administration panel.</p>
    </body>
</html>
```

**Response B:**

```html
<html>
    <body>
        <h1>Page Not Found</h1>
        <p>The requested resource does not exist.</p>
    </body>
</html>
```

Both responses could return `200 OK`, but their contents are different.

This is why response-body analysis matters.

### 3.1 Recognizing Generic Error Content

Applications may return generic error pages for nonexistent paths.

Common text examples include:

```text
Page Not Found
Resource does not exist
Invalid URL
The requested page could not be found
```

If many candidate paths return the same error content, those results may be false positives.

### 3.2 Excluding Response Text

Dirsearch provides `--exclude-text` to exclude responses containing specified text.

Example:

```bash
python3 dirsearch.py -u https://lab.example --exclude-text "Page Not Found"
```

You can use multiple instances:

```bash
python3 dirsearch.py -u https://lab.example \
  --exclude-text "Page Not Found" \
  --exclude-text "Invalid URL"
```

This is useful when the application returns recognizable text for missing resources.

### 3.3 Excluding Response Patterns

Sometimes the response contains variable text.

For example:

```text
Error: resource /admin was not found
Error: resource /dashboard was not found
Error: resource /random was not found
```

The requested path changes, but the overall response structure remains similar.

Dirsearch provides `--exclude-regex` for excluding responses that match a regular expression.

Example:

```bash
python3 dirsearch.py -u https://lab.example --exclude-regex "^Error:"
```

Regular expressions can match patterns rather than only fixed phrases.

Use them carefully. An overly broad expression may exclude legitimate results.

---

## 4. Redirect Analysis

Redirects are another important part of response analysis.

A redirect response can reveal where the application sends a request.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

The server is redirecting the request to `/login`.

This may indicate that the requested resource requires authentication.

However, a web application may also redirect every unknown path to the same homepage or login page.

### 4.1 Comparing Redirect Destinations

Consider:

| Requested path | Status | Redirect destination |
|---|---:|---|
| `/admin` | 302 | `/login` |
| `/dashboard` | 302 | `/login` |
| `/random` | 302 | `/login` |

The identical destination suggests that the application may use a common redirect rule.

### 4.2 Excluding Redirect Destinations

Dirsearch provides `--exclude-redirect` to exclude responses when their redirect URL matches a specified text or regular expression.

Example:

```bash
python3 dirsearch.py -u https://lab.example --exclude-redirect "/login"
```

Another example:

```bash
python3 dirsearch.py -u https://lab.example --exclude-redirect "/index.html"
```

This can be useful when the application redirects many nonexistent paths to a generic destination.

Do not automatically exclude every redirect. A redirect may reveal a real protected resource or an important application route.

---

## 5. Comparing Responses with a Known Error Page

One of the most useful response-analysis techniques is comparing candidate responses with the response from a known nonexistent path.

Suppose this path is known to be nonexistent:

```text
https://lab.example/this-path-should-not-exist
```

The application returns a generic error page.

You can compare other candidate responses with this known baseline.

Dirsearch provides `--exclude-response` for excluding responses similar to the response returned by a specified path.

Example:

```bash
python3 dirsearch.py -u https://lab.example \
  --exclude-response /this-path-should-not-exist
```

### 5.1 Why Is This Useful?

Consider these responses:

| Path | Status | Behavior |
|---|---:|---|
| `/admin` | 200 | Generic error page |
| `/dashboard` | 200 | Generic error page |
| `/backup` | 200 | Generic error page |
| `/login` | 200 | Actual login page |

A status-code-only analysis would treat all four as successful responses.

Comparing them with the known nonexistent-path response can help identify the first three as generic fallback results.

### 5.2 Choosing a Baseline

A good baseline should be:

- A path that is known to be nonexistent.
- Requested using the same target and relevant request settings.
- Representative of the application's normal missing-resource behavior.

If the application produces dynamic error pages, comparisons may be less reliable.

Use additional evidence before classifying a response.

---

## 6. Wildcard Responses and Soft 404

Some applications do not return conventional `404 Not Found` responses for nonexistent paths.

Instead, they return a successful response or redirect.

This behavior can make automated discovery difficult.

### 6.1 Wildcard Responses

A wildcard response occurs when an application responds similarly to many different paths, including paths that do not exist.

Example:

```text
/admin          -> 200 OK
/dashboard      -> 200 OK
/random         -> 200 OK
/anything       -> 200 OK
```

If these paths all return the same generic page, the application may be using a catch-all route.

### 6.2 Soft 404

A soft 404 occurs when a nonexistent resource produces a response that does not use the expected `404` status code.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Response body:

```html
<h1>404 - Page Not Found</h1>
```

The HTTP status says `200`, but the content indicates that the resource does not exist.

This is a classic reason why status-code filtering alone is insufficient.

### 6.3 Automatic Calibration

Dirsearch performs automatic wildcard and soft-404 calibration.

It normally uses this behavior without requiring manual configuration.

If a target is particularly noisy, you can force additional calibration samples from the beginning with:

```bash
python3 dirsearch.py -u https://lab.example --auto-calibration
```

Automatic calibration helps Dirsearch recognize generic response patterns.

It does not guarantee perfect classification. Applications with dynamic content, inconsistent error handling, or unusual routing may still require manual investigation.

---

## 7. Advanced Response Filtering

Dirsearch also provides optional filtering and matching controls inspired by tools such as ffuf and wfuzz.

These controls allow more detailed response analysis.

### 7.1 Matching Status Codes

Use `--match-status` to select responses based on status codes.

Example:

```bash
python3 dirsearch.py -u https://lab.example --match-status 200-299
```

### 7.2 Filtering Response Content with a Regular Expression

Use `--filter-regex` to filter responses matching a regular expression.

Example:

```bash
python3 dirsearch.py -u https://lab.example --filter-regex "Page Not Found"
```

This is different from `--exclude-regex`, which excludes responses based on a regular-expression match.

### 7.3 Filtering by Response Header

Use `--filter-header` to filter responses containing matching header text.

Example:

```bash
python3 dirsearch.py -u https://lab.example --filter-header "x-cache: fallback"
```

Header matching is case-insensitive.

### 7.4 Matching Header Patterns

Use `--match-header-regex` to match response headers using a regular expression.

Example:

```bash
python3 dirsearch.py -u https://lab.example \
  --match-header-regex "etag: W/.+"
```

This can be useful when investigating application behavior associated with particular headers.

### 7.5 Comparing Filtering Options

| Option | Purpose |
|---|---|
| `--exclude-sizes` | Excludes responses with specified sizes |
| `--min-response-size` | Excludes responses below a minimum size |
| `--max-response-size` | Excludes responses above a maximum size |
| `--exclude-text` | Excludes responses containing specified text |
| `--exclude-regex` | Excludes responses matching a regular expression |
| `--exclude-redirect` | Excludes responses based on redirect destination |
| `--exclude-response` | Excludes responses similar to a reference response |
| `--match-status` | Selects responses by status code |
| `--filter-regex` | Filters responses matching a regular expression |
| `--filter-header` | Filters responses by matching header text |
| `--match-header-regex` | Matches response headers using a regular expression |

These options are not interchangeable. Choose the one that matches the behavior you are investigating.

---

## 8. Building a Response Analysis Workflow

A systematic workflow helps avoid both false positives and false negatives.

### Step 1: Run a Baseline Scan

Start with a normal scan against an authorized target:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Record the initial results.

### Step 2: Identify Repeated Patterns

Look for:

- Identical status codes.
- Repeated response sizes.
- Similar response content.
- Identical redirect destinations.
- Repeated response headers.

### Step 3: Request a Known Nonexistent Path

Choose a random path that should not exist:

```text
http://127.0.0.1:8000/this-path-should-not-exist
```

Observe its status code, size, headers, and body.

This becomes your baseline for comparison.

### Step 4: Compare Suspicious Results

Compare the suspicious results with the baseline.

For example:

| Characteristic | Baseline | Candidate |
|---|---|---|
| Status | 200 | 200 |
| Size | 1.2 KB | 1.2 KB |
| Content | Generic error | Generic error |
| Redirect | None | None |

The candidate may be a false positive.

### Step 5: Apply Appropriate Filters

If the baseline has a stable response size:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --exclude-sizes 1.2KB
```

If it contains a recognizable message:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --exclude-text "Page Not Found"
```

If the response is similar to a known nonexistent-path response:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --exclude-response /this-path-should-not-exist
```

### Step 6: Review Filtered Results

Filtering is not proof that the remaining results are valid.

Inspect the remaining responses and investigate unusual behavior.

---

## 9. Practical Exercise

**Lab objective:** Identify generic responses and practice filtering them with Dirsearch.

Use a local training application or another explicitly authorized target.

### Exercise 1: Run a Baseline Scan

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Record:

- Status codes.
- Response sizes.
- Interesting paths.
- Repeated response patterns.

### Exercise 2: Identify a Nonexistent Path

Request:

```text
http://127.0.0.1:8000/this-path-should-not-exist
```

Record its response characteristics.

### Exercise 3: Compare Response Sizes

Look for candidate paths with the same response size as the nonexistent path.

Do not immediately classify them as false positives. Compare their content as well.

### Exercise 4: Test Text Filtering

If the generic error page contains `Page Not Found`, run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --exclude-text "Page Not Found"
```

Compare the output.

### Exercise 5: Test Reference Response Filtering

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --exclude-response /this-path-should-not-exist
```

Observe which similar responses are removed.

### Exercise 6: Test Automatic Calibration

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 \
  --auto-calibration
```

Compare the results with your original scan.

### Exercise 7: Write an Analysis

Create a small table:

| Candidate | Status | Size | Content similarity | Classification |
|---|---:|---:|---|---|
| `/admin` | | | | |
| `/login` | | | | |
| `/random` | | | | |
| `/dashboard` | | | | |

For each candidate, explain why you consider it interesting, generic, or inconclusive.

---

## 10. Knowledge Check

**1. Why is response analysis necessary?**

A. HTTP status codes are never useful  
B. Not every reported response represents a real resource  
C. It disables wordlist processing  
D. It replaces HTTP requests  

**2. Which characteristic represents the amount of response content?**

A. HTTP method  
B. Response size  
C. Host header  
D. URL scheme  

**3. Which option excludes responses based on their size?**

A. `--exclude-text`  
B. `--exclude-sizes`  
C. `--exclude-redirect`  
D. `--auto-calibration`  

**4. What is a soft 404?**

A. A server that always returns 500  
B. A nonexistent resource that returns a response such as 200 instead of 404  
C. A permanent redirect  
D. A successful file upload  

**5. Which option excludes responses similar to a reference response?**

A. `--exclude-response`  
B. `--exclude-status`  
C. `--wordlist-status`  
D. `--match-status`  

**6. Which option forces additional wildcard calibration samples from the beginning?**

A. `--recursive`  
B. `--auto-calibration`  
C. `--random-agent`  
D. `--force-extensions`  

**7. What does `--exclude-text` do?**

A. Excludes responses containing specified text  
B. Changes the HTTP request method  
C. Adds text to wordlist entries  
D. Changes the response status code  

**8. Why should identical response sizes be investigated rather than automatically discarded?**

A. Equal sizes always indicate identical content  
B. Different pages can have the same response size  
C. Response sizes are unrelated to HTTP  
D. Dirsearch cannot measure response sizes  

**9. Which option filters responses using matching header text?**

A. `--filter-header`  
B. `--headers-file`  
C. `--exclude-sizes`  
D. `--data-file`  

**10. What is the most reliable way to investigate a suspicious result?**

A. Trust its status code alone  
B. Assume every 200 response is valid  
C. Compare status, size, content, headers, and baseline behavior  
D. Ignore all redirects  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. B  
4. B  
5. A  
6. B  
7. A  
8. B  
9. A  
10. C  

</details>

---

## 11. Key Takeaways

- HTTP response analysis involves more than status codes.
- Response size can reveal repeated or generic server behavior.
- Response content helps distinguish real pages from fallback pages.
- Redirect destinations can reveal authentication and routing behavior.
- A known nonexistent path can serve as a useful comparison baseline.
- Soft 404 responses can make nonexistent paths appear successful.
- Dirsearch performs automatic wildcard and soft-404 calibration.
- `--auto-calibration` forces additional calibration samples from the beginning.
- Response filters can reduce irrelevant results, but they can also hide legitimate resources if configured incorrectly.
- Always investigate suspicious results using multiple response characteristics.

## 12. References

- [Dirsearch Official Usage Guide — Filters](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

## Next Lesson

**Lesson 14 — Recursive Discovery**

In the next lesson, we will explore recursive directory discovery, how Dirsearch follows discovered paths, and how recursion depth and status-code rules affect the scanning process.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>