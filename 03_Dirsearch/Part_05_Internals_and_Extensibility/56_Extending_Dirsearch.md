# 56. Extending Dirsearch

## 1. Overview

Dirsearch is an open-source Python project that can be extended through integrations, custom automation, and modifications to its source code.

Extending Dirsearch does not necessarily mean changing its internal implementation.

There are several ways to build additional functionality around the project:

1. Use the public Python API.
2. Build external automation around the CLI.
3. Develop custom result-processing components.
4. Modify existing source code.
5. Contribute new functionality to the upstream project.

Understanding these approaches helps developers choose the right extension strategy without creating unnecessary dependencies on internal implementation details.

### Learning Objectives

By the end of this lesson, you should be able to:

- Identify different ways to extend Dirsearch.
- Distinguish public API integration from internal modifications.
- Build a custom Python integration.
- Process and transform scan results.
- Understand the source-code modification workflow.
- Add a feature without unnecessarily coupling it to unrelated components.
- Test and document custom functionality.
- Prepare a contribution for upstream review.

---

## 2. What Does Extending Dirsearch Mean?

Consider a situation where you want to use Dirsearch as part of a larger security assessment application.

Your application might need to:

- Accept targets from a database.
- Validate authorized scope.
- Generate custom wordlists.
- Execute directory discovery.
- Classify discovered endpoints.
- Store results in a database.
- Generate custom reports.
- Notify another service when a finding appears.

Some of these tasks can be implemented without modifying Dirsearch itself.

Other requirements may need changes to the project.

### 2.1 Extension Approaches

| Approach | Modifies Dirsearch source? | Typical purpose |
|---|---|---|
| Python API integration | No | Programmatic scanning |
| CLI automation | No | External workflows |
| Result processing | No | Custom analysis and reporting |
| Source modification | Yes | New scanner functionality |
| Upstream contribution | Yes | Improve the original project |

The best approach is usually the one that solves the requirement with the least unnecessary coupling.

---

## 3. Understand the Public API Before Modifying Source Code

The public Python API should be the first extension point to investigate.

It provides structured configuration and results.

Example:

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig


config = FuzzerConfig(
    url="http://127.0.0.1:8000",
    wordlist=[
        "admin",
        "login",
        "api/users",
    ],
)

results = DirsearchFuzzer(config).run()

for result in results:
    print(
        result.status,
        result.url,
        result.length,
    )
```

This approach allows another Python application to use Dirsearch without directly importing its internal implementation modules.

### 3.1 Why Public APIs Are Important

Compare these approaches.

**Public API:**

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig
```

**Internal implementation import:**

```python
from lib.core import controller
```

The first approach uses the project's documented integration interface.

The second approach depends on internal implementation details.

Internal modules can change during development. A change to an internal class or function may break an external integration.

### 3.2 When the Public API Is Enough

Use the public API when the requirement involves:

- Programmatic scan configuration.
- Custom wordlists.
- Template-based path generation.
- Authenticated sessions.
- Custom result callbacks.
- Custom result predicates.
- Integration with another Python application.

Do not modify the scanner simply because you want to process its results differently.

---

## 4. Build an External Integration

Let's create a small application that uses Dirsearch and performs additional processing.

The example will:

1. Configure a local authorized target.
2. Execute a scan.
3. Process structured results.
4. Classify HTTP responses.
5. Produce a custom summary.

### 4.1 Project Structure

```text
dirsearch-extension-lab/
│
├── app.py
├── scanner.py
├── result_processor.py
├── requirements.txt
│
└── reports/
```

This is an external application structure, not a modification to Dirsearch's internal repository.

### 4.2 Scanner Module

Create `scanner.py`:

```python
from dirsearch import DirsearchFuzzer, FuzzerConfig


def run_scan(target, wordlist):
    config = FuzzerConfig(
        url=target,
        wordlist=wordlist,
        include_status_codes={
            200,
            204,
            301,
            302,
            401,
            403,
        },
    )

    return DirsearchFuzzer(config).run()
```

The module is responsible only for configuring and executing the scan.

### 4.3 Result Processor

Create `result_processor.py`:

```python
def classify_result(result):
    if result.status in {200, 204}:
        return "Accessible"

    if result.status in {301, 302, 307, 308}:
        return "Redirect"

    if result.status == 401:
        return "Authentication Required"

    if result.status == 403:
        return "Forbidden"

    return "Other"


def process_results(results):
    processed = []

    for result in results:
        processed.append({
            "url": result.url,
            "path": result.path,
            "status": result.status,
            "length": result.length,
            "classification": classify_result(result),
        })

    return processed
```

This module does not change how Dirsearch generates requests.

It only interprets the returned results.

### 4.4 Application Entry Point

Create `app.py`:

```python
from scanner import run_scan
from result_processor import process_results


TARGET = "http://127.0.0.1:8000"

WORDLIST = [
    "admin",
    "login",
    "dashboard",
    "api/users",
]


def main():
    results = run_scan(
        TARGET,
        WORDLIST,
    )

    processed = process_results(results)

    for item in processed:
        print(
            item["classification"],
            item["status"],
            item["url"],
        )


if __name__ == "__main__":
    main()
```

### 4.5 Architecture

```text
app.py
  |
  v
scanner.py
  |
  v
Dirsearch Python API
  |
  v
Structured Results
  |
  v
result_processor.py
  |
  v
Custom Application Output
```

The separation makes the application easier to maintain.

If the result classification logic changes, the scanner module does not need to change.

---

## 5. Extending Result Processing

A common requirement is to enrich scan results with additional information.

For example, you might want to classify findings according to:

- HTTP status.
- Content type.
- Redirect destination.
- Response length.
- Known application markers.

These operations can be implemented outside Dirsearch.

### 5.1 Content-Type Classification

```python
def identify_content_type(result):
    content_type = (
        result.content_type or ""
    ).lower()

    if "application/json" in content_type:
        return "JSON"

    if "text/html" in content_type:
        return "HTML"

    if "image/" in content_type:
        return "Image"

    return "Other"
```

### 5.2 Redirect Analysis

```python
def inspect_redirect(result):
    if not result.redirect:
        return None

    return {
        "source": result.url,
        "destination": result.redirect,
    }
```

### 5.3 Response Marker Detection

```python
def contains_marker(result, marker):
    body = result.body[:8192].decode(
        "utf-8",
        errors="replace",
    )

    return marker.lower() in body.lower()
```

Example:

```python
if contains_marker(result, "swagger"):
    print("Possible API documentation candidate:", result.url)
```

A matching marker is only a candidate indicator.

It does not prove that an endpoint is exploitable or exposes sensitive information.

### 5.4 Important Design Principle

Keep scanner execution and result interpretation separate.

This allows the same processor to work with:

- Dirsearch API results.
- Previously saved results.
- Test fixtures.
- Results from another compatible scanner.

---

## 6. Extending Through CLI Automation

Not every extension needs the Python API.

Sometimes an external application only needs to execute the existing CLI.

For example, a Python application can call Dirsearch as a subprocess.

```python
import subprocess


command = [
    "python",
    "dirsearch.py",
    "-u",
    "http://127.0.0.1:8000",
    "-w",
    "wordlist.txt",
    "-O",
    "json",
    "-o",
    "reports/results.json",
]

process = subprocess.run(
    command,
    capture_output=True,
    text=True,
    timeout=300,
)

print("Exit code:", process.returncode)
print(process.stdout)
```

### 6.1 Why Use CLI Automation?

CLI automation is useful when:

- You need CLI-only features.
- You want to reuse an existing command workflow.
- You need a process boundary between applications.
- You want to avoid depending on internal Python modules.

### 6.2 API or CLI?

| Requirement | Recommended approach |
|---|---|
| Structured Python objects | Python API |
| CLI-only recursion | CLI |
| CLI session resume | CLI |
| Custom Python callbacks | Python API |
| Existing shell automation | CLI |
| Integration with a Python service | Python API |
| Custom report processing | Either |

Choose based on the required capabilities, not personal preference alone.

---

## 7. When Source Code Modification Is Necessary

Some requirements cannot be implemented through the public API or external automation.

Examples include:

- Changing request-generation behavior.
- Adding a new internal response-processing capability.
- Modifying how a scan component handles a particular condition.
- Improving an existing internal algorithm.
- Adding support for a new internal workflow.

These requirements may justify modifying Dirsearch's source code.

Before changing anything, understand the project's architecture.

### 7.1 Relevant Source Areas

The repository contains several major implementation areas.

| Area | General responsibility |
|---|---|
| `lib/connection/` | HTTP communication |
| `lib/controller/` | Scan coordination |
| `lib/core/` | Core scanner behavior |
| `lib/parse/` | Input and parsing logic |
| `lib/report/` | Report generation |
| `lib/utils/` | Supporting utilities |
| `lib/view/` | Terminal presentation |
| `db/` | Bundled discovery data and related resources |
| `tests/` | Automated tests |

This table is an architectural guide, not a guarantee that every future feature belongs in only one directory.

A feature may involve several components.

### 7.2 Follow the Existing Architecture

Suppose you want to add a new response classification rule.

Do not immediately modify the request-generation layer.

First determine:

1. Where the response is received.
2. Where the response is normalized.
3. Where existing filters are applied.
4. Where results are classified.
5. Where the result is displayed or stored.
6. Which tests cover the affected behavior.

Modify the narrowest appropriate component.

---

## 8. A Safe Source Modification Workflow

Use a separate development branch.

```bash
git clone https://github.com/maurosoria/dirsearch.git
cd dirsearch
```

Create a branch:

```bash
git switch -c feature/custom-response-classification
```

Inspect the repository:

```bash
git status
git log -5 --oneline
```

Explore the relevant source directories:

```bash
find lib -maxdepth 2 -type f
```

Search for existing response-processing logic:

```bash
grep -R "status_code" lib/
```

Search for existing tests:

```bash
find tests -type f
```

### 8.1 Before Changing Code

Write down:

- The current behavior.
- The desired behavior.
- The affected component.
- Expected inputs.
- Expected outputs.
- Failure conditions.
- Required tests.

This prevents unnecessary modifications.

### 8.2 Make a Small Change

Avoid combining unrelated improvements into one patch.

For example, if you are adding a response classification capability:

- Do not simultaneously redesign the CLI.
- Do not rename unrelated classes.
- Do not replace the request backend.
- Do not restructure the report subsystem.

A small patch is easier to review and debug.

---

## 9. Testing an Extension

Every source modification should include appropriate tests.

Dirsearch uses Python's `unittest` framework.

The official development guidance documents:

```bash
python -m unittest discover -s tests -t .
```

You can also run focused test modules:

```bash
python3 -m unittest \
    tests.connection.test_requester \
    tests.connection.test_dns \
    tests.core.test_scanner
```

These commands exercise the existing test suite.

For a new feature, add tests that cover the new behavior rather than relying exclusively on existing tests.

### 9.1 Example Test Design

Imagine you have a custom classification function:

```python
def classify_status(status):
    if status in {200, 204}:
        return "success"

    if status in {301, 302, 307, 308}:
        return "redirect"

    if status == 403:
        return "forbidden"

    return "other"
```

Create tests:

```python
import unittest

from result_processor import classify_status


class ClassificationTests(unittest.TestCase):

    def test_success_status(self):
        self.assertEqual(
            classify_status(200),
            "success",
        )

    def test_redirect_status(self):
        self.assertEqual(
            classify_status(302),
            "redirect",
        )

    def test_forbidden_status(self):
        self.assertEqual(
            classify_status(403),
            "forbidden",
        )

    def test_unknown_status(self):
        self.assertEqual(
            classify_status(500),
            "other",
        )


if __name__ == "__main__":
    unittest.main()
```

The example tests an external helper.

For an internal Dirsearch feature, place tests according to the project's existing test organization.

### 9.2 Test More Than the Happy Path

Consider:

- Empty input.
- Invalid configuration.
- Unexpected response values.
- Network errors.
- Missing headers.
- Unexpected content types.
- Large response bodies.
- Duplicate results.
- Boundary conditions.

A feature that works only with one ideal input is not ready for integration.

---

## 10. Code Quality and Maintainability

The official project development guidance emphasizes consistent style and modularity.

Follow the existing conventions.

### 10.1 Naming

Use `snake_case` for functions and variables:

```python
def process_response():
    pass
```

Use `PascalCase` for classes:

```python
class ResponseProcessor:
    pass
```

### 10.2 Indentation

Use four spaces for indentation.

```python
def run_processor():
    if True:
        print("Processing")
```

### 10.3 Modularity

Avoid putting every responsibility into one large function.

Prefer:

```text
Input
  |
  v
Validation
  |
  v
Processing
  |
  v
Output
```

Each component should have a clear responsibility.

### 10.4 Avoid Unnecessary Dependencies

Before adding a dependency:

1. Check whether the standard library already provides the functionality.
2. Check whether the project already uses a suitable library.
3. Consider installation and maintenance costs.
4. Consider compatibility with supported Python versions.
5. Document any new dependency.

A small feature should not introduce a large dependency chain without a clear reason.

---

## 11. Contributing an Extension Upstream

If your modification improves Dirsearch generally, consider contributing it to the upstream project.

Before submitting a contribution:

1. Review the existing project documentation.
2. Search for an existing issue or implementation.
3. Identify the smallest useful change.
4. Add tests.
5. Run the relevant test suite.
6. Update documentation where necessary.
7. Review your changes.
8. Submit a focused pull request.

### 11.1 Inspect Your Changes

```bash
git diff
git diff --check
git status
```

### 11.2 Commit Your Work

```bash
git add lib/ tests/
git commit -m "Add custom response classification"
```

Only stage the files that belong to the feature.

### 11.3 Keep Pull Requests Focused

A good pull request should explain:

- What problem it solves.
- Why the change is necessary.
- How the implementation works.
- What tests were added.
- Whether behavior changes for existing users.
- Whether documentation was updated.

Do not claim a feature is compatible with all request backends unless you have tested the relevant implementations.

---

## 12. Extension Design: Common Mistakes

### Mistake 1 — Modifying Internal Code for an External Requirement

**Problem:** Changing the scanner just to generate a custom report.

**Better approach:** Use structured API results and implement an external report processor.

### Mistake 2 — Depending on Private Internal Modules

**Problem:** Importing internal implementation details from an external application.

**Better approach:** Prefer the documented public API.

### Mistake 3 — Mixing Responsibilities

**Problem:** One function performs scanning, filtering, database operations, and report generation.

**Better approach:** Separate scanning, processing, storage, and presentation.

### Mistake 4 — Skipping Tests

**Problem:** A new feature works manually but breaks another workflow.

**Better approach:** Add focused tests and run the relevant existing test suite.

### Mistake 5 — Assuming CLI and API Parity

**Problem:** Assuming every CLI feature is available through `FuzzerConfig`.

**Better approach:** Check the official Python API documentation before designing an integration.

### Mistake 6 — Trusting Remote Response Content

**Problem:** Treating target-provided response text as trusted instructions.

**Better approach:** Treat remote response data as untrusted, especially in LLM-powered integrations.

### Mistake 7 — Changing Too Many Components at Once

**Problem:** A small feature introduces unrelated changes across the repository.

**Better approach:** Keep changes minimal and isolate responsibilities.

---

## 13. Practical Labs

<badge color="success">Hands-on exercises</badge>

### Lab 01 — Build an External Integration

**Objective:** Use the public API without modifying Dirsearch.

Tasks:

1. Create a separate Python project.
2. Install Dirsearch.
3. Import `DirsearchFuzzer` and `FuzzerConfig`.
4. Configure a local authorized target.
5. Execute a scan.
6. Print structured results.

**Expected result:** A working external Python application that uses Dirsearch.

### Lab 02 — Create a Custom Result Processor

**Objective:** Enrich scan results.

Tasks:

1. Create `result_processor.py`.
2. Implement status classification.
3. Add content-type classification.
4. Inspect redirect destinations.
5. Produce a summary.
6. Keep the scanner module unchanged.

**Expected result:** A reusable processing component.

### Lab 03 — Add JSON Export

**Objective:** Store structured results.

Tasks:

1. Receive the result list.
2. Convert the fields you need into dictionaries.
3. Serialize them with Python's `json` module.
4. Save the report.
5. Load the report again.
6. Verify that the stored values match the original data.

Do not assume arbitrary response bytes can be directly serialized as JSON. Handle binary data explicitly if it must be retained.

### Lab 04 — Explore the Source Architecture

**Objective:** Understand where a new feature belongs.

Tasks:

1. Clone the official repository.
2. Inspect `lib/connection/`.
3. Inspect `lib/controller/`.
4. Inspect `lib/core/`.
5. Inspect `lib/report/`.
6. Find related tests.
7. Draw a small component diagram.

**Expected result:** A written explanation of the relevant source-code flow.

### Lab 05 — Implement and Test a Small Helper

**Objective:** Practice the development workflow without changing scanner internals.

Tasks:

1. Create a standalone response classification helper.
2. Write unit tests.
3. Test normal and unexpected status codes.
4. Run the tests.
5. Inspect the Git diff.
6. Commit the change on a feature branch.

**Expected result:** A small, tested extension component.

### Lab 06 — Prepare an Upstream Contribution Proposal

**Objective:** Practice contribution planning.

Choose a potential improvement and write:

- Problem statement.
- Proposed behavior.
- Relevant source area.
- Potential compatibility concerns.
- Test plan.
- Documentation changes.

Do not submit an upstream change until you have checked whether the project already has an equivalent feature or open issue.

---

## 14. Knowledge Check

**Question 1:** What should you investigate before modifying Dirsearch internals?

A. The terminal color scheme.  
B. The public API and existing architecture.  
C. The README logo.  
D. The GitHub star count.

**Question 2:** Which approach is generally suitable for building a custom Python report from scan results?

A. Modify request generation.  
B. Use the public API and an external result processor.  
C. Replace the HTTP backend.  
D. Modify the wordlist parser.

**Question 3:** Why should public API imports be preferred?

A. They always provide every CLI feature.  
B. They avoid all dependency requirements.  
C. They reduce coupling to internal implementation details.  
D. They automatically validate target authorization.

**Question 4:** When should source-code modification be considered?

A. Whenever a custom report is needed.  
B. When the requirement cannot reasonably be implemented through existing interfaces or external automation.  
C. Whenever a wordlist changes.  
D. Whenever a scan returns HTTP 403.

**Question 5:** Which command runs the documented complete test discovery?

A. `python -m unittest discover -s tests -t .`  
B. `python dirsearch.py --test-all`  
C. `pip install unittest`  
D. `git test --all`

**Question 6:** What is the benefit of separating scanner execution and result processing?

A. It removes the need for tests.  
B. It makes the scanner run without HTTP.  
C. It improves modularity and maintainability.  
D. It guarantees that every result is valid.

**Question 7:** What should a focused pull request contain?

A. Unrelated refactoring.  
B. Only a commit message.  
C. A clear problem, implementation, tests, and relevant documentation.  
D. A complete rewrite of the project.

**Question 8:** Is Dirsearch's public Python API a complete replacement for all CLI features?

A. Yes.  
B. No.  
C. Only on Windows.  
D. Only with JSON reports.

---

## 15. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Understand the public interfaces and architecture first. |
| 2 | B | Structured API results can be processed externally. |
| 3 | C | Public interfaces reduce dependence on private implementation details. |
| 4 | B | Source changes are appropriate when existing interfaces cannot satisfy the requirement. |
| 5 | A | This is the documented unittest discovery command. |
| 6 | C | Separate responsibilities improve maintainability. |
| 7 | C | A focused contribution needs a clear implementation and validation. |
| 8 | B | The API does not provide complete CLI feature parity. |

---

## 16. Key Takeaways

- Dirsearch can be extended without modifying its source code.
- The public Python API is the preferred starting point for Python integrations.
- CLI automation is useful when CLI-only functionality is required.
- Structured results can support custom classification and reporting.
- Internal source changes should follow the existing architecture.
- Keep new features isolated and responsibilities modular.
- Add tests for new behavior.
- Follow project naming, formatting, and development conventions.
- Keep upstream contributions focused and documented.
- Treat remote response content as untrusted data.

---

## 17. References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Python API](https://github.com/maurosoria/dirsearch/blob/master/docs/python-api.md)
- [Dirsearch — Installation](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python — unittest](https://docs.python.org/3/library/unittest.html)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python — json](https://docs.python.org/3/library/json.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>