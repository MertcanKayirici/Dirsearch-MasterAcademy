# 05 — Dirsearch Architecture

## Overview

Dirsearch is a modular web path discovery application built primarily with Python.

Its architecture is responsible for coordinating several operations:

- Processing command-line arguments.
- Loading configuration.
- Preparing target URLs.
- Processing wordlists.
- Generating candidate paths.
- Constructing HTTP requests.
- Executing requests through a selected backend.
- Processing HTTP responses.
- Applying filtering and classification logic.
- Reporting discovered resources.
- Managing scan progress and resumable sessions.

Understanding this architecture makes it easier to use Dirsearch effectively and investigate its behavior when something goes wrong.

This lesson introduces the major architectural components and explains how they interact during a scan.

**Version reference:** Dirsearch 0.5.0.

Official repository: https://github.com/maurosoria/dirsearch

---

## 1. Architectural Overview

Dirsearch can be understood as a collection of cooperating components rather than a single operation that simply sends HTTP requests.

At a high level, its architecture can be represented as follows:

```text
                 USER
                  |
                  v
          Command-Line Interface
                  |
                  v
          Configuration Management
                  |
                  v
           Target Preparation
                  |
                  v
           Wordlist Processing
                  |
                  v
         Candidate Path Generation
                  |
                  v
          Request Construction
                  |
                  v
          Request Execution Layer
                  |
          +-------+--------+
          |       |        |
          v       v        v
        Async  Threaded  Native
        Python Python    Rust
          |       |        |
          +-------+--------+
                  |
                  v
          HTTP Response Handling
                  |
                  v
          Filtering and Analysis
                  |
                  v
           Result Management
                  |
          +-------+--------+
          |       |        |
          v       v        v
       Terminal Reports Sessions
```

This is a conceptual architecture diagram, not a literal source-code dependency graph.

The actual implementation contains additional classes, modules, callbacks, and internal responsibilities.

---

## 2. Command-Line Interface Layer

The command-line interface is the entry point for normal Dirsearch execution.

It allows users to specify the target and configure scanning behavior.

For example:

```bash
python3 dirsearch.py -u https://example.com -e php,html,js
```

The CLI receives the supplied arguments and makes them available to the application's configuration and initialization process.

### Main Responsibilities

- Accept command-line arguments.
- Validate argument combinations.
- Provide help information.
- Configure target input.
- Configure wordlists and extensions.
- Select execution and request backends.
- Configure filtering and output behavior.

### Example Options

| Option | Architectural Purpose |
|---|---|
| `-u` | Provides a target URL |
| `-w` | Selects a wordlist |
| `-e` | Defines extensions |
| `-t` | Configures thread count |
| `--async` | Selects asynchronous execution |
| `--sync` | Selects the synchronous Python stack |
| `--request-backend` | Selects the request backend |
| `-o` | Specifies an output file |

The CLI is responsible for configuration input, not the entire scanning process.

---

## 3. Configuration Management Layer

After receiving user input, Dirsearch needs a consistent configuration that can be used by the rest of the application.

Configuration includes settings such as:

- Target URLs.
- HTTP methods.
- Request headers.
- Cookies.
- Authentication.
- Wordlist locations.
- File extensions.
- Recursion settings.
- Filtering rules.
- Concurrency.
- Timeouts.
- Proxy configuration.
- Output formats.

Configuration values may originate from command-line arguments and configuration files.

The application uses these settings to prepare the scanning workflow.

### Why Is This Layer Important?

Separating configuration from execution provides several advantages:

1. Different scans can use different settings.
2. Request behavior can be customized without rewriting scanning logic.
3. Configuration can be reused across multiple targets.
4. Execution components can consume a consistent set of options.

For the complete configuration reference, see the official documentation:

https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md

---

## 4. Target Preparation Layer

Before sending requests, Dirsearch must understand what it is scanning.

The target preparation stage handles the input used to identify web resources.

Depending on the selected input method, targets may come from:

- A single URL.
- Multiple URLs.
- A URL list.
- Standard input.
- CIDR-based target input.
- Raw HTTP request files.

Target preparation may involve:

- URL parsing.
- Scheme handling.
- Hostname processing.
- Path normalization.
- Target validation.
- Input expansion.

For example:

```text
Input:
https://example.com/admin/

Prepared target:
https://example.com/admin/
```

The prepared target provides the base information needed for candidate URL generation.

Target parsing is examined in detail in Lesson 08.

---

## 5. Wordlist Processing Layer

Wordlists provide candidate resource names.

Dirsearch processes these entries and prepares them for discovery.

Example wordlist:

```text
admin
login
dashboard
uploads
backup
```

Wordlist processing can involve:

- Reading dictionary entries.
- Removing or handling invalid entries.
- Applying selected transformations.
- Processing extension templates.
- Applying prefixes and suffixes.
- Handling wordlist categories.
- Expanding supported templates.

### Wordlist Backends in Version 0.5.0

The current project supports different wordlist processing backends.

| Backend | Description |
|---|---|
| `auto` | Selects an appropriate available backend |
| `python` | Uses the Python implementation |
| `native` | Uses the optional native implementation |

The native wordlist backend is part of the Rust integration introduced in the 0.5.0 development line.

Wordlist processing is covered in detail in Part 03.

---

## 6. Candidate Path Generation

After wordlist processing, Dirsearch needs to combine candidate entries with the prepared target.

For example:

```text
Base URL:
https://example.com

Wordlist:
admin
login
uploads

Generated candidates:
https://example.com/admin
https://example.com/login
https://example.com/uploads
```

Extensions and other wordlist transformations can increase the number of generated candidates.

For example, with the extensions `php` and `html`:

```text
admin.php
admin.html
login.php
login.html
uploads.php
uploads.html
```

The exact candidates depend on the selected options and wordlist processing behavior.

This stage provides the paths that will eventually be tested through HTTP requests.

---

## 7. Request Construction Layer

A candidate path is not yet a complete HTTP request.

Dirsearch must construct a request using the configured HTTP parameters.

These may include:

- HTTP method.
- Request URL.
- Headers.
- Cookies.
- Authentication.
- Request body.
- User-Agent.
- Proxy configuration.
- Redirect behavior.
- TLS-related settings.

### Example

A basic candidate request may look conceptually like this:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Dirsearch
Accept: */*
```

A customized request may contain additional headers or a different HTTP method.

The request construction layer prepares the information required by the selected request execution backend.

---

## 8. Request Execution Layer

The request execution layer is responsible for communicating with the target server.

Dirsearch 0.5.0 supports different execution paths.

### 8.1 Asynchronous Python Runtime

On supported Python versions, asynchronous scanning is the default runtime.

It uses coroutines to coordinate concurrent requests.

Conceptually:

```text
                 Scanner
                    |
                    v
             Async Scheduler
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Request  Request   Request
          1         2         3
          |         |         |
          v         v         v
       Response Response  Response
```

Asynchronous execution allows multiple requests to remain in progress without requiring one operating-system thread per request.

The runtime uses Python's asynchronous programming model.

### 8.2 Threaded Python Runtime

The legacy synchronous Python stack remains available through:

```bash
python3 dirsearch.py -u https://example.com --sync
```

The threaded execution model uses separate threads to perform concurrent scanning work.

Thread count can be configured using:

```bash
-t 25
```

The actual behavior depends on the selected execution stack and configuration.

### 8.3 Native Rust Backend

Dirsearch 0.5.0 also includes an optional Rust native backend.

It can be selected using:

```bash
--request-backend native
```

The native backend provides an alternative implementation for supported GET scans.

It uses Rust components and its own scheduling mechanism.

The native backend should not be confused with the asynchronous Python runtime.

The project documents the native backend as a separate execution path.

### Runtime Comparison

| Execution Path | Main Technology | Main Characteristics |
|---|---|---|
| Async | Python coroutines | Default runtime on supported Python versions |
| Threaded | Python threads | Legacy synchronous stack |
| Native | Rust | Separate native request scheduler |

These execution paths are not simply three names for the same implementation.

They have different internal execution models and compatibility characteristics.

---

## 9. HTTP Response Handling Layer

After a request reaches the server, the server returns an HTTP response.

Dirsearch must process the response before deciding how to report it.

A response can contain:

- Status code.
- Headers.
- Response body.
- Content length.
- Redirect information.
- Response timing.
- Connection or transport information.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1240

<html>
    <body>
        Admin Panel
    </body>
</html>
```

The response handling stage extracts information needed by subsequent analysis.

Not every response is considered an interesting discovery.

That decision depends on the configured filtering and classification behavior.

---

## 10. Filtering and Analysis Layer

A web application can return many responses that are not useful for discovery.

For example, nonexistent paths may return:

```text
404 Not Found
```

However, some applications return a successful status code even for nonexistent paths.

This behavior can create false positives.

Dirsearch includes filtering and calibration mechanisms to help handle such situations.

### Examples of Analysis Criteria

| Criterion | Purpose |
|---|---|
| HTTP status | Include or exclude selected status codes |
| Response size | Filter responses by size |
| Response text | Exclude responses containing selected text |
| Regular expressions | Match or exclude response patterns |
| Redirect behavior | Analyze redirect-related results |
| Wildcard calibration | Identify application-specific fallback responses |
| Duplicate detection | Reduce repeated or equivalent findings |

Filtering is a critical stage because raw HTTP responses do not automatically represent valid discoveries.

---

## 11. Result Management Layer

After response processing and filtering, Dirsearch manages the results.

This stage is responsible for making scan findings available to the user and other output mechanisms.

Possible output destinations include:

- Terminal output.
- JSON reports.
- CSV reports.
- XML reports.
- HTML reports.
- Markdown reports.
- SQLite databases.
- MySQL databases.
- PostgreSQL databases.

The available formats depend on the installed version and optional dependencies.

### Result Processing Concept

```text
HTTP Response
      |
      v
Response Analysis
      |
      v
Filtering
      |
      v
Result Classification
      |
      v
Result Management
      |
      +----------------+
      |                |
      v                v
Terminal Output   Report Output
```

The result management layer helps transform scan activity into information that can be reviewed and documented.

---

## 12. Session Management

Long-running scans may need to be paused and resumed.

Dirsearch includes session management functionality to support this workflow.

Sessions preserve controller state so that scanning can continue later.

Version 0.5.0 uses JSON-based controller state rather than the previous pickle-based session approach.

Useful session options include:

```bash
--list-sessions
--sessions-dir
-s
```

Session management is a separate operational concern from request execution.

It helps preserve scan progress and configuration across interruptions.

Detailed behavior is covered in Lesson 36.

---

## 13. How the Components Work Together

The following example connects the major architectural components.

Suppose the user runs:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -w wordlist.txt \
    -e php,html \
    --async
```

A simplified execution sequence is:

**Step 1 — CLI**

The application receives the target, wordlist, extensions, and runtime selection.

**Step 2 — Configuration**

The options are validated and prepared for the scanning process.

**Step 3 — Target Preparation**

The target URL is parsed and prepared.

**Step 4 — Wordlist Processing**

Candidate entries are loaded and processed.

**Step 5 — Candidate Generation**

The application combines candidate paths with the target and configured extensions.

**Step 6 — Request Construction**

HTTP request information is prepared.

**Step 7 — Request Execution**

The asynchronous Python runtime coordinates HTTP requests.

**Step 8 — Response Handling**

The returned HTTP responses are processed.

**Step 9 — Filtering**

Configured filtering and calibration rules are applied.

**Step 10 — Result Management**

Interesting findings are presented or written to the selected output destination.

### Complete Conceptual Flow

```text
User Command
     |
     v
CLI Argument Processing
     |
     v
Configuration Preparation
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
Selected Request Backend
     |
     v
HTTP Communication
     |
     v
Response Handling
     |
     v
Filtering and Classification
     |
     v
Result Management
     |
     v
Output and Reporting
```

---

## 14. Architecture and Modularity

A modular architecture separates responsibilities into components.

This provides several advantages.

### Maintainability

Developers can investigate or modify specific parts of the application without treating the entire scanner as one large operation.

### Extensibility

New capabilities can be introduced through additional components or implementations.

### Testing

Individual responsibilities can be tested independently where the implementation permits.

### Runtime Flexibility

Different request execution backends can provide alternative ways to perform scanning.

### Reusability

The Python API introduced in the 0.5.0 development line provides an importable interface for integrating Dirsearch functionality into Python applications.

---

## Practical Exercise

### Exercise 1 — Component Identification

For each responsibility, identify the most relevant architectural component.

1. Accepting the `-u` argument.
2. Loading candidate paths from a wordlist.
3. Preparing HTTP headers.
4. Executing concurrent HTTP requests.
5. Inspecting response status codes.
6. Writing JSON reports.
7. Preserving scan progress for later resumption.

### Exercise 2 — Trace a Scan

Consider this command:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -w wordlist.txt \
    -e php,html
```

Describe what happens from the moment the command is executed until the results are displayed.

Use the architectural stages discussed in this lesson.

### Exercise 3 — Runtime Comparison

Explain the differences between:

- Async Python runtime.
- Threaded Python runtime.
- Native Rust backend.

Do not describe them as interchangeable implementations.

### Exercise 4 — Architecture Reflection

Why is it useful to separate request execution from response analysis?

Write at least three reasons.

---

## Knowledge Check

**1. Which component receives command-line arguments?**

A. Response handler  
B. Command-line interface  
C. Result reporter  
D. Wordlist generator  

**2. Which component provides candidate paths?**

A. Wordlist processing  
B. Result reporting  
C. Session management  
D. HTTP response handling  

**3. What is the default runtime on supported Python versions in Dirsearch 0.5.0?**

A. Threaded Python  
B. Async Python  
C. Native Rust  
D. Multiprocessing only  

**4. Which option selects the native request backend?**

A. `--native-mode`  
B. `--rust`  
C. `--request-backend native`  
D. `--backend-rust`  

**5. What is the primary purpose of response filtering?**

A. Generate more wordlist entries  
B. Reduce irrelevant or unwanted results  
C. Change the target hostname  
D. Install Python dependencies  

**6. Which component is responsible for presenting scan findings?**

A. Result management  
B. Target parsing  
C. Request construction  
D. Wordlist loading  

**7. What does session management help preserve?**

A. Browser history  
B. Scan controller state and progress  
C. Server-side database records  
D. DNS cache entries  

---

## Answer Key

1. B — Command-line interface.
2. A — Wordlist processing.
3. B — Async Python.
4. C — `--request-backend native`.
5. B — Reduce irrelevant or unwanted results.
6. A — Result management.
7. B — Scan controller state and progress.

---

## Key Takeaways

- Dirsearch consists of multiple cooperating architectural components.
- The CLI provides the entry point for user configuration.
- Configuration and target preparation establish the scanning context.
- Wordlist processing and candidate generation prepare discovery inputs.
- Request construction and execution handle HTTP communication.
- Dirsearch 0.5.0 supports async Python, threaded Python, and an optional Rust native backend.
- Response handling and filtering determine how server responses are interpreted.
- Result management provides terminal output and reports.
- Session management supports resumable scanning.
- Understanding the architecture makes advanced usage and troubleshooting easier.

---

## References

- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)
- [Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)
- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Native Backend Documentation](https://github.com/maurosoria/dirsearch/tree/master/native)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>