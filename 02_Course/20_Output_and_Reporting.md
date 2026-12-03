# 20. Output and Reporting

## Introduction

A directory discovery scan is not complete when Dirsearch finishes sending HTTP requests.

The results must also be collected, reviewed, stored, and interpreted.

During a scan, Dirsearch displays discovered paths and their response information in the terminal. However, terminal output is not always sufficient for long-running scans, multiple targets, team collaboration, or professional security assessments.

Dirsearch provides several reporting formats and output options that allow scan results to be preserved for later analysis.

These include:

- Simple text reports.
- Plain text reports.
- JSON reports.
- XML reports.
- Markdown reports.
- CSV reports.
- HTML reports.
- SQLite reports.
- MySQL and PostgreSQL reports.
- Raw response capture.
- JSONL response capture.
- Log files.

This lesson explains how to configure output, choose suitable report formats, preserve response evidence, and organize findings.

## Learning Objectives

By the end of this lesson, you should be able to:

- Understand the difference between terminal output and saved reports.
- Configure output file locations.
- Select report formats.
- Generate multiple report formats in one scan.
- Understand the available reporting formats.
- Use verbose and quiet output modes.
- Save application response bodies.
- Understand JSONL response capture.
- Configure database reporting.
- Organize scan evidence.
- Build a practical reporting workflow.

---

## 1. Understanding Dirsearch Output

Dirsearch provides information about discovered paths while a scan is running.

A result may contain information such as:

```text
200 -  1KB - /admin/
301 -  0B  - /images
403 -  2KB - /config/
```

The exact presentation depends on the output configuration and version.

### 1.1 Understanding Result Information

| Information | Description |
|---|---|
| Status code | HTTP response status |
| Response size | Size of the received response |
| Discovered path | Candidate path identified by Dirsearch |
| Full URL | Complete URL, when enabled |
| Redirect information | Redirect details, when available |

### 1.2 Terminal Output vs. Report Files

| Terminal output | Saved report |
|---|---|
| Displayed during execution | Stored on disk or in a database |
| Useful for immediate monitoring | Useful for later analysis |
| May disappear when the terminal closes | Can be preserved |
| Convenient for interactive scans | Useful for documentation and automation |

For repeatable assessments, save the results instead of relying exclusively on terminal output.

---

## 2. Understanding Output Options

The current Dirsearch CLI provides several options for controlling output.

| Option | Purpose |
|---|---|
| `-O` / `--output-formats` | Select report formats |
| `-o` / `--output-file` | Specify the output destination |
| `--log` | Specify a log file |
| `--full-url` | Display full URLs |
| `--redirects-history` | Display redirect history |
| `--no-color` | Disable colored terminal output |
| `-q` / `--quiet-mode` | Enable quiet output |
| `-v` / `--verbose` | Show additional response information |
| `--disable-cli` | Disable command-line output |

The exact available options can be checked using:

```bash
python3 dirsearch.py -hh
```

### 2.1 Output Format

The `-O` and `--output-formats` options select the report format.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O json
```

### 2.2 Output Destination

The `-o` and `--output-file` options specify where the report should be written.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O json \
  -o report.json
```

### 2.3 Understanding the Two Options

These options have different responsibilities.

```text
-O json
```

Selects the report format.

```text
-o report.json
```

Specifies the output destination.

You generally need both when generating a report file.

---

## 3. Supported Report Formats

The current official usage guide documents the following formats:

| Format | Extension | Typical use |
|---|---|---|
| `simple` | `.txt` | Simple discovery output |
| `plain` | `.txt` | Plain-text reporting |
| `json` | `.json` | Structured data and automation |
| `xml` | `.xml` | Structured reporting and integrations |
| `md` | `.md` | Markdown documentation |
| `csv` | `.csv` | Spreadsheet analysis |
| `html` | `.html` | Browser-based report viewing |
| `sqlite` | `.sqlite` | Local database storage |
| `mysql` | Database | MySQL reporting |
| `postgresql` | Database | PostgreSQL reporting |

The output format and destination must be compatible.

### 3.1 Simple Report

The `simple` format provides a straightforward representation of discovered results.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O simple \
  -o results.txt
```

Useful when you need a basic record of discovered paths.

### 3.2 Plain Text Report

The `plain` format creates a plain-text report.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O plain \
  -o report.txt
```

Useful for:

- Text-based documentation.
- Quick manual review.
- Archiving scan output.
- Sharing results in text-oriented workflows.

### 3.3 JSON Report

JSON is a structured data format commonly used by applications and automation tools.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O json \
  -o report.json
```

JSON is particularly useful when you want to process results using Python or another programming language.

Example JSON structure:

```json
{
  "target": "https://lab.example",
  "results": [
    {
      "path": "/admin/",
      "status": 200
    },
    {
      "path": "/config/",
      "status": 403
    }
  ]
}
```

This is an illustrative example of structured reporting, not a guarantee of Dirsearch's exact serialized schema.

Always inspect the generated report before writing an integration that depends on its fields.

### 3.4 XML Report

XML is another structured format.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O xml \
  -o report.xml
```

XML may be useful when integrating results into systems that accept XML documents.

### 3.5 Markdown Report

Markdown is convenient for documentation and GitHub repositories.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O md \
  -o report.md
```

Markdown reports can be reviewed directly in compatible editors and repository platforms.

### 3.6 CSV Report

CSV is useful for tabular analysis.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O csv \
  -o report.csv
```

CSV files can be opened with:

- Microsoft Excel.
- LibreOffice Calc.
- Python pandas.
- Other spreadsheet applications.

### 3.7 HTML Report

HTML reports can be opened in a web browser.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O html \
  -o report.html
```

HTML is useful when you want a browser-readable report without manually processing structured data.

### 3.8 SQLite Report

SQLite stores reporting data in a local database.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -O sqlite \
  -o report.sqlite
```

This is useful when you want to retain scan results in a database file for later querying.

### 3.9 MySQL and PostgreSQL Reports

Dirsearch also supports database reporting through MySQL and PostgreSQL.

These formats use database connection URLs rather than ordinary report filenames.

The CLI provides:

- `--mysql-url`
- `--postgres-url`

The database drivers are optional dependencies.

For installations that need both database integrations, consult the official installation documentation for the appropriate extras.

---

## 4. Generating Multiple Reports in One Scan

One of the useful capabilities in the current Dirsearch version is support for multiple output formats in a single run.

The `--output-formats` option accepts comma-separated formats.

### 4.1 Example: JSON and HTML

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --output-formats json,html \
  --output-file report
```

This requests both JSON and HTML reporting.

### 4.2 Example: JSON, CSV, and Markdown

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --output-formats json,csv,md \
  --output-file scan-report
```

This is useful when the same scan needs to support:

- Automated processing.
- Spreadsheet review.
- Technical documentation.

### 4.3 Why Generate Multiple Formats?

Different consumers need different representations.

| Consumer | Useful format |
|---|---|
| Python automation | JSON |
| Spreadsheet analysis | CSV |
| GitHub documentation | Markdown |
| Browser review | HTML |
| Database analysis | SQLite |
| Structured integrations | XML |

The exact output filenames and behavior should be checked in the generated output and the installed version's help.

---

## 5. Quiet and Verbose Output

Dirsearch provides options for controlling how much information is displayed in the terminal.

### 5.1 Quiet Mode

Use:

```text
-q
--quiet-mode
```

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -q
```

Quiet mode reduces normal terminal output.

This can be useful when:

- Running automated workflows.
- Reducing terminal noise.
- Processing a large number of targets.
- Saving output to a report file.

Quiet mode does not mean that the scan stops collecting results.

### 5.2 Verbose Mode

Use:

```text
-v
--verbose
```

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --verbose
```

The current documentation describes verbose output as including additional response information such as elapsed time and content type.

Useful when investigating:

- Slow responses.
- Differences between response types.
- Application behavior.
- Performance issues.

### 5.3 Quiet vs. Verbose

| Mode | Purpose |
|---|---|
| Quiet | Reduce terminal output |
| Verbose | Display additional response information |

Choose the mode based on whether you need a compact scan display or additional diagnostic information.

---

## 6. Displaying Full URLs

Dirsearch normally presents discovered paths in its output.

The `--full-url` option displays complete URLs.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --full-url
```

A path-based result might look like:

```text
/admin/
```

A full URL result might look like:

```text
https://lab.example/admin/
```

Full URLs are useful when:

- Scanning multiple hosts.
- Comparing results from different targets.
- Reviewing redirect destinations.
- Preparing reports for multiple applications.

The option is also enabled automatically in quiet mode according to the current CLI documentation.

---

## 7. Redirect History

Some discovered paths redirect through multiple destinations.

Dirsearch provides:

```text
--redirects-history
```

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --redirects-history
```

This enables the display of redirect history.

### 7.1 Why Is Redirect History Useful?

Consider the following sequence:

```text
/requested-path
      |
      v
/old-location
      |
      v
/new-location
```

The final destination alone may not explain the application's behavior.

Redirect history can help identify:

- Canonical URL changes.
- Authentication redirects.
- Legacy paths.
- Redirect chains.
- Application routing behavior.

Do not assume that a redirect chain proves the original path is a valid resource. Verify the behavior.

---

## 8. Disabling Terminal Colors

Dirsearch uses colored terminal output to make results easier to distinguish.

For environments that do not display terminal colors correctly, use:

```text
--no-color
```

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --no-color
```

This can be useful when:

- Capturing terminal output.
- Working in environments with limited ANSI support.
- Reviewing logs.
- Copying output into plain-text documentation.

---

## 9. Saving Log Files

Dirsearch provides:

```text
--log
```

This specifies a log file path.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --log scan.log
```

A log file is useful for preserving execution information.

### 9.1 Report vs. Log

A report and a log serve different purposes.

| Report | Log |
|---|---|
| Focuses on scan findings | Records execution information |
| Useful for reviewing discovered paths | Useful for investigating scan behavior |
| Often structured for analysis | Useful for troubleshooting |
| Can be shared as an assessment artifact | May contain operational details |

Do not assume that a log file and a report file contain identical information.

### 9.2 Keep Logs Organized

Use separate names for separate scans.

Example:

```text
reports/
├── target-a.json
├── target-a.html
├── target-a.log
├── target-b.json
└── target-b.log
```

Avoid overwriting earlier evidence accidentally.

---

## 10. Saving Raw HTTP Responses

Dirsearch supports:

```text
--save-response
```

This option saves the raw response bodies of matched results into a directory.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --save-response responses/
```

### 10.1 Why Save Raw Responses?

A summary report may tell you that a path returned a particular status code.

However, it may not contain the complete response body.

Raw response capture can preserve additional evidence for later investigation.

For example, it can help you examine:

- HTML page content.
- Application error messages.
- Response differences.
- Unexpected content.
- Binary resources.

### 10.2 Important Limitations

The current configuration documentation specifies:

- Response capture is limited to 80 MiB per match.
- Query values are replaced with a short hash in filenames.
- Numeric suffixes are added when filenames collide.
- Existing files are not overwritten.
- On Python request backends, capturing binary bodies can increase memory and network usage because the body must be read through the capture limit before filtering.

Response capture should be enabled only when the additional evidence is useful.

---

## 11. Saving Responses as JSONL

Dirsearch also provides:

```text
--save-response-jsonl
```

This option appends matched response information to a JSONL file.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --save-response-jsonl responses.jsonl
```

### 11.1 What Is JSONL?

JSONL stands for JSON Lines.

Unlike a traditional JSON document containing one large array, JSONL stores one JSON object per line.

Example:

```jsonl
{"id":1,"path":"/admin/","status":200}
{"id":2,"path":"/config/","status":403}
{"id":3,"path":"/backup/","status":200}
```

This is an illustrative example of JSONL structure.

### 11.2 Dirsearch Response Records

The current documentation describes a versioned response record format:

```text
dirsearch.response.v1
```

The response body is Base64-encoded and identified through the `bodyEncoding` field.

Additional fields include:

| Field | Purpose |
|---|---|
| `body` | Encoded response body |
| `bodyEncoding` | Identifies the body encoding |
| `capturedBodyLength` | Number of stored body bytes |
| `bodyComplete` | Indicates whether the captured body is complete |
| `bodyTruncated` | Indicates whether the capture limit truncated the body |

The exact record structure should be inspected from an actual generated file before building custom parsers.

### 11.3 Why Use JSONL?

JSONL is useful when:

- Processing large numbers of responses.
- Building custom analysis tools.
- Preserving response evidence.
- Integrating scan output into data pipelines.
- Reading records incrementally.

### 11.4 Using Both Response Capture Options

Both options can be enabled in the same scan.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --save-response responses/ \
  --save-response-jsonl responses.jsonl
```

This preserves raw response files and structured response records.

### 11.5 Existing JSONL Files

The official configuration documentation states that existing non-empty JSONL files must contain compatible `dirsearch.response.v1` records.

Do not append unrelated JSONL data to the same file.

---

## 12. Report Recovery and Interrupted Scans

Long-running scans may be interrupted.

The current Dirsearch usage guide documents recovery behavior for JSON, XML, and HTML reports.

### 12.1 Recovery Journal

During an active scan, these report formats use a private recovery journal beside the output.

Dirsearch publishes an atomic report snapshot at checkpoints and when the scan completes.

### 12.2 Why Is This Useful?

If a write or process interruption leaves the hidden journal behind, the same output path can be reused to recover pending results.

This is especially relevant for long-running scans.

### 12.3 Practical Considerations

- Keep the original report path.
- Avoid deleting recovery files before investigating an interrupted scan.
- Reuse the same output path when following the documented recovery procedure.
- Inspect the resulting report after recovery.

Recovery behavior is format-specific; do not assume every report format uses the same mechanism.

---

## 13. Building a Reporting Workflow

A good reporting workflow separates discovery, evidence preservation, and analysis.

### Step 1: Define the Target

Identify the authorized target and the scope of the scan.

### Step 2: Select Report Formats

Choose formats according to the intended use.

For example:

- JSON for automation.
- HTML for visual review.
- Markdown for repository documentation.

### Step 3: Select the Output Location

Use a dedicated directory.

Example:

```text
reports/
```

### Step 4: Run the Scan

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -e php,html,js \
  --output-formats json,html,md \
  --output-file reports/target-report
```

### Step 5: Preserve Additional Evidence When Needed

For a more detailed evidence collection workflow:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -e php,html,js \
  --output-formats json,html \
  --output-file reports/target \
  --save-response reports/responses/ \
  --save-response-jsonl reports/responses.jsonl \
  --log reports/target.log
```

### Step 6: Review the Reports

Check:

- Whether the reports were generated.
- Whether the expected results are present.
- Whether the target information is correct.
- Whether response evidence is available.
- Whether any scan errors need investigation.

### Step 7: Organize the Findings

A practical directory structure:

```text
reports/
├── target/
│   ├── target.json
│   ├── target.html
│   ├── target.log
│   ├── responses.jsonl
│   └── responses/
└── README.md
```

### Step 8: Document Important Findings

For each relevant discovery, record:

- Target URL.
- Discovered path.
- HTTP status code.
- Response characteristics.
- Date and time of testing.
- Validation status.
- Relevant evidence.
- Analyst notes.

A discovered path should not automatically be described as a vulnerability.

Discovery, validation, and security impact assessment are separate activities.

---

## 14. Practical Exercise

**Lab objective:** Generate different report formats and preserve response evidence using Dirsearch.

Use a local training application or another target for which you have explicit authorization.

### Exercise 1: Generate a Plain Text Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --output-formats plain \
  --output-file reports/plain.txt
```

Open the generated file and review its contents.

### Exercise 2: Generate a JSON Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --output-formats json \
  --output-file reports/results.json
```

Inspect the JSON structure.

### Exercise 3: Generate an HTML Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --output-formats html \
  --output-file reports/results.html
```

Open the report in a browser.

### Exercise 4: Generate a CSV Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --output-formats csv \
  --output-file reports/results.csv
```

Open the file in a spreadsheet application.

### Exercise 5: Generate Multiple Formats

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --output-formats json,html,md \
  --output-file reports/multiple
```

Check the generated outputs.

### Exercise 6: Enable Verbose Output

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --verbose
```

Observe the additional response information.

### Exercise 7: Enable Quiet Mode

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --quiet-mode \
  --output-formats json \
  --output-file reports/quiet.json
```

Compare the terminal output with the previous exercise.

### Exercise 8: Save a Log File

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --log reports/scan.log
```

Inspect the generated log.

### Exercise 9: Save Raw Responses

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --save-response reports/responses/
```

Inspect the captured response files.

### Exercise 10: Save JSONL Response Records

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --save-response-jsonl reports/responses.jsonl
```

Inspect the generated records and identify the response body encoding fields.

### Exercise 11: Complete the Reporting Table

| Exercise | Output configuration | Generated file | Verified |
|---|---|---|---|
| Plain text | `plain` | `plain.txt` | |
| JSON | `json` | `results.json` | |
| HTML | `html` | `results.html` | |
| CSV | `csv` | `results.csv` | |
| Multiple formats | `json,html,md` | Multiple reports | |
| Log | `--log` | `scan.log` | |
| Raw responses | `--save-response` | Response directory | |
| JSONL | `--save-response-jsonl` | `responses.jsonl` | |

Explain which report format you would choose for manual review, automation, and long-term evidence preservation.

---

## 15. Knowledge Check

**1. Which option selects report formats?**

A. `--output-file`  
B. `--output-formats`  
C. `--log`  
D. `--full-url`  

**2. Which option specifies the output destination?**

A. `--output-file`  
B. `--output-formats`  
C. `--verbose`  
D. `--no-color`  

**3. Which format is especially useful for structured data processing?**

A. HTML  
B. Plain text  
C. JSON  
D. Terminal color output  

**4. Which format is useful for spreadsheet analysis?**

A. CSV  
B. XML  
C. HTML  
D. Simple  

**5. Which option enables additional response information such as elapsed time and content type?**

A. `--quiet-mode`  
B. `--verbose`  
C. `--disable-cli`  
D. `--no-color`  

**6. Which option displays complete URLs?**

A. `--redirects-history`  
B. `--full-url`  
C. `--output-file`  
D. `--save-response`  

**7. What does `--save-response` do?**

A. Saves raw matched response bodies into a directory  
B. Saves only HTTP status codes  
C. Changes the HTTP method  
D. Generates a wordlist  

**8. What is JSONL?**

A. A database engine  
B. A format that stores one JSON object per line  
C. An HTML report format  
D. A network protocol  

**9. Which option saves matched responses as JSONL records?**

A. `--save-response`  
B. `--save-response-jsonl`  
C. `--output-file`  
D. `--log`  

**10. Why should discovery findings be validated before being reported as vulnerabilities?**

A. A discovered path does not automatically prove a security weakness  
B. Every discovered path is vulnerable  
C. HTTP status codes cannot be recorded  
D. Reports cannot contain URLs  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. A  
3. C  
4. A  
5. B  
6. B  
7. A  
8. B  
9. B  
10. A  

</details>

---

## 16. Key Takeaways

- Terminal output is useful for immediate monitoring, while saved reports support later analysis.
- `-O` / `--output-formats` selects report formats.
- `-o` / `--output-file` specifies the output destination.
- Dirsearch supports simple, plain, JSON, XML, Markdown, CSV, HTML, SQLite, MySQL, and PostgreSQL reporting.
- Multiple report formats can be generated in one scan.
- `--verbose` displays additional response information.
- `--quiet-mode` reduces terminal output.
- `--full-url` displays complete URLs.
- `--redirects-history` displays redirect history.
- `--no-color` disables colored terminal output.
- `--log` specifies a log file.
- `--save-response` preserves raw matched response bodies.
- `--save-response-jsonl` saves matched response records in JSONL format.
- Response capture has documented size and storage limitations.
- JSON, XML, and HTML reports have documented recovery-journal behavior.
- Reports and logs should be organized and reviewed.
- A discovered path is not automatically a confirmed vulnerability.

## 17. References

- [Dirsearch Official Usage Guide — Reports](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options — Output Settings](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official Configuration — Response Capture](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [JSON — Introducing JSON](https://www.json.org/json-en.html)
- [RFC 4180 — Common Format and MIME Type for CSV Files](https://www.rfc-editor.org/rfc/rfc4180)

## Next Lesson

**Lesson 21 — Configuration and Sessions**

In the next lesson, we will explore Dirsearch configuration files, persistent settings, scan sessions, interrupted scans, and how to resume previous work.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>