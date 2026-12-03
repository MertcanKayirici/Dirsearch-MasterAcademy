# 54. Result Handling and Reporting Internals

## 1. Overview

A web path discovery tool does more than send HTTP requests.

After receiving a response, Dirsearch must determine what the response means, decide whether it should be included in the scan results, and make the information available to the user.

For example, consider a request to:

```text
https://example.com/admin
```

The server responds:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

Dirsearch must process several pieces of information:

- Requested URL.
- HTTP status code.
- Response size.
- Content type.
- Redirect information.
- Response timing.
- Response headers.
- Response body, when available.

The resulting information can then be displayed in the terminal or exported into a report.

This lesson explores the result-handling and reporting responsibilities within Dirsearch.

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand how HTTP responses become scan results.
- Identify the information stored in a structured result.
- Understand filtering and result classification.
- Explain the difference between terminal output and report generation.
- Understand supported report formats.
- Explain how report recovery journals work.
- Understand response-body capture.
- Inspect result-related code and tests.
- Trace a result from HTTP response to exported report.

---

## 2. The Result Processing Pipeline

A simplified result-processing pipeline looks like this:

```text
       HTTP Request
             |
             v
       HTTP Response
             |
             v
    Response Information
             |
             v
      Result Processing
             |
             v
       Filtering Logic
             |
             v
    Accepted Scan Result
          /       \
         v         v
   Terminal      Reporting
    Output        System
         |           |
         v           v
      Console     Exported File
```

This is a conceptual architecture diagram. It describes the major responsibilities rather than a literal sequence of function calls.

### 2.1 Why Result Processing Matters

An HTTP response does not automatically represent a useful discovery.

For example:

```text
/admin       -> 200
/not-real    -> 200
/dashboard   -> 200
/random      -> 200
```

A server may return the same custom error page for nonexistent paths.

Therefore, Dirsearch needs response filtering and calibration to reduce false positives.

The result-processing stage helps determine which responses should be treated as meaningful scan findings.

---

## 3. Understanding Structured Results

Dirsearch provides a structured result object through its Python API.

The public API exposes:

```python
FuzzerResult
```

The documented result fields include:

| Field | Description |
|---|---|
| `url` | Complete result URL |
| `path` | Discovered path |
| `status` | HTTP status code |
| `length` | Response length |
| `content_type` | Response content type |
| `redirect` | Redirect information |
| `elapsed` | Request elapsed time |
| `headers` | Response headers |
| `body` | Response body |

These fields allow application code to inspect results without parsing terminal output.

### 3.1 Example Result

The following is an illustrative representation of a result.

```python
result = {
    "url": "https://example.com/admin",
    "path": "/admin",
    "status": 200,
    "length": 1250,
    "content_type": "text/html",
    "redirect": None,
    "elapsed": 0.42,
}
```

This is a conceptual dictionary, not a claim that `FuzzerResult` is implemented as a dictionary.

The actual public API returns `FuzzerResult` objects.

### 3.2 Inspecting a Result Through the Python API

Example:

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig

config = FuzzerConfig(
    url="https://example.com",
    wordlist=["admin", "login", "dashboard"],
)

results = DirsearchFuzzer(config).run()

for result in results:
    print("URL:", result.url)
    print("Path:", result.path)
    print("Status:", result.status)
    print("Length:", result.length)
    print("Content Type:", result.content_type)
    print("Elapsed:", result.elapsed)
```

This example demonstrates the documented public API.

Use it only against systems you own or are explicitly authorized to assess.

### 3.3 Why Structured Results Are Useful

Structured results make it possible to:

- Build custom reports.
- Process results with Python.
- Integrate Dirsearch into automation.
- Compare findings.
- Perform deduplication.
- Store findings in databases.
- Feed results into other security tools.

Structured data is generally more reliable for automation than parsing human-readable terminal output.

---

## 4. Result Filtering and Classification

Not every response should appear in the final findings.

Dirsearch provides several filtering mechanisms.

### 4.1 Status Code Filtering

You can include specific HTTP status codes:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -i 200,301,403
```

Or exclude them:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -x 404,500
```

These options control which status codes are included or excluded.

### 4.2 Response Size Filtering

Some applications return identical error pages with a consistent response size.

You can exclude known response sizes:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --exclude-sizes 1250B
```

You can also specify minimum and maximum response sizes:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --min-response-size 100B \
    --max-response-size 500KB
```

This can help remove uninteresting responses.

However, response size alone is not proof that a path exists.

### 4.3 Content-Based Filtering

Dirsearch supports filtering based on response content.

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --exclude-text "Page not found"
```

Regular expressions can also be used:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --exclude-regex "^Not Found$"
```

### 4.4 Redirect Filtering

Redirect behavior can provide useful information about an endpoint.

Dirsearch supports redirect-based filtering:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --exclude-redirect "https://example.com/error"
```

This can help remove responses that redirect to a known generic error page.

### 4.5 Advanced Matching and Filtering

Additional controls include:

```text
--match-status
--filter-regex
--filter-header
--match-header-regex
```

These provide more advanced response matching and filtering behavior.

For example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --match-status 200-299
```

The distinction is important:

- Traditional include/exclude options define basic status and response filtering.
- Advanced matching options provide additional conditions for selecting results.

Consult the current CLI documentation for exact matching semantics and combinations.

---

## 5. Wildcard and Soft-404 Calibration

One of the biggest challenges in web path discovery is the soft-404 response.

### 5.1 What Is a Soft 404?

A normal nonexistent path may return:

```http
HTTP/1.1 404 Not Found
```

But some applications return:

```http
HTTP/1.1 200 OK
```

even when the requested resource does not exist.

For example:

```text
/admin       -> 200
/random123   -> 200
/doesnotexist -> 200
```

If the responses are similar, the scanner may incorrectly identify nonexistent paths as valid discoveries.

### 5.2 Calibration

Dirsearch performs automatic wildcard and soft-404 calibration.

Calibration helps identify patterns associated with nonexistent paths.

The option:

```text
--auto-calibration
```

forces extra calibration samples from the beginning.

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --auto-calibration
```

### 5.3 Why Calibration Matters

Without calibration, a scan can produce:

- False positives.
- Duplicate-looking findings.
- Noisy reports.
- Incorrect assumptions about application structure.

Calibration is not a guarantee that every false positive will be eliminated.

Always validate important findings manually.

---

## 6. Result Handling in the Source Code

The official repository separates result-related responsibilities across its application packages.

The repository guidelines identify:

```text
lib/connection/
lib/controller/
lib/core/
lib/report/
lib/view/
```

as major application areas.

For result investigation, these packages provide useful starting points.

### 6.1 `lib/connection/`

This area handles HTTP and DNS communication.

When investigating response acquisition, inspect the connection-related implementation.

Questions to investigate:

- Where is the HTTP response received?
- How are connection errors classified?
- How is response timing recorded?
- How are response headers made available?

### 6.2 `lib/controller/`

The controller drives scans and sessions.

It is an important starting point when investigating how scan execution and result handling are coordinated.

Questions to investigate:

- Where are scan operations coordinated?
- How are results passed between components?
- How does interruption affect pending work?
- How are sessions saved and restored?

### 6.3 `lib/core/`

The core package contains important application state and shared functionality.

The public Python API also defines structured result types in the core API module.

The CLI entry point imports:

```python
from lib.core.api import (
    DirsearchFuzzer,
    FuzzerConfig,
    FuzzerResult,
)
```

This is a useful starting point for understanding the public result contract.

### 6.4 `lib/report/`

The report package contains output handlers.

This is where you should begin when investigating how scan results are exported.

Questions to investigate:

- How are report formats selected?
- How are result records passed to writers?
- How are output files created?
- How are SQL report destinations handled?

### 6.5 `lib/view/`

The view package formats terminal output.

It is responsible for presenting scan information to the user.

For example, when a scan discovers a path, the terminal view can display its status and other relevant information.

### 6.6 Finding the Relevant Code

Search for the public result class:

```bash
grep -RIn "class FuzzerResult" lib/
```

Search for report-related modules:

```bash
find lib/report -type f -name "*.py"
```

Search for report format handling:

```bash
grep -RIn "output_formats" lib/
```

Search for result-related methods:

```bash
grep -RIn "on_result" lib/
```

The exact file names and function boundaries should be confirmed in your current checkout.

---

## 7. Terminal Output vs. Report Generation

Dirsearch separates terminal presentation from exported reporting.

These are related but different responsibilities.

### 7.1 Terminal Output

The terminal view is intended for interactive use.

Example:

```text
200    1250B    https://example.com/admin
301     320B    https://example.com/dashboard
403     180B    https://example.com/private
```

This is an illustrative output format.

The actual display depends on the selected output mode and configuration.

Terminal output is useful for:

- Monitoring scan progress.
- Reviewing discoveries immediately.
- Troubleshooting.
- Interactive operation.

### 7.2 Exported Reports

Reports preserve results in formats that can be inspected later or consumed by other tools.

Dirsearch supports:

```text
simple
plain
json
xml
md
csv
html
sqlite
mysql
postgresql
```

You can select one or more formats using:

```text
-O
--output-formats
```

And specify an output destination using:

```text
-o
--output-file
```

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -O json \
    -o report.json
```

### 7.3 Multiple Output Formats

Dirsearch can write multiple report formats in one run.

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -O json,html,csv \
    -o report
```

Consult the current documentation for output path and naming behavior for multiple formats.

---

## 8. Report Recovery Journals

A particularly important implementation detail is report recovery.

The current usage documentation explains that JSON, XML, and HTML reports use a private recovery journal beside the output file while a scan is active.

The application can publish an atomic report snapshot at checkpoints and at completion.

### 8.1 Why Use a Recovery Journal?

Consider a long-running scan.

If the process is interrupted while writing a report, the output could otherwise be incomplete.

A recovery journal provides a mechanism for preserving pending report data.

Conceptually:

```text
           Scan Results
                |
                v
         Report Journal
                |
                v
         Snapshot Creation
                |
                v
         Published Report
```

This is a simplified conceptual diagram.

### 8.2 Atomic Snapshot

An atomic publication process helps avoid exposing a partially written report as the final output.

The report is prepared and then published as a complete snapshot.

### 8.3 Recovery Behavior

If a write or process interruption leaves the hidden journal in place, the current documentation explains that reusing the same output path allows pending results to be recovered.

This behavior is documented for JSON, XML, and HTML reports.

Do not assume every report format uses the same journal mechanism.

### 8.4 Why This Matters

Recovery support is important for:

- Long-running scans.
- Interrupted execution.
- Large target lists.
- Reliable report generation.
- Operational continuity.

---

## 9. Response Body Capture

Sometimes response metadata is not sufficient.

You may need the actual response body for further analysis.

Dirsearch provides two response-capture options.

### 9.1 Save Raw Responses

Use:

```text
--save-response DIR
```

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --save-response captured-responses
```

This writes raw response bytes for matched responses into the selected directory.

Important documented behavior:

- Capture is limited to 80 MiB per match.
- Query values are replaced with short hashes in filenames.
- Numeric suffixes are added when filenames collide.
- Existing files are not overwritten.
- On Python request backends, capturing binary bodies can increase memory and network usage.

### 9.2 Save Responses as JSONL

Use:

```text
--save-response-jsonl FILE
```

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --save-response-jsonl responses.jsonl
```

This appends one versioned JSON object per matched response.

The body is always Base64 encoded.

### 9.3 Important JSONL Fields

| Field | Purpose |
|---|---|
| `body` | Base64-encoded response body |
| `bodyEncoding` | Identifies the encoding |
| `capturedBodyLength` | Number of stored bytes |
| `bodyComplete` | Indicates whether the full body was captured |
| `bodyTruncated` | Indicates whether capture was truncated |

The schema is versioned using:

```text
dirsearch.response.v1
```

Existing non-empty JSONL files must contain compatible records.

### 9.4 Why Base64?

HTTP response bodies can contain:

- HTML.
- JSON.
- Images.
- Compressed or binary data.
- Other non-text content.

Base64 provides a consistent representation for storing binary data inside JSON.

### 9.5 Capture Both Formats

The two response-saving options can be enabled together.

For example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --save-response captured-responses \
    --save-response-jsonl responses.jsonl
```

Use response capture carefully.

Large binary responses can increase disk usage, memory consumption, and network transfer.

---

## 10. SQL Reporting

Dirsearch also supports database-backed report formats.

The supported formats include:

```text
sqlite
mysql
postgresql
```

### 10.1 SQLite

SQLite stores structured report data in a local database file.

It is useful when you want to query findings without setting up a separate database server.

### 10.2 MySQL and PostgreSQL

These formats allow results to be written to external database systems.

The corresponding database drivers are optional dependencies.

The documented installation extras include:

```bash
pip install "dirsearch[mysql]"
```

```bash
pip install "dirsearch[postgresql]"
```

For both:

```bash
pip install "dirsearch[db]"
```

### 10.3 Why Use Database Reports?

Database-backed results can be useful for:

- Centralized assessment records.
- Custom SQL queries.
- Aggregating multiple scans.
- Integration with internal dashboards.
- Long-term reporting workflows.

Database access should be protected with appropriate credentials and network restrictions.

---

## 11. Python API Result Callbacks

The public Python API supports callbacks for result-related events.

Documented callbacks include:

```python
on_result
on_not_found
on_error
```

These callbacks allow a caller to respond to events during execution.

### 11.1 Example Concept

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig


def handle_result(result):
    print("Found:", result.url)


def handle_not_found(result):
    print("Not found:", result.url)


def handle_error(error):
    print("Error:", error)


config = FuzzerConfig(
    url="https://example.com",
    wordlist=["admin", "login", "dashboard"],
)

fuzzer = DirsearchFuzzer(
    config,
    on_result=handle_result,
    on_not_found=handle_not_found,
    on_error=handle_error,
)

results = fuzzer.run()
```

This example illustrates the documented callback interface.

Check the current API documentation for the exact callback signatures and supported callback behavior in your installed version.

### 11.2 Why Callbacks Are Useful

Callbacks make it possible to:

- Process findings immediately.
- Send results to another system.
- Update a dashboard.
- Maintain custom statistics.
- Implement application-specific workflows.

They also allow integrations to react to results without parsing terminal output.

---

## 12. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Inspect the Public Result Model

**Objective:** Understand the `FuzzerResult` contract.

Tasks:

1. Open the official Python API documentation.
2. Find the `FuzzerResult` definition.
3. Record every documented field.
4. Find its source declaration.
5. Identify how the fields are used.
6. Write a short explanation of the result object.

Deliverable: A result-field reference table.

### Lab 02 — Trace Result Handling

**Objective:** Follow a result through the application.

Tasks:

1. Inspect `lib/connection/`.
2. Find where HTTP response information is obtained.
3. Inspect the controller package.
4. Find how scan results are coordinated.
5. Inspect the view package.
6. Identify where results are presented.
7. Record the files and functions involved.

Deliverable: A source-backed result-processing diagram.

### Lab 03 — Generate JSON and HTML Reports

**Objective:** Compare report formats.

Run against an authorized local test service:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -O json,html \
    -o lab-report
```

Tasks:

1. Inspect the generated reports.
2. Compare their structure.
3. Identify which fields are present.
4. Compare human readability.
5. Explain when you would use each format.

### Lab 04 — Inspect JSONL Response Capture

**Objective:** Understand captured response records.

Run:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --save-response-jsonl lab-responses.jsonl
```

Tasks:

1. Open the generated JSONL file.
2. Identify the record version.
3. Find `body`.
4. Find `bodyEncoding`.
5. Find `capturedBodyLength`.
6. Inspect `bodyComplete` and `bodyTruncated`.
7. Explain why Base64 is used.

Only inspect data from systems you are authorized to test.

### Lab 05 — Inspect Report Recovery

**Objective:** Understand the recovery journal mechanism.

Tasks:

1. Read the official usage documentation.
2. Find the section describing reports.
3. Identify the formats using private recovery journals.
4. Explain what an atomic snapshot means.
5. Explain how the documentation describes recovery after interruption.

Do not deliberately interrupt production assessments to test this behavior.

### Lab 06 — Inspect Report Implementation

**Objective:** Locate report-writing logic.

Tasks:

1. Open `lib/report/`.
2. List its Python modules.
3. Identify the modules associated with JSON, HTML, and CSV.
4. Find where output formats are selected.
5. Find where results are passed to report handlers.
6. Locate relevant tests.

Useful commands:

```bash
find lib/report -type f -name "*.py"
```

```bash
grep -RIn "json" lib/report/
```

```bash
grep -RIn "output-formats" lib/
```

Record actual file names and function names from your checkout.

---

## 13. Knowledge Check

**Question 1:** Which public API class represents a structured scan result?

A. `FuzzerConfig`  
B. `FuzzerResult`  
C. `Controller`  
D. `WordlistTemplate`

**Question 2:** Which package is responsible for exported report handlers?

A. `lib/report/`  
B. `lib/view/`  
C. `lib/connection/`  
D. `lib/parse/`

**Question 3:** Which package formats terminal output?

A. `lib/report/`  
B. `lib/view/`  
C. `db/`  
D. `tests/`

**Question 4:** What is a soft 404?

A. A slow HTTP response.  
B. A response that indicates a nonexistent path without necessarily returning HTTP 404.  
C. A TLS certificate error.  
D. A server-side redirect.

**Question 5:** Which option saves raw response bytes?

A. `--save-response DIR`  
B. `--save-json FILE`  
C. `--response-body`  
D. `--raw-output`

**Question 6:** How are response bodies represented in the JSONL capture format?

A. Always plain text.  
B. Always hexadecimal.  
C. Base64 encoded.  
D. Only as file paths.

**Question 7:** Which report formats use private recovery journals according to the current usage documentation?

A. CSV, Markdown, and SQLite.  
B. JSON, XML, and HTML.  
C. Plain text only.  
D. MySQL and PostgreSQL only.

**Question 8:** What is the purpose of a report recovery journal?

A. To increase HTTP request speed.  
B. To preserve pending report data for recovery.  
C. To modify HTTP status codes.  
D. To generate wordlists.

**Question 9:** Why are structured results useful?

A. They eliminate the need for HTTP requests.  
B. They make programmatic processing and integration easier.  
C. They guarantee that every discovery is valid.  
D. They prevent all false positives.

---

## 14. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | `FuzzerResult` represents structured scan results. |
| 2 | A | `lib/report/` contains report handlers. |
| 3 | B | `lib/view/` handles terminal presentation. |
| 4 | B | A soft 404 can represent a nonexistent resource without returning a normal 404 status. |
| 5 | A | `--save-response DIR` captures raw response bytes. |
| 6 | C | JSONL response bodies are Base64 encoded. |
| 7 | B | JSON, XML, and HTML use private recovery journals. |
| 8 | B | The journal preserves pending report data for recovery. |
| 9 | B | Structured results are easier to process and integrate programmatically. |

---

## 15. Key Takeaways

- HTTP responses must be processed before they become useful scan findings.
- `FuzzerResult` provides a structured representation of scan results.
- Result information includes URL, path, status, length, content type, redirect, elapsed time, headers, and body.
- Status, size, content, and redirect filters help reduce unwanted results.
- Wildcard and soft-404 calibration helps reduce false positives.
- `lib/view/` handles terminal presentation.
- `lib/report/` handles exported reports.
- Dirsearch supports multiple report formats.
- JSON, XML, and HTML reports use private recovery journals during active scans.
- `--save-response` captures raw response bytes.
- `--save-response-jsonl` stores versioned JSONL records with Base64-encoded bodies.
- The Python API provides callbacks for result-related events.
- Important discoveries should always be validated rather than trusted solely because of their HTTP status code.

---

## 16. References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Python API](https://github.com/maurosoria/dirsearch/blob/master/docs/python-api.md)
- [Dirsearch — Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Repository Guidelines](https://github.com/maurosoria/dirsearch/blob/master/AGENTS.md)
- [Python — JSON](https://docs.python.org/3/library/json.html)
- [Python — Base64](https://docs.python.org/3/library/base64.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>