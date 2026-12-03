# Status and Response Filters

## 1. Overview

Dirsearch uses HTTP responses to identify potentially interesting web resources.

However, not every response represents a useful discovery. Web applications may return:

- `200 OK` for existing resources.
- `301` or `302` for redirected resources.
- `403 Forbidden` for restricted resources.
- `404 Not Found` for missing resources.
- Identical response pages for different nonexistent paths.

Dirsearch provides filtering options to reduce irrelevant results and improve scan accuracy.

This reference covers:

- HTTP status code filtering.
- Response size filtering.
- Response text filtering.
- Regular expression filtering.
- Redirect filtering.
- Response comparison.
- Automatic wildcard and soft-404 calibration.
- Advanced response matching and filtering.

## 2. Quick Reference

| Option | Description |
|---|---|
| `-i`, `--include-status` | Include selected HTTP status codes |
| `-x`, `--exclude-status` | Exclude selected HTTP status codes |
| `--exclude-sizes` | Exclude responses with specified sizes |
| `--min-response-size` | Set minimum response size |
| `--max-response-size` | Set maximum response size |
| `--exclude-text` | Exclude responses containing specified text |
| `--exclude-regex` | Exclude responses matching a regular expression |
| `--exclude-redirect` | Exclude responses based on redirect destinations |
| `--exclude-response` | Exclude responses matching a reference response |
| `--auto-calibration` | Force additional wildcard and soft-404 calibration |
| `--match-status` | Match selected HTTP status codes |
| `--filter-regex` | Filter responses using a regular expression |
| `--filter-header` | Filter responses using response header text |
| `--match-header-regex` | Match response headers using a regular expression |

## 3. HTTP Status Code Filtering

HTTP status codes describe how a server handled an HTTP request.

Dirsearch can include or exclude results based on their response status codes.

### 3.1 Include Status Codes

Use `-i` or `--include-status` to specify status codes that should be included.

Syntax:

```text
-i CODES
--include-status CODES
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200
```

This includes responses with status code `200`.

### 3.2 Include Multiple Status Codes

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200,301,302,403
```

### 3.3 Include Status Code Ranges

Status code ranges can also be specified.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200-299,301-302
```

### 3.4 Exclude Status Codes

Use `-x` or `--exclude-status` to exclude selected response status codes.

Syntax:

```text
-x CODES
--exclude-status CODES
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -x 404
```

### 3.5 Exclude Multiple Status Codes

```bash
python3 dirsearch.py \
  -u https://example.com \
  -x 404,500,502,503
```

### 3.6 Exclude Status Code Ranges

```bash
python3 dirsearch.py \
  -u https://example.com \
  -x 400-499,500-599
```

### 3.7 Include vs. Exclude

| Option | Behavior |
|---|---|
| `-i 200` | Include status `200` |
| `-x 404` | Exclude status `404` |
| `-i 200,403` | Include `200` and `403` |
| `-x 400-499` | Exclude client error responses |

Use one or the other according to the desired result set. Avoid assuming that combining include and exclude filters produces a particular precedence without checking the installed version.

## 4. Response Size Filtering

Different paths may return responses with identical or similar sizes.

Response size filtering can help remove repetitive responses.

Dirsearch supports:

- Excluding specific response sizes.
- Setting a minimum response size.
- Setting a maximum response size.

### 4.1 Exclude Specific Sizes

Option:

```text
--exclude-sizes SIZES
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-sizes 123B,4KB
```

Responses matching the specified sizes are excluded.

### 4.2 Minimum Response Size

Option:

```text
--min-response-size SIZE
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --min-response-size 100B
```

This sets a minimum response size threshold.

### 4.3 Maximum Response Size

Option:

```text
--max-response-size SIZE
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-response-size 2MB
```

This sets a maximum response size threshold.

### 4.4 Supported Size Units

Dirsearch accepts raw byte values and readable size units.

| Unit | Meaning |
|---|---|
| `B` | Bytes |
| `KB` | Kilobytes |
| `MB` | Megabytes |
| `GB` | Gigabytes |

Examples:

```text
100
100B
4KB
2MB
1GB
```

### 4.5 Combined Size Filtering

```bash
python3 dirsearch.py \
  -u https://example.com \
  --min-response-size 100B \
  --max-response-size 2MB \
  --exclude-sizes 123B,4KB
```

### Important Notes

- Response size alone does not establish whether a resource is valid.
- A legitimate page can be small.
- A custom error page can be large.
- Dynamic content may produce different response sizes.
- Size filters should be based on observed response behavior.

## 5. Response Text Filtering

Some applications return recognizable text in their error or fallback pages.

Use `--exclude-text` to exclude responses containing specified text.

### Option

```text
--exclude-text TEXT
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-text "403 Forbidden"
```

Responses containing the specified text are excluded.

### Multiple Text Filters

The option can be repeated.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-text "Page not found" \
  --exclude-text "Access denied"
```

### When to Use

Text filtering is useful when:

- The application returns a recognizable error message.
- Missing resources share a common response message.
- A custom error page contains predictable text.
- Response sizes are not sufficient to distinguish results.

## 6. Regular Expression Filtering

Regular expressions allow more flexible response matching.

Use `--exclude-regex` to exclude responses matching a regular expression.

### Option

```text
--exclude-regex REGEX
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-regex "^Error$"
```

### Example: Match a Common Error Message

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-regex "Page not found|Resource unavailable"
```

### Example: Match Numeric Error Identifiers

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-regex "Error [0-9]{3}"
```

### Common Regex Elements

| Expression | Meaning |
|---|---|
| `.` | Any character except newline by default |
| `.*` | Zero or more characters |
| `^` | Beginning of a string |
| `$` | End of a string |
| `[0-9]` | Any digit |
| `[a-z]` | Lowercase letter |
| `\d` | Digit |
| `\s` | Whitespace |
| `a|b` | Either expression |
| `+` | One or more occurrences |
| `*` | Zero or more occurrences |

Regular expression behavior depends on the expression and the data being matched.

## 7. Redirect Filtering

Some web applications redirect nonexistent or restricted paths to a common destination.

Use `--exclude-redirect` to exclude responses based on redirect destinations.

### Option

```text
--exclude-redirect VALUE
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-redirect "https://example.com/login"
```

### Example: Wildcard Pattern

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-redirect "https://(.*).example.com/*"
```

### Why Redirect Filtering Matters

Consider the following responses:

```text
/admin
    -> 302 /login

/random-path
    -> 302 /login

/nonexistent
    -> 302 /login
```

If many unrelated paths redirect to the same login page, the results may contain noise.

Redirect filtering helps remove responses matching the specified redirect pattern.

## 8. Response Comparison

Dirsearch provides `--exclude-response` to exclude responses based on the content of a reference path.

### Option

```text
--exclude-response PATH
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-response /error.html
```

This uses the response from the specified path as a reference for excluding matching responses.

### When to Use

Response comparison is useful when:

- The application has a custom error page.
- Missing paths return a consistent fallback response.
- Status codes differ but response content remains similar.
- Simple status or size filtering is insufficient.

The reference path should represent the unwanted response pattern, not a resource you intend to discover.

## 9. Wildcard and Soft-404 Calibration

Some web applications return successful status codes for nonexistent paths.

For example:

```text
Request:
GET /this-path-does-not-exist

Response:
HTTP/1.1 200 OK
```

This can make ordinary status code filtering unreliable.

### 9.1 Wildcard Responses

A wildcard response occurs when an application returns a similar response for many unrelated paths.

Example:

```text
/random-one     -> 200 OK
/random-two     -> 200 OK
/not-existing   -> 200 OK
```

All three paths may return the same generic page.

### 9.2 Soft-404 Responses

A soft-404 occurs when a nonexistent resource returns a response that does not use the normal HTTP `404` status code.

Example:

```text
GET /missing-page

HTTP/1.1 200 OK

<html>
  <h1>Page Not Found</h1>
</html>
```

The status code is `200`, but the content indicates that the resource does not exist.

### 9.3 Automatic Calibration

Dirsearch automatically performs wildcard and soft-404 calibration.

Normally, additional manual calibration is unnecessary.

### 9.4 Force Additional Calibration

Use:

```text
--auto-calibration
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

This forces extra calibration samples from the beginning of the scan.

### When to Use

Consider enabling additional calibration when:

- The target returns highly repetitive responses.
- Many nonexistent paths appear to return valid results.
- The application uses custom error handling.
- Normal automatic calibration does not adequately identify the response pattern.

## 10. Advanced Matching and Filtering

Dirsearch also provides opt-in advanced response matching and filtering controls.

### 10.1 Match Status

Option:

```text
--match-status CODES
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-status 200-299
```

This selects responses matching the specified status codes or ranges.

### 10.2 Filter by Regular Expression

Option:

```text
--filter-regex REGEX
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --filter-regex "not found"
```

This applies regular expression filtering to response content.

### 10.3 Filter by Response Header Text

Option:

```text
--filter-header HEADER
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --filter-header "x-cache: fallback"
```

Header text matching is case-insensitive.

### 10.4 Match Response Header Regex

Option:

```text
--match-header-regex REGEX
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-header-regex "etag: W/.+"
```

This uses a regular expression to match response header content.

### Important Distinction

Advanced matching and filtering options are opt-in controls. They provide additional response-selection behavior beyond the traditional exclusion filters.

Use them when you have a specific response pattern to identify.

## 11. Practical Filtering Workflows

### Workflow 1: Include Only Successful Responses

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200
```

### Workflow 2: Exclude Common Error Responses

```bash
python3 dirsearch.py \
  -u https://example.com \
  -x 404,500,502,503
```

### Workflow 3: Exclude Repetitive Response Sizes

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-sizes 123B,4KB
```

### Workflow 4: Exclude Error Messages

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-text "Page not found" \
  --exclude-text "Access denied"
```

### Workflow 5: Exclude Custom Error Responses

```bash
python3 dirsearch.py \
  -u https://example.com \
  --exclude-response /error.html
```

### Workflow 6: Improve Wildcard Detection

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

### Workflow 7: Combine Multiple Filters

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200,301,302,403 \
  --exclude-sizes 123B,4KB \
  --exclude-text "Page not found" \
  --auto-calibration
```

Use combined filters carefully. Overly restrictive conditions can hide legitimate discoveries.

## 12. Common Mistakes

### Mistake 1: Assuming Every HTTP 200 Response Is Valid

An application may return a generic fallback page with status `200`.

**Correction:** Review response content and use automatic calibration when necessary.

### Mistake 2: Filtering Only by Status Code

Two responses with the same status code may have completely different meanings.

**Correction:** Combine status filtering with response size, text, or content-based filtering.

### Mistake 3: Using Incorrect Size Units

Incorrect:

```text
--exclude-sizes 4K
```

Recommended:

```text
--exclude-sizes 4KB
```

Use the documented units: `B`, `KB`, `MB`, and `GB`.

### Mistake 4: Writing an Incorrect Regular Expression

Incorrect:

```text
--exclude-regex "["
```

This is an incomplete regular expression.

**Correction:** Test regular expressions independently before using them in a scan.

### Mistake 5: Overusing Exclusion Filters

A legitimate endpoint may return the same response size or text as an error page.

**Correction:** Validate filtering rules against known valid resources.

### Mistake 6: Confusing Recursion Status with Result Filtering

`--recursion-status` determines which responses trigger recursive scanning.

`--include-status` and `--exclude-status` control result status selection.

These options serve different purposes.

### Mistake 7: Assuming Calibration Is Always Perfect

Dynamic applications may return different responses for the same nonexistent path.

**Correction:** Review suspicious results manually and compare multiple responses.

## 13. Filter Option Comparison

| Requirement | Option |
|---|---|
| Include selected status codes | `-i` |
| Exclude selected status codes | `-x` |
| Exclude specific response sizes | `--exclude-sizes` |
| Set minimum response size | `--min-response-size` |
| Set maximum response size | `--max-response-size` |
| Exclude response text | `--exclude-text` |
| Exclude matching response regex | `--exclude-regex` |
| Exclude redirect destinations | `--exclude-redirect` |
| Compare against a reference response | `--exclude-response` |
| Force extra calibration | `--auto-calibration` |
| Match status codes | `--match-status` |
| Filter response content by regex | `--filter-regex` |
| Filter response headers by text | `--filter-header` |
| Match response headers by regex | `--match-header-regex` |

## 14. Quick Reference

```bash
# Include status codes
python3 dirsearch.py -u https://example.com \
  -i 200,301,302

# Exclude status codes
python3 dirsearch.py -u https://example.com \
  -x 404,500-599

# Exclude response sizes
python3 dirsearch.py -u https://example.com \
  --exclude-sizes 123B,4KB

# Minimum response size
python3 dirsearch.py -u https://example.com \
  --min-response-size 100B

# Maximum response size
python3 dirsearch.py -u https://example.com \
  --max-response-size 2MB

# Exclude response text
python3 dirsearch.py -u https://example.com \
  --exclude-text "Page not found"

# Exclude response regex
python3 dirsearch.py -u https://example.com \
  --exclude-regex "^Error$"

# Exclude redirect destination
python3 dirsearch.py -u https://example.com \
  --exclude-redirect "/login"

# Exclude reference response
python3 dirsearch.py -u https://example.com \
  --exclude-response /error.html

# Force additional calibration
python3 dirsearch.py -u https://example.com \
  --auto-calibration

# Match status codes
python3 dirsearch.py -u https://example.com \
  --match-status 200-299

# Filter response content
python3 dirsearch.py -u https://example.com \
  --filter-regex "not found"

# Filter response headers
python3 dirsearch.py -u https://example.com \
  --filter-header "x-cache: fallback"

# Match response header regex
python3 dirsearch.py -u https://example.com \
  --match-header-regex "etag: W/.+"
```

## 15. Important Notes

- Status codes describe server responses, not necessarily resource validity.
- Response size filtering is useful for identifying repetitive responses.
- Text and regular expression filters help identify common error pages.
- Redirect filtering can reduce noise from shared redirect destinations.
- Response comparison can help identify custom fallback pages.
- Dirsearch automatically performs wildcard and soft-404 calibration.
- `--auto-calibration` forces additional calibration samples.
- Advanced matching and filtering options provide more precise response selection.
- Always validate filter behavior against known resources.

## 16. Official References

- [Dirsearch Usage Guide — Filters](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>