# 57. Debugging and Testing

## 1. Overview

Debugging and testing are essential parts of maintaining and extending Dirsearch.

A scanner interacts with multiple external components:

- DNS resolution.
- HTTP and HTTPS connections.
- Request backends.
- Wordlist processing.
- Response handling.
- Filtering and classification.
- Reporting and output.

A problem in any of these components can affect scan behavior.

For developers, the challenge is not simply identifying that something went wrong. It is determining **where the failure occurred, why it happened, and how to prevent it from happening again**.

This lesson covers the debugging workflow, the project's testing structure, regression testing, and development validation.

### Learning Objectives

By the end of this lesson, you should be able to:

- Navigate Dirsearch's test structure.
- Run the complete test suite.
- Execute focused tests.
- Perform a CLI smoke test.
- Reproduce and isolate bugs.
- Use Python debugging tools.
- Write unit and integration tests.
- Understand regression testing.
- Validate changes before submitting them.

---

## 2. Understanding the Testing Environment

Before debugging Dirsearch, prepare a consistent development environment.

### 2.1 Clone the Repository

```bash
git clone https://github.com/maurosoria/dirsearch.git --depth 1
cd dirsearch
```

### 2.2 Check Python

Dirsearch requires Python 3.11 or newer.

```bash
python --version
```

### 2.3 Create a Virtual Environment

Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2.4 Install the Project

From the repository root:

```bash
python -m pip install --upgrade pip
python -m pip install .
```

This installs the project and its declared dependencies.

### 2.5 Verify the Installation

```bash
python dirsearch.py --version
```

Also inspect the available CLI options:

```bash
python dirsearch.py -h
```

Use `-hh` for the full option list.

---

## 3. Understanding the Test Structure

Dirsearch uses Python's `unittest` framework.

Tests are stored under:

```text
tests/
```

Static test resources are stored under:

```text
tests/static/
```

The repository organizes tests around the components they validate.

Examples of focused test modules include:

```text
tests/
├── connection/
│   ├── test_requester.py
│   └── test_dns.py
│
├── core/
│   └── test_scanner.py
│
└── static/
    └── wordlist.txt
```

This is an illustrative subset, not a complete listing of the repository.

### 3.1 Why Tests Are Organized by Component

Component-oriented tests help developers isolate failures.

For example:

| Component | Example test area |
|---|---|
| HTTP request handling | `tests/connection/test_requester.py` |
| DNS behavior | `tests/connection/test_dns.py` |
| Scanner behavior | `tests/core/test_scanner.py` |
| Static test resources | `tests/static/` |

If a DNS test fails, you can investigate DNS-related behavior before examining unrelated reporting code.

---

## 4. Running the Complete Test Suite

The official repository guidance identifies this as the canonical test command:

```bash
python -m unittest discover -s tests -t .
```

### 4.1 Understanding the Command

| Argument | Meaning |
|---|---|
| `python -m unittest` | Runs Python's unittest framework |
| `discover` | Automatically discovers tests |
| `-s tests` | Uses `tests/` as the starting directory |
| `-t .` | Uses the repository root as the top-level directory |

### 4.2 When to Run It

Run the complete suite:

- Before submitting a pull request.
- After modifying shared components.
- After changing request or response behavior.
- After updating dependencies.
- Before creating a release build.

A passing test suite provides useful evidence, but it does not prove that every possible runtime scenario works.

---

## 5. Running Focused Tests

Running every test after every small change can slow down development.

For faster feedback, execute the tests associated with the modified component.

The official development guidance documents this focused regression command:

```bash
python3 -m unittest \
    tests.connection.test_requester \
    tests.connection.test_dns \
    tests.core.test_scanner
```

### 5.1 Example Workflow

Suppose you changed request handling.

Start with:

```bash
python3 -m unittest tests.connection.test_requester
```

If the change also affects DNS or scanner behavior, run the relevant additional tests.

Then run the complete suite:

```bash
python -m unittest discover -s tests -t .
```

### 5.2 Focused Testing Strategy

A practical sequence is:

1. Run the test directly related to the change.
2. Run nearby component tests.
3. Run the complete test suite.
4. Perform a CLI smoke test.
5. Inspect the final Git diff.

This approach provides quick feedback while still checking for regressions.

---

## 6. CLI Smoke Testing

Unit tests do not always verify that the complete application can start and execute a scan.

A smoke test checks whether the main application workflow works at a basic level.

The official repository guidance provides this example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    -w tests/static/wordlist.txt \
    -q
```

For development, prefer a local test application or another explicitly authorized target.

### 6.1 What Does a Smoke Test Verify?

A basic CLI smoke test can help identify:

- Import errors.
- Startup failures.
- CLI parsing problems.
- Wordlist loading failures.
- Basic request execution problems.
- Unexpected application termination.

It does not comprehensively validate every feature.

### 6.2 Inspect the Version and Help

Additional smoke checks:

```bash
python3 dirsearch.py --version
```

```bash
python3 dirsearch.py -h
```

These are useful after changes to packaging, entry points, or CLI initialization.

---

## 7. Debugging a Failure Systematically

A good debugging process starts with a reproducible failure.

Avoid changing several components before understanding the problem.

Use the following workflow.

### Step 1 — Reproduce the Problem

Record:

- The command or code used.
- Python version.
- Operating system.
- Request backend.
- Relevant configuration.
- Error message.
- Expected behavior.
- Actual behavior.

Example problem report:

```text
Problem:
A scan terminates unexpectedly.

Expected:
The scan should complete and return the results.

Actual:
The process exits after a request error.

Environment:
Python 3.x
Local development installation

Reproduction:
A minimal command against a local test service.
```

### Step 2 — Identify the Failing Layer

Use the project architecture as a guide.

```text
CLI / Python API
       |
       v
Configuration
       |
       v
Controller
       |
       v
Connection Layer
       |
       v
Response Processing
       |
       v
Result Handling
       |
       v
Reporting
```

Ask:

- Does the application start?
- Is configuration loaded?
- Is the target parsed correctly?
- Is the request generated?
- Does the connection succeed?
- Is the response received?
- Is the result filtered?
- Is the result displayed or saved?

### Step 3 — Reduce the Reproduction

Remove unnecessary variables.

For example:

- Use one target.
- Use one wordlist entry.
- Disable unrelated options.
- Use a simple request method.
- Remove unnecessary headers.
- Avoid recursive scanning while investigating a basic request problem.

A smaller reproduction is easier to understand.

### Step 4 — Inspect the Relevant Code

Search for the relevant function or behavior.

```bash
grep -R "request" lib/
```

Inspect the relevant module and its callers.

Do not assume the function that displays an error is necessarily the component that caused it.

### Step 5 — Add a Focused Test

Once the expected behavior is understood, write a test that reproduces the problem.

A regression test should fail before the fix and pass after the fix.

### Step 6 — Implement and Verify the Fix

After implementing the change:

1. Run the new test.
2. Run focused regression tests.
3. Run the complete test suite.
4. Perform a smoke test.
5. Review the changes.

---

## 8. Using Python Debugging Tools

Python provides several tools that can help investigate failures.

### 8.1 Traceback Analysis

Consider:

```python
def calculate_length(value):
    return len(value)


def process_response(response):
    return calculate_length(response.body)
```

If `response` is `None`, the program may raise an exception.

A traceback helps identify the call sequence that led to the failure.

Read tracebacks from the bottom upward to find the exception type and the line where it occurred.

### 8.2 Using `print()` for Temporary Inspection

For simple local debugging:

```python
def process_response(response):
    print("Response:", response)
    print("Response type:", type(response))

    return len(response.body)
```

Temporary print statements can help inspect:

- Variable values.
- Object types.
- Function execution order.
- Unexpected empty values.

Remove unnecessary debugging statements before submitting a change.

### 8.3 Using `breakpoint()`

Python includes a built-in debugging breakpoint.

```python
def process_response(response):
    breakpoint()

    return len(response.body)
```

When execution reaches the breakpoint, Python enters the debugger.

Useful commands include:

| Command | Purpose |
|---|---|
| `n` | Execute the next line |
| `s` | Step into a function |
| `c` | Continue execution |
| `p variable` | Print a variable |
| `l` | Display nearby source lines |
| `q` | Quit the debugger |

Example:

```text
(Pdb) p response
(Pdb) p type(response)
(Pdb) n
```

This is useful when the failure depends on a specific object state.

### 8.4 Using Python Logging

For longer-running applications, logging is often more useful than temporary print statements.

```python
import logging

logger = logging.getLogger(__name__)


def process_response(response):
    logger.debug(
        "Processing response with status %s",
        response.status,
    )
```

Logging allows developers to control which messages are displayed.

Do not log authentication tokens, passwords, or sensitive response content.

---

## 9. Writing Unit Tests

A unit test verifies a small, isolated piece of functionality.

For example, consider a function that classifies HTTP status codes.

Create a test module:

```python
import unittest


def classify_status(status):
    if status in {200, 204}:
        return "success"

    if status in {301, 302, 307, 308}:
        return "redirect"

    if status == 403:
        return "forbidden"

    return "other"


class StatusClassificationTests(unittest.TestCase):

    def test_success(self):
        self.assertEqual(
            classify_status(200),
            "success",
        )

    def test_redirect(self):
        self.assertEqual(
            classify_status(302),
            "redirect",
        )

    def test_forbidden(self):
        self.assertEqual(
            classify_status(403),
            "forbidden",
        )

    def test_other(self):
        self.assertEqual(
            classify_status(500),
            "other",
        )


if __name__ == "__main__":
    unittest.main()
```

### 9.1 Important Assertions

Common `unittest` assertions include:

| Assertion | Purpose |
|---|---|
| `assertEqual(a, b)` | Checks equality |
| `assertNotEqual(a, b)` | Checks inequality |
| `assertTrue(value)` | Checks truth |
| `assertFalse(value)` | Checks falsehood |
| `assertIsNone(value)` | Checks for `None` |
| `assertIn(a, b)` | Checks membership |
| `assertRaises(Error)` | Checks whether an exception is raised |

### 9.2 Naming Conventions

The repository guidance recommends:

- Test files named like `test_requester.py`.
- Test methods beginning with `test_`.
- Tests placed under `tests/`.

Follow the existing conventions of the component you are modifying.

---

## 10. Integration and Regression Testing

Unit tests and integration tests answer different questions.

### 10.1 Unit Testing

Tests one component in isolation.

Example:

```text
Input
  |
  v
Status Classifier
  |
  v
Expected Classification
```

### 10.2 Integration Testing

Tests whether multiple components work together.

Example:

```text
Configuration
      |
      v
Scanner
      |
      v
HTTP Request
      |
      v
Response Processing
      |
      v
Result
```

### 10.3 Regression Testing

Regression testing checks whether a change has broken previously working behavior.

Imagine a modification to response filtering.

It should not accidentally break:

- Existing status-code filters.
- Response-size filters.
- Redirect handling.
- Normal result generation.

The best regression tests target the behavior most likely to be affected by the change.

### 10.4 Test Assertions Beyond Smoke Checks

The official project guidance recommends message-level or artifact-level assertions when modifying request, packaging, or report behavior.

For example, a report test should inspect the generated report's contents rather than only checking that a command completed.

A request test should verify relevant request behavior rather than only checking that no exception occurred.

---

## 11. Debugging Different Dirsearch Components

Different failure types require different investigation strategies.

### 11.1 DNS Problems

Possible symptoms:

- Hostname resolution failures.
- Incorrect target resolution.
- Connection attempts to unexpected addresses.

Investigate:

- The target hostname.
- DNS configuration.
- The DNS-related test module.
- Whether the failure occurs before an HTTP connection is established.

Relevant test:

```bash
python3 -m unittest tests.connection.test_dns
```

### 11.2 Request Handling Problems

Possible symptoms:

- Unexpected request failures.
- Incorrect response handling.
- Connection-related exceptions.

Investigate:

- Request parameters.
- Headers.
- Timeout behavior.
- TLS configuration.
- Proxy configuration.
- Request backend compatibility.

Relevant test:

```bash
python3 -m unittest tests.connection.test_requester
```

### 11.3 Scanner Problems

Possible symptoms:

- Incorrect result classification.
- Missing results.
- Unexpected scanning behavior.

Investigate:

- Wordlist input.
- Generated request paths.
- Response processing.
- Status filtering.
- Scanner control flow.

Relevant test:

```bash
python3 -m unittest tests.core.test_scanner
```

### 11.4 Reporting Problems

Possible symptoms:

- Missing report entries.
- Invalid output.
- Incorrect serialization.
- Unexpected report content.

Investigate:

- The report format.
- Result conversion.
- File-writing behavior.
- Encoding.
- Database-specific dependencies, if applicable.

When changing reporting behavior, validate the generated artifact itself.

### 11.5 Packaging Problems

Possible symptoms:

- The source installation works but a packaged executable fails.
- Missing runtime imports.
- Missing bundled data.
- Dependency loading failures.

Investigate:

- `pyproject.toml`.
- `setup.py`.
- `requirements/`.
- `pyinstaller/`.
- GitHub Actions workflows.
- Bundled runtime resources.

A successful source test does not guarantee that a packaged application contains every required resource.

---

## 12. Validating Compatibility-Sensitive Changes

Some changes affect more than the Python source code.

Examples include:

- Dependency changes.
- Packaging changes.
- Docker changes.
- Runtime stack changes.
- Native backend changes.
- Release workflow changes.

These require additional validation.

### 12.1 Dependency Validation

When changing dependencies, keep the relevant declarations aligned.

The official repository guidance specifically identifies:

```text
requirements.txt
requirements/runtime.txt
packaging metadata
```

Verify that installation still works:

```bash
python -m pip install .
```

### 12.2 Docker Validation

For changes involving Docker images, dependencies, release packaging, or stack defaults, the official development guidance recommends using the Compose-generated Bake plan.

The following example builds the async stack:

```bash
set -o pipefail

docker compose -f - build --print dirsearch <<'YAML' |
docker buildx bake --file - --allow=network.host --load dirsearch
services:
  dirsearch:
    image: dirsearch:test-async
    build:
      context: .
      dockerfile: Dockerfile
      network: host
      entitlements:
        - network.host
      args:
        DIRSEARCH_STACK: async
YAML
```

For compatibility-sensitive release changes, validate all relevant release stacks:

- `threaded`
- `async`
- `native-rust`

Do not assume that a change tested against one stack automatically works with the others.

### 12.3 Docker Smoke Tests

After building an image:

```bash
docker run --rm dirsearch:test-async --version
```

```bash
docker run --rm dirsearch:test-async --help
```

A minimal scan can also be performed with a mounted test wordlist:

```bash
docker run --rm \
    -v "$PWD/tests/static/wordlist.txt:/tmp/wordlist.txt:ro" \
    dirsearch:test-async \
    -u https://example.com \
    -w /tmp/wordlist.txt \
    -q
```

Use an authorized test target when executing this workflow.

---

## 13. Git-Based Debugging

Git can help identify when a regression was introduced.

### 13.1 Inspect the Working Tree

```bash
git status
```

### 13.2 Review Recent Commits

```bash
git log --oneline -10
```

### 13.3 Inspect Changes

```bash
git diff
```

### 13.4 Compare Against the Previous Commit

```bash
git diff HEAD~1 HEAD
```

### 13.5 Find the Commit That Introduced a Regression

Git provides:

```bash
git bisect
```

Example:

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Git then checks out commits between the known-good and known-bad points.

At each step, run the relevant reproduction or test.

Mark the result:

```bash
git bisect good
```

or:

```bash
git bisect bad
```

When the investigation is complete:

```bash
git bisect reset
```

This is especially useful when a bug appears after several changes.

---

## 14. A Complete Development Validation Workflow

Use the following sequence when preparing a Dirsearch modification.

### Phase 1 — Understand

- Reproduce the issue.
- Inspect the relevant implementation.
- Identify expected behavior.
- Find existing tests.

### Phase 2 — Implement

- Make a focused change.
- Follow project naming conventions.
- Preserve existing component boundaries.
- Avoid unrelated modifications.

### Phase 3 — Test

Run the new test first.

Then run focused tests:

```bash
python3 -m unittest \
    tests.connection.test_requester \
    tests.connection.test_dns \
    tests.core.test_scanner
```

Run the complete suite:

```bash
python -m unittest discover -s tests -t .
```

### Phase 4 — Smoke Test

```bash
python3 dirsearch.py --version
```

```bash
python3 dirsearch.py -h
```

Run a minimal scan against an authorized test target.

### Phase 5 — Review

```bash
git diff --check
git status
git diff
```

### Phase 6 — Document

Update relevant documentation when behavior, configuration, packaging, or CLI options change.

### Phase 7 — Commit

Use a short imperative commit message:

```bash
git add lib/ tests/
git commit -m "Fix response classification and add tests"
```

Stage only the files belonging to the change.

---

## 15. Practical Labs

<badge color="success">Hands-on exercises</badge>

### Lab 01 — Run the Existing Test Suite

**Objective:** Become familiar with Dirsearch's test environment.

Tasks:

1. Clone the official repository.
2. Create a virtual environment.
3. Install the project.
4. Run the complete unittest suite.
5. Record the number of tests and any failures.
6. Run the focused regression command.

**Expected result:** A working development environment and an understanding of the test workflow.

### Lab 02 — Perform a CLI Smoke Test

**Objective:** Verify basic application execution.

Tasks:

1. Inspect `tests/static/wordlist.txt`.
2. Run the version command.
3. Run the help command.
4. Execute a minimal scan against a local authorized target.
5. Inspect the output.

**Expected result:** Basic validation of the CLI entry point.

### Lab 03 — Write Your First Unit Test

**Objective:** Practice isolated testing.

Tasks:

1. Create a simple status classification function.
2. Write a `unittest.TestCase`.
3. Test successful responses.
4. Test redirects.
5. Test forbidden responses.
6. Test unexpected status codes.
7. Run the test module.

**Expected result:** A working test module with multiple assertions.

### Lab 04 — Debug a Deliberate Error

**Objective:** Practice using Python's debugger.

Tasks:

1. Create a function that expects a response object.
2. Pass an unexpected value.
3. Reproduce the exception.
4. Inspect the traceback.
5. Add `breakpoint()`.
6. Inspect variable values.
7. Correct the function.
8. Add a regression test.

**Expected result:** A reproducible bug report and a verified fix.

### Lab 05 — Test a Result Processing Change

**Objective:** Understand regression testing.

Tasks:

1. Create a result-processing helper.
2. Add a new classification rule.
3. Write tests for the new behavior.
4. Test existing classification cases.
5. Verify that the change does not alter unrelated behavior.

**Expected result:** A focused change with regression coverage.

### Lab 06 — Investigate a Git Regression

**Objective:** Practice historical debugging.

Tasks:

1. Create a test repository or use a disposable branch.
2. Introduce a deliberate bug in a small function.
3. Commit the working version.
4. Commit the broken version.
5. Use `git bisect`.
6. Identify the problematic commit.
7. Reset the bisect session.

**Expected result:** An understanding of how Git can isolate regressions.

---

## 16. Knowledge Check

**Question 1:** Which framework does Dirsearch use for its tests?

A. pytest  
B. unittest  
C. Jest  
D. Mocha

**Question 2:** What is the canonical test discovery command?

A. `python -m unittest discover -s tests -t .`  
B. `python dirsearch.py --test`  
C. `pip test dirsearch`  
D. `git test`

**Question 3:** Which test module is associated with DNS behavior?

A. `tests/core/test_scanner.py`  
B. `tests/connection/test_dns.py`  
C. `tests/report/test_html.py`  
D. `tests/static/test_dns.py`

**Question 4:** What is a regression test designed to detect?

A. New Python installations.  
B. Previously working behavior broken by a change.  
C. Missing Git branches.  
D. Invalid terminal colors.

**Question 5:** What does `breakpoint()` do?

A. Deletes a test.  
B. Starts Python's debugger at that location.  
C. Stops the operating system.  
D. Installs a dependency.

**Question 6:** Why should a failing issue be reproduced with minimal inputs?

A. To hide the problem.  
B. To make the failure easier to isolate.  
C. To avoid writing tests.  
D. To skip source inspection.

**Question 7:** When modifying report behavior, what should tests inspect?

A. Only the process exit code.  
B. Only the terminal color.  
C. The generated report contents or artifact.  
D. Only the Git commit message.

**Question 8:** Which command helps locate a regression across Git commits?

A. `git bisect`  
B. `git clone`  
C. `git clean`  
D. `git stash`

**Question 9:** Why should compatibility-sensitive changes be tested across relevant runtime stacks?

A. Each stack necessarily has identical behavior.  
B. A change working in one stack may fail in another.  
C. It eliminates the need for unit tests.  
D. It changes the project's license.

**Question 10:** What should be done before submitting a code modification?

A. Ignore the test suite.  
B. Remove all existing tests.  
C. Run relevant tests, review the diff, and validate the change.  
D. Commit unrelated files.

---

## 17. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Dirsearch uses Python's `unittest` framework. |
| 2 | A | This is the documented test discovery command. |
| 3 | B | DNS tests are located in `tests/connection/test_dns.py`. |
| 4 | B | Regression tests detect previously working behavior that has broken. |
| 5 | B | `breakpoint()` enters Python's debugger. |
| 6 | B | Minimal reproductions reduce unrelated variables. |
| 7 | C | Report tests should inspect the resulting artifact. |
| 8 | A | `git bisect` helps identify the commit that introduced a problem. |
| 9 | B | Different runtime stacks can behave differently. |
| 10 | C | Validation and review are essential before submission. |

---

## 18. Key Takeaways

- Dirsearch uses `unittest` for automated testing.
- The canonical test command is `python -m unittest discover -s tests -t .`.
- Focused tests provide faster feedback during development.
- CLI smoke tests verify basic application execution.
- Tracebacks help identify where exceptions occur.
- `breakpoint()` provides interactive debugging.
- Unit tests validate isolated behavior.
- Integration tests validate interactions between components.
- Regression tests protect existing functionality.
- Report and packaging changes require artifact-level validation.
- Compatibility-sensitive changes may require testing across multiple runtime stacks.
- Git history and `git bisect` can help identify regressions.
- A reliable fix includes a reproducible issue, a focused implementation, and appropriate tests.

---

## 19. References

- [Dirsearch — Official Repository Guidelines (AGENTS.md)](https://github.com/maurosoria/dirsearch/blob/master/AGENTS.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python — unittest](https://docs.python.org/3/library/unittest.html)
- [Python — pdb](https://docs.python.org/3/library/pdb.html)
- [Python — logging](https://docs.python.org/3/library/logging.html)
- [Git — git bisect](https://git-scm.com/docs/git-bisect)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>