

# Dirsearch Architecture

## 1. Introduction

Understanding how Dirsearch works internally is an important step toward becoming an effective web content discovery practitioner.

So far, you have learned how to install Dirsearch, execute basic commands, and understand the HTTP communication model.

Now it is time to explore how Dirsearch processes a scan internally.

Dirsearch is a modular Python-based application. Its source code is organized into components responsible for command-line processing, configuration, wordlist generation, HTTP communication, scan orchestration, and result reporting.

Understanding these components helps you:

- Understand the lifecycle of a Dirsearch scan.
- Identify the responsibilities of different modules.
- Understand how wordlists become HTTP requests.
- Follow how responses are processed.
- Troubleshoot unexpected behavior.
- Understand how advanced features fit into the application.

In this lesson, you will explore:

- The overall architecture of Dirsearch.
- Its main source code directories.
- The command execution lifecycle.
- The role of the controller.
- Wordlist and dictionary processing.
- HTTP request handling.
- Response processing.
- Result reporting.
- Runtime and request backends.

## 2. Overview of Dirsearch Architecture

Dirsearch follows a modular architecture in which different components handle specific responsibilities.

At a high level, the application performs the following operations:

1. Starts the command-line application.
2. Reads command-line arguments.
3. Builds the configuration.
4. Initializes the scan controller.
5. Prepares candidate paths from wordlists.
6. Generates HTTP requests.
7. Sends requests to the target.
8. Processes responses.
9. Displays and stores results.

### 2.1 Simplified Architecture

```text
+-----------------------------+
|       Command Line          |
|         dirsearch.py        |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Option Processing       |
|     Configuration Setup     |
+--------------+--------------+
               |
               v
+-----------------------------+
|          Controller         |
|       Scan Orchestration    |
+--------------+--------------+
               |
       +-------+-------+
       |               |
       v               v
+--------------+ +--------------+
|   Wordlist   | |   Settings   |
|  Processing  | |  and Options |
+------+-------+ +--------------+
       |
       v
+-----------------------------+
|       Request Handling      |
|     HTTP / DNS Connection   |
+--------------+--------------+
               |
               v
+-----------------------------+
|      Target Web Server      |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Response Processing     |
|     Filtering / Analysis    |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Output / Reports      |
+-----------------------------+
```

This diagram is a conceptual representation of the main responsibilities. It is not a complete representation of every internal class or execution path.

## 3. Main Project Structure

The official Dirsearch repository contains several directories and files.

The exact structure can change between versions, so always inspect the source code of the version you are using.

A simplified representation of the current project structure is:

```text
dirsearch/
│
├── dirsearch.py
│
├── lib/
│   ├── connection/
│   ├── controller/
│   ├── core/
│   ├── report/
│   ├── view/
│   └── utils/
│
├── db/
│
├── docs/
│
├── tests/
│
├── requirements/
│
├── config.ini
├── requirements.txt
├── pyproject.toml
└── README.md
```

### 3.1 Main Entry Point — `dirsearch.py`

The `dirsearch.py` file is the main command-line entry point.

It is responsible for starting the application.

Its responsibilities include:

- Checking the Python version.
- Capturing execution metadata.
- Loading default options.
- Parsing command-line arguments.
- Handling special wordlist status operations.
- Initializing the controller.
- Starting the scan.

The main execution flow can be represented as:

```python
def main():
    metadata = RunMetadata.capture()

    options = default_options()
    options.update(parse_options())

    controller = Controller(
        options,
        metadata=metadata
    )

    controller.run()
```

This is simplified educational pseudocode. It illustrates the main flow rather than reproducing the complete implementation.

### 3.2 The `lib/` Directory

The `lib/` directory contains the main application logic.

Different subdirectories handle different responsibilities.

| Directory | Main Responsibility |
|---|---|
| `lib/connection/` | HTTP and DNS communication |
| `lib/controller/` | Scan orchestration and session handling |
| `lib/core/` | Core configuration, options, and scanning logic |
| `lib/report/` | Report generation and output handling |
| `lib/view/` | Terminal output formatting |
| `lib/utils/` | Shared utility functions |

These components work together to execute discovery operations.

### 3.3 The `db/` Directory

The `db/` directory contains data files used by Dirsearch.

Depending on the project version and configuration, these may include:

- Bundled wordlists.
- Blacklist files.
- Other supporting discovery data.

Wordlists provide candidate names that can be transformed into possible web paths.

### 3.4 The `docs/` Directory

The `docs/` directory contains the official documentation.

It includes topics such as:

- Installation.
- Usage.
- Wordlists.
- CLI options.
- Configuration.
- Sessions.
- Python API.
- Building and packaging.

### 3.5 The `tests/` Directory

The `tests/` directory contains automated tests.

Tests help verify that individual components behave as expected.

They may cover areas such as:

- HTTP request handling.
- DNS functionality.
- Core scanning behavior.
- Configuration.
- Wordlist processing.

## 4. Command-Line Processing

The first major stage of a Dirsearch execution is command-line processing.

When you execute:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e php,html
```

Dirsearch must interpret the supplied arguments.

The command contains:

| Argument | Purpose |
|---|---|
| `python3` | Runs the Python interpreter |
| `dirsearch.py` | Starts the application |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000/` | Defines the target |
| `-e` | Specifies file extensions |
| `php,html` | Defines the requested extensions |

### 4.1 Option Parsing

Dirsearch uses its option-processing components to interpret command-line arguments.

The parsed values become part of the application's runtime configuration.

For example, the configuration may contain information about:

- Target URLs.
- Wordlist files.
- File extensions.
- HTTP methods.
- Request headers.
- Thread or concurrency settings.
- Output options.
- Filtering rules.

### 4.2 Default Options

Not every option must be explicitly supplied.

Dirsearch defines default values for many settings.

For example, if you do not provide a custom wordlist, the application can use its configured default wordlist.

This behavior allows users to run basic scans without specifying every setting.

## 5. The Controller

The controller is responsible for coordinating the scanning process.

It connects the different components and manages the overall execution.

Its responsibilities include:

- Initializing the scan.
- Coordinating wordlist processing.
- Managing scan execution.
- Handling discovered results.
- Managing sessions.
- Coordinating interruption and pause behavior.

### 5.1 Why Is a Controller Necessary?

Imagine that every component independently managed the entire scan.

The application would become difficult to maintain because:

- Request handling would be mixed with configuration.
- Wordlist processing would be mixed with reporting.
- Session management would be mixed with HTTP communication.
- Changes in one component could affect unrelated components.

A controller helps coordinate these responsibilities.

### 5.2 Simplified Controller Workflow

```text
Controller Starts
       |
       v
Load Scan Configuration
       |
       v
Prepare Wordlist Data
       |
       v
Generate Candidate Paths
       |
       v
Coordinate HTTP Requests
       |
       v
Receive Responses
       |
       v
Process Results
       |
       v
Update Output and Session
       |
       v
Scan Complete
```

The exact internal execution order can vary depending on the selected runtime and features.

## 6. Wordlist and Dictionary Processing

Wordlists are one of the most important parts of Dirsearch.

A wordlist contains candidate names that may correspond to resources on a target web application.

Example:

```text
admin
login
dashboard
backup
uploads
robots.txt
```

Dirsearch processes these entries and prepares candidate paths.

### 6.1 Wordlist Processing

Consider this example wordlist:

```text
admin
login
backup
```

If the selected extensions are:

```text
php,html
```

Candidate filenames may include:

```text
admin.php
admin.html

login.php
login.html

backup.php
backup.html
```

The generated candidates are then used during discovery.

### 6.2 Dictionary Responsibilities

The dictionary-related components are responsible for preparing candidate entries from the configured wordlist sources.

Depending on the configuration, processing can include:

- Reading wordlist files.
- Combining entries.
- Applying extensions.
- Applying prefixes and suffixes.
- Processing templates.
- Enforcing generation limits.

### 6.3 Wordlist Generation

The relationship between wordlists and requests can be represented as:

```text
Original Wordlist
       |
       v
Candidate Processing
       |
       v
Extension Handling
       |
       v
Candidate Path Generation
       |
       v
HTTP Request Queue
```

For example:

```text
Wordlist:
admin
config
backup

Extensions:
php,txt

Generated Candidates:
admin.php
admin.txt
config.php
config.txt
backup.php
backup.txt
```

This is a simplified example. Actual candidate generation depends on the wordlist configuration and selected options.

## 7. HTTP Request Handling

After candidate paths are prepared, Dirsearch needs to communicate with the target server.

This is handled by the connection-related components.

The official project organizes connection functionality under:

```text
lib/connection/
```

These components handle communication-related responsibilities, including HTTP and DNS operations.

### 7.1 Request Generation

Suppose the target is:

```text
http://127.0.0.1:8000/
```

And the candidate path is:

```text
admin
```

The resulting request target may be:

```text
http://127.0.0.1:8000/admin
```

A simplified HTTP request could look like:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Dirsearch
```

The actual headers and protocol details depend on the active configuration and request backend.

### 7.2 Request Execution

Dirsearch sends requests to the target using its configured request engine.

The request engine is responsible for communication details such as:

- Establishing connections.
- Sending requests.
- Handling timeouts.
- Processing connection errors.
- Receiving responses.

### 7.3 Concurrency

A discovery scan may need to send many requests.

Instead of waiting for every request to finish before sending the next one, Dirsearch can process multiple requests concurrently.

This improves throughput when used appropriately.

Concurrency and performance will be explored in a dedicated lesson.

## 8. Response Processing

After a request reaches the target, the server returns an HTTP response.

Dirsearch analyzes the response to determine how it should be handled.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 512
```

Another response:

```http
HTTP/1.1 403 Forbidden
Content-Length: 145
```

The response-processing stage may consider information such as:

- HTTP status code.
- Response size.
- Redirect information.
- Response content.
- Filtering rules.
- Calibration behavior.

### 8.1 Why Response Processing Matters

A web application may return similar responses for different requested paths.

For example:

```text
/admin
/random-path-123
```

Both paths might return an HTTP 200 response containing the same custom application page.

A simple status-code check could incorrectly treat both paths as valid discoveries.

Dirsearch uses response analysis and filtering mechanisms to help identify meaningful results.

### 8.2 Automatic Calibration

Dirsearch includes automatic wildcard and soft-404 calibration.

This helps the tool recognize noisy target behavior where nonexistent paths may return responses that look successful.

Calibration is especially useful when a server uses custom error pages or wildcard routing.

It is not a guarantee that every false positive will be eliminated.

## 9. Output and Reporting

After processing a response, Dirsearch determines whether the result should be displayed or recorded.

The project separates reporting and terminal presentation into dedicated components.

Relevant directories include:

```text
lib/report/
lib/view/
```

### 9.1 Terminal Output

The view components are responsible for presenting information in the terminal.

A simplified result might look like:

```text
[200] - /admin
[403] - /backup
[301] - /uploads
```

These lines are illustrative examples, not guaranteed output formatting.

### 9.2 Report Generation

Dirsearch can save scan results in different report formats.

Depending on the selected options and installed dependencies, supported reporting formats include:

- Plain text.
- JSON.
- XML.
- CSV.
- HTML.
- Database-backed reporting.

The report components handle the formatting and storage of scan information.

### 9.3 Why Reporting Matters

Reports help users:

- Review discovery results.
- Compare different scans.
- Preserve evidence.
- Document findings.
- Share results with authorized teams.

Reporting options will be explored in a later lesson.

## 10. Runtime and Request Backends

Modern Dirsearch versions support different execution approaches.

Understanding these concepts is important because the internal execution model can affect performance and compatibility.

### 10.1 Asynchronous Runtime

The current Python runtime uses asynchronous execution by default on supported Python versions.

Asynchronous execution allows the application to manage multiple operations without waiting for each one to finish sequentially.

This is useful for network-heavy applications because requests often spend significant time waiting for responses.

### 10.2 Threaded Runtime

Dirsearch also retains a synchronous Python stack that can be used for compatibility and comparison.

The `--sync` option selects the synchronous execution path.

The threaded runtime uses multiple threads to handle concurrent work.

### 10.3 Native Request Backend

Dirsearch also provides an optional Rust-based native request backend.

This backend is selected with:

```bash
--request-backend native
```

It is an optional installation path and requires the appropriate native build support.

### 10.4 Runtime Comparison

| Execution Approach | Description |
|---|---|
| Async Python | Uses asynchronous operations and is the default Python runtime on supported versions |
| Synchronous Python | Uses the legacy synchronous/threaded Python stack |
| Native Rust | Uses the optional native request engine |

These are execution choices, not separate discovery tools.

**Important:** The native backend has its own execution behavior and compatibility requirements. Do not assume that every option or feature behaves identically across all backends.

## 11. Complete Scan Lifecycle

Now combine the components into one simplified workflow.

Consider this command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -e php,html
```

The scan lifecycle can be represented as follows:

```text
+--------------------------+
|      User Command        |
+------------+-------------+
             |
             v
+--------------------------+
|     CLI Argument Parsing |
+------------+-------------+
             |
             v
+--------------------------+
|   Configuration Setup    |
+------------+-------------+
             |
             v
+--------------------------+
|      Controller          |
+------------+-------------+
             |
             v
+--------------------------+
|   Wordlist Processing    |
+------------+-------------+
             |
             v
+--------------------------+
| Candidate Path Generation|
+------------+-------------+
             |
             v
+--------------------------+
|    HTTP Request Engine   |
+------------+-------------+
             |
             v
+--------------------------+
|      Target Server       |
+------------+-------------+
             |
             v
+--------------------------+
|    Response Processing  |
+------------+-------------+
             |
             v
+--------------------------+
| Filtering and Calibration|
+------------+-------------+
             |
             v
+--------------------------+
|   Terminal / Reports     |
+--------------------------+
```

This lifecycle gives you a mental model for understanding the tool.

When a scan produces unexpected results, you can use this model to ask:

- Was the command parsed correctly?
- Was the expected wordlist loaded?
- Were candidate paths generated?
- Did requests reach the target?
- Did the server return unexpected responses?
- Did filtering remove results?
- Was the output saved correctly?

This is a much more effective troubleshooting approach than changing random command-line options.

## 12. Practical Exercise

Use your local Dirsearch repository for these exercises.

### Exercise 1 — Inspect the Main Entry Point

Open:

```text
dirsearch.py
```

Find the following elements:

1. Python version check.
2. Default option initialization.
3. Command-line argument parsing.
4. Controller initialization.
5. Controller execution.

Write down what each part does.

### Exercise 2 — Explore the Source Directories

Navigate into:

```text
lib/
```

Identify the following directories:

```text
connection/
controller/
core/
report/
view/
```

For each directory, write one sentence describing its responsibility.

### Exercise 3 — Inspect the Wordlist Data

Find the wordlist files available in:

```text
db/
```

Open one of the wordlists and inspect its entries.

Answer:

1. What types of names are included?
2. Are the entries mostly directories, files, or a mixture?
3. How might extensions change the generated candidates?

### Exercise 4 — Trace a Basic Scan

Run a controlled scan against a local application that you own.

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w tests/static/wordlist.txt \
  -q
```

Observe:

- Which target is used.
- Which wordlist is loaded.
- What results are displayed.
- Whether the scan completes successfully.

### Exercise 5 — Explore the Official Source Code

Open the following official source directories:

- [lib/connection](https://github.com/maurosoria/dirsearch/tree/master/lib/connection)
- [lib/controller](https://github.com/maurosoria/dirsearch/tree/master/lib/controller)
- [lib/core](https://github.com/maurosoria/dirsearch/tree/master/lib/core)
- [lib/report](https://github.com/maurosoria/dirsearch/tree/master/lib/report)
- [lib/view](https://github.com/maurosoria/dirsearch/tree/master/lib/view)

Choose one file from each directory and identify its main responsibility.

## 13. Knowledge Check

**1. Which file acts as the main command-line entry point?**

A. `config.ini`

B. `dirsearch.py`

C. `requirements.txt`

D. `README.md`

**2. Which directory contains the main controller components?**

A. `lib/controller/`

B. `lib/report/`

C. `lib/view/`

D. `db/`

**3. What is the primary responsibility of the controller?**

A. Store website files.

B. Coordinate scan execution.

C. Replace the HTTP protocol.

D. Manage the target's database.

**4. What is the purpose of wordlist processing?**

A. Encrypt HTTP responses.

B. Generate candidate paths for discovery.

C. Install Python.

D. Create database tables.

**5. Which directory handles HTTP and DNS communication?**

A. `lib/report/`

B. `lib/view/`

C. `lib/connection/`

D. `lib/utils/`

**6. What is the purpose of response processing?**

A. Interpret server responses and apply relevant analysis.

B. Install additional Python versions.

C. Modify the target's source code.

D. Generate random IP addresses.

**7. Which option selects the native request backend?**

A. `--native`

B. `--request-backend native`

C. `--rust-only`

D. `--backend-rust`

**8. Which directory is responsible for terminal presentation?**

A. `lib/view/`

B. `lib/controller/`

C. `lib/connection/`

D. `lib/core/`

## 14. Key Takeaways

- Dirsearch uses a modular Python architecture.
- `dirsearch.py` is the main command-line entry point.
- `lib/` contains the main application components.
- `lib/controller/` coordinates scan execution.
- Wordlist processing prepares candidate paths.
- `lib/connection/` handles HTTP and DNS communication.
- Response processing analyzes server responses.
- `lib/report/` handles report generation.
- `lib/view/` handles terminal presentation.
- Modern Dirsearch supports asynchronous execution.
- Synchronous and native request backends are also available.
- Understanding the scan lifecycle makes troubleshooting easier.

## 15. References

- [Dirsearch Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Main Entry Point](https://github.com/maurosoria/dirsearch/blob/master/dirsearch.py)
- [Dirsearch Repository Guidelines](https://github.com/maurosoria/dirsearch/blob/master/AGENTS.md)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official Documentation Index](https://github.com/maurosoria/dirsearch/blob/master/docs/index.md)
- [Dirsearch Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

## 16. Next Lesson

Continue to:

[07 — Command Structure](07_Command_Structure.md)

In the next lesson, you will learn how Dirsearch commands are structured, how options and arguments work, and how to build commands step by step.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

