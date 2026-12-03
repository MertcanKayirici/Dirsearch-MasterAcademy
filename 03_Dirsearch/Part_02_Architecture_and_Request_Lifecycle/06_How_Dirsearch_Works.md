# 06 — How Dirsearch Works

## Overview

Dirsearch performs web path discovery by generating candidate URLs, sending HTTP requests, processing server responses, and identifying potentially interesting resources.

A scan is not a single operation. It is a sequence of coordinated stages that transform user input into meaningful discovery results.

Understanding this process is essential for using Dirsearch effectively, troubleshooting unexpected behavior, and eventually understanding its source code.

This lesson follows a simplified scan from initialization to result reporting.

**Version reference:** Dirsearch 0.5.0.

---

## 1. The Complete Scanning Process

At a high level, Dirsearch follows this workflow:

```text
User Configuration
        |
        v
Application Initialization
        |
        v
Target Preparation
        |
        v
Wordlist Processing
        |
        v
Candidate Generation
        |
        v
Request Construction
        |
        v
Request Scheduling
        |
        v
HTTP Communication
        |
        v
Response Processing
        |
        v
Filtering and Classification
        |
        v
Result Reporting
```

Each stage has a specific responsibility.

The stages work together to transform a target URL and a collection of candidate paths into structured discovery results.

---

## 2. Stage 1 — Application Initialization

The process begins when the user executes Dirsearch.

Example:

```bash
python3 dirsearch.py -u https://example.com -e php,html,js
```

The application starts by processing the supplied command-line arguments.

These arguments determine how the scan should operate.

In this example:

| Argument | Purpose |
|---|---|
| `python3` | Executes the Python interpreter |
| `dirsearch.py` | Starts Dirsearch |
| `-u` | Specifies the target URL |
| `https://example.com` | Defines the target |
| `-e` | Specifies file extensions |
| `php,html,js` | Defines the extensions to include |

During initialization, Dirsearch prepares its configuration and establishes the selected scanning behavior.

### Configuration Sources

Settings can originate from:

- Command-line arguments.
- The default `config.ini`.
- A custom configuration file.
- Environment-based configuration.

The resulting configuration is used by subsequent stages.

---

## 3. Stage 2 — Target Preparation

Dirsearch needs to understand the target before generating candidate URLs.

Consider:

```text
https://example.com
```

The target contains several important components:

| Component | Value |
|---|---|
| Scheme | `https` |
| Hostname | `example.com` |
| Base path | `/` |

Target preparation establishes the base URL used during discovery.

Dirsearch supports several target input methods, including:

- Single URLs.
- Multiple URLs.
- URL lists.
- Standard input.
- CIDR-based input.
- Raw HTTP requests.

The exact preparation process depends on the selected input method.

### Example

Input:

```text
https://example.com/admin/
```

Candidate paths may be generated relative to this base path:

```text
https://example.com/admin/login
https://example.com/admin/dashboard
https://example.com/admin/config
```

Target parsing and URL construction are examined in later lessons.

---

## 4. Stage 3 — Wordlist Processing

A wordlist contains candidate resource names.

Example:

```text
admin
login
dashboard
uploads
backup
```

Dirsearch reads and processes these entries before using them for discovery.

The processing stage may involve:

- Loading one or more wordlists.
- Applying extension templates.
- Expanding supported placeholders.
- Applying prefixes and suffixes.
- Performing case transformations.
- Selecting technology-specific categories.
- Applying wordlist limits.

### Extension Processing Example

Suppose the selected extensions are:

```text
php,html
```

A wordlist entry may be transformed into:

```text
admin.php
admin.html
```

The actual behavior depends on the wordlist format and extension options.

### Wordlist Backends

Dirsearch 0.5.0 supports different wordlist processing backends:

| Backend | Description |
|---|---|
| `auto` | Automatically selects an available implementation |
| `python` | Uses the Python implementation |
| `native` | Uses the optional native implementation |

The native backend requires an appropriate native build.

Wordlist processing is covered in detail in Part 03.

---

## 5. Stage 4 — Candidate URL Generation

After wordlist processing, Dirsearch combines candidate entries with the target.

Suppose the target is:

```text
https://example.com
```

And the processed wordlist contains:

```text
admin
login
dashboard
```

The resulting candidate URLs are:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
```

These URLs represent resources that Dirsearch will attempt to discover.

### Candidate Generation Concept

```text
Target:
https://example.com

Candidate:
admin

Generated URL:
https://example.com/admin
```

This operation is repeated for the remaining candidates.

With extensions, prefixes, suffixes, and templates enabled, candidate generation can produce a much larger set of URLs.

**Important:** Generating a candidate URL does not mean that the resource exists.

Existence must be investigated through the HTTP response.

---

## 6. Stage 5 — HTTP Request Construction

A generated URL must be converted into an HTTP request.

Dirsearch constructs requests according to the selected configuration.

A basic request may look like this:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Dirsearch
Accept: */*
```

Depending on the scan configuration, requests may also contain:

- Custom HTTP methods.
- Additional headers.
- Cookies.
- Authentication information.
- Request bodies.
- Proxy settings.
- Redirect behavior.

### Example: Custom HTTP Method

```bash
python3 dirsearch.py -u https://example.com -m HEAD
```

This changes the HTTP method used by the scanning workflow.

The method can affect the amount and type of response information returned by the server.

### Why Is Request Construction Important?

The same URL can behave differently depending on the request.

For example:

```http
GET /admin HTTP/1.1
```

And:

```http
HEAD /admin HTTP/1.1
```

Both target the same path, but their responses may differ.

Request configuration is therefore an important part of discovery accuracy.

---

## 7. Stage 6 — Request Scheduling and Concurrency

A wordlist may contain thousands of candidate paths.

Sending requests strictly one after another can make a scan slow.

Dirsearch supports concurrent execution to manage multiple requests.

Version 0.5.0 provides three important execution paths.

### 7.1 Asynchronous Python Runtime

On supported Python versions, asynchronous scanning is the default runtime.

It uses coroutines to coordinate concurrent operations.

Conceptually:

```text
                 Async Runtime
                       |
              +--------+--------+
              |        |        |
              v        v        v
           Request  Request  Request
              1        2        3
              |        |        |
              v        v        v
           Response Response Response
              1        2        3
```

The event loop coordinates these operations without requiring a separate operating-system thread for every request.

### 7.2 Threaded Python Runtime

The legacy synchronous Python stack uses threads.

It can be selected with:

```bash
python3 dirsearch.py -u https://example.com --sync
```

The thread count can be configured using:

```bash
-t 25
```

### 7.3 Native Rust Backend

The optional native backend provides a separate request execution implementation.

It can be selected with:

```bash
python3 dirsearch.py -u https://example.com --request-backend native
```

The native backend has its own scheduler.

It should not be confused with the asynchronous Python runtime.

### Comparison

| Runtime | Execution Model |
|---|---|
| Async Python | Coroutines and an event loop |
| Threaded Python | Concurrent worker threads |
| Native Rust | Native scheduler implemented in Rust |

### Rate Control

Concurrency is not the same as request rate.

A scan can have multiple requests in progress while still limiting how frequently requests are sent.

Dirsearch provides controls such as:

```bash
--max-rate 10
--delay 0.5
```

These settings help control traffic generation.

Always consider the target's capacity and authorization scope before increasing concurrency or request rates.

---

## 8. Stage 7 — HTTP Communication

After requests are scheduled, the selected backend performs HTTP communication with the target.

The server receives each request and processes it according to its application logic.

For example:

```text
Dirsearch
    |
    | GET /admin
    v
Web Server
    |
    | HTTP/1.1 200 OK
    v
Dirsearch
```

The server may return different responses:

| Response | Possible Meaning |
|---|---|
| `200 OK` | Request was successfully handled |
| `301 Moved Permanently` | Resource redirected permanently |
| `302 Found` | Resource redirected temporarily |
| `401 Unauthorized` | Authentication is required |
| `403 Forbidden` | Access is forbidden |
| `404 Not Found` | Resource was not found |
| `429 Too Many Requests` | Request rate limit was triggered |
| `500 Internal Server Error` | Server encountered an error |

These meanings are general HTTP interpretations.

They do not independently establish whether a discovered resource is valid or security-sensitive.

---

## 9. Stage 8 — Response Processing

Once a response is received, Dirsearch processes its information.

Relevant response properties include:

- Status code.
- Response headers.
- Response body.
- Response size.
- Redirect information.
- Response timing.
- Connection errors.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
    <body>
        Administration Panel
    </body>
</html>
```

The response handler makes information available to the subsequent analysis and filtering logic.

### Why Is This Necessary?

A status code alone is not always sufficient to determine whether a candidate path is interesting.

For example, an application may return:

```text
200 OK
```

For both existing and nonexistent paths.

Response processing provides additional information that helps distinguish these situations.

---

## 10. Stage 9 — Filtering and Classification

After processing, responses are evaluated against the configured discovery rules.

Dirsearch supports several filtering mechanisms.

Examples include:

| Filter | Purpose |
|---|---|
| Status-code filters | Include or exclude selected status codes |
| Response-size filters | Filter by response size |
| Text filters | Exclude responses containing selected text |
| Regex filters | Match or exclude response patterns |
| Redirect filters | Exclude selected redirect destinations |
| Wildcard calibration | Identify generic fallback responses |
| Duplicate detection | Reduce equivalent results |

### Example

Suppose a target returns the following responses:

```text
/admin       -> 200 OK
/login       -> 200 OK
/random-path -> 200 OK
```

The last path may be a soft 404 response.

If all three responses have similar content, size, and behavior, the scanner needs additional analysis to avoid treating every response as a valid discovery.

This is one reason response filtering and calibration are important.

---

## 11. Stage 10 — Result Reporting

After filtering and classification, Dirsearch presents the findings.

Results can be displayed in the terminal or saved in supported report formats.

For example:

```text
[200] - https://example.com/admin
[301] - https://example.com/uploads
[403] - https://example.com/backup
```

These lines are illustrative examples, not actual scan results.

### Supported Report Formats

Dirsearch 0.5.0 supports:

- Simple.
- Plain.
- JSON.
- XML.
- Markdown.
- CSV.
- HTML.
- SQLite.
- MySQL.
- PostgreSQL.

Example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --output-formats json \
    -o report.json
```

The report can then be reviewed or processed by another application.

---

## 12. Stage 11 — Pause and Resume

A scan may take a considerable amount of time.

The user can interrupt scanning with:

```text
CTRL+C
```

Dirsearch provides an interactive pause workflow that can allow the operator to save progress, continue, or skip certain targets or directories.

Saved sessions can be resumed later.

Useful options include:

```bash
--list-sessions
--sessions-dir
-s
```

The exact session behavior depends on the current version.

Dirsearch 0.5.0 uses JSON-based controller state rather than directly loading legacy pickle sessions.

See the official session documentation:

https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md

---

## 13. Complete Example: Following a Scan

Consider the following command:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -w wordlist.txt \
    -e php,html \
    -t 20 \
    --async
```

Assume the wordlist contains:

```text
admin
login
uploads
```

### Step 1 — Initialization

Dirsearch reads the supplied options.

### Step 2 — Target Preparation

The target is prepared:

```text
https://example.com
```

### Step 3 — Wordlist Processing

The candidate entries are loaded and processed.

### Step 4 — Candidate Generation

The scanner generates candidate paths according to the selected wordlist and extension settings.

Illustrative candidates:

```text
/admin
/admin.php
/admin.html
/login
/login.php
/login.html
/uploads
/uploads.php
/uploads.html
```

The exact expansion depends on wordlist format and extension behavior.

### Step 5 — Request Construction

HTTP request details are prepared.

### Step 6 — Scheduling

The selected runtime coordinates request execution.

### Step 7 — Communication

Requests are sent to the target server.

### Step 8 — Response Processing

The returned responses are inspected.

### Step 9 — Filtering

Unwanted or misleading results are filtered according to the configured rules.

### Step 10 — Reporting

The remaining findings are displayed or saved.

The complete process transforms a small command into a coordinated discovery workflow.

---

## 14. Important Architectural Observations

Understanding how Dirsearch works reveals several important principles.

### Candidate Generation and Discovery Are Different

Generating a URL does not prove that the resource exists.

The server response must be analyzed.

### Concurrency and Rate Control Are Different

Concurrency controls how many operations can be active at once.

Rate control limits how frequently requests are generated.

### HTTP Status Codes Are Not Complete Evidence

Application-specific behavior can make responses misleading.

Content analysis and calibration help improve result interpretation.

### Runtime Selection Changes Execution Behavior

Async Python, threaded Python, and native Rust are different execution paths.

Their compatibility and behavior should not be assumed to be identical.

### Discovery Is Not Vulnerability Confirmation

A valid discovery is a starting point for further investigation, not proof of a security weakness.

---

## Practical Exercise

### Exercise 1 — Workflow Ordering

Arrange these stages in the correct order:

- Response processing.
- Target preparation.
- Result reporting.
- Request construction.
- Wordlist processing.
- Application initialization.
- HTTP communication.
- Candidate generation.
- Filtering and classification.

### Exercise 2 — Trace the Request

Given the following candidate:

```text
https://example.com/admin
```

Explain:

1. How the candidate could have been generated.
2. How it becomes an HTTP request.
3. Which component executes the request.
4. What information the server returns.
5. Why the response must be analyzed before reporting.

### Exercise 3 — Understand False Positives

A web application returns `200 OK` for every requested path, including nonexistent paths.

Explain:

- Why this behavior can produce false positives.
- Why status-code filtering alone may not solve the problem.
- How wildcard or soft-404 calibration can help.

### Exercise 4 — Runtime Selection

Explain the difference between:

```bash
--async
```

```bash
--sync
```

```bash
--request-backend native
```

Use the official usage guide to verify your answer.

---

## Knowledge Check

**1. What happens after Dirsearch processes its configuration?**

A. It immediately reports results  
B. It prepares the target and scanning inputs  
C. It installs additional software  
D. It modifies the web server  

**2. What is the purpose of candidate URL generation?**

A. Create possible resource URLs for testing  
B. Confirm vulnerabilities  
C. Change server configuration  
D. Generate authentication tokens  

**3. Which component coordinates asynchronous request execution?**

A. Wordlist processor  
B. Async runtime and event loop  
C. Report generator  
D. Configuration file  

**4. What is the difference between concurrency and rate control?**

A. They are identical  
B. Concurrency controls active operations; rate control limits request frequency  
C. Rate control changes the HTTP method  
D. Concurrency filters HTTP responses  

**5. Why is response analysis necessary?**

A. All status codes are reliable indicators of resource existence  
B. Application behavior can produce misleading responses  
C. It replaces wordlists  
D. It prevents all network errors  

**6. What does `CTRL+C` allow the operator to do in Dirsearch?**

A. Permanently delete all results  
B. Enter the pause and progress-handling workflow  
C. Change the target URL automatically  
D. Install the native backend  

**7. What is the final purpose of result reporting?**

A. Present or store discovery findings  
B. Generate additional candidate paths  
C. Parse command-line arguments  
D. Configure the event loop  

---

## Answer Key

1. B — It prepares the target and scanning inputs.
2. A — Create possible resource URLs for testing.
3. B — Async runtime and event loop.
4. B — Concurrency controls active operations; rate control limits request frequency.
5. B — Application behavior can produce misleading responses.
6. B — Enter the pause and progress-handling workflow.
7. A — Present or store discovery findings.

---

## Key Takeaways

- Dirsearch follows a sequence of coordinated scanning stages.
- Initialization and configuration establish the scan behavior.
- Target preparation and wordlist processing provide discovery inputs.
- Candidate generation creates URLs to test.
- Request construction prepares HTTP communication.
- Request scheduling coordinates concurrent execution.
- Response processing extracts useful server information.
- Filtering and classification help reduce misleading findings.
- Reporting presents the final discovery results.
- Session management supports interrupted scans.
- Understanding the complete workflow makes it easier to troubleshoot and use Dirsearch effectively.

---

## References

- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)
- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Official Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>