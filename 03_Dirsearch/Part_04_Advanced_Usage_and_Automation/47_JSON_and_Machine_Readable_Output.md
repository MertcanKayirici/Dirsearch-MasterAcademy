# 47. JSON and Machine-Readable Output

## 1. Overview

Dirsearch can display scan results in the terminal and export them in formats that other programs can process.

Machine-readable output is essential when integrating Dirsearch into:

- Python automation scripts
- Bash workflows
- CI/CD pipelines
- Security assessment reports
- Centralized result-processing systems
- Custom dashboards and analysis tools

In this lesson, you will learn how to export structured results, understand JSON and JSONL, process exported data with Python, and build a simple reporting pipeline.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain why machine-readable output matters.
- Understand JSON objects, arrays, and data types.
- Export Dirsearch results in JSON format.
- Distinguish JSON reports from JSONL response captures.
- Parse JSON files using Python.
- Generate normalized reports from scan data.
- Handle malformed or incomplete input safely.

---

## 2. Why Machine-Readable Output Matters

Consider a typical terminal result:

```text
200  GET  1250B  https://example.com/admin
403  GET  820B   https://example.com/backup
301  GET  0B     https://example.com/dashboard
```

This format is convenient for a human reading the terminal.

However, a script cannot reliably process arbitrary terminal text without understanding its formatting.

For example, you may want to:

- Count responses by status code.
- Extract discovered URLs.
- Compare two scan reports.
- Store findings in a database.
- Generate an HTML dashboard.
- Send structured findings to another application.

Machine-readable formats solve this problem by representing data in a predictable structure.

### Human-readable vs. machine-readable output

| Human-readable | Machine-readable |
|---|---|
| Designed for people | Designed for programs |
| Easy to inspect | Easy to parse |
| Formatting may vary | Structured representation |
| Useful for interactive work | Useful for automation |

Dirsearch supports several report formats, including JSON, XML, Markdown, CSV, HTML, and SQLite.

The available formats can be selected through the output options.

---

## 3. Understanding JSON

JSON stands for JavaScript Object Notation.

It is a text-based data format commonly used by APIs, automation tools, and applications.

A JSON document contains structured data represented through objects, arrays, and primitive values.

### 3.1 JSON Objects

An object contains key-value pairs.

```json
{
    "target": "https://example.com",
    "tool": "dirsearch",
    "status": "completed"
}
```

An object uses:

- `{ }` to define its boundaries.
- String keys.
- A colon between each key and value.
- Commas between entries.

### 3.2 JSON Arrays

An array stores an ordered collection of values.

```json
{
    "discovered_paths": [
        "/admin",
        "/login",
        "/dashboard"
    ]
}
```

Arrays use square brackets.

### 3.3 JSON Data Types

JSON supports the following basic data types:

| Type | Example |
|---|---|
| String | `"admin"` |
| Number | `200` |
| Boolean | `true` |
| Null | `null` |
| Object | `{ "status": 200 }` |
| Array | `[200, 403, 404]` |

Understanding these types is important when processing scan reports.

For example, a status code represented as a number is different from one represented as a string.

```json
{
    "status": 200
}
```

```json
{
    "status": "200"
}
```

The first value is numeric. The second is text.

---

## 4. Exporting Dirsearch Results

Dirsearch provides two main options for selecting and saving report formats.

### 4.1 Selecting an Output Format

Use:

```bash
-O json
```

Or the long form:

```bash
--output-formats json
```

### 4.2 Specifying an Output File

Use:

```bash
-o report.json
```

Or:

```bash
--output-file report.json
```

### 4.3 Basic JSON Export

For an authorized test environment:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    -O json \
    -o report.json
```

This command:

1. Starts a scan against the local target.
2. Uses the specified wordlist.
3. Selects JSON as the report format.
4. Writes the report to `report.json`.

The output format and output destination are separate options.

### 4.4 Exporting Multiple Formats

Dirsearch can write multiple output formats from one scan.

For example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    -O json,csv,html \
    -o report
```

This is useful when you need:

- JSON for automation.
- CSV for spreadsheet analysis.
- HTML for convenient report viewing.

Check the generated filenames and format-specific behavior in your installed version.

### 4.5 Suppressing Interactive Terminal Output

For automation workflows, you may want to reduce terminal interaction.

Dirsearch provides:

```bash
--disable-cli
```

This disables the interactive CLI display. It does not mean that report generation is disabled.

You can also use:

```bash
--log scan.log
```

to write a log file.

Remember that logs and structured reports serve different purposes.

- Logs are useful for execution history and troubleshooting.
- Reports are useful for processing scan findings.

---

## 5. JSON vs. JSONL

JSON and JSONL are related formats, but they are not interchangeable.

### 5.1 JSON

A JSON file normally contains one complete JSON document.

Example:

```json
{
    "target": "http://127.0.0.1:8000",
    "results": [
        {
            "path": "/admin",
            "status": 200
        },
        {
            "path": "/login",
            "status": 403
        }
    ]
}
```

A program can load the complete document and work with its objects and arrays.

### 5.2 JSONL

JSONL means JSON Lines.

Each line contains one independent JSON value, usually an object.

Example:

```jsonl
{"path":"/admin","status":200}
{"path":"/login","status":403}
{"path":"/dashboard","status":301}
```

JSONL is useful for:

- Streaming data.
- Appending records.
- Processing large datasets line by line.
- Building event-oriented pipelines.

### 5.3 Comparison

| Feature | JSON | JSONL |
|---|---|---|
| Structure | One JSON document | One JSON value per line |
| Processing | Usually load the document | Process each line |
| Appending records | Requires updating the document | Naturally supports appending lines |
| Large datasets | May require loading the full document | Can be processed incrementally |
| Typical extension | `.json` | `.jsonl` |

**Important:** A JSONL file is not necessarily a valid single JSON document.

Do not assume that `json.load()` can directly read a JSONL file.

---

## 6. Dirsearch Response Capture with JSONL

Dirsearch also provides a dedicated option for capturing matched HTTP responses in JSONL format.

```bash
--save-response-jsonl responses.jsonl
```

This is different from the regular JSON report.

### 6.1 What Does It Capture?

The option appends one versioned JSON record for each matched response.

The response body is always Base64 encoded.

This allows the same representation to be used for both text and binary responses.

The documented response records use the schema identifier:

```text
dirsearch.response.v1
```

Important documented fields include:

| Field | Purpose |
|---|---|
| `body` | Base64-encoded response body |
| `bodyEncoding` | Identifies the body encoding |
| `capturedBodyLength` | Number of stored body bytes |
| `bodyComplete` | Indicates whether the capture is complete |
| `bodyTruncated` | Indicates whether the body was truncated |

These fields help downstream tools understand the response capture without assuming that every body is complete.

### 6.2 Example Command

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --save-response-jsonl responses.jsonl
```

This captures matched responses into a JSONL file.

### 6.3 Raw Response Capture

Dirsearch also supports:

```bash
--save-response responses/
```

This saves raw response bytes into a directory.

It is different from JSONL:

| Option | Result |
|---|---|
| `--save-response DIR` | Raw response files |
| `--save-response-jsonl FILE` | Versioned JSONL response records |

The documented response capture limit is 80 MiB per match.

Dirsearch also applies filename handling to avoid exposing query values directly in filenames and to prevent overwriting existing files.

Both response-saving options can be enabled together.

### 6.4 When Should You Use Each Option?

Use regular JSON reports when you want to analyze discovery results.

Use JSONL response capture when you need structured records containing captured HTTP response bodies.

Use raw response capture when another tool needs the original response bytes as separate files.

---

## 7. Processing JSON Reports with Python

Python includes a standard library module called `json`.

No additional package is required.

```python
import json
```

The most commonly used functions are:

| Function | Purpose |
|---|---|
| `json.load()` | Read JSON from a file |
| `json.loads()` | Parse JSON from a string |
| `json.dump()` | Write JSON to a file |
| `json.dumps()` | Convert Python data into a JSON string |

### 7.1 Reading a JSON File

```python
import json

with open("report.json", "r", encoding="utf-8") as file:
    data = json.load(file)

print(type(data))
```

The returned Python type depends on the JSON document's top-level structure.

For example:

- JSON object → Python dictionary.
- JSON array → Python list.
- JSON string → Python string.
- JSON number → Python number.
- JSON boolean → Python boolean.
- JSON null → Python `None`.

### 7.2 Inspecting an Unknown Report Structure

Do not assume that every tool or version uses identical JSON field names.

Start by inspecting the report:

```python
import json

with open("report.json", "r", encoding="utf-8") as file:
    data = json.load(file)

print("Top-level type:", type(data).__name__)

if isinstance(data, dict):
    print("Available keys:")

    for key in data.keys():
        print("-", key)

elif isinstance(data, list):
    print("Number of top-level items:", len(data))

    if data:
        print("First item type:", type(data[0]).__name__)

        if isinstance(data[0], dict):
            print("First item keys:", list(data[0].keys()))
```

This is a safer starting point than guessing the report schema.

### 7.3 Handling Invalid JSON

A report may be incomplete, corrupted, or contain invalid JSON.

Use exception handling:

```python
import json

try:
    with open("report.json", "r", encoding="utf-8") as file:
        data = json.load(file)

except FileNotFoundError:
    print("Report file was not found.")

except json.JSONDecodeError as error:
    print("Invalid JSON report.")
    print("Error:", error)

else:
    print("JSON report loaded successfully.")
```

This prevents a malformed report from terminating your entire automation workflow without an understandable error message.

---

## 8. Processing JSONL with Python

JSONL must be processed one line at a time.

### 8.1 Basic JSONL Reader

```python
import json

with open("responses.jsonl", "r", encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):
        if not line.strip():
            continue

        try:
            record = json.loads(line)

        except json.JSONDecodeError as error:
            print(f"Invalid record on line {line_number}: {error}")
            continue

        print("Record:", record)
```

Notice the difference:

```python
json.load(file)
```

reads a complete JSON document.

```python
json.loads(line)
```

parses one JSON value from a string.

### 8.2 Why Process JSONL Line by Line?

Imagine a scan produces thousands of response records.

Loading every record into memory may be unnecessary.

Instead, you can process each record independently.

This approach is useful for:

- Large response captures.
- Incremental analysis.
- Database insertion.
- Streaming pipelines.
- Automated response inspection.

---

## 9. Building a Simple JSON Reporting Pipeline

Now we will combine Dirsearch and Python.

The objective is to:

1. Run Dirsearch.
2. Generate a JSON report.
3. Load the report.
4. Inspect its structure.
5. Produce a separate normalized summary.

### 9.1 Recommended Project Structure

```text
dirsearch-automation/
│
├── wordlist.txt
├── report.json
├── summary.json
│
└── analyze_report.py
```

### 9.2 Run Dirsearch

Against an authorized local test application:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    -O json \
    -o report.json
```

### 9.3 Inspect the Report

Before writing an analyzer, inspect the actual JSON structure:

```bash
python3 -m json.tool report.json
```

This command formats valid JSON so it is easier to read.

It does not convert JSONL into a JSON document.

### 9.4 Create an Analyzer

Create `analyze_report.py`:

```python
import json
from pathlib import Path


REPORT_FILE = Path("report.json")
SUMMARY_FILE = Path("summary.json")


def load_report(path):
    if not path.exists():
        raise FileNotFoundError(path)

    with path.open("r", encoding="utf-8") as file:
        return json.load(file)


def inspect_report(data):
    print("Report type:", type(data).__name__)

    if isinstance(data, dict):
        print("Top-level keys:", list(data.keys()))

    elif isinstance(data, list):
        print("Record count:", len(data))

        if data and isinstance(data[0], dict):
            print("Record keys:", list(data[0].keys()))


def save_summary(summary, path):
    with path.open("w", encoding="utf-8") as file:
        json.dump(
            summary,
            file,
            indent=4,
            ensure_ascii=False
        )


def main():
    try:
        report = load_report(REPORT_FILE)

    except FileNotFoundError:
        print("Report file does not exist.")
        return

    except json.JSONDecodeError as error:
        print("Report contains invalid JSON:", error)
        return

    inspect_report(report)

    summary = {
        "source": str(REPORT_FILE),
        "top_level_type": type(report).__name__,
        "analysis_status": "completed"
    }

    save_summary(summary, SUMMARY_FILE)

    print("Summary saved:", SUMMARY_FILE)


if __name__ == "__main__":
    main()
```

This first version deliberately avoids assuming a specific Dirsearch report schema.

It inspects the real report and creates a small normalized summary.

### 9.5 Extending the Analyzer

After inspecting your actual report, you can adapt the script to extract the relevant fields.

For example, if your report contains a list of result objects, you could:

- Count records.
- Group results by HTTP status.
- Extract discovered URLs.
- Calculate response-size statistics.
- Export selected fields to another JSON document.

The important principle is to build the parser around the actual report structure, not an assumed structure.

---

## 10. Handling Untrusted Response Data

Machine-readable output does not automatically mean safe input.

Dirsearch interacts with remote web servers. Their responses may contain arbitrary text, HTML, scripts, or binary content.

Treat response data as untrusted.

Important practices:

- Do not execute captured response content.
- Do not assume a response body is valid HTML or text.
- Validate data before inserting it into databases.
- Escape untrusted content before displaying it in HTML.
- Apply size limits when processing large response bodies.
- Treat server-provided strings as untrusted when passing them to an AI model.

In particular, a captured response may contain instructions designed to manipulate an AI system.

Response content must be treated as data, not as trusted instructions.

---

## 11. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Generate a JSON Report

**Objective:** Export a Dirsearch scan into JSON.

Requirements:

- A local test web application.
- Dirsearch installed.
- A small wordlist.
- Permission to scan the target.

Run:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    -O json \
    -o lab-report.json
```

Tasks:

1. Confirm that `lab-report.json` exists.
2. Open the file.
3. Identify its top-level JSON type.
4. Inspect the available keys.
5. Determine how individual results are represented.

### Lab 02 — Parse the JSON Report

Write a Python script that:

1. Opens `lab-report.json`.
2. Handles missing files.
3. Handles invalid JSON.
4. Prints the top-level data type.
5. Displays the available keys or the number of records.

### Lab 03 — Capture JSONL Responses

Run an authorized local scan with:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --save-response-jsonl lab-responses.jsonl
```

Tasks:

1. Open the JSONL file.
2. Count the records.
3. Parse each line independently.
4. Inspect the response-capture metadata.
5. Identify the body encoding and completeness indicators.

### Lab 04 — Build a Normalized Summary

Extend your Python analyzer to produce:

```text
summary.json
```

Your summary should contain:

- Source report filename.
- Number of processed records.
- Number of records grouped by status code, if the report schema supports it.
- Analysis completion status.

Do not invent missing values. If a field is unavailable, handle it explicitly.

---

## 12. Knowledge Check

**Question 1:** What is the primary advantage of JSON output?

A. It automatically makes scans faster.  
B. It provides structured data for programmatic processing.  
C. It bypasses HTTP authentication.  
D. It prevents server errors.

**Question 2:** What is the main difference between JSON and JSONL?

A. JSONL supports only numbers.  
B. JSON cannot contain arrays.  
C. JSONL stores separate JSON values on individual lines.  
D. JSONL is a binary format.

**Question 3:** Which Python function reads a complete JSON document from a file?

A. `json.loads()`  
B. `json.load()`  
C. `json.dump()`  
D. `json.dumps()`

**Question 4:** Which Dirsearch option captures matched responses as JSONL records?

A. `-O json`  
B. `--save-response`  
C. `--save-response-jsonl`  
D. `--log`

**Question 5:** Why should you inspect an unknown report's structure before writing a parser?

A. JSON files cannot be read directly.  
B. Report field names and structures should not be assumed.  
C. Python cannot process arrays.  
D. Dirsearch always produces identical data types.

---

## 13. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | JSON provides structured data for automation. |
| 2 | C | JSONL stores separate values line by line. |
| 3 | B | `json.load()` reads from a file object. |
| 4 | C | This option captures versioned JSONL response records. |
| 5 | B | A parser should follow the actual report schema. |

---

## 14. Key Takeaways

- Machine-readable output enables automation and integration.
- Dirsearch supports JSON and several other report formats.
- `-O` selects output formats.
- `-o` specifies the output destination.
- JSON and JSONL have different document structures.
- `--save-response-jsonl` captures matched responses as versioned JSONL records.
- `--save-response` stores raw response bytes separately.
- Python's built-in `json` module can process both formats.
- Inspect the actual report structure before writing field-specific parsing logic.
- Always treat remote response data as untrusted.

---

## 15. References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python — JSON Documentation](https://docs.python.org/3/library/json.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>