# 18. Filters and False Positive Handling

## Introduction

Dirsearch tests many candidate paths against a web application. However, not every response represents a genuinely discovered resource.

Some applications return identical responses for nonexistent paths. Others redirect unknown URLs to a homepage, return generic error pages, or respond with the same status code regardless of whether a resource exists.

These behaviors can produce misleading discovery results.

For example, consider the following requests:

```text
/admin/
/dashboard/
/random-path-123/
/this-page-does-not-exist/
```

Suppose the application returns:

```text
/admin/                    → 200 OK
/dashboard/                → 200 OK
/random-path-123/          → 200 OK
/this-page-does-not-exist/ → 200 OK
```

Does this mean all four resources exist?

Not necessarily. The application may return its homepage or a generic fallback page for every unknown path.

This is where response filtering and false positive analysis become important.

Dirsearch provides multiple filtering mechanisms based on status codes, response sizes, response text, regular expressions, redirects, and response similarity.

This lesson explains how to identify misleading responses and configure filters to improve discovery accuracy.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain false positives in directory discovery.
- Understand wildcard responses and soft-404 behavior.
- Recognize why HTTP status codes alone are insufficient.
- Filter responses by status code.
- Exclude responses by size.
- Filter responses using text and regular expressions.
- Exclude unwanted redirects.
- Compare responses against a reference page.
- Understand automatic wildcard and soft-404 calibration.
- Use advanced matching and filtering options.
- Build a systematic false positive investigation workflow.

---

## 1. What Is a False Positive?

A false positive occurs when a scan reports a result that appears meaningful but does not represent the resource the tester expects to have discovered.

For example, suppose a web application returns the same generic page for every nonexistent path.

A scan might report:

```text
/admin/          200
/backup/         200
/config/         200
/secret/         200
```

However, all four paths may return the same fallback page.

The status code suggests that the requests succeeded, but the response content does not prove that the resources exist.

### 1.1 Why Do False Positives Occur?

Common causes include:

- Wildcard routing.
- Soft-404 responses.
- Generic application error pages.
- Automatic redirects to a homepage.
- Authentication redirects.
- Custom server error handling.
- Applications that return identical responses for unknown paths.

### 1.2 False Positive Example

Consider these responses:

| Requested path | Status | Response size | Content |
|---|---:|---:|---|
| `/admin/` | 200 | 5 KB | Admin dashboard |
| `/backup/` | 200 | 5 KB | Generic fallback |
| `/config/` | 200 | 5 KB | Generic fallback |
| `/random/` | 200 | 5 KB | Generic fallback |

The identical response sizes may indicate that the application is returning the same page for nonexistent paths.

However, identical response sizes alone do not prove that the results are false positives.

The response bodies and application behavior must also be examined.

---

## 2. Understanding Wildcard Responses

A wildcard response occurs when an application responds similarly to many different paths, including paths that do not correspond to real resources.

For example:

```text
https://lab.example/anything
https://lab.example/random
https://lab.example/not-found
```

All three requests might return the same application page.

### 2.1 Example Wildcard Behavior

```http
GET /random-path-123 HTTP/1.1
Host: lab.example
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Response body:

```html
<h1>Welcome to Example Application</h1>
<p>Page not found.</p>
```

The server returns `200 OK`, but the page indicates that the requested resource was not found.

### 2.2 Why Is This a Problem?

Dirsearch uses HTTP responses to identify potentially interesting paths.

When the application returns generic responses, normal discovery results can become noisy.

This makes it harder to distinguish:

- Real directories.
- Real files.
- Generic fallback pages.
- Authentication redirects.
- Custom error responses.

### 2.3 Wildcard Responses vs. Soft-404

These concepts are related but not identical.

| Concept | Description |
|---|---|
| Wildcard response | Different paths receive similar or identical responses |
| Soft-404 | A nonexistent resource returns a response that does not use the expected HTTP 404 status |
| False positive | A reported result is incorrectly interpreted as a real resource |

A wildcard response can cause soft-404 behavior, but not every wildcard response is necessarily a soft-404.

---

## 3. Establishing a Baseline

Before configuring filters, understand how the target responds to paths that should not exist.

This is called establishing a baseline.

### 3.1 Test a Random Path

Use a deliberately unlikely path on an authorized test target:

```text
https://lab.example/this-path-should-not-exist-928374/
```

Record the response.

Pay attention to:

- HTTP status code.
- Response size.
- Response body.
- Redirect location.
- Response headers.

### 3.2 Compare Multiple Random Paths

Test several different nonexistent paths:

```text
/not-found-test-001/
/not-found-test-002/
/not-found-test-003/
```

Example results:

| Path | Status | Size | Redirect |
|---|---:|---:|---|
| `/not-found-test-001/` | 200 | 4096 B | None |
| `/not-found-test-002/` | 200 | 4096 B | None |
| `/not-found-test-003/` | 200 | 4096 B | None |

The repeated response characteristics suggest wildcard behavior.

### 3.3 Why Baseline Testing Matters

Without a baseline, a tester may incorrectly assume:

- Every `200` response is a valid resource.
- Every `403` response proves a directory exists.
- Every redirect indicates a discovered page.
- Every response with a different size represents a unique resource.

Baseline testing provides evidence for deciding which filters are appropriate.

---

## 4. Filtering by HTTP Status Code

Dirsearch provides two main options for status-code filtering:

- `-i` or `--include-status`
- `-x` or `--exclude-status`

### 4.1 Include Specific Status Codes

Use `-i` to select the status codes that should be included.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --include-status 200,204,301,302
```

This configures the scan to include responses matching the specified codes.

### 4.2 Exclude Specific Status Codes

Use `-x` to exclude unwanted status codes.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-status 404,500
```

You can also use the short form:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -x 404,500
```

### 4.3 Status-Code Ranges

Both options support ranges.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-status 400-499
```

This excludes responses with status codes in the specified range.

Another example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --include-status 200-299,301-302
```

### 4.4 Include vs. Exclude

| Option | Purpose |
|---|---|
| `-i` | Include selected status codes |
| `-x` | Exclude selected status codes |

### 4.5 Important Consideration

Status-code filtering should not replace response analysis.

A `200` response may be a soft-404 page, while a `403` response may represent an access-restricted resource.

Do not automatically classify a resource based on its status code alone.

---

## 5. Filtering by Response Size

Response size is another useful property when identifying generic responses.

Dirsearch provides:

- `--exclude-sizes`
- `--min-response-size`
- `--max-response-size`

### 5.1 Exclude Specific Response Sizes

Suppose your baseline tests show that nonexistent paths consistently return responses of approximately 4 KB.

You can exclude that response size:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-sizes 4KB
```

Multiple sizes can be specified:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-sizes 4KB,8KB,12KB
```

### 5.2 Supported Size Units

Dirsearch accepts raw byte values and readable size units.

| Format | Meaning |
|---|---|
| `4096` | 4096 bytes |
| `4KB` | 4 kilobytes |
| `512B` | 512 bytes |
| `1MB` | 1 megabyte |
| `2GB` | 2 gigabytes |

The same size format is used by the response-size filtering options.

### 5.3 Minimum Response Size

Use `--min-response-size` to exclude responses smaller than the configured minimum.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --min-response-size 1KB
```

### 5.4 Maximum Response Size

Use `--max-response-size` to exclude responses larger than the configured maximum.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --max-response-size 500KB
```

### 5.5 When Should You Use Size Filtering?

Size filtering can help when:

- Generic error pages have consistent sizes.
- A target returns identical fallback responses.
- Very small or very large responses are irrelevant.
- You want to reduce repetitive results.

### 5.6 Important Limitation

Two different resources can have identical response sizes.

Likewise, two responses for the same generic page may have slightly different sizes because of dynamic content.

Therefore, response size should be combined with other evidence.

---

## 6. Filtering by Response Text

Sometimes the response body contains a recognizable phrase.

Examples:

```text
Page not found
Access denied
Invalid request
Resource unavailable
```

Dirsearch provides `--exclude-text` to exclude responses containing specified text.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-text "Page not found"
```

### 6.2 Excluding Multiple Text Patterns

You can use the option multiple times:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-text "Page not found" \
  --exclude-text "Resource unavailable"
```

### 6.3 Example

Suppose nonexistent paths return:

```html
<html>
  <body>
    <h1>Page not found</h1>
  </body>
</html>
```

Using:

```bash
--exclude-text "Page not found"
```

allows Dirsearch to exclude matching responses.

### 6.4 When Is Text Filtering Useful?

Text filtering is useful when:

- The application returns a consistent error message.
- Generic pages contain recognizable phrases.
- Response sizes are inconsistent.
- You need to remove known fallback content.

### 6.5 Important Limitation

Text filtering depends on the response content.

A legitimate resource may contain the same phrase.

Always confirm that the excluded text is genuinely characteristic of unwanted responses.

---

## 7. Filtering with Regular Expressions

Regular expressions allow more flexible matching than plain text.

Dirsearch provides `--exclude-regex` to exclude responses matching a regular expression.

### 7.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-regex "^Page not found$"
```

### 7.2 Example: Match an Error Message

Suppose the response body contains:

```text
Error: resource does not exist
```

A regular expression could match this phrase:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-regex "Error: resource does not exist"
```

### 7.3 Example: Match Multiple Error Variations

A pattern can match several related phrases:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-regex "(Page not found|Resource unavailable|Invalid path)"
```

### 7.4 Understanding Regex Syntax

| Pattern | Meaning |
|---|---|
| `^` | Start of a string |
| `$` | End of a string |
| `.` | Any character |
| `.*` | Zero or more characters |
| `|` | Alternative |
| `(...)` | Grouping |
| `[0-9]` | Any digit from 0 to 9 |

### 7.5 Text vs. Regex

| Feature | `--exclude-text` | `--exclude-regex` |
|---|---|---|
| Matching | Text-based | Regular-expression-based |
| Complexity | Simple | More flexible |
| Best use | Known error phrases | Variable response patterns |

Regular expressions should be tested carefully. An overly broad expression can exclude legitimate results.

---

## 8. Filtering Redirect Responses

Some applications redirect nonexistent paths to a common destination.

For example:

```text
/random-path/ → /home/
```

Dirsearch provides `--exclude-redirect` to exclude responses when the redirect destination matches specified text or a regular expression.

### 8.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-redirect "/home/"
```

### 8.2 Matching a Redirect Pattern

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-redirect "https://example.com/login"
```

A pattern can also be used to match a group of redirect destinations.

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-redirect "https://.*example.com/login.*"
```

### 8.3 Why Filter Redirects?

Redirect filtering can help when:

- Unknown paths redirect to the homepage.
- Unauthenticated requests redirect to a login page.
- The application uses a common fallback route.
- Many candidate paths produce the same redirect.

### 8.4 Important Consideration

Not every redirect is a false positive.

A `301` or `302` response may point to a real resource or a canonical URL.

Analyze the redirect destination before excluding it.

---

## 9. Filtering by Response Similarity

Sometimes a generic response cannot be reliably identified using only status codes, sizes, or text.

Dirsearch provides `--exclude-response` to compare responses against a reference page.

### 9.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-response /error.html
```

The specified path acts as a reference response.

Responses similar to that reference can be excluded.

### 9.2 Example

Suppose the application has a generic error page at:

```text
https://lab.example/error.html
```

Unknown paths return a similar page.

You can use:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --exclude-response /error.html
```

Dirsearch uses the reference response when evaluating discovered responses.

### 9.3 Why Is This Useful?

Response similarity filtering can help when:

- Error pages contain dynamic values.
- Response sizes are not identical.
- Generic responses contain changing timestamps or identifiers.
- Simple text filters are insufficient.

### 9.4 Important Consideration

The reference page must represent the unwanted response behavior.

If you select a legitimate application page as the reference, valid results may be excluded.

Always verify the reference response before using it.

---

## 10. Automatic Wildcard and Soft-404 Calibration

Dirsearch performs automatic wildcard and soft-404 calibration.

This helps identify targets that return similar responses for different paths.

### 10.1 What Is Calibration?

Calibration is the process of testing additional paths and examining their responses to identify generic application behavior.

For example:

```text
/random-test-001/
/random-test-002/
/random-test-003/
```

If these paths produce similar responses, Dirsearch can use that behavior when evaluating discovery results.

### 10.2 Automatic Calibration

Dirsearch normally performs automatic wildcard and soft-404 calibration when needed.

This means that manual filtering is not always necessary.

Start with the default behavior before adding several filters.

### 10.3 Force Additional Calibration

Dirsearch provides:

```bash
--auto-calibration
```

This forces additional calibration samples from the beginning of the scan.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auto-calibration
```

### 10.4 When Should You Use It?

Additional calibration may be useful when:

- The target is especially noisy.
- Generic responses are difficult to distinguish.
- Application behavior changes between paths.
- Default calibration does not provide enough confidence.

### 10.5 Automatic vs. Forced Calibration

| Behavior | Description |
|---|---|
| Normal automatic calibration | Dirsearch performs calibration as needed |
| `--auto-calibration` | Forces extra calibration samples from the beginning |

Calibration improves response interpretation, but it does not guarantee perfect classification.

---

## 11. Advanced Matching and Filtering

Dirsearch also provides advanced matching and filtering options.

These are opt-in controls that allow more precise response selection.

### 11.1 Matching vs. Filtering

Matching selects responses that satisfy specified conditions.

Filtering removes responses that satisfy specified exclusion conditions.

For example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --match-status 200-299
```

This configures an advanced status-code matcher.

A filter example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --filter-regex "not found"
```

This configures an advanced response-body filter.

### 11.2 Common Advanced Options

| Option | Purpose |
|---|---|
| `--match-status` | Match selected HTTP status codes |
| `--filter-status` | Filter selected HTTP status codes |
| `--match-size` | Match response sizes |
| `--filter-size` | Filter response sizes |
| `--match-words` | Match response word counts |
| `--filter-words` | Filter response word counts |
| `--match-lines` | Match response line counts |
| `--filter-lines` | Filter response line counts |
| `--match-regex` | Match response bodies using a regex |
| `--filter-regex` | Filter response bodies using a regex |
| `--match-header` | Match response headers by text |
| `--filter-header` | Filter response headers by text |
| `--match-header-regex` | Match response headers using a regex |
| `--filter-header-regex` | Filter response headers using a regex |

### 11.3 Header-Based Filtering

Suppose the application returns a response header:

```http
X-Cache: fallback
```

You can filter responses containing that header value:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --filter-header "x-cache: fallback"
```

Header text matching is case-insensitive.

### 11.4 Header Regex Matching

You can also use a regular expression:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --match-header-regex "etag: W/.+"
```

This matches responses whose headers satisfy the specified expression.

### 11.5 Matcher and Filter Modes

Advanced matching and filtering also provide:

- `--matcher-mode`
- `--filter-mode`

These options control how multiple advanced conditions are combined.

Supported modes include:

```text
and
or
```

Use the full help output to inspect the exact advanced options supported by your installed Dirsearch version:

```bash
python3 dirsearch.py -hh
```

For most basic discovery tasks, the standard filtering options are sufficient.

---

## 12. Building a False Positive Investigation Workflow

A systematic workflow is more reliable than immediately adding several filters.

### Step 1: Run an Initial Scan

Start with a normal discovery command:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt
```

Review the results.

### Step 2: Test Random Nonexistent Paths

Request several paths that should not exist.

Record their:

- Status codes.
- Response sizes.
- Response text.
- Redirect locations.

### Step 3: Identify the Generic Response Pattern

Look for repeated behavior.

Example:

```text
/random-001/ → 200, 4096 bytes
/random-002/ → 200, 4096 bytes
/random-003/ → 200, 4096 bytes
```

This may indicate a wildcard response.

### Step 4: Select an Appropriate Filter

Choose a filter based on the observed behavior.

| Observed behavior | Possible filter |
|---|---|
| Repeated status code | `--exclude-status` |
| Consistent response size | `--exclude-sizes` |
| Known error phrase | `--exclude-text` |
| Variable error message | `--exclude-regex` |
| Common redirect destination | `--exclude-redirect` |
| Similar generic response page | `--exclude-response` |
| Noisy wildcard behavior | `--auto-calibration` |

### Step 5: Run the Scan Again

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  --exclude-text "Page not found"
```

### Step 6: Compare Results

Check:

- Which results disappeared?
- Did valid resources disappear?
- Did the number of false positives decrease?
- Are the remaining results more meaningful?

### Step 7: Validate Important Findings

Inspect suspicious results individually.

A filtered scan is still an automated interpretation of HTTP responses.

Do not treat every remaining result as confirmed without verification.

---

## 13. Practical Exercise

**Lab objective:** Identify false positives and improve discovery accuracy using Dirsearch filters.

Use a local training application or another target for which you have explicit authorization.

### Exercise 1: Run an Initial Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Record the status codes and response sizes.

### Exercise 2: Establish a Baseline

Test several random paths:

```text
/random-test-001/
/random-test-002/
/random-test-003/
```

Record the response characteristics.

### Exercise 3: Test Status Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-status 404,500
```

Compare the output with the initial scan.

### Exercise 4: Test Size Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-sizes 4KB
```

Use a size observed during baseline testing rather than assuming that 4 KB is always a generic response.

### Exercise 5: Test Text Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-text "Page not found"
```

Observe whether known fallback responses disappear.

### Exercise 6: Test Regex Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-regex "(Page not found|Resource unavailable)"
```

Compare the results with Exercise 5.

### Exercise 7: Test Redirect Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-redirect "/home/"
```

Observe how common redirect destinations affect the results.

### Exercise 8: Test Response Similarity

If your lab provides a generic error page:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --exclude-response /error.html
```

Compare the results with and without the reference response.

### Exercise 9: Test Automatic Calibration

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --auto-calibration
```

Observe how additional calibration affects the results.

### Exercise 10: Document Your Findings

Complete the table:

| Test | Filter configuration | Observation |
|---|---|---|
| Initial scan | No additional filters | |
| Status filtering | `--exclude-status` | |
| Size filtering | `--exclude-sizes` | |
| Text filtering | `--exclude-text` | |
| Regex filtering | `--exclude-regex` | |
| Redirect filtering | `--exclude-redirect` | |
| Response similarity | `--exclude-response` | |
| Automatic calibration | `--auto-calibration` | |

Explain which filters improved the accuracy of your results and whether any legitimate resources were accidentally excluded.

---

## 14. Knowledge Check

**1. What is a false positive in directory discovery?**

A. A confirmed administrative resource  
B. A result incorrectly interpreted as a real resource  
C. A successful HTTP request  
D. A valid wordlist entry  

**2. What is a soft-404 response?**

A. A nonexistent resource returning a response that does not use the expected HTTP 404 status  
B. A server that always returns 404  
C. A successful authentication response  
D. A DNS resolution failure  

**3. Which option excludes selected HTTP status codes?**

A. `--include-status`  
B. `--exclude-status`  
C. `--match-size`  
D. `--exclude-text`  

**4. Which option excludes responses based on their size?**

A. `--exclude-sizes`  
B. `--exclude-regex`  
C. `--exclude-redirect`  
D. `--auto-calibration`  

**5. Which option excludes responses containing specified text?**

A. `--exclude-status`  
B. `--exclude-text`  
C. `--exclude-response`  
D. `--match-header`  

**6. What is the purpose of `--exclude-regex`?**

A. Exclude responses matching a regular expression  
B. Change the target URL  
C. Generate random paths  
D. Disable response analysis  

**7. Which option filters responses based on their redirect destination?**

A. `--exclude-response`  
B. `--exclude-redirect`  
C. `--exclude-sizes`  
D. `--include-status`  

**8. What does `--exclude-response` use?**

A. A reference page for response similarity comparison  
B. A custom wordlist  
C. An authentication token  
D. A proxy configuration file  

**9. What does `--auto-calibration` do?**

A. Disables all filters  
B. Forces additional wildcard calibration samples from the beginning  
C. Changes the HTTP method  
D. Automatically authenticates the user  

**10. Why should filters be selected carefully?**

A. Filters can accidentally exclude legitimate resources  
B. Filters always improve accuracy  
C. Filters change the target's permissions  
D. Filters eliminate the need for manual verification  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. A  
3. B  
4. A  
5. B  
6. A  
7. B  
8. A  
9. B  
10. A  

</details>

---

## 15. Key Takeaways

- False positives are misleading results that appear to represent real resources.
- Wildcard responses can make nonexistent paths appear valid.
- Soft-404 responses do not always use HTTP status code 404.
- Baseline testing helps identify generic application responses.
- `-i` or `--include-status` selects status codes to include.
- `-x` or `--exclude-status` excludes selected status codes.
- `--exclude-sizes` filters responses by size.
- `--min-response-size` and `--max-response-size` define response-size boundaries.
- `--exclude-text` filters responses containing specified text.
- `--exclude-regex` filters responses using regular expressions.
- `--exclude-redirect` filters responses based on redirect destinations.
- `--exclude-response` compares responses against a reference page.
- `--auto-calibration` forces additional wildcard calibration from the beginning.
- Advanced matchers and filters provide more precise response selection.
- No single filter guarantees perfect discovery accuracy.
- Important results should always be validated against the target's actual behavior.

## 16. References

- [Dirsearch Official Usage Guide — Filters](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

## Next Lesson

**Lesson 19 — Threads, Rate Limits, and Performance**

In the next lesson, we will examine how Dirsearch handles concurrent requests, how thread counts affect scanning speed, and how to balance performance with target stability and responsible request rates.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>