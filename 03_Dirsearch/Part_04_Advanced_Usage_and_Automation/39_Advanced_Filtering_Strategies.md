# Advanced Filtering Strategies

## 1. Overview

Dirsearch can generate a large number of HTTP responses during content discovery.

Not every response represents an interesting resource.

For example, a web application may:

- Return the same status code for many different paths.
- Display a custom error page for nonexistent resources.
- Redirect unknown paths to a login page.
- Return identical response sizes for unrelated requests.
- Include dynamic values in otherwise similar responses.

Advanced filtering helps reduce irrelevant results and focus on responses that match specific conditions.

This lesson explores how to design filtering strategies using status codes, response sizes, text, regular expressions, headers, response timing, and automatic calibration.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between matching and filtering.
- Combine status-code and response-size conditions.
- Filter responses using text and regular expressions.
- Analyze response headers.
- Use response-time conditions.
- Understand matcher and filter operators.
- Recognize wildcard and soft-404 behavior.
- Build filtering strategies based on observed responses.
- Avoid filters that hide valid findings.

## 3. Why Advanced Filtering Matters

Consider a web application that responds to every unknown path with:

```text
HTTP/1.1 200 OK
Content-Length: 2450
```

The application may return the same custom error page for:

```text
/random-path
/not-a-real-page
/this-resource-does-not-exist
```

A basic status-code filter would not distinguish these responses because they all return `200 OK`.

However, their response bodies or other characteristics may reveal that they are not genuine resources.

Advanced filtering allows you to examine multiple response properties.

### 3.1 The Goal of Filtering

The goal is not to hide as many responses as possible.

The goal is to reduce noise while preserving potentially meaningful results.

A useful filtering strategy should be:

- Based on observed application behavior.
- Relevant to the assessment objective.
- Reproducible.
- Easy to explain.
- Conservative enough to avoid losing valid findings.

## 4. Matching vs. Filtering

Dirsearch provides two related concepts.

**Matching** defines which responses should be retained according to selected conditions.

**Filtering** defines which responses should be removed according to selected conditions.

For example:

```text
Matcher:
Keep responses with status 200.

Filter:
Remove responses containing "Page not found".
```

These operations are complementary.

### 4.1 Matcher Options

Examples of advanced matcher options include:

| Option | Purpose |
|---|---|
| `--match-status` | Matches HTTP status codes. |
| `--match-size` | Matches response sizes. |
| `--match-words` | Matches response word counts. |
| `--match-lines` | Matches response line counts. |
| `--match-regex` | Matches response bodies using a regular expression. |
| `--match-header` | Matches response headers using text. |
| `--match-header-regex` | Matches response headers using a regular expression. |
| `--match-time` | Matches response elapsed time. |

### 4.2 Filter Options

Examples of advanced filter options include:

| Option | Purpose |
|---|---|
| `--filter-status` | Filters HTTP status codes. |
| `--filter-size` | Filters response sizes. |
| `--filter-words` | Filters response word counts. |
| `--filter-lines` | Filters response line counts. |
| `--filter-regex` | Filters response bodies using a regular expression. |
| `--filter-header` | Filters responses using header text. |
| `--filter-header-regex` | Filters response headers using a regular expression. |
| `--filter-time` | Filters responses using elapsed time. |

These are advanced, opt-in controls. Normal Dirsearch discovery does not require enabling them.

## 5. Status-Code Filtering

HTTP status codes provide an initial way to classify responses.

Examples:

| Status | Meaning |
|---|---|
| `200` | OK |
| `301` | Moved Permanently |
| `302` | Found |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `429` | Too Many Requests |
| `500` | Internal Server Error |

Dirsearch provides the following advanced options:

```bash
--match-status
--filter-status
```

### 5.1 Match Selected Status Codes

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200-299
```

This configures an advanced matcher for successful response status codes.

### 5.2 Filter Selected Status Codes

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-status 500-599
```

This configures a filter for server-error responses.

### 5.3 Use Status Ranges

Ranges make it easier to select groups of status codes.

For example:

```bash
--match-status 200-299,401,403
```

This includes the specified status ranges and individual codes in the matcher criteria.

Remember that advanced matching and the standard `--include-status` and `--exclude-status` options are separate mechanisms.

Use the advanced options when you need more control over how response conditions are combined.

## 6. Response-Size Filtering

Response size can help identify repeated or unusual responses.

Consider these results:

| Path | Status | Response size |
|---|---:|---:|
| `/admin` | 200 | 3.2 KB |
| `/dashboard` | 200 | 8.4 KB |
| `/random-one` | 200 | 1.5 KB |
| `/random-two` | 200 | 1.5 KB |

The identical sizes of the last two responses may indicate a shared fallback page.

Dirsearch provides:

```bash
--match-size
--filter-size
```

### 6.1 Match a Response Size

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-size 1000-5000
```

This configures a matcher for responses within the selected size range.

### 6.2 Filter a Response Size

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-size 0
```

This configures a filter for responses with zero-length bodies.

### 6.3 Size Units

Dirsearch supports readable size values.

Examples:

```bash
--match-size 1KB-10KB
```

```bash
--filter-size 0B
```

Size conditions should be based on observed responses rather than arbitrary assumptions.

A real application may legitimately return many resources with identical sizes.

## 7. Word-Count and Line-Count Filtering

Response size is not the only way to compare response bodies.

Two responses can have similar byte sizes while containing different amounts of text.

Dirsearch provides:

```bash
--match-words
--filter-words
--match-lines
--filter-lines
```

### 7.1 Word Count

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-words 20-200
```

This configures a matcher for responses containing the selected number of words.

### 7.2 Line Count

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-lines 1
```

This configures a filter for responses containing one line.

### 7.3 Why Use These Metrics?

Consider two responses:

```text
Response A:
200 OK
1,500 bytes
120 words
35 lines
```

```text
Response B:
200 OK
1,500 bytes
15 words
2 lines
```

Their byte sizes are identical, but their textual structures differ.

Word and line counts provide additional comparison criteria.

## 8. Text and Regular-Expression Filtering

Some applications return recognizable messages for nonexistent paths.

Examples:

```text
Page not found
Resource does not exist
Unknown endpoint
Invalid request
```

Text and regular-expression filters can help remove these responses.

### 8.1 Basic Text Filtering

Dirsearch provides:

```bash
--exclude-text
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-text "Page not found"
```

This excludes responses containing the specified text.

The option can be supplied multiple times.

### 8.2 Regular-Expression Filtering

Dirsearch provides:

```bash
--exclude-regex
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-regex "^Page not found$"
```

This uses a regular expression to identify matching response content.

### 8.3 Advanced Regex Matching

The advanced matcher is:

```bash
--match-regex
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-regex "Welcome to the dashboard"
```

This configures a matcher for response bodies containing the selected pattern.

### 8.4 Regex Considerations

Regular expressions can be powerful, but overly broad expressions can produce unexpected results.

For example:

```text
error
```

may match:

```text
No errors were found.
```

It may also match:

```text
An error occurred.
```

Understand the application's response content before creating regular-expression rules.

## 9. Redirect Filtering

Some applications redirect unknown paths to a common location.

For example:

```text
/random-path
    |
    v
/login
```

If many unrelated paths redirect to the same destination, the results may contain unnecessary noise.

Dirsearch provides:

```bash
--exclude-redirect
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-redirect "/login"
```

This excludes responses whose redirect URL matches the specified text or pattern.

### 9.1 When Is Redirect Filtering Useful?

It can be useful when:

- Unknown paths redirect to a common error page.
- The application redirects unauthenticated requests.
- A fallback route creates repeated redirect results.

However, redirects may also reveal meaningful application behavior.

Do not automatically discard every redirect.

## 10. Response-Based Exclusion

Sometimes a simple text or size filter is not sufficient.

Dirsearch provides:

```bash
--exclude-response PATH
```

This option compares responses against the response obtained from a reference path.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-response /not-found-reference
```

The reference path should represent a known fallback or error response.

### 10.1 Why Use a Reference Response?

Imagine an application returns a custom HTML page for every nonexistent path.

The page may contain:

- Dynamic request identifiers.
- Timestamps.
- Random values.
- Session-specific information.

A simple exact text match may not identify every response as equivalent.

A reference response provides another way to identify similar fallback behavior.

The comparison is based on the application's response behavior, not on the filename alone.

## 11. Header-Based Filtering

HTTP response headers contain information about how the server handled a request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Server: nginx
Cache-Control: no-cache
X-Cache: fallback
```

Dirsearch provides header-based advanced matchers and filters.

### 11.1 Filter by Header Text

Use:

```bash
--filter-header
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-header "x-cache: fallback"
```

This filters responses whose headers contain the selected text.

Header text matching is case-insensitive.

### 11.2 Match by Header Text

Use:

```bash
--match-header
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-header "content-type: application/json"
```

This configures a matcher for responses with the specified header text.

### 11.3 Regular Expressions for Headers

Dirsearch also supports:

```bash
--match-header-regex
--filter-header-regex
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-header-regex "etag: .+"
```

This matches response headers using a regular expression.

Header matching is useful when response bodies are similar but header behavior differs.

## 12. Response-Time Filtering

Response time can provide another dimension for analysis.

For example:

| Path | Response time |
|---|---:|
| `/admin` | 120 ms |
| `/dashboard` | 180 ms |
| `/random-one` | 95 ms |
| `/random-two` | 1,800 ms |

Dirsearch provides:

```bash
--match-time
--filter-time
```

### 12.1 Match by Response Time

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-time ">100"
```

This configures a matcher for responses taking longer than the specified threshold.

### 12.2 Filter by Response Time

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-time ">2000"
```

This configures a filter for responses exceeding the specified elapsed-time threshold.

### 12.3 Important Considerations

Response time is affected by:

- Network latency.
- Server load.
- Application processing.
- Caching.
- Connection reuse.
- Temporary network conditions.

A slow response does not automatically indicate an interesting resource.

Use timing conditions as an additional analysis signal, not as proof of a particular application behavior.

## 13. Matcher and Filter Modes

When multiple advanced conditions are configured, Dirsearch provides operators for combining them.

The relevant options are:

```bash
--matcher-mode
--filter-mode
```

Both support:

```text
and
or
```

### 13.1 OR Mode

OR mode allows a response to satisfy any one of the configured conditions.

Conceptually:

```text
Condition A OR Condition B
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200 \
  --match-size 1000-5000 \
  --matcher-mode or
```

The matcher combines the configured conditions using OR logic.

### 13.2 AND Mode

AND mode requires all configured conditions to be satisfied.

Conceptually:

```text
Condition A AND Condition B
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200 \
  --match-size 1000-5000 \
  --matcher-mode and
```

This combines the status and size criteria using AND logic.

### 13.3 Matcher vs. Filter Mode

| Option | Controls |
|---|---|
| `--matcher-mode` | How multiple matcher conditions are combined. |
| `--filter-mode` | How multiple filter conditions are combined. |

Do not confuse the two.

A matcher determines which responses qualify for retention, while a filter determines which responses should be removed.

## 14. Wildcard and Soft-404 Calibration

Some web applications return misleading responses for nonexistent paths.

For example:

```text
/random-path-one → 200 OK
/random-path-two → 200 OK
/random-path-three → 200 OK
```

The application may be serving the same fallback page for every unknown path.

This behavior is commonly associated with soft-404 or wildcard responses.

Dirsearch performs automatic wildcard and soft-404 calibration.

You normally do not need to configure this manually.

### 14.1 Force Additional Calibration

Dirsearch provides:

```bash
--auto-calibration
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auto-calibration
```

This forces additional calibration samples from the beginning of the scan.

It can be useful when a target behaves unusually or produces noisy responses.

### 14.2 When Should You Use It?

Consider additional calibration when:

- The application returns similar responses for many nonexistent paths.
- Initial results contain suspiciously repetitive responses.
- The application uses custom fallback routing.
- Automatic calibration does not sufficiently characterize the target.

Calibration helps identify misleading responses, but it does not guarantee perfect classification.

## 15. Combining Advanced Filters

Advanced filtering becomes more useful when multiple response characteristics are considered together.

### Example Scenario

Suppose a local application has the following response behavior:

| Response | Status | Size | Header |
|---|---:|---:|---|
| Real dashboard | 200 | 4 KB | `content-type: text/html` |
| Fallback page | 200 | 1 KB | `x-cache: fallback` |
| Missing page | 404 | 800 B | `content-type: text/html` |
| Server error | 500 | 2 KB | `content-type: text/html` |

A filtering strategy could focus on successful responses while removing the known fallback header.

### Example Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200 \
  --filter-header "x-cache: fallback" \
  --matcher-mode and
```

This is an illustrative strategy.

Before using it, verify that the header actually distinguishes fallback responses from legitimate application resources.

### 15.1 A Better Filtering Process

Use the following sequence:

1. Run a baseline scan.
2. Identify repeated responses.
3. Inspect their status codes.
4. Compare response sizes.
5. Examine response bodies.
6. Review response headers.
7. Identify reliable differences.
8. Add one filter at a time.
9. Compare the filtered results with the baseline.
10. Confirm that important findings were not removed.

This approach makes filtering easier to understand and troubleshoot.

## 16. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A running local web application.
- A wordlist.
- Permission to inspect the application's responses.
- A terminal.

### Exercise 1 — Baseline Scan

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Record:

- Status codes.
- Response sizes.
- Redirect destinations.
- Repeated response patterns.

Do not apply advanced filters yet.

### Exercise 2 — Status Matching

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200-299
```

Questions:

1. Which status codes qualify?
2. How does this differ from ordinary status filtering?
3. Could a legitimate resource returning `403` be excluded?

### Exercise 3 — Response-Size Filtering

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-size 0
```

Questions:

1. Which responses are filtered?
2. Why might zero-length responses be relevant?
3. Could a valid endpoint legitimately return an empty body?

### Exercise 4 — Text and Regex Filtering

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-text "Page not found"
```

Then test:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --exclude-regex "^Page not found$"
```

Compare the results.

Questions:

1. What is the difference between text and regex matching?
2. Why can a regular expression be more flexible?
3. What risks come from overly broad patterns?

### Exercise 5 — Header Filtering

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --filter-header "x-cache: fallback"
```

Questions:

1. Which response header is being checked?
2. Why can headers help distinguish fallback responses?
3. What happens if the same header appears on legitimate resources?

### Exercise 6 — Matcher Modes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200 \
  --match-size 1000-5000 \
  --matcher-mode and
```

Then compare it with:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --match-status 200 \
  --match-size 1000-5000 \
  --matcher-mode or
```

Questions:

1. How does AND differ from OR?
2. Why can changing the matcher mode change the number of results?
3. Which mode is more restrictive in this example?

### Exercise 7 — Automatic Calibration

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auto-calibration
```

Compare the results with the baseline scan.

Questions:

1. Did calibration change the results?
2. Why might a custom error page cause misleading findings?
3. When might additional calibration be useful?

### Exercise 8 — Build a Filtering Strategy

Design a command for your local application that:

- Matches HTTP `200` responses.
- Filters a known fallback response header.
- Uses AND mode.
- Saves results as JSON.

Write the command and explain why each condition is included.

Do not invent filters without first observing the application's behavior.

## 17. Knowledge Check

### Questions

**1. What is the primary difference between matching and filtering?**

A. Matching selects qualifying responses; filtering removes responses.

B. Matching changes the wordlist; filtering changes the target.

C. They are identical.

D. Matching enables recursion.

**2. Which option matches response status codes?**

A. `--filter-size`

B. `--match-status`

C. `--exclude-text`

D. `--timeout`

**3. Which option filters responses using a regular expression?**

A. `--match-time`

B. `--filter-header`

C. `--filter-regex`

D. `--match-size`

**4. Which option matches response word counts?**

A. `--match-words`

B. `--match-lines`

C. `--filter-status`

D. `--exclude-redirect`

**5. What does `--matcher-mode and` mean?**

A. Any configured matcher condition can qualify.

B. All configured matcher conditions must be satisfied.

C. All responses are discarded.

D. Filtering is disabled.

**6. Which option controls the combination of filter conditions?**

A. `--matcher-mode`

B. `--filter-mode`

C. `--match-status`

D. `--auto-calibration`

**7. What does `--filter-header` inspect?**

A. Wordlist entries.

B. Response headers.

C. Request body files.

D. Target IP addresses.

**8. Which option forces additional wildcard calibration from the beginning?**

A. `--recursive`

B. `--auto-calibration`

C. `--find-backup`

D. `--save-response`

**9. Why should response-size filters be based on observed behavior?**

A. Legitimate resources can share response sizes.

B. Response size is always unique.

C. Response size cannot be measured.

D. It changes the HTTP method.

**10. What is the recommended filtering approach?**

A. Apply every available filter immediately.

B. Start with a baseline, identify response patterns, and add filters carefully.

C. Filter every `200` response.

D. Ignore response headers and content.

### Answer Key

1. **A** — Matching selects qualifying responses; filtering removes responses.
2. **B** — `--match-status` matches status codes.
3. **C** — `--filter-regex` filters response bodies using a regular expression.
4. **A** — `--match-words` matches word counts.
5. **B** — AND requires all configured matcher conditions.
6. **B** — `--filter-mode` controls filter-condition combination.
7. **B** — Header filtering examines response headers.
8. **B** — `--auto-calibration` forces additional calibration.
9. **A** — Legitimate resources may have identical response sizes.
10. **B** — Establish a baseline and add evidence-based filters.

## 18. Key Takeaways

- Advanced filtering helps reduce irrelevant scan results.
- Matching and filtering are different operations.
- Status codes, sizes, word counts, and line counts provide response characteristics.
- Text and regular expressions can identify repeated error messages.
- Redirect filters can remove known fallback destinations.
- Reference-response exclusion can help identify similar fallback responses.
- Header-based matching and filtering provide additional response information.
- Response-time conditions can be used as another analysis signal.
- Matcher and filter modes control how multiple conditions are combined.
- Dirsearch performs automatic wildcard and soft-404 calibration.
- `--auto-calibration` forces additional calibration samples from the beginning.
- Filters should be based on observed application behavior.
- Always compare filtered results with a baseline to avoid hiding valid findings.

## 19. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>