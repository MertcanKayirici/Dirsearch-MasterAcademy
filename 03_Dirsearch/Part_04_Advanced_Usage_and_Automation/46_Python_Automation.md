# Python Automation

## 1. Overview

Python is a general-purpose programming language that can automate command-line tools, process files, manage workflows, and analyze data.

When working with Dirsearch, Python can be used to build automation scripts that:

- Execute Dirsearch against authorized targets.
- Process target lists.
- Manage command-line arguments.
- Capture standard output and errors.
- Detect execution failures.
- Apply timeouts.
- Organize scan reports.
- Generate summaries.
- Integrate scanning into larger applications.

There are two important approaches to controlling Dirsearch from Python:

1. **CLI automation:** Execute Dirsearch as an external process using Python's `subprocess` module.
2. **Python API integration:** Import Dirsearch's public Python API and work with its configuration and result objects directly.

This lesson focuses primarily on CLI automation. The public API will be examined in more detail in `55_Python_API_Overview.md`.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain Python-based command automation.
- Use Python's `subprocess` module.
- Execute Dirsearch commands from Python.
- Build command arguments safely.
- Read targets from a file.
- Validate target entries.
- Capture process output.
- Handle errors and timeouts.
- Generate separate reports for targets.
- Build a reusable multi-target automation script.

## 3. Understanding Python Automation

Python automation means writing code that performs repetitive operations without requiring manual interaction for every step.

Consider a workflow with three authorized targets:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
http://127.0.0.1:8082
```

Running Dirsearch manually against each target requires multiple commands.

Python can manage this process.

### 3.1 Manual Workflow

```text
Open Terminal
     |
     v
Run Dirsearch
     |
     v
Change Target
     |
     v
Run Dirsearch Again
     |
     v
Save Reports
```

### 3.2 Automated Workflow

```text
       Python Script
             |
             v
       Read Target File
             |
             v
       Validate Targets
             |
             v
       Build Command
             |
             v
       Execute Dirsearch
             |
             v
       Capture Exit Status
             |
             v
       Save Reports
             |
             v
       Generate Summary
```

Python acts as the controller. Dirsearch performs the actual discovery scan.

## 4. Preparing the Environment

For this lesson, use Python 3.11 or newer and an installed Dirsearch copy.

Example project structure:

```text
dirsearch-python-automation/
├── dirsearch/
│   └── dirsearch.py
│
├── wordlists/
│   └── common.txt
│
├── targets/
│   └── targets.txt
│
├── scripts/
│   └── scan.py
│
└── reports/
```

### 4.1 Check Python

```bash
python3 --version
```

### 4.2 Check Dirsearch

```bash
cd dirsearch
python3 dirsearch.py -h
```

For the complete option list:

```bash
python3 dirsearch.py -hh
```

### 4.3 Check the Required Python Module

The `subprocess` module is included in Python's standard library.

```python
import subprocess

print("Subprocess module is available.")
```

You do not need to install an additional package to use it.

## 5. Understanding the `subprocess` Module

Python's `subprocess` module allows a Python program to start and manage external processes.

For example, Python can execute:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080
```

The most commonly recommended high-level function for this type of task is:

```python
subprocess.run()
```

### 5.1 Basic Example

```python
import subprocess

result = subprocess.run(["python3", "--version"])

print("Exit code:", result.returncode)
```

### 5.2 Understanding the Result

`subprocess.run()` returns a `CompletedProcess` object.

Important attributes include:

| Attribute | Purpose |
|---|---|
| `args` | Command arguments used to start the process. |
| `returncode` | Process exit status. |
| `stdout` | Captured standard output, if requested. |
| `stderr` | Captured standard error, if requested. |

A return code of `0` conventionally indicates successful process completion.

A non-zero return code indicates that the process reported an unsuccessful execution.

A successful exit status does not guarantee that every HTTP request succeeded.

## 6. Running Dirsearch from Python

Now execute Dirsearch through Python.

### 6.1 Basic Execution

```python
import subprocess

command = [
    "python3",
    "./dirsearch/dirsearch.py",
    "-u",
    "http://127.0.0.1:8080",
    "-w",
    "./wordlists/common.txt"
]

result = subprocess.run(command)

print("Exit code:", result.returncode)
```

### 6.2 Why Use a List?

The command is represented as a Python list:

```python
command = [
    "python3",
    "./dirsearch/dirsearch.py",
    "-u",
    "http://127.0.0.1:8080"
]
```

Each item represents a separate command argument.

This is generally safer and easier to maintain than constructing one long shell command.

### 6.3 Avoid Unnecessary `shell=True`

Avoid this pattern when it is not needed:

```python
subprocess.run(
    "python3 dirsearch.py -u http://127.0.0.1:8080",
    shell=True
)
```

Using `shell=True` introduces shell interpretation and can create command-injection risks when untrusted input is included.

Prefer an argument list:

```python
subprocess.run([
    "python3",
    "dirsearch.py",
    "-u",
    "http://127.0.0.1:8080"
])
```

## 7. Using Variables for Configuration

Store reusable configuration in Python variables.

```python
DIRSEARCH_PATH = "./dirsearch/dirsearch.py"
WORDLIST_PATH = "./wordlists/common.txt"

TARGET = "http://127.0.0.1:8080"

EXTENSIONS = "php,html,js"
```

Build the command:

```python
import subprocess

command = [
    "python3",
    DIRSEARCH_PATH,
    "-u",
    TARGET,
    "-w",
    WORDLIST_PATH,
    "-e",
    EXTENSIONS
]

subprocess.run(command)
```

This separates configuration from command execution.

It also makes the script easier to modify.

## 8. Capturing Standard Output and Errors

By default, Python does not capture the command's output into the `CompletedProcess` object.

Use `capture_output=True` to capture both standard output and standard error.

### 8.1 Example

```python
import subprocess

command = ["python3", "--version"]

result = subprocess.run(
    command,
    capture_output=True,
    text=True
)

print("Output:")
print(result.stdout)

print("Errors:")
print(result.stderr)
```

### 8.2 Understanding `text=True`

Without text mode, captured output is normally returned as bytes.

With:

```python
text=True
```

Python returns decoded strings.

### 8.3 Capturing Dirsearch Output

```python
import subprocess

command = [
    "python3",
    "./dirsearch/dirsearch.py",
    "-u",
    "http://127.0.0.1:8080",
    "-w",
    "./wordlists/common.txt"
]

result = subprocess.run(
    command,
    capture_output=True,
    text=True
)

print(result.stdout)
```

### 8.4 When Should You Capture Output?

Capture output when you need to:

- Analyze terminal messages.
- Record execution information.
- Inspect errors.
- Build a summary.
- Pass command output to another Python function.

For long-running scans, consider writing output directly to files instead of keeping all output in memory.

## 9. Reading Targets from a File

Python can read target URLs from a text file.

Create:

```text
targets/targets.txt
```

Example contents:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
http://127.0.0.1:8082
```

### 9.1 Basic File Reading

```python
with open("targets/targets.txt", "r", encoding="utf-8") as file:
    targets = file.readlines()

print(targets)
```

### 9.2 Clean the Entries

`readlines()` preserves newline characters.

Use `strip()`:

```python
with open("targets/targets.txt", "r", encoding="utf-8") as file:
    targets = [
        line.strip()
        for line in file
        if line.strip()
    ]

print(targets)
```

### 9.3 Skip Comment Lines

A target file may contain comments:

```text
# Local application targets

http://127.0.0.1:8080
http://127.0.0.1:8081

# Additional test environment
http://127.0.0.1:8082
```

Process the file:

```python
targets = []

with open("targets/targets.txt", "r", encoding="utf-8") as file:
    for line in file:
        target = line.strip()

        if not target:
            continue

        if target.startswith("#"):
            continue

        targets.append(target)
```

This produces a clean list of target entries.

## 10. Basic Target Validation

Before executing a scan, validate the target entries.

Python provides the `urllib.parse` module for URL parsing.

Example:

```python
from urllib.parse import urlparse

def validate_target(target):
    parsed = urlparse(target)

    return (
        parsed.scheme in ("http", "https")
        and bool(parsed.hostname)
    )
```

Usage:

```python
targets = [
    "http://127.0.0.1:8080",
    "https://example.test",
    "invalid-target"
]

for target in targets:
    if validate_target(target):
        print("Accepted:", target)
    else:
        print("Rejected:", target)
```

### 10.1 What Does This Validation Check?

| Check | Purpose |
|---|---|
| `parsed.scheme` | Checks for HTTP or HTTPS. |
| `parsed.hostname` | Checks whether a hostname exists in the parsed URL. |

This is basic syntax validation.

It does not verify:

- Whether the server is reachable.
- Whether the hostname resolves.
- Whether the URL is within the authorized scope.
- Whether the application is available.

For real assessments, use an explicit scope allowlist in addition to syntax validation.

## 11. Executing Dirsearch for Multiple Targets

Now combine target-file processing with `subprocess.run()`.

```python
import subprocess

DIRSEARCH_PATH = "./dirsearch/dirsearch.py"
WORDLIST_PATH = "./wordlists/common.txt"

targets = [
    "http://127.0.0.1:8080",
    "http://127.0.0.1:8081"
]

for target in targets:

    print(f"Scanning: {target}")

    command = [
        "python3",
        DIRSEARCH_PATH,
        "-u",
        target,
        "-w",
        WORDLIST_PATH
    ]

    result = subprocess.run(command)

    print("Exit code:", result.returncode)
```

This example executes the scans sequentially.

The next target is processed after the current Dirsearch process finishes.

### 11.1 Why Sequential Execution?

Sequential execution is easier to understand and control.

It helps you:

- Keep request activity predictable.
- Separate target results.
- Simplify error handling.
- Avoid launching too many processes.

Parallel execution should only be introduced after considering the combined request volume and target limits.

## 12. Handling Errors

A robust automation script must handle failures.

Common problems include:

- Dirsearch script not found.
- Wordlist missing.
- Invalid command arguments.
- Python interpreter unavailable.
- Process execution errors.
- Network-related failures reported by Dirsearch.

### 12.1 Checking the Return Code

```python
import subprocess

command = ["python3", "--version"]

result = subprocess.run(command)

if result.returncode == 0:
    print("Command completed successfully.")
else:
    print("Command reported an error.")
```

### 12.2 Using `check=True`

You can ask Python to raise an exception when a process returns a non-zero exit status.

```python
import subprocess

try:
    subprocess.run(
        ["python3", "--version"],
        check=True
    )

    print("Command completed.")

except subprocess.CalledProcessError as error:
    print("Command failed.")
    print("Exit code:", error.returncode)
```

### 12.3 Handling Process Startup Errors

A process may fail to start at all.

For example, the requested executable may not exist.

```python
import subprocess

try:
    subprocess.run(
        ["missing-program"],
        check=True
    )

except FileNotFoundError:
    print("Executable was not found.")

except subprocess.CalledProcessError as error:
    print("Process failed:", error.returncode)
```

These are different failure conditions:

- `FileNotFoundError`: Python could not start the executable.
- `CalledProcessError`: The process started but returned a non-zero status when `check=True` was used.

## 13. Using Timeouts

Some scans may take longer than expected.

Python allows you to set a timeout for process execution.

Example:

```python
import subprocess

command = [
    "python3",
    "./dirsearch/dirsearch.py",
    "-u",
    "http://127.0.0.1:8080",
    "-w",
    "./wordlists/common.txt"
]

try:
    result = subprocess.run(
        command,
        timeout=300
    )

    print("Exit code:", result.returncode)

except subprocess.TimeoutExpired:
    print("The process exceeded the allowed time.")
```

### 13.1 Understanding the Timeout

```python
timeout=300
```

The Python subprocess call waits up to 300 seconds.

If the timeout expires, Python raises `TimeoutExpired` and terminates the child process.

This is different from Dirsearch's own scan-time controls.

Dirsearch also provides options such as:

```bash
--timeout
--max-time
--target-max-time
```

These control different aspects of the scan.

Do not confuse an HTTP request timeout with a Python process timeout.

## 14. Saving Reports Automatically

Dirsearch supports several report formats.

The CLI options include:

```bash
-O json
-o results.json
```

For example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8080 \
    -w wordlist.txt \
    -O json \
    -o results.json
```

### 14.1 Generate Report Paths in Python

```python
from pathlib import Path

report_dir = Path("reports")

report_dir.mkdir(parents=True, exist_ok=True)

report_file = report_dir / "target_001.json"

print(report_file)
```

`Path` provides an object-oriented way to work with filesystem paths.

### 14.2 Use Separate Reports for Targets

```python
command = [
    "python3",
    DIRSEARCH_PATH,
    "-u",
    target,
    "-w",
    WORDLIST_PATH,
    "-O",
    "json",
    "-o",
    str(report_file)
]
```

This allows each target to have its own report file.

### 14.3 Create a Unique Run Directory

```python
from datetime import datetime
from pathlib import Path

timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

run_dir = Path("reports") / f"run_{timestamp}"

run_dir.mkdir(parents=True, exist_ok=True)
```

Example:

```text
reports/
└── run_20261203_143000/
    ├── target_001.json
    ├── target_002.json
    └── target_003.json
```

The timestamp is illustrative.

## 15. Logging Execution Information

Python's built-in `logging` module provides structured logging.

Example:

```python
import logging

logging.basicConfig(
    filename="scan.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Automation started.")
logging.warning("A target was skipped.")
logging.error("A scan process failed.")
```

### 15.1 Common Logging Levels

| Level | Purpose |
|---|---|
| `DEBUG` | Detailed diagnostic information. |
| `INFO` | Normal execution information. |
| `WARNING` | Unexpected but recoverable conditions. |
| `ERROR` | An operation failed. |
| `CRITICAL` | A serious failure affecting the application. |

### 15.2 Logging a Scan

```python
logging.info("Starting target: %s", target)

if result.returncode == 0:
    logging.info("Completed target: %s", target)
else:
    logging.error(
        "Dirsearch failed for %s with exit code %s",
        target,
        result.returncode
    )
```

Logging is useful when scans run unattended or process many targets.

## 16. Building a Complete Python Automation Script

Now combine the concepts from this lesson.

The script below:

1. Checks required files.
2. Reads targets from a file.
3. Skips blank and comment lines.
4. Performs basic URL validation.
5. Checks targets against an explicit allowlist.
6. Creates a unique report directory.
7. Runs Dirsearch sequentially.
8. Generates one JSON report per target.
9. Records execution logs.
10. Handles process failures and timeouts.
11. Prints a final summary.

### 16.1 Create the Script

Create:

```text
scripts/scan.py
```

Contents:

```python
import logging
import subprocess

from datetime import datetime
from pathlib import Path
from urllib.parse import urlparse


# Configuration
DIRSEARCH_PATH = Path("./dirsearch/dirsearch.py")
WORDLIST_PATH = Path("./wordlists/common.txt")
TARGET_FILE = Path("./targets/targets.txt")

MAX_RATE = "5"
PROCESS_TIMEOUT = 300

# Explicitly approved local lab targets
ALLOWED_HOSTS = {
    "127.0.0.1"
}


def validate_target(target):
    """Perform basic URL syntax validation."""

    parsed = urlparse(target)

    return (
        parsed.scheme in ("http", "https")
        and bool(parsed.hostname)
    )


def is_authorized_target(target):
    """Check whether the target hostname is in the allowlist."""

    parsed = urlparse(target)

    return parsed.hostname in ALLOWED_HOSTS


def load_targets(file_path):
    """Read targets while ignoring blank and comment lines."""

    targets = []

    with file_path.open("r", encoding="utf-8") as file:
        for line in file:

            target = line.strip()

            if not target:
                continue

            if target.startswith("#"):
                continue

            targets.append(target)

    return targets


def build_command(target, report_file):
    """Build a Dirsearch command as an argument list."""

    return [
        "python3",
        str(DIRSEARCH_PATH),
        "-u",
        target,
        "-w",
        str(WORDLIST_PATH),
        "-e",
        "php,html,js",
        "--max-rate",
        MAX_RATE,
        "-O",
        "json",
        "-o",
        str(report_file)
    ]


def main():

    # Validate required files
    if not DIRSEARCH_PATH.is_file():
        raise FileNotFoundError("Dirsearch script not found.")

    if not WORDLIST_PATH.is_file():
        raise FileNotFoundError("Wordlist not found.")

    if not TARGET_FILE.is_file():
        raise FileNotFoundError("Target file not found.")

    # Create a unique run directory
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    run_dir = Path("reports") / f"run_{timestamp}"

    run_dir.mkdir(parents=True, exist_ok=True)

    # Configure logging
    logging.basicConfig(
        filename=run_dir / "automation.log",
        level=logging.INFO,
        format="%(asctime)s - %(levelname)s - %(message)s"
    )

    targets = load_targets(TARGET_FILE)

    completed = 0
    failed = 0
    skipped = 0

    logging.info("Automation started.")

    for index, target in enumerate(targets, start=1):

        print(f"\n[{index}] Processing: {target}")

        if not validate_target(target):
            print("Skipped: Invalid URL format.")
            logging.warning("Invalid target entry: %s", target)
            skipped += 1
            continue

        if not is_authorized_target(target):
            print("Skipped: Host is not in the approved allowlist.")
            logging.warning("Out-of-scope target rejected: %s", target)
            skipped += 1
            continue

        report_file = run_dir / f"target_{index:03d}.json"

        command = build_command(target, report_file)

        try:

            result = subprocess.run(
                command,
                capture_output=True,
                text=True,
                timeout=PROCESS_TIMEOUT,
                check=False
            )

            if result.stdout:
                logging.info(
                    "Output for %s:\n%s",
                    target,
                    result.stdout
                )

            if result.stderr:
                logging.warning(
                    "Stderr for %s:\n%s",
                    target,
                    result.stderr
                )

            if result.returncode == 0:

                print("Process completed.")

                logging.info("Completed: %s", target)

                completed += 1

            else:

                print(
                    "Process failed with exit code:",
                    result.returncode
                )

                logging.error(
                    "Failed: %s (exit code %s)",
                    target,
                    result.returncode
                )

                failed += 1

        except subprocess.TimeoutExpired:

            print("Process timed out.")

            logging.error("Timeout: %s", target)

            failed += 1

        except OSError as error:

            print("Execution error:", error)

            logging.exception(
                "Could not execute Dirsearch for %s",
                target
            )

            failed += 1

    # Final summary
    print("\n==============================")
    print("       SCAN SUMMARY")
    print("==============================")

    print("Total targets:", len(targets))
    print("Completed:", completed)
    print("Failed:", failed)
    print("Skipped:", skipped)
    print("Reports:", run_dir)

    logging.info(
        "Finished. Total=%s Completed=%s Failed=%s Skipped=%s",
        len(targets),
        completed,
        failed,
        skipped
    )


if __name__ == "__main__":
    main()
```

### 16.2 Prepare the Target File

Create:

```text
targets/targets.txt
```

Example:

```text
# Local Dirsearch lab

http://127.0.0.1:8080
http://127.0.0.1:8081
http://127.0.0.1:8082
```

All three targets use the loopback hostname, so they pass the example hostname allowlist.

The local services must actually be running for the scans to produce meaningful results.

### 16.3 Execute the Script

From the project root:

```bash
python3 scripts/scan.py
```

### 16.4 Expected Report Structure

```text
reports/
└── run_20261203_143000/
    ├── automation.log
    ├── target_001.json
    ├── target_002.json
    └── target_003.json
```

The report directory name depends on the execution time.

### 16.5 Important Implementation Notes

- The example uses a hostname allowlist, not a complete network-scope validator.
- The allowlist does not verify the exact port or URL path. A production assessment should validate the complete approved target scope.
- The script runs scans sequentially.
- `MAX_RATE` applies to each Dirsearch process, not to a global scheduler.
- Captured output is stored in memory for each process. For very large output, redirect it to files instead.
- `PROCESS_TIMEOUT` controls the Python subprocess wait, not the timeout of each HTTP request.
- A process returning code `0` is counted as completed; this does not mean every HTTP request succeeded.
- The report file is expected to be written by Dirsearch. Check its existence and contents before treating it as a valid report.

## 17. CLI Automation vs. Dirsearch Python API

Dirsearch also provides a public Python API.

These two approaches serve different purposes.

### 17.1 CLI Automation

Python launches Dirsearch as an external process.

```python
import subprocess

result = subprocess.run([
    "python3",
    "dirsearch/dirsearch.py",
    "-u",
    "http://127.0.0.1:8080",
    "-w",
    "wordlists/common.txt"
])
```

This approach is useful when you want to control the existing command-line application.

### 17.2 Python API

The public API allows Python code to configure and run Dirsearch directly.

A minimal example from the current official documentation:

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig

config = FuzzerConfig(
    url="https://example.com",
    wordlist=["admin", "login.php", "api/users"]
)

results = DirsearchFuzzer(config).run()

for result in results:
    print(
        result.status,
        result.path,
        result.url,
        result.length
    )
```

This approach does not execute the CLI as a separate process.

It uses the public library interface.

### 17.3 Comparison

| Feature | CLI + `subprocess` | Python API |
|---|---|---|
| Executes CLI | Yes | No |
| Uses CLI arguments | Yes | No |
| Returns structured result objects | Not automatically | Yes |
| Captures process exit status | Yes | Not as a CLI process |
| Integrates with Python code | Through process I/O | Directly |
| CLI feature coverage | Uses CLI options | Not full CLI parity |

The Python API has its own documented capabilities and limitations.

For example, the current API documentation identifies recursive scanning, session resume, native request backend selection, and CLI report writers as CLI-only features.

Use the public API documentation when building direct integrations.

## 18. Common Mistakes

### 18.1 Building Commands as Strings

Problem:

```python
command = (
    "python3 dirsearch.py "
    "-u " + target
)

subprocess.run(command, shell=True)
```

This can introduce quoting problems and command-injection risks.

Solution:

Use an argument list:

```python
command = [
    "python3",
    "dirsearch.py",
    "-u",
    target
]

subprocess.run(command)
```

### 18.2 Forgetting `capture_output=True`

Problem:

You expect `result.stdout` to contain terminal output, but output capture was not enabled.

Solution:

```python
result = subprocess.run(
    command,
    capture_output=True,
    text=True
)
```

### 18.3 Ignoring Return Codes

Problem:

The script assumes every process completed successfully.

Solution:

Inspect:

```python
result.returncode
```

### 18.4 Treating URL Parsing as Authorization

Problem:

A syntactically valid URL is automatically accepted as an approved target.

Solution:

Use an explicit scope allowlist and validate the complete target against the assessment rules.

### 18.5 Using One Report File for Every Target

Problem:

Each execution overwrites the previous report.

Solution:

Generate a separate output path for each target.

### 18.6 Capturing Excessive Output in Memory

Problem:

A large scan produces substantial terminal output.

Solution:

Redirect output to log files instead of always using `capture_output=True`.

### 18.7 Confusing API and CLI Features

Problem:

A CLI option is assumed to be available through the Python API.

Solution:

Check the official API documentation. The API does not provide full CLI feature parity.

## 19. Practical Lab

All exercises must use local applications or systems you own or have explicit permission to test.

### Lab Environment

Prepare:

```text
dirsearch-python-automation/
├── dirsearch/
│   └── dirsearch.py
├── wordlists/
│   └── common.txt
├── targets/
│   └── targets.txt
├── scripts/
└── reports/
```

Use local services such as:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
```

### Exercise 1 — Import Subprocess

Write a Python program that:

1. Imports `subprocess`.
2. Executes `python3 --version`.
3. Prints the exit status.

Questions:

1. What does `subprocess` do?
2. What does `subprocess.run()` return?
3. What is `returncode`?

### Exercise 2 — Execute Dirsearch

Write a Python program that executes Dirsearch against one local target.

Use:

- The Dirsearch script path.
- A target URL.
- A wordlist.

Do not use `shell=True`.

### Exercise 3 — Capture Output

Modify the program to capture:

- Standard output.
- Standard error.
- Exit status.

Print each value separately.

### Exercise 4 — Read Targets from a File

Create:

```text
targets/targets.txt
```

Write code that:

- Reads each line.
- Removes surrounding whitespace.
- Ignores empty lines.
- Ignores comment lines.
- Stores valid entries in a list.

### Exercise 5 — Validate Targets

Implement:

```python
validate_target(target)
```

The function should check whether the URL has:

- An HTTP or HTTPS scheme.
- A hostname.

Test it with valid and invalid examples.

### Exercise 6 — Handle Errors

Modify your Dirsearch execution to handle:

- `FileNotFoundError`.
- `subprocess.CalledProcessError`.
- `subprocess.TimeoutExpired`.

Explain the difference between a process that cannot start and a process that starts but returns a non-zero exit code.

### Exercise 7 — Generate JSON Reports

Run Dirsearch with:

```bash
-O json
-o report.json
```

Generate a unique report filename for every target.

### Exercise 8 — Build the Complete Automation Script

Implement the script from Section 16.

Verify that:

- Missing files are detected.
- Blank lines are ignored.
- Comment lines are ignored.
- Invalid URLs are rejected.
- Out-of-scope hosts are skipped.
- Scans execute sequentially.
- Separate JSON reports are generated.
- Failures are recorded.
- A final summary is displayed.

### Exercise 9 — Compare CLI and Python API

Read the official Dirsearch Python API documentation.

Answer:

1. What is `FuzzerConfig`?
2. What does `DirsearchFuzzer` do?
3. What does `run()` return?
4. What information is available in a `FuzzerResult`?
5. Which capabilities are documented as CLI-only?

Do not assume that every CLI option has an equivalent Python API setting.

## 20. Knowledge Check

### Questions

**1. Which Python module is used to execute external commands?**

A. `subprocess`

B. `json`

C. `datetime`

D. `pathlib`

**2. What does `subprocess.run()` return?**

A. A `CompletedProcess` object.

B. A Python list of URLs.

C. A JSON report.

D. A Bash script.

**3. Which attribute contains the process exit status?**

A. `stdout`

B. `stderr`

C. `returncode`

D. `args`

**4. What does `capture_output=True` do?**

A. Captures standard output and standard error.

B. Generates a JSON report automatically.

C. Changes the HTTP method.

D. Enables recursion.

**5. What is the purpose of `text=True`?**

A. Requests decoded text output instead of bytes.

B. Enables colored terminal output.

C. Changes the wordlist format.

D. Enables HTTPS.

**6. Why should command arguments usually be passed as a list?**

A. To preserve argument boundaries and avoid unnecessary shell interpretation.

B. To automatically validate authorization.

C. To increase the request rate.

D. To generate reports.

**7. What happens when `timeout` expires in `subprocess.run()`?**

A. Python raises `TimeoutExpired` and terminates the child process.

B. Dirsearch automatically resumes.

C. The target becomes authorized.

D. The process is guaranteed to finish successfully.

**8. Which exception is raised when `check=True` and a process returns a non-zero status?**

A. `FileNotFoundError`

B. `CalledProcessError`

C. `ValueError`

D. `KeyError`

**9. What is the purpose of `pathlib.Path`?**

A. Working with filesystem paths.

B. Sending HTTP requests.

C. Parsing HTTP headers.

D. Managing DNS records.

**10. What is the main difference between CLI automation and direct Python API integration?**

A. CLI automation starts an external process, while the API is imported and called directly.

B. Both approaches always use identical interfaces.

C. The API requires Bash.

D. CLI automation cannot process multiple targets.

### Answer Key

1. **A** — `subprocess` manages external processes.
2. **A** — `subprocess.run()` returns a `CompletedProcess` object.
3. **C** — `returncode` contains the process exit status.
4. **A** — Both output streams are captured.
5. **A** — Text mode returns decoded strings.
6. **A** — Argument lists preserve boundaries and avoid unnecessary shell interpretation.
7. **A** — The timeout raises an exception and terminates the child process.
8. **B** — `CalledProcessError` represents a non-zero exit status when checking is enabled.
9. **A** — `pathlib` provides filesystem path operations.
10. **A** — One controls the CLI process; the other uses the library directly.

## 21. Key Takeaways

- Python can automate Dirsearch through external process execution.
- `subprocess.run()` is the primary high-level function for straightforward command execution.
- Pass commands as argument lists rather than constructing shell strings.
- `capture_output=True` captures standard output and standard error.
- `text=True` provides decoded text.
- `returncode` helps determine process completion status.
- Exceptions allow scripts to handle startup failures and timeouts.
- Python can read and validate target lists.
- Separate reports make multi-target workflows easier to manage.
- Logging preserves execution history.
- An allowlist helps enforce assessment scope.
- Dirsearch also provides a public Python API, but it does not offer full CLI feature parity.

## 22. References

- [Dirsearch — Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Python API](https://github.com/maurosoria/dirsearch/blob/master/docs/python-api.md)
- [Python — subprocess Documentation](https://docs.python.org/3/library/subprocess.html)
- [Python — pathlib Documentation](https://docs.python.org/3/library/pathlib.html)
- [Python — urllib.parse Documentation](https://docs.python.org/3/library/urllib.parse.html)
- [Python — logging Documentation](https://docs.python.org/3/library/logging.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>