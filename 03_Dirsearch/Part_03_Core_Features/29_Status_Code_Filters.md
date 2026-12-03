

# 29. Status Code Filters

## Overview

HTTP status codes describe how a server responds to an HTTP request.

During directory and file discovery, Dirsearch may receive many different status codes. Some responses indicate accessible resources, while others may represent redirects, authentication requirements, access restrictions, or missing resources.

Dirsearch provides two options for filtering results by HTTP status code:

- `-i` / `--include-status`
- `-x` / `--exclude-status`

This lesson covers:

- Understanding HTTP status codes.
- Including specific status codes in scan results.
- Excluding unwanted status codes.
- Using individual codes and ranges.
- Combining status filters with other scanning options.
- Distinguishing result filtering from recursion filtering.

> **Lab safety:** Perform the exercises against your own local application or an explicitly authorized target.

## 1. Understanding HTTP Status Codes

An HTTP response contains a status code that communicates the result of a request.

For example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

The status code is:

```text
200
```

HTTP status codes are divided into five main categories.

| Range | Category | Description |
|---|---|---|
| 1xx | Informational | The request is being processed |
| 2xx | Success | The request was successfully received and processed |
| 3xx | Redirection | Further action or redirection is required |
| 4xx | Client Error | The request has an issue or cannot be fulfilled |
| 5xx | Server Error | The server encountered an error |

### Common status codes during directory discovery

| Status | Meaning | Possible interpretation |
|---|---|---|
| 200 | OK | Resource returned successfully |
| 201 | Created | Resource was created |
| 204 | No Content | Request succeeded without a response body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 307 | Temporary Redirect | Temporary redirect preserving the request method |
| 401 | Unauthorized | Authentication is required or invalid |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | HTTP method is not supported |
| 429 | Too Many Requests | Rate limiting may be active |
| 500 | Internal Server Error | Server encountered an internal error |
| 503 | Service Unavailable | Service is temporarily unavailable |

**Important:** A status code alone does not prove whether a path contains an interesting resource.

For example, a `403` response may indicate that a resource exists but access is restricted. A `200` response may also contain a generic error page.

Always consider response content, size, redirects, and application behavior.

## 2. Including Status Codes

Dirsearch provides:

```bash
-i
```

or:

```bash
--include-status
```

This option specifies which HTTP status codes should be included in scan results.

**Basic syntax:**

```bash
--include-status CODE_1,CODE_2
```

### Example: Include HTTP 200

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200
```

This configuration selects responses with status code `200`.

### Example: Include multiple status codes

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200,301,403
```

The selected status codes are:

- `200`
- `301`
- `403`

### When is inclusion useful?

You may want to include specific response codes when:

- You are interested in successfully returned resources.
- You want to investigate redirects.
- You want to identify restricted resources.
- You want to reduce unrelated output.

For example, including `200` and `403` can help identify both accessible and access-restricted paths.

## 3. Excluding Status Codes

Dirsearch also provides:

```bash
-x
```

or:

```bash
--exclude-status
```

This option specifies which HTTP status codes should be excluded from scan results.

**Basic syntax:**

```bash
--exclude-status CODE_1,CODE_2
```

### Example: Exclude HTTP 404

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 404
```

Responses with status code `404` are excluded from the results.

### Example: Exclude multiple status codes

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 404,500,503
```

This excludes:

- `404`
- `500`
- `503`

### When is exclusion useful?

Exclusion is useful when:

- A target generates many irrelevant responses.
- You want to remove common missing-resource responses.
- You want to focus on specific response categories.
- You want cleaner scan output.

**Important:** Excluding a status code filters matching results. It does not mean Dirsearch stops sending requests that produce that status code.

## 4. Using Status Code Ranges

Dirsearch supports status code ranges.

You do not have to specify every individual status code.

### Example: Include all successful responses

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200-299
```

This selects the `2xx` range.

### Example: Include redirects

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 300-399
```

This selects the `3xx` range.

### Example: Exclude client and server errors

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 400-599
```

This excludes responses in the `4xx` and `5xx` ranges.

### Combining individual codes and ranges

You can combine individual codes and ranges using commas.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200,300-399,403
```

This selects:

- `200`
- All codes from `300` through `399`
- `403`

### Range syntax summary

| Expression | Meaning |
|---|---|
| `200` | Only status 200 |
| `200,403` | Status 200 and 403 |
| `200-299` | All codes from 200 through 299 |
| `300-399` | All codes from 300 through 399 |
| `200,300-399,403` | Individual codes combined with a range |

## 5. Include vs. Exclude

Both options filter scan results, but they express different selection rules.

| Feature | `--include-status` | `--exclude-status` |
|---|---|---|
| Purpose | Select status codes to include | Select status codes to exclude |
| Short option | `-i` | `-x` |
| Accepts individual codes | Yes | Yes |
| Accepts ranges | Yes | Yes |
| Filters displayed results | Yes | Yes |

### Example comparison

Suppose a scan produces these responses:

```text
/admin/          200
/login/          301
/config/         403
/backup/         404
/api/            500
```

Using:

```bash
--include-status 200,301,403
```

The selected results are:

```text
/admin/          200
/login/          301
/config/         403
```

Using:

```bash
--exclude-status 404,500
```

The selected results are also:

```text
/admin/          200
/login/           301
/config/         403
```

The examples produce the same selection, but the filtering rules are expressed differently.

## 6. Status Filtering vs. Recursion Filtering

Dirsearch has another option:

```bash
--recursion-status
```

This option belongs to recursive scanning.

It determines which response status codes qualify paths for recursive scanning.

It is not the same as `--include-status` or `--exclude-status`.

### Comparison

| Option | Purpose |
|---|---|
| `--include-status` | Selects status codes included in scan results |
| `--exclude-status` | Removes selected status codes from scan results |
| `--recursion-status` | Controls which responses qualify for recursive scanning |

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --recursion-status 200-399 \
  --exclude-status 404
```

This configuration:

- Enables recursive scanning.
- Uses `200-399` as the recursion status range.
- Excludes `404` responses from scan results.

Remember that recursion eligibility and result filtering are separate concerns.

## 7. Combining Status Filters with Other Options

Status filters can be combined with other Dirsearch features.

### Example A — Status filtering with extensions

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -e php,html,js \
  --include-status 200,403
```

This scans the selected extensions and includes the specified status codes.

### Example B — Exclude missing resources

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 404
```

This removes `404` responses from the results.

### Example C — Combine status and size filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 404 \
  --exclude-sizes 0B,1KB
```

This combines status-code filtering with response-size filtering.

The size filter is covered in detail in the next lesson.

### Example D — Combine status filtering with recursion

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200-399 \
  --exclude-status 404
```

This configuration controls both recursive discovery and result filtering.

## 8. Important Considerations

### 8.1 A 403 response is not necessarily uninteresting

A `403 Forbidden` response may indicate that a path exists but access is restricted.

Do not automatically discard every `403` response during an authorized assessment.

### 8.2 A 200 response does not always indicate a valid resource

Some applications return the same HTTP `200` response for:

- Existing pages.
- Missing pages.
- Generic application errors.

This behavior is sometimes called a soft 404.

Response analysis is therefore important.

### 8.3 Redirects may contain useful information

A `301` or `302` response may reveal:

- Canonical paths.
- Login pages.
- Authentication workflows.
- Alternative application locations.

Filtering all redirects can remove useful information.

### 8.4 Filtering does not reduce all network activity

Status filters affect result selection. They should not be confused with rate limiting or request generation controls.

If you want to control request volume, study:

- `--max-rate`
- `--delay`
- `-t` / `--threads`

These options are covered in the concurrency and rate-control lesson.

## 9. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local application that returns different HTTP status codes for different paths.

Example:

| Path | Expected status |
|---|---:|
| `/public/` | 200 |
| `/redirect/` | 301 |
| `/private/` | 403 |
| `/missing/` | 404 |
| `/error/` | 500 |

The exact responses depend on your local application's configuration.

### Exercise 1 — Inspect normal results

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080
```

Tasks:

1. Observe the returned status codes.
2. Identify successful responses.
3. Identify redirects and errors.
4. Explain why different status codes matter during discovery.

### Exercise 2 — Include selected status codes

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200,301,403
```

Tasks:

1. Identify the selected status codes.
2. Compare the output with Exercise 1.
3. Explain why `403` may be useful during discovery.

### Exercise 3 — Exclude missing resources

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --exclude-status 404
```

Tasks:

1. Identify which responses are excluded.
2. Explain whether Dirsearch still sends requests that return `404`.
3. Compare the resulting output with Exercise 1.

### Exercise 4 — Use status code ranges

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --include-status 200-299,300-399
```

Tasks:

1. Explain the meaning of both ranges.
2. Identify which status categories are selected.
3. Explain why range syntax is useful.

### Exercise 5 — Combine recursion and status filtering

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -r \
  --recursion-status 200-399 \
  --exclude-status 404
```

Tasks:

1. Explain the purpose of `--recursion-status`.
2. Explain the purpose of `--exclude-status`.
3. Describe the difference between recursion eligibility and result filtering.

## 10. Knowledge Check

**Question 1**

Which option includes specific HTTP status codes in scan results?

A. `--exclude-status`

B. `--include-status`

C. `--recursion-status`

D. `--max-recursion-depth`

**Question 2**

Which short option corresponds to `--exclude-status`?

A. `-i`

B. `-r`

C. `-x`

D. `-e`

**Question 3**

What does the following expression represent?

```bash
--include-status 200-299
```

A. All 2xx status codes.

B. All 3xx status codes.

C. Only status 200.

D. All 4xx status codes.

**Question 4**

What does a `403 Forbidden` response generally indicate?

A. The server successfully created a resource.

B. Access to the requested resource is denied.

C. The server is permanently unavailable.

D. The resource was deleted.

**Question 5**

Does `--exclude-status 404` prevent Dirsearch from sending requests that return 404?

A. Yes.

B. No.

**Question 6**

Which option controls the status codes that qualify paths for recursive scanning?

A. `--include-status`

B. `--exclude-status`

C. `--recursion-status`

D. `--exclude-sizes`

**Question 7**

Why should a `200` response be analyzed beyond its status code?

A. It always indicates a valid resource.

B. It may contain a generic error page or soft-404 response.

C. It always indicates authentication is required.

D. It means the server has stopped responding.

## 11. Answer Key

1. **B** — `--include-status` selects status codes to include.
2. **C** — `-x` is the short option for `--exclude-status`.
3. **A** — `200-299` represents the 2xx status code range.
4. **B** — A 403 response indicates that access is denied.
5. **B** — The option filters results; it does not prevent the requests from being sent.
6. **C** — `--recursion-status` controls recursive scanning eligibility.
7. **B** — A 200 response may still contain generic error content.

## 12. Key Takeaways

- HTTP status codes describe server responses.
- `-i` / `--include-status` selects status codes to include.
- `-x` / `--exclude-status` removes selected status codes from results.
- Both options support individual codes and ranges.
- A `403` response may reveal a restricted resource.
- A `200` response does not always indicate a valid resource.
- `--recursion-status` controls recursive scanning eligibility, not ordinary result filtering.
- Status filtering does not replace response-content analysis.
- Filtering results is different from reducing request volume.

## 13. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

