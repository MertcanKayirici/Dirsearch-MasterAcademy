# 11 — Response Processing

## 1. Overview

After Dirsearch sends an HTTP request, the target server returns a response or the request ends with an error.

The response contains information that helps Dirsearch evaluate the requested path.

However, receiving a response does not automatically mean that the requested resource exists.

A server may return:

- A successful response.
- A redirect.
- An authorization error.
- A not-found response.
- A rate-limit response.
- A server error.
- A response that looks successful but represents a nonexistent resource.

Dirsearch analyzes response characteristics and applies configured filtering and calibration behavior to make discovery results more meaningful.

This lesson focuses on response acquisition and analysis. Detailed result classification and queueing are covered in Lesson 12.

### Learning Objectives

By the end of this lesson, you should be able to:

- Identify the main components of an HTTP response.
- Understand how status codes contribute to response analysis.
- Explain response headers and body information.
- Understand response-size and content-based filtering.
- Recognize redirects, soft 404 responses, and wildcard responses.
- Explain automatic wildcard and soft-404 calibration.
- Understand the purpose of response capture options.

---

## 2. Anatomy of an HTTP Response

Consider this example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
Server: ExampleServer

<html>
  <body>
    <h1>Administration Panel</h1>
  </body>
</html>
```

An HTTP response has three major parts:

| Component | Example | Purpose |
|---|---|---|
| Status line | `HTTP/1.1 200 OK` | Describes the response status |
| Headers | `Content-Type: text/html` | Provides response metadata |
| Body | HTML content | Contains the returned resource representation |

The exact response format depends on the HTTP version and transport behavior.

### Why These Components Matter

Dirsearch can use response characteristics to help distinguish interesting paths from uninteresting responses.

For example:

- Status codes help identify server behavior.
- Response sizes help identify repeated error pages.
- Headers can reveal server or application behavior.
- Response content can help distinguish real resources from generic error pages.
- Redirect destinations can reveal where a request is being sent.

No single characteristic should be interpreted without considering the target's behavior.

---

## 3. HTTP Status Codes

An HTTP status code describes the result of a request from the server's perspective.

Common status codes include:

| Status | Meaning | Possible interpretation during discovery |
|---|---|---|
| 200 | OK | Resource or application response returned |
| 201 | Created | Server reports that a resource was created |
| 204 | No Content | Successful response without a body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 307 | Temporary Redirect | Temporary redirect preserving the request method |
| 308 | Permanent Redirect | Permanent redirect preserving the request method |
| 400 | Bad Request | Request rejected as invalid |
| 401 | Unauthorized | Authentication is required or invalid |
| 403 | Forbidden | Access is refused |
| 404 | Not Found | Requested resource was not found |
| 405 | Method Not Allowed | HTTP method is not supported for the resource |
| 429 | Too Many Requests | Request rate is being limited |
| 500 | Internal Server Error | Server encountered an internal error |
| 502 | Bad Gateway | Gateway received an invalid upstream response |
| 503 | Service Unavailable | Service is temporarily unavailable |

### Important: Status Codes Are Not Proof

Consider:

```text
/admin       -> 200
/random-path -> 200
```

Both paths return HTTP 200.

This does not prove that both resources exist.

The application might return the same generic page for every unknown path.

Likewise, HTTP 403 does not necessarily mean that a resource is absent. It may indicate that access is restricted.

A status code is evidence, not a complete conclusion.

---

## 4. Response Headers

Response headers provide metadata about the returned response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 85
Cache-Control: no-store
Server: ExampleServer
```

Some useful headers include:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the media type |
| `Content-Length` | Indicates the message body length when supplied |
| `Location` | Identifies a redirect destination or another relevant location |
| `Server` | May identify server software |
| `Cache-Control` | Provides caching instructions |
| `Set-Cookie` | Sends cookie information to the client |
| `WWW-Authenticate` | Provides an authentication challenge |

### Why Headers Matter

Headers can help distinguish responses that otherwise appear similar.

For example, two paths may both return HTTP 200 but use different content types:

```text
/admin       -> application/json
/random-path -> text/html
```

This difference may provide useful context.

Dirsearch also supports response-header-based filtering.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --filter-header "x-cache: fallback"
```

Header matching is case-insensitive.

For regular-expression matching, use:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-header-regex "etag: W/.+"
```

---

## 5. Response Body

The response body contains the returned content.

For example, a server might return HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Admin Panel</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

Another server might return JSON:

```json
{
  "status": "ok",
  "message": "Resource found"
}
```

The response body can help identify:

- Application pages.
- Generic error messages.
- Authentication pages.
- API responses.
- Redirect or fallback content.
- Repeated responses for nonexistent paths.

### Example: Generic Error Page

Suppose the server returns the following content for unknown paths:

```html
<html>
<body>
    <h1>Page Not Found</h1>
    <p>The requested resource does not exist.</p>
</body>
</html>
```

If many nonexistent paths return this same content, it may be possible to identify and filter that response pattern.

This is one reason content-based filtering is useful.

---

## 6. Response Size Analysis

Response size is another useful characteristic.

Consider these results:

| Path | Status | Response size |
|---|---:|---:|
| `/admin` | 200 | 2450 B |
| `/dashboard` | 200 | 5320 B |
| `/random-one` | 200 | 2450 B |
| `/random-two` | 200 | 2450 B |

The repeated size of 2450 bytes may indicate a generic fallback response.

It is not definitive proof, but it is a useful signal.

### Excluding Specific Sizes

Dirsearch provides:

```bash
--exclude-sizes
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-sizes 2450B
```

Multiple sizes can be supplied:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-sizes 1B,2450B,243KB
```

### Minimum Response Size

Use:

```bash
--min-response-size
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --min-response-size 100B
```

### Maximum Response Size

Use:

```bash
--max-response-size
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-response-size 10KB
```

### Supported Size Units

The documented size filters support:

- Raw byte values without a suffix.
- `B`
- `KB`
- `MB`
- `GB`

Response-size filters are useful when the target returns repeated or irrelevant content.

---

## 7. Content-Based Filtering

Sometimes response size is not enough to distinguish useful results.

Two responses can have the same size but different content.

Dirsearch supports text and regular-expression filters.

### Exclude Text

Use:

```bash
--exclude-text
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-text "403 Forbidden"
```

This excludes responses matching the specified text.

The option can be repeated when multiple text patterns are needed.

### Exclude Regular Expressions

Use:

```bash
--exclude-regex
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-regex "^Error$"
```

Regular expressions allow more flexible matching than fixed text.

### Exclude Redirects

Use:

```bash
--exclude-redirect
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-redirect "https://(.*).okta.com/*"
```

This filters responses according to redirect destination patterns.

### Exclude Response Paths

Use:

```bash
--exclude-response
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-response /error.html
```

This is useful when multiple requests are redirected to or otherwise associated with a known generic error resource.

### Important Distinction

Filtering does not establish that a path is nonexistent.

It only changes which responses are retained in the scan output according to the configured rules.

---

## 8. Wildcard Responses

Some applications return a response for paths that do not actually exist.

For example:

```text
https://example.com/random-one
https://example.com/random-two
https://example.com/random-three
```

All three requests might return:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The application may be configured to serve the same fallback page for every unknown path.

This behavior is commonly called a wildcard response.

### Why Wildcard Detection Matters

Without calibration, a scanner may report many nonexistent paths as potential discoveries.

For example:

| Candidate | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 1800 B |
| `/random-one` | 200 | 1800 B |
| `/random-two` | 200 | 1800 B |
| `/random-three` | 200 | 1800 B |

If the random paths produce the same response pattern, the scanner has evidence that the target may be returning a generic fallback page.

Dirsearch performs automatic wildcard and soft-404 calibration.

---

## 9. Soft 404 Responses

A soft 404 occurs when a server returns content indicating that a resource does not exist but uses a status code other than HTTP 404.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Response body:

```html
<html>
<body>
    <h1>Page Not Found</h1>
</body>
</html>
```

This response is misleading if interpreted only by its status code.

### Traditional 404 vs. Soft 404

| Behavior | Status | Content |
|---|---:|---|
| Traditional 404 | 404 | Not-found page |
| Soft 404 | 200 | Not-found page |
| Normal resource | 200 | Actual resource content |

The distinction matters because automated discovery tools need to recognize generic application behavior.

### Automatic Calibration

Dirsearch automatically performs wildcard and soft-404 calibration.

In particularly noisy environments, you can request additional calibration samples from the beginning:

```bash
--auto-calibration
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

This option is intended for targets where normal calibration may not be sufficient.

It is not a guarantee that every unusual response will be identified correctly.

---

## 10. Advanced Match and Filter Controls

Dirsearch also supports additional matching and filtering controls.

These are opt-in controls rather than the primary discovery model.

### Match Status

```bash
--match-status
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-status 200-299
```

This selects responses matching the specified status range.

### Filter Regular Expressions

```bash
--filter-regex
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --filter-regex "not found"
```

### Match Header Regex

```bash
--match-header-regex
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-header-regex "etag: W/.+"
```

These controls provide additional ways to select responses based on their characteristics.

For the complete supported syntax, consult the official Usage Guide and CLI options.

---

## 11. Saving Response Data

Sometimes the normal scan output does not provide enough information for later analysis.

Dirsearch provides response-capture options.

### Save Raw Responses

Use:

```bash
--save-response
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --save-response responses/
```

This saves raw response bytes for matched responses in the specified directory.

### Save JSONL Response Records

Use:

```bash
--save-response-jsonl
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --save-response-jsonl responses.jsonl
```

This appends versioned JSON records to a JSONL file.

The response body is stored using Base64 encoding, with metadata describing the captured body.

### Response Capture Limitations

The official configuration guide documents an 80 MiB capture limit per matched response.

On the Python request backends, saving responses requires reading binary bodies through the capture limit before filtering. This can increase memory and network usage, especially when scanning targets that return large binary files.

Use response capture selectively.

---

## 12. A Complete Response Analysis Example

Consider an authorized local lab.

Target:

```text
http://127.0.0.1:8080
```

Wordlist:

```text
admin
dashboard
random-one
random-two
```

Imagine the server returns:

| Candidate | Status | Size | Body |
|---|---:|---:|---|
| `/admin` | 200 | 3200 B | Admin page |
| `/dashboard` | 200 | 5400 B | Dashboard page |
| `/random-one` | 200 | 1200 B | Generic not-found page |
| `/random-two` | 200 | 1200 B | Generic not-found page |

Analysis:

1. `/admin` returns a successful response with a distinct size and body.
2. `/dashboard` also returns a distinct response.
3. `/random-one` and `/random-two` return matching response characteristics.
4. The repeated responses suggest a generic fallback behavior.
5. Calibration and response filters can help prevent these fallback responses from being mistaken for discoveries.

The important lesson is that response interpretation requires multiple signals.

---

## 13. Common Misunderstandings

### Misunderstanding 1 — HTTP 200 Always Means the Resource Exists

Incorrect.

A server can return HTTP 200 for a generic fallback page.

### Misunderstanding 2 — HTTP 403 Means the Resource Does Not Exist

Incorrect.

A 403 response indicates that access is forbidden. The resource may still exist.

### Misunderstanding 3 — Equal Response Sizes Prove Two Pages Are Identical

Incorrect.

Different pages can have the same size. Response size is a useful signal, not proof.

### Misunderstanding 4 — A Soft 404 Is Always Returned With HTTP 404

Incorrect.

A soft 404 commonly uses another status code, such as HTTP 200.

### Misunderstanding 5 — Filtering Changes the Server Response

Incorrect.

Filtering changes how Dirsearch handles or displays responses. It does not modify the server's original response.

### Misunderstanding 6 — Automatic Calibration Guarantees Perfect Detection

Incorrect.

Calibration helps identify common wildcard and soft-404 patterns, but unusual application behavior may still require manual investigation.

---

## 14. Practical Exercises

Perform these exercises only against a local lab or a system you are explicitly authorized to test.

### Exercise 1 — Compare Status Codes

Run a small scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Record the returned status codes.

Explain why a 403 response should not automatically be treated as a nonexistent resource.

### Exercise 2 — Exclude a Response Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-sizes 1200B
```

Compare the output with the unfiltered scan.

### Exercise 3 — Exclude Generic Text

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-text "Page Not Found"
```

Observe how matching response content affects the output.

### Exercise 4 — Enable Calibration

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auto-calibration
```

Compare the behavior with a scan that does not explicitly enable additional calibration samples.

### Exercise 5 — Save Response Data

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --save-response responses/
```

Inspect the saved files and explain why response capture can help with later analysis.

---

## 15. Knowledge Check

**Question 1**

What are the three major components of an HTTP response?

**Question 2**

Why is HTTP 200 not sufficient evidence that a resource exists?

**Question 3**

What is the difference between a traditional 404 and a soft 404?

**Question 4**

Which option excludes responses with specific sizes?

**Question 5**

Which option excludes responses containing specified text?

**Question 6**

What is the purpose of `--auto-calibration`?

**Question 7**

Which option filters responses according to redirect destination patterns?

**Question 8**

What is the purpose of `--save-response`?

**Question 9**

Why should response size be treated as evidence rather than proof?

**Question 10**

Does response filtering change the original response returned by the server?

### Answer Key

1. Status line, headers, and body.
2. The server may return a generic fallback page with HTTP 200.
3. A traditional 404 uses status 404; a soft 404 indicates a missing resource using another status, commonly 200.
4. `--exclude-sizes`.
5. `--exclude-text`.
6. It requests additional wildcard and soft-404 calibration samples from the beginning.
7. `--exclude-redirect`.
8. It saves raw response bytes for matched responses.
9. Different pages can have equal sizes, and repeated sizes do not prove identical content.
10. No. Filtering changes how Dirsearch handles the response, not the server's original response.

---

## 16. Key Takeaways

- HTTP responses contain a status line, headers, and a body.
- Status codes provide useful information but do not independently prove resource existence.
- Response headers and body content provide additional context.
- Response-size filters can help remove repeated generic responses.
- Text and regular-expression filters can identify unwanted response patterns.
- Wildcard responses can make nonexistent paths appear valid.
- Soft 404 responses may use HTTP 200 instead of HTTP 404.
- Dirsearch performs automatic wildcard and soft-404 calibration.
- `--auto-calibration` requests additional calibration samples.
- Response capture can preserve information for later investigation.

---

## 17. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>