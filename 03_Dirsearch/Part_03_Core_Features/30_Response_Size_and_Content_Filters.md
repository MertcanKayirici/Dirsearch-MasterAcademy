

# 30. Response Size and Content Filters

## Overview

HTTP status codes are not always sufficient to identify interesting resources.

Consider these responses:

```text
/admin/       200
/random/      200
/backup/      200
```

All three paths return HTTP `200`, but they may contain completely different content.

Some applications also return identical error pages for nonexistent paths. This can make directory discovery noisy and difficult to analyze.

Dirsearch provides response filters that help identify and remove unwanted results.

This lesson covers:

- Response size filtering.
- Minimum and maximum response sizes.
- Text-based filtering.
- Regular expression filtering.
- Redirect filtering.
- Reference response comparison.
- Automatic wildcard and soft-404 calibration.
- Combining multiple filters.

> **Lab safety:** Perform the exercises only against your local lab or systems you are explicitly authorized to assess.

## 1. Understanding HTTP Response Size

An HTTP response contains several components:

```text
HTTP Response
├── Status Code
├── Response Headers
└── Response Body
```

The response body contains the content returned by the application.

For example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024

<html>
    <body>
        <h1>Welcome</h1>
    </body>
</html>
```

The response size represents the amount of response content measured by Dirsearch.

Size can be useful when identifying repeated responses.

Consider this example:

| Path | Status | Size |
|---|---:|---:|
| `/admin/` | 200 | 4 KB |
| `/login/` | 200 | 8 KB |
| `/random/` | 200 | 4 KB |
| `/dashboard/` | 200 | 12 KB |

If nonexistent paths consistently return approximately 4 KB, that size may indicate a generic error page.

Filtering repeated response sizes can help reduce noise.

**Important:** Equal response sizes do not prove that two responses contain identical content. Always validate suspicious results.

## 2. Excluding Specific Response Sizes

Dirsearch provides:

```bash
--exclude-sizes
```

This option excludes responses matching specified sizes.

**Syntax:**

```bash
--exclude-sizes SIZE_1,SIZE_2
```

### Example: Exclude a response of 4 KB

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-sizes 4KB
```

Responses matching the specified size are excluded from the results.

### Example: Exclude multiple sizes

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-sizes 0B,4KB,8KB
```

This excludes responses matching:

- 0 bytes.
- 4 KB.
- 8 KB.

### Supported size formats

Dirsearch accepts raw byte values and readable size units.

| Format | Meaning |
|---|---|
| `1024` | 1024 bytes |
| `1024B` | 1024 bytes |
| `4KB` | 4 kilobytes |
| `1MB` | 1 megabyte |
| `2GB` | 2 gigabytes |

The same size notation is used by the minimum and maximum response size options.

## 3. Setting Minimum and Maximum Response Sizes

Instead of excluding individual sizes, you can define a response size range.

Dirsearch provides two options:

```bash
--min-response-size
--max-response-size
```

### 3.1 Minimum response size

This option specifies the minimum response length to retain.

**Example:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --min-response-size 1KB
```

This sets a minimum response size of 1 KB.

### 3.2 Maximum response size

This option specifies the maximum response length to retain.

**Example:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --max-response-size 10KB
```

This sets a maximum response size of 10 KB.

### 3.3 Combining both options

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --min-response-size 1KB \
  --max-response-size 10KB
```

This defines a response size range between the configured minimum and maximum.

### Comparison

| Option | Purpose |
|---|---|
| `--exclude-sizes` | Excludes specified response sizes |
| `--min-response-size` | Sets the minimum response size |
| `--max-response-size` | Sets the maximum response size |

### When are size filters useful?

They can help when:

- An application returns identical-sized error pages.
- Many responses are empty.
- You want to focus on responses within a particular size range.
- You need to reduce repetitive output.

**Important:** Do not automatically discard small responses. A valid API endpoint may return an empty response, such as HTTP `204 No Content`.

## 4. Filtering by Response Text

Response size is not always sufficient.

Two responses may have identical sizes but different content.

Dirsearch provides:

```bash
--exclude-text
```

This option excludes responses containing specified text.

**Basic syntax:**

```bash
--exclude-text "TEXT"
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-text "Page not found"
```

Responses containing the specified text are excluded.

### Example: Exclude multiple text patterns

The option can be supplied multiple times:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-text "Page not found" \
  --exclude-text "Resource unavailable"
```

This allows you to define multiple unwanted text patterns.

### When is text filtering useful?

Imagine an application returns:

```html
<h1>Application Error</h1>
<p>The requested page was not found.</p>
```

If this text appears consistently in responses for nonexistent paths, you can use it as a filtering pattern.

**Important:** Text filters depend on the actual response content. A phrase may also appear on legitimate pages, so validate the filter before using it in a large scan.

## 5. Filtering with Regular Expressions

Dirsearch provides:

```bash
--exclude-regex
```

This option excludes responses matching a regular expression.

Regular expressions allow you to describe patterns rather than matching only one fixed phrase.

### Example: Exclude a specific error message

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-regex "^Page not found$"
```

The expression matches the specified text pattern.

### Example: Exclude messages containing an error identifier

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-regex "Error ID: [0-9]+"
```

This pattern matches text such as:

```text
Error ID: 123
Error ID: 456
Error ID: 789
```

### Regular expression basics

| Expression | Meaning |
|---|---|
| `^` | Start of a string |
| `$` | End of a string |
| `.` | Any character |
| `*` | Zero or more repetitions |
| `+` | One or more repetitions |
| `[0-9]` | A digit |
| `[a-z]` | A lowercase letter |
| `\d` | A digit |
| `\s` | Whitespace |

### Text filtering vs. regex filtering

| Feature | `--exclude-text` | `--exclude-regex` |
|---|---|---|
| Matching method | Text matching | Regular expression |
| Complexity | Simple | More flexible |
| Example | `Page not found` | `Error ID: [0-9]+` |
| Best use | Known error phrases | Variable content patterns |

Start with simple text filters. Use regular expressions when the response contains variable values or structured patterns.

## 6. Filtering Redirect Responses

HTTP redirects may also create noisy results.

For example:

```http
HTTP/1.1 302 Found
Location: /login/
```

An application may redirect many different paths to the same login page.

Dirsearch provides:

```bash
--exclude-redirect
```

This option excludes responses when the redirect URL matches the specified text or regular expression.

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-redirect "/login/"
```

This excludes responses whose redirect destination matches `/login/`.

### Example: Match a redirect destination pattern

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-redirect "https://.*\.example\.com/login"
```

This uses a regular expression to match redirect destinations.

### When is redirect filtering useful?

It can help when:

- Many nonexistent paths redirect to one page.
- Authentication redirects create repetitive results.
- You want to focus on resources with different redirect behavior.

**Important:** A redirect may still reveal a valid resource or authentication boundary. Do not exclude redirects without understanding their behavior.

## 7. Comparing Responses with a Reference Page

Sometimes an application returns generic responses that cannot be reliably identified using status codes, sizes, or text alone.

Dirsearch provides:

```bash
--exclude-response
```

This option excludes responses similar to the response from a specified reference path.

### Example

Suppose you know that the application returns a generic error page for nonexistent resources.

You can use that page as a reference:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-response /not-found-reference
```

Dirsearch compares scan responses with the response from the supplied path and excludes similar responses.

### Why is this useful?

Consider an application that responds to every nonexistent path with:

```text
HTTP 200 OK
```

The response may contain a generic page:

```html
<h1>Welcome to the application</h1>
<p>The requested page could not be found.</p>
```

A status-code filter alone cannot distinguish this response from a legitimate page.

A reference response provides another way to identify these generic responses.

### Important considerations

- The reference path should produce the generic response you want to identify.
- The reference response should be representative of the unwanted behavior.
- Application behavior may change over time.
- Similarity does not necessarily mean two responses are identical.

## 8. Automatic Wildcard and Soft-404 Calibration

Dirsearch performs automatic wildcard and soft-404 calibration.

These mechanisms help identify targets that return misleading responses for nonexistent paths.

### What is a wildcard response?

Imagine requesting several nonexistent paths:

```text
/random-path-a
/random-path-b
/random-path-c
```

The application responds to all three with:

```text
HTTP 200 OK
```

This can make it appear that every path exists.

A wildcard response is a server behavior where unrelated or nonexistent paths produce similar responses.

### What is a soft 404?

A soft 404 occurs when a nonexistent resource returns a response that does not use the expected HTTP `404` status.

For example:

```http
HTTP/1.1 200 OK
```

But the response body says:

```html
<h1>Page Not Found</h1>
```

This makes status-code-only filtering unreliable.

### Automatic calibration

Dirsearch normally performs automatic wildcard and soft-404 calibration.

You usually do not need to configure this manually.

However, it also provides:

```bash
--auto-calibration
```

This option forces additional calibration samples from the beginning of the scan.

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auto-calibration
```

This can be useful when a target is especially noisy or its response behavior is ambiguous.

**Important:** Automatic calibration does not guarantee that every false positive will be detected. Review suspicious results manually.

## 9. Combining Response Filters

You can combine multiple filtering techniques in one scan.

### Example A — Size and text filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-sizes 0B,4KB \
  --exclude-text "Page not found"
```

This combines size-based and text-based filtering.

### Example B — Response range and regex

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --min-response-size 1KB \
  --max-response-size 20KB \
  --exclude-regex "Error ID: [0-9]+"
```

This defines a response size range and excludes responses matching the specified pattern.

### Example C — Redirect and reference response filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-redirect "/login/" \
  --exclude-response /not-found-reference
```

This combines redirect filtering with reference-response comparison.

### Example D — Controlled recursive scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 2 \
  --exclude-status 404 \
  --exclude-sizes 0B \
  --exclude-text "Page not found"
```

This combines recursive scanning with several response filters.

### Important: Filtering behavior

Multiple filters should not be assumed to behave like a single universal rule.

Dirsearch also provides advanced matcher and filter controls with configurable logical operators.

Those advanced controls are covered in a later lesson.

## 10. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local web application that returns different response bodies and sizes.

Example test paths:

| Path | Example behavior |
|---|---|
| `/admin/` | Valid page |
| `/login/` | Login page |
| `/missing/` | Generic error page |
| `/random/` | Generic wildcard response |
| `/empty/` | Empty response |
| `/redirect/` | Redirect to login |

Actual response behavior depends on your local application.

### Exercise 1 — Inspect response sizes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080
```

Tasks:

1. Observe the response sizes.
2. Identify repeated response sizes.
3. Compare the paths returning similar sizes.
4. Explain why size alone cannot prove that responses are identical.

### Exercise 2 — Exclude specific sizes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-sizes 0B,4KB
```

Tasks:

1. Identify the excluded sizes.
2. Compare the output with Exercise 1.
3. Explain why excluding all empty responses may hide useful information.

### Exercise 3 — Filter by text

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-text "Page not found"
```

Tasks:

1. Identify the matching response content.
2. Explain why text filtering can be useful when status codes are misleading.
3. Describe one possible false-positive scenario.

### Exercise 4 — Use regular expressions

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-regex "Error ID: [0-9]+"
```

Tasks:

1. Explain the meaning of `[0-9]+`.
2. Identify which response pattern it matches.
3. Explain when regex filtering is more useful than fixed text filtering.

### Exercise 5 — Exclude redirects

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-redirect "/login/"
```

Tasks:

1. Inspect redirect destinations.
2. Identify responses redirected to `/login/`.
3. Explain why repeated authentication redirects may create noise.

### Exercise 6 — Use a reference response

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-response /not-found-reference
```

Tasks:

1. Explain the purpose of the reference path.
2. Identify which responses are similar to the reference.
3. Explain why a reference response can be useful against soft-404 behavior.

### Exercise 7 — Enable automatic calibration

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auto-calibration
```

Tasks:

1. Explain the purpose of calibration.
2. Describe wildcard responses.
3. Explain why automatic calibration is useful when the target is noisy.

## 11. Knowledge Check

**Question 1**

Which option excludes specific response sizes?

A. `--exclude-status`

B. `--exclude-sizes`

C. `--max-recursion-depth`

D. `--exclude-subdirs`

**Question 2**

Which option sets a minimum response size?

A. `--min-response-size`

B. `--max-response-size`

C. `--exclude-text`

D. `--exclude-regex`

**Question 3**

What does `--exclude-text` do?

A. Excludes responses containing specified text.

B. Changes the HTTP request body.

C. Changes the User-Agent.

D. Excludes target URLs from a URL list.

**Question 4**

What is the main purpose of `--exclude-regex`?

A. Match IP addresses.

B. Exclude responses matching a regular expression.

C. Change response status codes.

D. Modify the wordlist.

**Question 5**

Which option filters responses based on their redirect destination?

A. `--exclude-response`

B. `--exclude-redirect`

C. `--exclude-status`

D. `--auto-calibration`

**Question 6**

What does `--exclude-response` use?

A. A reference response from a specified path.

B. A list of HTTP methods.

C. A proxy server.

D. A custom User-Agent.

**Question 7**

What is a soft 404?

A. A server that always returns HTTP 500.

B. A nonexistent resource that returns a response such as HTTP 200 instead of HTTP 404.

C. A response with no HTTP headers.

D. A redirect to an HTTPS endpoint.

**Question 8**

What does `--auto-calibration` do?

A. Automatically changes the target URL.

B. Forces additional wildcard calibration samples from the beginning.

C. Changes the wordlist.

D. Disables response filtering.

## 12. Answer Key

1. **B** — `--exclude-sizes` excludes specified response sizes.
2. **A** — `--min-response-size` sets the minimum response length.
3. **A** — It excludes responses containing specified text.
4. **B** — It filters responses using regular expressions.
5. **B** — `--exclude-redirect` filters matching redirect destinations.
6. **A** — It compares responses against a reference path.
7. **B** — A soft 404 returns misleading status information for a nonexistent resource.
8. **B** — It forces extra calibration samples from the beginning.

## 13. Key Takeaways

- HTTP status codes alone are not always sufficient for identifying valid resources.
- `--exclude-sizes` removes responses matching specified sizes.
- `--min-response-size` and `--max-response-size` define response size boundaries.
- `--exclude-text` filters responses by text.
- `--exclude-regex` filters responses using regular expressions.
- `--exclude-redirect` filters responses based on redirect destinations.
- `--exclude-response` compares responses against a reference path.
- Dirsearch performs automatic wildcard and soft-404 calibration.
- `--auto-calibration` forces additional calibration samples from the beginning.
- Filters can reduce noise, but overly aggressive filtering can hide valid resources.
- Always validate suspicious results before drawing conclusions.

## 14. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

