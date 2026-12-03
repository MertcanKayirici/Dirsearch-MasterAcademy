# Output Formats and Report Options

## 1. Overview

Dirsearch provides several ways to display, export, and preserve scan results.

Output options are useful when you need to:

- Save scan results for later analysis.
- Generate reports for documentation.
- Process results with scripts.
- Store findings in a database.
- Preserve matched HTTP response bodies.
- Keep a record of scan activity.

Dirsearch supports multiple report formats, including text-based, structured, and database-oriented outputs.

---

## 2. Quick Reference

| Option | Description |
|---|---|
| `-O`, `--output-formats` | Selects one or more report formats |
| `-o`, `--output-file` | Sets the output file location |
| `--log` | Specifies a log file |
| `--full-url` | Displays complete URLs in results |
| `--no-color` | Disables colored terminal output |
| `-q`, `--quiet-mode` | Reduces terminal output |
| `-v`, `--verbose` | Displays additional response information |
| `--disable-cli` | Disables command-line output |
| `--save-response` | Saves matched response bodies to a directory |
| `--save-response-jsonl` | Saves matched responses as JSONL records |

Check the complete option list for the exact syntax supported by your installed version:

```bash
python3 dirsearch.py -hh
```

---

## 3. Supported Report Formats

Dirsearch supports the following report formats:

| Format | Description | Typical Use |
|---|---|---|
| `simple` | Compact human-readable report | Quick review |
| `plain` | Plain-text report | General documentation |
| `json` | Structured JSON data | Automation and parsing |
| `xml` | XML report | XML-based integrations |
| `md` | Markdown report | Project documentation |
| `csv` | Comma-separated values | Spreadsheet analysis |
| `html` | HTML report | Browser-based review |
| `sqlite` | SQLite database output | Local structured storage |
| `mysql` | MySQL database output | Centralized storage |
| `postgresql` | PostgreSQL database output | Database integration |

The available formats can be selected using `--output-formats`.

---

## 4. Selecting an Output Format

### 4.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json \
  -o results.json
```

This selects JSON output and specifies the output path.

### 4.2 Plain-Text Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O plain \
  -o report.txt
```

Plain-text reports are useful for:

- Simple documentation.
- Manual review.
- Sharing scan results.
- Keeping lightweight records.

### 4.3 HTML Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O html \
  -o report.html
```

HTML reports can be opened in a web browser and are useful for reviewing findings in a readable format.

### 4.4 Markdown Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O md \
  -o report.md
```

Markdown output is useful when scan results need to be included in project documentation or a security assessment.

### 4.5 CSV Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O csv \
  -o report.csv
```

CSV output can be imported into spreadsheet applications or processed with Python.

---

## 5. Multiple Output Formats

Dirsearch can generate multiple report formats in a single scan.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json,html,csv \
  -o "reports/{host}.{extension}"
```

The output path can use supported variables to organize generated reports.

Common variables include:

| Variable | Description |
|---|---|
| `{extension}` | File extension associated with the report format |
| `{format}` | Selected report format |
| `{host}` | Target hostname or IP |
| `{scheme}` | URI scheme, such as HTTP or HTTPS |
| `{port}` | Target port |
| `{date}` | Scan date |
| `{datetime}` | Scan date and time |

These variables are useful when scanning multiple targets and generating separate reports.

---

## 6. Database Output

Dirsearch can store scan results in database systems.

Supported database formats:

- SQLite
- MySQL
- PostgreSQL

### 6.1 SQLite

SQLite is useful for local database storage without requiring a separate database server.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O sqlite \
  -o results.db
```

### 6.2 MySQL

MySQL output requires a database connection URL.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O mysql \
  --mysql-url "mysql://user:password@localhost/dirsearch"
```

### 6.3 PostgreSQL

PostgreSQL output also uses a database connection URL.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O postgresql \
  --postgres-url "postgres://user:password@localhost/dirsearch"
```

### 6.4 Database Considerations

When using database output:

- Verify that the database server is available.
- Ensure the database exists and the account has appropriate permissions.
- Protect database credentials.
- Use a dedicated database or table for scan results.
- Verify the connection URL syntax for your database driver and installed version.

Avoid placing real credentials directly in shell history or public scripts.

---

## 7. Terminal Output Controls

Report files and terminal output serve different purposes.

The terminal controls determine what you see while the scan is running.

### 7.1 Full URLs

Use `--full-url` to display complete URLs in the output.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --full-url
```

This is useful when scanning multiple paths or targets and you need the complete URL for each finding.

### 7.2 Quiet Mode

Use `-q` or `--quiet-mode` to reduce terminal output.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -q
```

Quiet mode is useful for automation and scripts where excessive terminal output is undesirable.

### 7.3 Verbose Mode

Use `-v` or `--verbose` to display additional response information.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -v
```

Verbose output can include information such as response time and content type.

### 7.4 Disable Colors

Use `--no-color` to disable colored terminal output.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --no-color
```

This can improve readability when saving terminal output to text files or viewing it in environments without color support.

### 7.5 Disable CLI Output

Use `--disable-cli` to turn off command-line output.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --disable-cli \
  -O json \
  -o results.json
```

This is useful when you only need the generated report.

---

## 8. Log Files

Use `--log` to specify a log file.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --log scan.log
```

Logs can help preserve operational information for later troubleshooting.

**Important distinction:**

- A report focuses on scan findings.
- A log records operational activity.
- A saved response preserves matched HTTP response content.

These outputs have different purposes and should not be treated as interchangeable.

---

## 9. Saving Matched HTTP Responses

Dirsearch can preserve the raw response bodies of matched results.

This is useful when a status code and response size are not enough to understand a finding.

### 9.1 Save Responses to a Directory

Use `--save-response`.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --save-response responses/
```

This stores the response bodies of matched results in the specified directory.

Important behavior:

- Response capture is limited to 80 MiB per match.
- Query values are replaced with short hashes in filenames.
- Numeric suffixes are added when filenames collide.
- Existing files are not overwritten.
- On Python request backends, response capture can increase memory and network usage because binary response bodies must be read through the capture limit before filtering.

### 9.2 Save Responses as JSONL

Use `--save-response-jsonl` to append matched responses to a JSON Lines file.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --save-response-jsonl responses.jsonl
```

JSONL stores one JSON object per line.

The response body is Base64 encoded and identified by the `bodyEncoding` field.

Relevant fields include:

| Field | Description |
|---|---|
| `body` | Base64-encoded response body |
| `bodyEncoding` | Identifies the body encoding |
| `capturedBodyLength` | Number of stored body bytes |
| `bodyComplete` | Indicates whether the complete body was captured |
| `bodyTruncated` | Indicates whether the body was truncated |

The JSONL format uses versioned records identified by:

```text
dirsearch.response.v1
```

Existing non-empty JSONL files must contain compatible records.

### 9.3 Enable Both Response-Saving Options

Both response-saving options can be enabled together.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --save-response responses/ \
  --save-response-jsonl responses.jsonl
```

This preserves response bodies in both directory-based and JSONL formats.

---

## 10. Report Recovery and Interrupted Scans

JSON, XML, and HTML reports use a private recovery journal while a scan is active.

Dirsearch publishes an atomic report snapshot at checkpoints and when the scan completes.

If a write failure or process interruption leaves the hidden journal behind, reusing the same output path allows Dirsearch to recover pending results.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O html \
  -o report.html
```

If an interrupted scan leaves a recovery journal, use the same report output path when restarting the operation.

This behavior is specific to the report recovery mechanism. It should not be confused with scan session management.

---

## 11. Practical Workflows

### 11.1 Generate a JSON Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json \
  -o reports/results.json
```

### 11.2 Generate HTML and CSV Reports

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O html,csv \
  -o "reports/{host}.{extension}"
```

### 11.3 Generate a Quiet JSON Report

```bash
python3 dirsearch.py \
  -u https://example.com \
  -q \
  --disable-cli \
  -O json \
  -o results.json
```

### 11.4 Save Findings and Matched Responses

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json \
  -o results.json \
  --save-response responses/ \
  --save-response-jsonl responses.jsonl
```

### 11.5 Generate Reports for Multiple Targets

```bash
python3 dirsearch.py \
  -l targets.txt \
  -O json,html \
  -o "reports/{host}_{format}.{extension}"
```

The output naming variables help keep reports organized by target and format.

---

## 12. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Selecting a format without specifying an output path | The report may not be saved where expected |
| Using the same output filename for unrelated scans | Can cause report organization problems |
| Confusing logs with reports | They preserve different kinds of information |
| Treating JSONL as a regular JSON array | JSONL contains one JSON object per line |
| Forgetting that saved response bodies can be large | Storage and memory usage can increase |
| Exposing database credentials in commands | Credentials may remain in shell history |
| Assuming every report format uses the same recovery behavior | Recovery journals are documented for JSON, XML, and HTML |
| Expecting `--disable-cli` to disable report generation | It disables terminal output, not the selected report output |

---

## 13. Quick Reference

| Objective | Option |
|---|---|
| Select report format | `-O`, `--output-formats` |
| Set report destination | `-o`, `--output-file` |
| Save operational logs | `--log` |
| Display full URLs | `--full-url` |
| Enable quiet mode | `-q`, `--quiet-mode` |
| Enable verbose output | `-v`, `--verbose` |
| Disable colors | `--no-color` |
| Disable terminal output | `--disable-cli` |
| Save matched response bodies | `--save-response` |
| Save matched responses as JSONL | `--save-response-jsonl` |

---

## 14. Important Notes

1. Choose an output format based on how you intend to analyze the results.
2. Use JSON or JSONL when building automated processing workflows.
3. Use CSV when spreadsheet analysis is required.
4. Use HTML or Markdown when preparing human-readable documentation.
5. Protect database credentials and report files.
6. Be aware of the response capture size limit and its resource implications.
7. Keep logs, reports, response bodies, and scan sessions conceptually separate.
8. Check the official documentation for version-specific options and behavior.

---

## 15. Official References

- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>