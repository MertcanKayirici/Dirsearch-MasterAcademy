# Output Formats and Reports

## 1. Overview

Dirsearch displays discovered paths and scan information in the terminal. However, terminal output is not always sufficient for documentation, analysis, collaboration, or long-term storage.

Dirsearch supports multiple report formats, allowing scan results to be saved for later inspection or processed by other tools.

This lesson explores the available output formats, the `--output-formats` and `--output-file` options, and practical reporting workflows.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain why scan reports are useful.
- Identify Dirsearch's supported report formats.
- Save results using `--output-file`.
- Select formats using `--output-formats`.
- Generate reports in multiple formats.
- Understand database output options.
- Distinguish report generation from logging and response-body storage.

## 3. Why Save Scan Results?

Imagine performing a scan that discovers 40 paths.

If you only rely on terminal output, you may lose convenient access to those results after closing the terminal.

Saving reports makes it easier to:

- Review findings later.
- Compare results from different scans.
- Share findings with an authorized team.
- Process results with scripts.
- Maintain assessment documentation.
- Build structured records of discovered resources.

A report also provides a more convenient format for integrating Dirsearch into larger workflows.

## 4. Supported Output Formats

The current Dirsearch usage documentation lists these report formats:

| Format | Description |
|---|---|
| `simple` | Compact, simplified report. |
| `plain` | Plain-text report. |
| `json` | Structured JSON data. |
| `xml` | XML-formatted report. |
| `md` | Markdown report. |
| `csv` | Comma-separated values. |
| `html` | HTML report. |
| `sqlite` | SQLite database output. |
| `mysql` | MySQL database output. |
| `postgresql` | PostgreSQL database output. |

Each format serves a different purpose.

### 4.1 Simple

The `simple` format provides a simplified representation of scan findings.

It is useful when you want a compact report without requiring a structured data format.

### 4.2 Plain

The `plain` format saves results as readable text.

Example filename:

```text
report.txt
```

Useful for:

- Quick review.
- Terminal-independent storage.
- Simple documentation.
- Sharing findings as text.

### 4.3 JSON

JSON is a structured data format commonly used in automation and software integration.

Example filename:

```text
report.json
```

JSON is useful when another program needs to process scan results.

For example, Python can load JSON data for further analysis.

### 4.4 XML

XML represents data using structured elements.

Example filename:

```text
report.xml
```

It can be useful when integrating with systems that expect XML documents.

### 4.5 Markdown

The `md` format produces a Markdown report.

Example filename:

```text
report.md
```

Markdown is useful for:

- GitHub documentation.
- Project reports.
- Technical notes.
- Readable findings in repositories.

### 4.6 CSV

CSV stores tabular data in a format that can be opened by spreadsheet applications.

Example filename:

```text
report.csv
```

Useful for:

- Spreadsheet analysis.
- Sorting and filtering findings.
- Comparing results.
- Creating custom summaries.

### 4.7 HTML

HTML reports can be opened in a web browser.

Example filename:

```text
report.html
```

This format is useful when you want to inspect findings through a browser rather than a terminal or text editor.

### 4.8 Database Formats

Dirsearch also supports database output:

- SQLite
- MySQL
- PostgreSQL

These formats are useful when scan findings need to be stored in a database for later querying or integration.

Database output requires the appropriate connection configuration.

## 5. The `--output-formats` Option

Dirsearch uses:

```bash
-O FORMAT
```

Or the long form:

```bash
--output-formats FORMAT
```

This option selects the report format.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --output-formats json
```

This selects JSON as the report format.

You can also use the short option:

```bash
-O json
```

### 5.1 Selecting Multiple Formats

Dirsearch supports selecting multiple report formats separated by commas.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json,html,csv
```

This requests JSON, HTML, and CSV reports.

When selecting multiple formats, provide suitable output paths using the output-file configuration.

For advanced output naming, Dirsearch supports variables in the output path, explained later in this lesson.

## 6. The `--output-file` Option

The `--output-file` option specifies where the report should be written.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --output-formats html \
  --output-file report.html
```

This selects HTML output and specifies `report.html` as the output location.

The short form is:

```bash
-o report.html
```

### 6.1 Combining Both Options

A typical reporting command combines format selection and an output path:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o report.json
```

The two options have separate responsibilities:

| Option | Responsibility |
|---|---|
| `--output-formats` | Selects the report format. |
| `--output-file` | Specifies the output location. |

## 7. Generating Different Reports

The following examples demonstrate common reporting workflows.

### 7.1 Plain-Text Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O plain \
  -o report.txt
```

### 7.2 JSON Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o report.json
```

### 7.3 HTML Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O html \
  -o report.html
```

### 7.4 CSV Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O csv \
  -o report.csv
```

### 7.5 Markdown Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O md \
  -o report.md
```

The selected output format determines how findings are represented in the report.

## 8. Database Output

For larger workflows, saving findings directly to a database can be useful.

Dirsearch supports:

- SQLite
- MySQL
- PostgreSQL

### 8.1 SQLite

SQLite stores database information in a local database file.

This can be convenient for local analysis because it does not require a separate database server.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O sqlite \
  -o results.db
```

### 8.2 MySQL

MySQL output uses a database connection URL.

The documented URL format is:

```text
mysql://username:password@host:port/database-name
```

An example command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O mysql \
  --mysql-url "mysql://user:password@127.0.0.1:3306/dirsearch"
```

Replace the example credentials and database information with your own authorized database configuration.

### 8.3 PostgreSQL

PostgreSQL output uses a PostgreSQL connection URL.

The documented URL format is:

```text
postgres://username:password@host:port/database-name
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O postgresql \
  --postgres-url "postgres://user:password@127.0.0.1:5432/dirsearch"
```

### 8.4 Database Security

Avoid placing real database credentials directly into commands that may be stored in shell history or shared logs.

Use appropriate credential-management practices and restrict access to report databases.

## 9. Dynamic Output Paths

Dirsearch configuration supports variables in output paths.

These variables help organize reports automatically.

Documented variables include:

| Variable | Meaning |
|---|---|
| `{extension}` | File extension associated with the report format. |
| `{format}` | Selected output format. |
| `{host}` | Target hostname or IP address. |
| `{scheme}` | URI scheme, such as HTTP or HTTPS. |
| `{port}` | Target port. |
| `{date}` | Scan date in `DD-MM-YYYY` format. |
| `{datetime}` | Scan date and time in `DD-MM-YYYY_HH-MM-SS` format. |

For example, a configuration could use:

```ini
[output]
output-formats = plain
output-file = reports/{host}/{scheme}_{port}.{extension}
```

This makes the report path dependent on the target information.

### 9.1 Why Use Dynamic Paths?

Imagine scanning several authorized local development services.

Instead of manually naming every report, a dynamic path can help organize results by hostname, scheme, and port.

This is particularly useful in repeatable automation workflows.

## 10. Report Recovery and Interrupted Scans

Current Dirsearch documentation describes a recovery mechanism for JSON, XML, and HTML reports.

While a scan is active, these formats use a private recovery journal beside the output.

Dirsearch publishes an atomic report snapshot at checkpoints and when the scan completes.

If a write or process interruption leaves the hidden journal in place, reusing the same output path allows Dirsearch to recover pending results.

Important considerations:

- Do not manually edit an active report's recovery journal.
- Keep the output path consistent when attempting recovery.
- Do not assume that every report format uses this same recovery mechanism.
- Preserve report files when you need to investigate an interrupted scan.

This mechanism helps protect report data during long-running scans.

## 11. Reports vs. Logs vs. Saved Responses

These concepts are related, but they serve different purposes.

| Feature | Purpose |
|---|---|
| Report output | Stores structured or readable scan findings. |
| Log output | Records execution-related information. |
| Saved responses | Stores matched HTTP response bodies. |
| Response JSONL output | Appends matched response information to a JSON Lines file. |

### 11.1 Log Output

Dirsearch provides:

```bash
--log
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --log dirsearch.log
```

A log is useful for keeping execution-related records.

It should not be confused with a structured scan report.

### 11.2 Saving Matched Response Bodies

Dirsearch provides:

```bash
--save-response
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --save-response responses/
```

This option saves matched response bodies into a directory.

Response bodies may contain sensitive information. Store them securely and only retain data that is necessary for the authorized assessment.

### 11.3 Saving Responses as JSONL

Dirsearch also provides:

```bash
--save-response-jsonl
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --save-response-jsonl responses.jsonl
```

JSONL stores separate JSON records, making it useful for processing response information with scripts.

This option is distinct from selecting `json` as the main report format.

## 12. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A running local web application.
- A small wordlist.
- A directory where you can save reports.

### Exercise 1 — Generate a Plain-Text Report

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O plain \
  -o report.txt
```

Inspect the generated report.

Questions:

- Where was the report saved?
- Can you read it without opening the terminal?
- What advantages does saving the output provide?

### Exercise 2 — Generate a JSON Report

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o report.json
```

Open the generated file in a text editor.

Questions:

- Is the report structured?
- Why is JSON useful for automation?
- How could another program consume this information?

### Exercise 3 — Generate an HTML Report

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O html \
  -o report.html
```

Open the report in a browser.

Compare its presentation with the plain-text report.

### Exercise 4 — Generate Multiple Formats

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json,html,csv \
  -o "reports/{host}.{extension}"
```

Inspect the generated reports.

Questions:

- Which formats were requested?
- Why is a dynamic output path useful?
- Why should report naming be consistent across repeated scans?

### Exercise 5 — Distinguish Report and Log Output

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O plain \
  -o report.txt \
  --log dirsearch.log
```

Inspect both files.

Explain the difference between the report and the execution log.

## 13. Knowledge Check

### Questions

**1. Which option selects the report format?**

A. `--timeout`

B. `--output-formats`

C. `--threads`

D. `--wordlist`

**2. Which option specifies the output location?**

A. `--output-file`

B. `--max-rate`

C. `--retries`

D. `--cookie`

**3. Which format is particularly useful for programmatic processing?**

A. JSON

B. Plain text only

C. Terminal colors

D. HTTP headers

**4. Which format can be opened in a web browser as a report?**

A. CSV

B. SQLite

C. HTML

D. Plain text

**5. What is the purpose of `--log`?**

A. Selects the wordlist.

B. Records execution-related information.

C. Changes the HTTP method.

D. Enables recursion.

**6. What does `--save-response` do?**

A. Saves matched response bodies into a directory.

B. Saves only the terminal colors.

C. Changes the output format to CSV.

D. Disables response processing.

**7. Which report formats use the documented private recovery journal mechanism?**

A. CSV, Markdown, and plain text.

B. JSON, XML, and HTML.

C. SQLite and MySQL only.

D. All formats without exception.

### Answer Key

1. **B** — `--output-formats` selects report formats.
2. **A** — `--output-file` specifies the output location.
3. **A** — JSON is suitable for structured programmatic processing.
4. **C** — HTML reports can be opened in a browser.
5. **B** — `--log` records execution-related information.
6. **A** — Matched response bodies are saved into a directory.
7. **B** — JSON, XML, and HTML use the documented recovery journal mechanism.

## 14. Key Takeaways

- Dirsearch supports simple, plain, JSON, XML, Markdown, CSV, HTML, SQLite, MySQL, and PostgreSQL output.
- `--output-formats` selects the report format.
- `--output-file` specifies the output location.
- Multiple formats can be selected in one command.
- Dynamic output paths help organize reports.
- Database formats support persistent result storage.
- JSON, XML, and HTML have a documented recovery journal mechanism.
- Logs, reports, and saved response bodies serve different purposes.
- Response data and database credentials should be handled securely.

## 15. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>