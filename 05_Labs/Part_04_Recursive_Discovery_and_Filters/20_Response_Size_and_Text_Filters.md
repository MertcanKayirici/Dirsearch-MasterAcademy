# Lab 20 — Response Size and Text Filters

## 1. Lab Overview

In this lab, you will learn how to filter HTTP responses based on their size and content using Dirsearch.

During content discovery, different paths may return responses that look different in the URL but contain almost identical content.

For example:

```text
/admin/              200
/dashboard/          200
/config/             200
/random-page/        200
```

At first glance, these paths appear to be valid resources.

However, the application might return the same generic page for every requested path. This behavior can produce misleading results.

Response filtering helps identify and remove repetitive or irrelevant responses.

Dirsearch provides several options for this purpose:

- `--exclude-sizes`
- `--min-response-size`
- `--max-response-size`
- `--exclude-text`
- `--exclude-regex`

You will learn how to measure response sizes, identify repeated response content, apply filters, and verify the results.

**Difficulty:** Intermediate

**Estimated Time:** 45–60 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 16 — Recursive Scanning
- Lab 19 — Status Code Filtering

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Understand HTTP response size.
2. Explain why response size matters during content discovery.
3. Use `--exclude-sizes` to remove responses of specific sizes.
4. Use `--min-response-size` to define a minimum response size.
5. Use `--max-response-size` to define a maximum response size.
6. Use `--exclude-text` to filter responses containing specific text.
7. Use `--exclude-regex` to filter responses using regular expressions.
8. Compare response sizes and content.
9. Establish a response baseline.
10. Verify filtering results manually with curl.

---

## 3. Understanding HTTP Response Size

When a web server responds to an HTTP request, it can return:

- HTTP status code.
- Response headers.
- Response body.

The response body contains the actual content returned by the server.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 45

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

The response body has a measurable size.

Dirsearch can use response size as a filtering condition.

### Why Does Response Size Matter?

Consider an application that returns the same generic page for every nonexistent path.

Example:

```text
/random-page/       200
/unknown/           200
/not-found/         200
/missing/           200
```

All four requests might return the same HTML page.

If their response bodies have identical sizes, response size can help identify these repetitive responses.

However, equal response size does not prove that two responses contain identical content.

Different pages can have the same size, and similar pages can have different sizes.

Always combine size analysis with content inspection.

---

## 4. Understanding the Response Size Filters

Dirsearch provides three important response size options.

| Option | Purpose |
|---|---|
| `--exclude-sizes` | Excludes responses matching specified sizes. |
| `--min-response-size` | Sets the minimum response size to retain. |
| `--max-response-size` | Sets the maximum response size to retain. |

### Supported Size Units

The current Dirsearch usage guide supports:

| Unit | Meaning |
|---|---|
| `B` | Bytes |
| `KB` | Kilobytes |
| `MB` | Megabytes |
| `GB` | Gigabytes |

You can also provide a raw byte value without a suffix.

Examples:

```text
120
512B
2KB
1MB
```

### Important

Response size filters operate on response size, not the HTTP status code.

For example, two responses can both return HTTP 200 but have completely different body sizes.

---

## 5. Understanding `--exclude-sizes`

This option excludes responses matching specific sizes.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --exclude-sizes SIZE
```

### Example — Exclude a Response Size

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-sizes 512B
```

Responses matching the specified size are excluded.

### Example — Exclude Multiple Sizes

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-sizes 512B,1KB,2KB
```

This excludes responses matching the listed sizes.

### Example — Exclude a Raw Byte Size

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-sizes 1024
```

The value `1024` represents a size in bytes.

### When Should You Use It?

Use `--exclude-sizes` when you have identified a response size that repeatedly appears for irrelevant or generic responses.

Do not guess the size. Measure the actual response first.

---

## 6. Understanding `--min-response-size`

This option defines the minimum response size to retain.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --min-response-size SIZE
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --min-response-size 100B
```

This sets a minimum response size of 100 bytes.

Responses smaller than the configured minimum are excluded.

### Practical Scenario

Imagine an application returns:

| Path | Response Size |
|---|---:|
| `/admin/` | 150 B |
| `/api/` | 800 B |
| `/backup/` | 45 B |
| `/assets/` | 1200 B |

Using:

```bash
--min-response-size 100B
```

The `/backup/` response would be below the configured minimum.

### Important Considerations

- Small responses can still contain important information.
- API endpoints can legitimately return short JSON responses.
- Empty responses may be meaningful.
- A minimum size should be selected according to the target application.

Do not automatically assume that small responses are irrelevant.

---

## 7. Understanding `--max-response-size`

This option defines the maximum response size to retain.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --max-response-size SIZE
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --max-response-size 5KB
```

This sets the maximum response size to 5 KB.

Responses larger than the configured maximum are excluded.

### Practical Scenario

Imagine an application returns:

| Path | Response Size |
|---|---:|
| `/admin/` | 1 KB |
| `/api/` | 2 KB |
| `/backup/` | 15 KB |
| `/assets/` | 3 KB |

Using:

```bash
--max-response-size 5KB
```

The `/backup/` response would exceed the configured maximum.

### When Should You Use It?

A maximum response size can help when:

- The target returns very large generic pages.
- You want to focus on smaller responses.
- Large responses are not relevant to your current assessment.
- You need to reduce noise in a specific scan.

Remember that large responses can also contain valuable information.

---

## 8. Combining Response Size Filters

You can combine minimum and maximum response size options.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --min-response-size 100B \
  --max-response-size 5KB
```

This defines a response size interval.

The intended selection is:

```text
100 bytes <= response size <= 5 KB
```

Responses outside the configured interval are excluded.

### Comparison

| Option | Example | Effect |
|---|---|---|
| `--exclude-sizes` | `512B,1KB` | Excludes specific sizes. |
| `--min-response-size` | `100B` | Excludes responses below the minimum. |
| `--max-response-size` | `5KB` | Excludes responses above the maximum. |
| Combined | `100B` and `5KB` | Keeps responses within the configured size limits. |

### Example — Combined Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-sizes 512B,1KB \
  --min-response-size 100B \
  --max-response-size 5KB
```

This combines exact-size exclusions with minimum and maximum size boundaries.

---

## 9. Understanding `--exclude-text`

Response size is not the only way to identify irrelevant responses.

Sometimes different responses have different sizes but contain the same error message.

Dirsearch provides:

```text
--exclude-text
```

This option excludes responses containing specified text.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --exclude-text "TEXT"
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-text "Page Not Found"
```

Responses containing the specified text are excluded.

### Example — Exclude a Generic Error Message

Imagine the application returns:

```html
<html>
<body>
<h1>Application Error</h1>
<p>The requested page does not exist.</p>
</body>
</html>
```

You can filter responses containing:

```text
Application Error
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-text "Application Error"
```

### Example — Repeating the Option

You can specify multiple text exclusions by repeating the option:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-text "Page Not Found" \
  --exclude-text "Application Error"
```

This allows you to exclude responses containing either configured text.

### Important Considerations

- Choose text that reliably identifies the unwanted response.
- Generic words may also appear on legitimate pages.
- Text matching is different from regular expression matching.
- Inspect the actual response body before creating a filter.

---

## 10. Understanding `--exclude-regex`

Sometimes a response contains variable text.

For example:

```text
Error: Resource not found - Request ID 12345
```

Another response might contain:

```text
Error: Resource not found - Request ID 67890
```

The request ID changes, but the rest of the message remains the same.

A regular expression can match the shared pattern.

Dirsearch provides:

```text
--exclude-regex
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --exclude-regex "REGULAR_EXPRESSION"
```

### Example — Match an Exact Error Message

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-regex "^Error$"
```

This excludes responses whose matched content satisfies the expression.

### Example — Match a Variable Request ID

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/status-wordlist.txt \
  --exclude-regex "Request ID [0-9]+"
```

The expression matches text such as:

```text
Request ID 12345
Request ID 67890
Request ID 10001
```

### Common Regular Expression Elements

| Expression | Meaning |
|---|---|
| `.` | Matches any character except a newline by default. |
| `*` | Matches zero or more repetitions of the preceding expression. |
| `+` | Matches one or more repetitions of the preceding expression. |
| `[0-9]` | Matches one digit. |
| `[a-z]` | Matches a lowercase letter. |
| `^` | Matches the beginning of the input. |
| `$` | Matches the end of the input. |
| `\d` | Matches a digit. |
| `\s` | Matches whitespace. |

### Important

Regular expressions can be too broad.

For example:

```text
Error
```

might match both generic error pages and legitimate application content.

Use a specific expression and verify the results.

---

## 11. Preparing the Training Environment

For this lab, you will create a small local application that returns different response bodies and sizes.

This gives you predictable responses to compare and filter.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/response-filter-lab
cd ~/dirsearch-labs/response-filter-lab
```

Create:

```text
server.py
```

Add the following Python code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class TrainingHandler(BaseHTTPRequestHandler):

    def send_page(self, status, body):
        body_bytes = body.encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body_bytes)))
        self.end_headers()

        if self.command != "HEAD":
            self.wfile.write(body_bytes)

    def do_GET(self):
        path = self.path.split("?")[0]

        if path == "/":
            self.send_page(
                200,
                "<html><body><h1>Training Portal</h1></body></html>"
            )

        elif path == "/admin/":
            self.send_page(
                200,
                "<html><body><h1>Admin Dashboard</h1></body></html>"
            )

        elif path == "/api/":
            self.send_page(
                200,
                "<html><body><h1>API Documentation</h1></body></html>"
            )

        elif path == "/backup/":
            self.send_page(
                200,
                "<html><body><h1>Backup Archive</h1></body></html>"
            )

        elif path == "/small/":
            self.send_page(
                200,
                "OK"
            )

        elif path == "/error/":
            self.send_page(
                200,
                "<html><body><h1>Application Error</h1>"
                "<p>The requested resource is unavailable.</p></body></html>"
            )

        elif path == "/error-123/":
            self.send_page(
                200,
                "<html><body><h1>Application Error</h1>"
                "<p>Request ID 123</p></body></html>"
            )

        elif path == "/error-456/":
            self.send_page(
                200,
                "<html><body><h1>Application Error</h1>"
                "<p>Request ID 456</p></body></html>"
            )

        elif path == "/large/":
            self.send_page(
                200,
                "<html><body><h1>Large Response</h1>"
                + ("TRAINING DATA " * 200)
                + "</body></html>"
            )

        else:
            self.send_page(
                404,
                "<html><body><h1>Page Not Found</h1></body></html>"
            )

    def do_HEAD(self):
        self.do_GET()

    def log_message(self, format, *args):
        print(f"[{self.command}] {self.path}")


server = HTTPServer(("127.0.0.1", 8000), TrainingHandler)

print("Response filtering lab server running at http://127.0.0.1:8000")

server.serve_forever()
```

### Understanding the Training Endpoints

| Endpoint | Response | Purpose |
|---|---|---|
| `/` | Training Portal | Baseline |
| `/admin/` | Admin Dashboard | Normal response |
| `/api/` | API Documentation | Normal response |
| `/backup/` | Backup Archive | Normal response |
| `/small/` | `OK` | Small response |
| `/error/` | Application Error | Text filtering |
| `/error-123/` | Application Error + Request ID | Regex filtering |
| `/error-456/` | Application Error + Request ID | Regex filtering |
| `/large/` | Large Response | Maximum size filtering |
| Other paths | Page Not Found | Generic 404 response |

All endpoints are intentionally designed for local training.

---

## 12. Start the Training Server

Start the server:

```bash
cd ~/dirsearch-labs/response-filter-lab
python3 server.py
```

Keep this terminal open.

Target:

```text
http://127.0.0.1:8000/
```

Open another terminal.

### Verify the Endpoints

Test a normal response:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Test a small response:

```bash
curl -i http://127.0.0.1:8000/small/
```

Test an error response:

```bash
curl -i http://127.0.0.1:8000/error/
```

Test a large response:

```bash
curl -i http://127.0.0.1:8000/large/
```

Test a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/does-not-exist/
```

Observe the response bodies and headers.

---

## 13. Prepare a Wordlist

Create:

```text
~/dirsearch-labs/response-wordlist.txt
```

Add:

```text
admin/
api/
backup/
small/
error/
error-123/
error-456/
large/
missing/
unknown/
```

Inspect the file:

```bash
cat ~/dirsearch-labs/response-wordlist.txt
```

This wordlist includes:

- Normal responses.
- Small responses.
- Error-related responses.
- A large response.
- Nonexistent paths.

---

## 14. Exercise 1 — Establish a Response Baseline

Run an unfiltered scan:

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt
```

Record the results.

| Path | Status | Response Size | Observation |
|---|---|---|---|
| `/admin/` | | | |
| `/api/` | | | |
| `/backup/` | | | |
| `/small/` | | | |
| `/error/` | | | |
| `/error-123/` | | | |
| `/error-456/` | | | |
| `/large/` | | | |
| `/missing/` | | | |

Use the actual values returned by your scan.

### Questions

1. Which responses have similar sizes?
2. Which response is noticeably smaller?
3. Which response is noticeably larger?
4. Which responses contain error-related text?
5. Why is the baseline useful?

---

## 15. Exercise 2 — Exclude a Specific Response Size

First, identify the response size of `/small/`.

Use:

```bash
curl -i http://127.0.0.1:8000/small/
```

The body is:

```text
OK
```

Its body size is 2 bytes when encoded as UTF-8.

Now run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-sizes 2B
```

Observe the results.

### Tasks

- Identify whether `/small/` is excluded.
- Compare the results with the baseline.
- Check whether other responses have the same size.
- Explain why equal response sizes do not necessarily indicate identical content.

### Additional Exercise

Try excluding a size that appears in your baseline:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-sizes 100B
```

Replace `100B` with a size you actually observed.

---

## 16. Exercise 3 — Set a Minimum Response Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B
```

This excludes responses smaller than 10 bytes.

### Tasks

- Check whether `/small/` is excluded.
- Identify which responses remain.
- Compare the results with the baseline.
- Explain when a minimum response size might be useful.

### Additional Test

Change the minimum:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 100B
```

Compare both scans.

---

## 17. Exercise 4 — Set a Maximum Response Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --max-response-size 1KB
```

This excludes responses larger than 1 KB.

### Tasks

- Check whether `/large/` is excluded.
- Compare the response sizes.
- Identify which responses remain.
- Explain why a maximum response size can be useful.

### Additional Test

Increase the maximum size:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --max-response-size 5KB
```

Compare the results.

---

## 18. Exercise 5 — Combine Size Filters

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B \
  --max-response-size 1KB
```

This sets both a minimum and maximum response size.

Now combine the size range with an exact-size exclusion:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B \
  --max-response-size 5KB \
  --exclude-sizes 512B
```

The example size is illustrative.

### Tasks

- Compare the results with previous exercises.
- Identify the effect of each option.
- Explain why combining filters can be useful.
- Record any response that disappeared after applying the filters.

---

## 19. Exercise 6 — Filter Responses by Text

The training server returns this message for `/error/`:

```html
<h1>Application Error</h1>
<p>The requested resource is unavailable.</p>
```

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-text "Application Error"
```

Responses containing the configured text are excluded.

### Tasks

- Check whether `/error/` is excluded.
- Check whether `/error-123/` is excluded.
- Check whether `/error-456/` is excluded.
- Compare the results with the baseline.
- Explain why text filtering can be useful when response sizes differ.

### Try a Different Text Filter

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-text "Page Not Found"
```

This targets the generic 404 response body.

Observe the results.

---

## 20. Exercise 7 — Filter Responses Using Regular Expressions

The training server returns different request IDs:

```text
Request ID 123
Request ID 456
```

The numeric value changes, but the surrounding message is similar.

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-regex "Request ID [0-9]+"
```

This expression matches the text `Request ID` followed by one or more digits.

### Tasks

- Check whether `/error-123/` is excluded.
- Check whether `/error-456/` is excluded.
- Compare the results with `--exclude-text`.
- Explain why regular expressions are useful for variable response content.

### Additional Exercise

Try matching the application error heading:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-regex "Application Error"
```

Observe the results.

---

## 21. Exercise 8 — Combine Text and Size Filters

You can combine different response filtering options in one scan.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B \
  --max-response-size 5KB \
  --exclude-text "Application Error"
```

Now add a regular expression:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B \
  --max-response-size 5KB \
  --exclude-text "Page Not Found" \
  --exclude-regex "Request ID [0-9]+"
```

### Tasks

- Identify which filters are active.
- Compare the output with the baseline.
- Determine which responses are excluded by each filter.
- Explain why applying too many filters can hide useful results.

---

## 22. Manual Verification with curl

Never rely exclusively on filtered scan output.

Use curl to inspect the actual response body.

### Inspect Response Headers

```bash
curl -sS -D - -o /dev/null \
  http://127.0.0.1:8000/admin/
```

### Inspect Response Body

```bash
curl -sS http://127.0.0.1:8000/error/
```

### Measure Downloaded Body Size

```bash
curl -sS -o /dev/null \
  -w "Downloaded body size: %{size_download} bytes\n" \
  http://127.0.0.1:8000/small/
```

Repeat for:

```text
/admin/
/api/
/backup/
/error/
/error-123/
/error-456/
/large/
```

### Record Your Observations

| Endpoint | Body Size | Content | Filter Candidate |
|---|---:|---|---|
| `/admin/` | | | |
| `/api/` | | | |
| `/backup/` | | | |
| `/small/` | | | |
| `/error/` | | | |
| `/error-123/` | | | |
| `/error-456/` | | | |
| `/large/` | | | |

### Important

`curl` measures the downloaded response body in this exercise. Do not confuse that value with the total HTTP response size, which can also include headers.

---

## 23. Understanding False Positives

A false positive occurs when a scan result appears interesting but does not represent the resource you expected to discover.

Response filtering can help reduce false positives.

### Example — Generic Application Response

Imagine these paths:

```text
/admin/
/dashboard/
/private/
/random/
```

All return:

```text
200 OK
```

And all contain:

```html
<h1>Application Error</h1>
```

These responses may represent a generic application fallback rather than four valid application resources.

A text filter can help remove this repeated response pattern.

### Example — Similar Response Sizes

Imagine:

| Path | Status | Size |
|---|---:|---:|
| `/admin/` | 200 | 850 B |
| `/dashboard/` | 200 | 850 B |
| `/random/` | 200 | 850 B |

The identical sizes are worth investigating, but they do not prove that the responses are identical.

### Verification Strategy

1. Establish a baseline.
2. Compare response sizes.
3. Inspect response bodies.
4. Identify repeated content.
5. Apply a suitable filter.
6. Repeat the scan.
7. Verify potentially important results manually.

Do not use filtering as a substitute for understanding the target.

---

## 24. Saving Results

You can save scan output in JSON format.

### Example — Size Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-sizes 2B \
  -o ~/dirsearch-labs/size-filter-results.json \
  -O json
```

### Example — Text Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-text "Application Error" \
  -o ~/dirsearch-labs/text-filter-results.json \
  -O json
```

### Example — Regex Filtering

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-regex "Request ID [0-9]+" \
  -o ~/dirsearch-labs/regex-filter-results.json \
  -O json
```

Inspect the files:

```bash
cat ~/dirsearch-labs/size-filter-results.json
```

```bash
cat ~/dirsearch-labs/text-filter-results.json
```

```bash
cat ~/dirsearch-labs/regex-filter-results.json
```

### Documenting Findings

| Path | Original Size | Filter Applied | Result |
|---|---:|---|---|
| `/small/` | | `--exclude-sizes` | |
| `/large/` | | `--max-response-size` | |
| `/error/` | | `--exclude-text` | |
| `/error-123/` | | `--exclude-regex` | |
| `/error-456/` | | `--exclude-regex` | |

Replace the example values with your actual observations.

---

## 25. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Guessing response sizes | The filter may remove the wrong responses. | Measure actual body sizes first. |
| Treating equal sizes as identical content | Different pages can have the same size. | Inspect response bodies. |
| Setting the minimum too high | Small but important responses may disappear. | Choose a minimum based on the target. |
| Setting the maximum too low | Large resources may be excluded. | Review large responses before filtering. |
| Using generic text filters | Legitimate pages may contain the same text. | Use distinctive response content. |
| Writing overly broad regular expressions | Useful responses may be filtered accidentally. | Test expressions against known responses. |
| Confusing body size with total response size | HTTP headers are not part of the downloaded body measurement. | Compare equivalent measurements. |
| Applying filters before a baseline | You may not know what was removed. | Run an unfiltered scan first. |
| Combining too many filters | Important discoveries can be hidden. | Add filters incrementally. |
| Skipping manual verification | False positives may remain undetected. | Verify important results with curl. |

---

## 26. Practical Exercises

Complete the following exercises using the local training environment.

### Exercise 1 — Measure Response Sizes

Use curl to measure:

```bash
curl -sS -o /dev/null -w "%{size_download}\n" \
  http://127.0.0.1:8000/admin/
```

Repeat for:

```text
/api/
/backup/
/small/
/error/
/error-123/
/error-456/
/large/
```

Tasks:

- Record each response size.
- Identify the smallest response.
- Identify the largest response.
- Compare responses with similar sizes.

### Exercise 2 — Exclude an Exact Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-sizes 2B
```

Tasks:

- Identify the excluded response.
- Explain how the size was determined.
- Compare the results with the baseline.

### Exercise 3 — Configure a Minimum Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B
```

Tasks:

- Identify responses below the minimum.
- Compare the output with the baseline.
- Explain the purpose of the option.

### Exercise 4 — Configure a Maximum Size

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --max-response-size 1KB
```

Tasks:

- Identify responses exceeding the maximum.
- Verify the large response with curl.
- Explain when a maximum size filter is useful.

### Exercise 5 — Filter by Text

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-text "Application Error"
```

Tasks:

- Identify the excluded responses.
- Explain why the selected text is useful.
- Compare the output with the baseline.

### Exercise 6 — Filter by Regular Expression

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --exclude-regex "Request ID [0-9]+"
```

Tasks:

- Identify the matching responses.
- Explain the role of `[0-9]+`.
- Compare the output with the text filter.

### Exercise 7 — Combine Filters

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/response-wordlist.txt \
  --min-response-size 10B \
  --max-response-size 5KB \
  --exclude-text "Application Error"
```

Tasks:

- Record all active filters.
- Identify which responses are removed.
- Explain how each filter contributes to the result.

### Exercise 8 — Verify and Document

Choose three paths from your scan.

Tasks:

- Verify each path using curl.
- Record its status code.
- Record its downloaded body size.
- Inspect its response content.
- Explain whether the response is relevant.
- Save your final JSON report.

---

## 27. Knowledge Check

Answer these questions before continuing.

**Q1.** What is an HTTP response body?

**Q2.** Why is response size useful during content discovery?

**Q3.** What does `--exclude-sizes` do?

**Q4.** What is the purpose of `--min-response-size`?

**Q5.** What is the purpose of `--max-response-size`?

**Q6.** What is the difference between excluding a specific size and setting a minimum size?

**Q7.** What does `--exclude-text` do?

**Q8.** What is the purpose of `--exclude-regex`?

**Q9.** Why might regular expressions be more useful than exact text matching?

**Q10.** Can two different responses have the same size?

**Q11.** Why should you establish a baseline before applying filters?

**Q12.** Why can overly broad filters hide important discoveries?

**Q13.** What is the difference between response body size and total HTTP response size?

**Q14.** Why should you verify filtered results with curl?

---

## 28. Completion Checklist

- [ ] Created the local response filtering application.
- [ ] Started the local training server.
- [ ] Verified the training endpoints.
- [ ] Created `response-wordlist.txt`.
- [ ] Performed an unfiltered baseline scan.
- [ ] Measured response body sizes.
- [ ] Used `--exclude-sizes`.
- [ ] Used `--min-response-size`.
- [ ] Used `--max-response-size`.
- [ ] Combined size filters.
- [ ] Used `--exclude-text`.
- [ ] Used `--exclude-regex`.
- [ ] Combined text and size filters.
- [ ] Verified responses with curl.
- [ ] Compared filtered and unfiltered results.
- [ ] Saved JSON reports.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 29. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 17 | Recursion Depth and Status | Covers status codes used for recursive scanning. |
| Lab 19 | Status Code Filtering | Introduces filtering based on HTTP status codes. |
| Lab 21 | Soft 404 and Wildcard Responses | Explores misleading responses and automatic calibration. |
| Lab 26 | Save and Interpret Reports | Develops result storage and analysis skills. |
| Lab 30 | Web Application Content Assessment | Applies discovery techniques to a broader assessment. |

---

## 30. Next Lab

**Lab 21 — Soft 404 and Wildcard Responses**

In the next lab, you will investigate applications that return misleading responses for nonexistent paths.

Topics include:

- Understanding soft 404 responses.
- Understanding wildcard responses.
- Identifying generic response patterns.
- Automatic wildcard and soft-404 calibration.
- Using `--auto-calibration`.
- Comparing normal and calibrated scans.
- Reducing false positives.

---

## 31. Official References

- [Dirsearch — Usage Guide: Filters](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>