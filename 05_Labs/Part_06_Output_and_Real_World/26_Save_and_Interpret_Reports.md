# Lab 26 — Save and Interpret Reports

## 1. Lab Overview

In this lab, you will learn how to save Dirsearch scan results and interpret the generated reports.

A directory and file discovery scan can produce a large amount of output. Reading everything directly from the terminal is not always practical, especially when:

- A scan takes several minutes or hours.
- Multiple targets are being assessed.
- Results need to be reviewed later.
- Findings must be shared with a team.
- Scan evidence needs to be documented.
- Results need to be processed by another tool.

Dirsearch provides output options that allow you to save scan results in different formats.

In this lab, you will work with:

- The `-o` option.
- The `-O` option.
- Simple and plain output.
- JSON output.
- CSV output.
- Markdown output.
- HTML output.
- XML output.
- SQLite output.
- Full URL reporting.
- Verbose and quiet modes.
- Report interpretation and evidence documentation.

**Difficulty:** Intermediate

**Estimated Time:** 60–75 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 19 — Status Code Filtering
- Lab 25 — HTTP and SOCKS Proxy

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why scan results should be saved.
2. Use `-o` to specify an output file.
3. Use `-O` to select output formats.
4. Understand the difference between output formats.
5. Generate JSON and CSV reports.
6. Generate Markdown and HTML reports.
7. Understand XML and database output options.
8. Interpret discovered paths and HTTP status codes.
9. Understand the role of response size and redirect information.
10. Use `--full-url` when documenting results.
11. Understand the difference between terminal output and saved reports.
12. Create a basic scan evidence record.

---

## 3. Why Save Scan Results?

Consider a scan that discovers the following paths:

```text
/admin/       (Status: 200)
/api/         (Status: 200)
/backup/      (Status: 403)
/config/      (Status: 301)
/dashboard/   (Status: 200)
```

These findings may be useful during an assessment, but terminal output is temporary.

If the terminal is closed, the results may be lost unless they were saved.

Saving reports provides several advantages.

| Advantage | Description |
|---|---|
| Persistence | Results remain available after the scan ends. |
| Evidence | Findings can be reviewed later. |
| Reporting | Results can be shared with authorized team members. |
| Automation | Structured formats can be processed by scripts. |
| Comparison | Reports can be compared across different scans. |
| Documentation | Findings can be added to assessment notes. |

### Important Principle

A discovered path is not automatically a vulnerability.

For example:

- HTTP 200 indicates that the server returned a successful response.
- HTTP 403 indicates that access was forbidden.
- HTTP 301 indicates that the resource redirects elsewhere.
- HTTP 404 indicates that the requested resource was not found.

You must inspect and validate interesting results before making security conclusions.

---

## 4. Understanding Dirsearch Output Options

Dirsearch provides two important output options.

| Option | Purpose |
|---|---|
| `-o` / `--output-file` | Specifies the output file path. |
| `-O` / `--output-formats` | Selects one or more output formats. |

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -o OUTPUT_FILE
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -o results.txt
```

This specifies the output file.

The output format is selected separately.

### Selecting a Format

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -o results.json \
  -O json
```

The important distinction is:

- `-o` specifies where the report is written.
- `-O` specifies how the report is formatted.

Do not confuse the filename extension with the actual output format. Use `-O` to explicitly select the format you want.

---

## 5. Understanding Available Output Formats

Dirsearch supports several output formats.

| Format | Description | Common Use |
|---|---|---|
| `simple` | Compact result output | Quick review |
| `plain` | Plain-text output | Manual inspection |
| `json` | Structured JSON data | Automation and scripting |
| `xml` | Structured XML data | Tool integration |
| `md` | Markdown report | Documentation |
| `csv` | Comma-separated values | Spreadsheet analysis |
| `html` | HTML report | Browser-based review |
| `sqlite` | SQLite database output | Database-based analysis |
| `mysql` | MySQL database output | Database integration |
| `postgresql` | PostgreSQL database output | Database integration |

### Choosing a Format

Different formats serve different purposes.

For example:

- Use `plain` for simple text review.
- Use `json` when processing results with Python.
- Use `csv` when reviewing results in spreadsheet software.
- Use `md` when documenting findings in a repository.
- Use `html` when a browser-readable report is useful.
- Use database formats when integrating results into a database workflow.

Not every format is equally useful for every task.

---

## 6. Prepare the Training Environment

We will use a local training application.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/report-lab
cd ~/dirsearch-labs/report-lab
```

Create:

```text
training_server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


class TrainingHandler(BaseHTTPRequestHandler):

    def do_GET(self):

        path = self.path.split("?")[0]

        routes = {
            "/": (200, "Training Application"),
            "/admin/": (200, "Administrative Area"),
            "/api/": (200, "API Endpoint"),
            "/about/": (200, "About Page"),
            "/dashboard/": (200, "Dashboard"),
            "/backup/": (403, "Access Forbidden"),
            "/config/": (301, "Redirecting"),
            "/health/": (200, "Application Health"),
        }

        if path in routes:

            status, message = routes[path]

        else:

            status = 404
            message = "Resource Not Found"

        body = message.encode("utf-8")

        self.send_response(status)

        if status == 301:
            self.send_header("Location", "/about/")

        self.send_header(
            "Content-Type",
            "text/plain"
        )

        self.send_header(
            "Content-Length",
            str(len(body))
        )

        self.end_headers()
        self.wfile.write(body)

        print(f"[{status}] {path}")

    def log_message(self, format, *args):
        return


server = ThreadingHTTPServer(
    ("127.0.0.1", 8000),
    TrainingHandler
)

print("Training server running at http://127.0.0.1:8000/")

server.serve_forever()
```

Start the application:

```bash
python3 training_server.py
```

Target:

```text
http://127.0.0.1:8000/
```

---

## 7. Prepare the Wordlist

Create:

```text
report-wordlist.txt
```

Add:

```text
admin/
api/
about/
dashboard/
backup/
config/
health/
login/
profile/
settings/
robots.txt
uploads/
```

Inspect the wordlist:

```bash
cat report-wordlist.txt
```

The wordlist contains 12 entries.

---

## 8. Exercise 1 — Save a Basic Report

Start by running a normal scan.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.txt
```

The `-o` option specifies the output file.

After the scan completes, inspect the file:

```bash
cat ~/dirsearch-labs/report-lab/results.txt
```

You can also use:

```bash
less ~/dirsearch-labs/report-lab/results.txt
```

### Tasks

- Run the scan.
- Locate the generated report.
- Open the report.
- Identify discovered paths.
- Compare the report with the terminal output.

### Questions

1. What does `-o` do?
2. Where was the report saved?
3. Does saving a report prevent Dirsearch from displaying terminal output?
4. Why is a persistent report useful?

---

## 9. Exercise 2 — Generate a Plain-Text Report

Now explicitly select the plain-text format.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results-plain.txt \
  -O plain
```

Inspect the generated file:

```bash
cat ~/dirsearch-labs/report-lab/results-plain.txt
```

### Tasks

- Generate a plain-text report.
- Identify the discovered paths.
- Identify the HTTP status codes.
- Compare the plain-text report with the default report.

### Questions

1. Why might plain-text output be useful?
2. Is plain text convenient for automated processing?
3. What information would you want to preserve in an assessment report?

---

## 10. Exercise 3 — Generate a JSON Report

JSON is useful when scan results need to be processed programmatically.

For example, Python can load JSON data and extract discovered paths.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.json \
  -O json
```

Inspect the report:

```bash
cat ~/dirsearch-labs/report-lab/results.json
```

If `jq` is installed, you can format the JSON:

```bash
jq . ~/dirsearch-labs/report-lab/results.json
```

### Understand JSON Structure

JSON represents information using objects, arrays, strings, numbers, booleans, and null values.

A simplified example:

```json
{
  "target": "http://127.0.0.1:8000/",
  "results": [
    {
      "path": "/admin/",
      "status": 200
    },
    {
      "path": "/api/",
      "status": 200
    }
  ]
}
```

This is an illustrative example of structured scan data, not a guaranteed copy of Dirsearch's exact JSON schema.

Always inspect the generated file before writing scripts that depend on its fields.

### Validate the JSON

Run:

```bash
python3 -m json.tool \
  ~/dirsearch-labs/report-lab/results.json
```

If the JSON is valid, Python will display formatted output.

### Tasks

- Generate a JSON report.
- Inspect its structure.
- Validate the JSON.
- Identify the fields representing discovered resources.
- Identify how the target is represented, if included.

### Questions

1. Why is JSON useful for automation?
2. What is the difference between a JSON object and a JSON array?
3. Why should you inspect the actual schema before writing a parser?
4. Can JSON preserve structured information more conveniently than plain text?

---

## 11. Exercise 4 — Generate a CSV Report

CSV is useful when scan results need to be reviewed in spreadsheet software.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.csv \
  -O csv
```

Inspect the file:

```bash
cat ~/dirsearch-labs/report-lab/results.csv
```

You can also open the report with spreadsheet software.

### Understanding CSV

CSV stands for Comma-Separated Values.

Example:

```csv
path,status
/admin/,200
/api/,200
/backup/,403
```

This is a simplified illustration.

The actual Dirsearch CSV output may contain additional fields and a different column arrangement.

### Tasks

- Generate a CSV report.
- Inspect its header row.
- Identify the columns.
- Open it in a spreadsheet application.
- Sort the results by status code.

### Questions

1. What does CSV stand for?
2. Why is CSV convenient for manual analysis?
3. What problems can occur when CSV fields contain commas or special characters?
4. When would you prefer JSON over CSV?

---

## 12. Exercise 5 — Generate a Markdown Report

Markdown is useful for documentation.

It can be displayed directly on platforms such as GitHub.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.md \
  -O md
```

Inspect the file:

```bash
cat ~/dirsearch-labs/report-lab/results.md
```

Markdown reports can be useful for:

- Academy documentation.
- Lab evidence.
- Internal assessment notes.
- Repository documentation.
- Team collaboration.

### Tasks

- Generate a Markdown report.
- Inspect its headings and tables, if present.
- Identify the discovered paths.
- Open the report in a Markdown editor or GitHub preview.

### Questions

1. Why is Markdown useful for technical documentation?
2. What is the difference between Markdown and HTML?
3. Why might Markdown be more convenient than plain text for a repository?

---

## 13. Exercise 6 — Generate an HTML Report

HTML output can be useful when results need to be reviewed in a browser.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.html \
  -O html
```

Open the generated file in your browser.

Alternatively, on Linux:

```bash
xdg-open ~/dirsearch-labs/report-lab/results.html
```

### What to Inspect

- Report structure.
- Target information.
- Discovered paths.
- Status codes.
- Additional response metadata, if included.

### Tasks

- Generate an HTML report.
- Open it in a browser.
- Compare it with the plain-text report.
- Identify which format is easier to review visually.

### Questions

1. Why might HTML be useful for report presentation?
2. Can an HTML report be modified after generation?
3. Why should generated reports be treated as potentially sensitive data?

---

## 14. Exercise 7 — Understand XML and Database Formats

Dirsearch also supports XML and database-oriented output formats.

### XML

XML represents structured data using elements and attributes.

Example:

```xml
<scan>
    <target>http://127.0.0.1:8000/</target>
    <results>
        <result>
            <path>/admin/</path>
            <status>200</status>
        </result>
    </results>
</scan>
```

This is a simplified illustration, not a guaranteed representation of Dirsearch's exact XML schema.

Generate an XML report:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -o ~/dirsearch-labs/report-lab/results.xml \
  -O xml
```

Inspect it:

```bash
cat ~/dirsearch-labs/report-lab/results.xml
```

### Database Formats

Dirsearch also lists:

```text
sqlite
mysql
postgresql
```

These formats are useful when scan results need to be stored in a database-oriented workflow.

They are not interchangeable with simple text reports.

Database output may require additional configuration, database availability, or connection details.

Do not assume that selecting a database format alone creates a complete database integration.

### Tasks

- Generate an XML report.
- Inspect its structure.
- Explain the difference between XML and JSON.
- Identify when database output might be useful.
- Review the current Dirsearch documentation before attempting database integration.

### Questions

1. What is XML?
2. How is XML different from JSON?
3. Why might a database be useful for storing results from repeated assessments?
4. Why should database configuration be verified before using database output?

---

## 15. Exercise 8 — Use `--full-url`

By default, results may be displayed as paths relative to the target.

For example:

```text
/admin/
/api/
/dashboard/
```

Sometimes it is useful to record complete URLs.

Use:

```text
--full-url
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  --full-url \
  -o ~/dirsearch-labs/report-lab/full-url-results.txt
```

Inspect:

```bash
cat ~/dirsearch-labs/report-lab/full-url-results.txt
```

### Why Use Full URLs?

Full URLs can make findings easier to interpret when:

- Multiple hosts are being assessed.
- Reports contain results from different base paths.
- Results are shared with a team.
- Findings are imported into another system.

### Tasks

- Run the scan without `--full-url`.
- Run it again with `--full-url`.
- Compare the result representations.
- Explain which format is more useful for multi-target documentation.

### Questions

1. What does `--full-url` change?
2. Why can full URLs improve report readability?
3. Why should the target scope still be documented separately?

---

## 16. Exercise 9 — Understand Verbose and Quiet Output

Dirsearch provides options that affect terminal output.

### Verbose Mode

Use:

```text
-v
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -v
```

Verbose mode provides additional information during execution.

### Quiet Mode

Use:

```text
-q
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -q
```

Quiet mode reduces terminal output.

### Disable CLI Output

Dirsearch also provides:

```text
--disable-cli
```

This disables normal CLI display output.

It can be useful in workflows where output is being written to a report or handled through another mechanism.

### Important Distinction

| Option | Purpose |
|---|---|
| `-v` | Increases terminal verbosity. |
| `-q` | Reduces terminal output. |
| `--disable-cli` | Disables CLI display output. |
| `-o` | Specifies the output file. |
| `-O` | Selects the report format. |

These options control different aspects of the scan.

### Tasks

- Run a scan with `-v`.
- Run a scan with `-q`.
- Compare terminal output.
- Generate a report using `-o`.
- Explain why terminal verbosity and report formatting are separate concepts.

---

## 17. Exercise 10 — Save Multiple Report Formats

A single assessment may require multiple report formats.

For example:

- JSON for automated processing.
- CSV for spreadsheet review.
- Markdown for documentation.

Dirsearch's output format option supports multiple formats.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/report-lab/report-wordlist.txt \
  -O json,csv,md \
  -o ~/dirsearch-labs/report-lab/multi-format-report
```

The exact generated filenames and extensions depend on the current output implementation.

After the scan, inspect the output directory:

```bash
find ~/dirsearch-labs/report-lab -maxdepth 1 -type f
```

### Tasks

- Run a scan using multiple output formats.
- Inspect all generated files.
- Identify the format used by each file.
- Open each report.
- Compare the information represented.

### Questions

1. Why might an assessment require more than one report format?
2. Which format is best for scripting?
3. Which format is convenient for spreadsheets?
4. Which format is suitable for repository documentation?

---

## 18. Exercise 11 — Interpret the Results

A scan report is only useful if you understand what the results mean.

Consider these example findings:

```text
/admin/       200
/api/         200
/backup/      403
/config/      301
/login/       404
```

### Result 1 — HTTP 200

```text
/admin/ (Status: 200)
```

The server returned a successful response.

This does not automatically mean that the resource contains sensitive information or is vulnerable.

You should inspect the resource in the context of the authorized assessment.

### Result 2 — HTTP 403

```text
/backup/ (Status: 403)
```

The server denied access.

This may indicate that the resource exists but access is restricted.

However, some applications return 403 responses for resources that do not actually exist.

Manual verification is necessary.

### Result 3 — HTTP 301

```text
/config/ (Status: 301)
```

The server returned a permanent redirect.

Inspect the `Location` header to understand the destination.

A redirect does not automatically indicate that the original path contains an accessible resource.

### Result 4 — HTTP 404

```text
/login/ (Status: 404)
```

The server returned a not-found response.

This usually indicates that the requested resource was not found, but application behavior and custom error pages should still be considered.

### Important Report Fields

Depending on the selected format and output implementation, a report may include information such as:

| Field | Meaning |
|---|---|
| Target | The assessed URL |
| Path | Discovered path |
| Status | HTTP response status |
| Response size | Size of the response |
| Redirect | Redirect destination, if available |
| Content type | Response content type, if available |
| Timestamp | Time-related information, if included |

Always inspect the actual generated report to determine which fields are present.

---

## 19. Exercise 12 — Create an Evidence Record

A useful assessment report should contain more than a list of paths.

Create a Markdown document:

```text
assessment-notes.md
```

Use this structure:

```markdown
# Dirsearch Assessment Notes

## Assessment Information

- Target: http://127.0.0.1:8000/
- Tool: Dirsearch
- Assessment Type: Local Training
- Date:
- Wordlist:

## Scan Configuration

- HTTP Method:
- Proxy:
- Recursion:
- Extensions:
- Status Filters:

## Findings

| Path | Status | Observation |
|---|---:|---|
| /admin/ | 200 | Requires manual inspection |
| /api/ | 200 | API endpoint discovered |
| /backup/ | 403 | Access denied |
| /config/ | 301 | Redirect response |

## Validation

- [ ] Interesting paths manually inspected
- [ ] Redirect destinations reviewed
- [ ] Response behavior compared
- [ ] False positives considered

## Output Files

- JSON:
- CSV:
- Markdown:
- HTML:

## Conclusion

Write a short summary of the assessment.
```

This is an assessment-note template, not an automatic Dirsearch report.

### Tasks

- Create the Markdown file.
- Record the target.
- Record the scan configuration.
- Document at least three findings.
- Add validation notes.
- Write a short conclusion.

---

## 20. Common Mistakes

| Mistake | Why It Is a Problem | Correct Approach |
|---|---|---|
| Confusing `-o` and `-O` | One specifies the output file; the other selects the format. | Configure both correctly. |
| Assuming the file extension selects the format | The extension alone should not be relied upon to select formatting. | Use `-O`. |
| Not inspecting generated reports | You may miss important information or formatting issues. | Open and validate each report. |
| Assuming JSON has a particular schema | Scripts may fail when fields differ. | Inspect actual JSON before parsing. |
| Assuming every result is a vulnerability | Discovery does not prove exploitability. | Validate findings manually. |
| Ignoring HTTP 403 | Restricted resources may still be relevant. | Investigate within the authorized scope. |
| Treating redirects as confirmed content | A redirect may lead somewhere unrelated. | Inspect the `Location` header. |
| Saving reports in an unorganized directory | Evidence becomes difficult to manage. | Use a consistent report directory. |
| Sharing reports without reviewing sensitive data | Reports may expose internal paths and application details. | Review before sharing. |
| Using only terminal output | Results may be lost or difficult to process. | Save persistent reports. |

---

## 21. Practical Exercises

### Exercise 1 — Basic Report

- [ ] Run a Dirsearch scan.
- [ ] Save results using `-o`.
- [ ] Inspect the generated file.
- [ ] Identify discovered paths.

### Exercise 2 — Output Formats

- [ ] Generate plain-text output.
- [ ] Generate JSON output.
- [ ] Generate CSV output.
- [ ] Generate Markdown output.
- [ ] Generate HTML output.
- [ ] Generate XML output.
- [ ] Compare their structures.

### Exercise 3 — Full URLs

- [ ] Run a scan without `--full-url`.
- [ ] Run a scan with `--full-url`.
- [ ] Compare the output.
- [ ] Explain the difference.

### Exercise 4 — Terminal Output

- [ ] Use `-v`.
- [ ] Use `-q`.
- [ ] Use `--disable-cli`.
- [ ] Compare the behavior.

### Exercise 5 — Multiple Formats

- [ ] Generate multiple output formats in one scan.
- [ ] Inspect the generated files.
- [ ] Identify the most suitable format for automation.
- [ ] Identify the most suitable format for documentation.

### Exercise 6 — Evidence Documentation

- [ ] Create an assessment note.
- [ ] Record the target and configuration.
- [ ] Document interesting paths.
- [ ] Validate findings.
- [ ] Write a conclusion.

---

## 22. Knowledge Check

**Q1.** Why should Dirsearch scan results be saved?

**Q2.** What does `-o` do?

**Q3.** What does `-O` do?

**Q4.** What is the difference between `-o` and `-O`?

**Q5.** Which format is useful for Python-based automation?

**Q6.** Which format is convenient for spreadsheet analysis?

**Q7.** What is the purpose of Markdown output?

**Q8.** What is the purpose of HTML output?

**Q9.** What is the difference between JSON and XML?

**Q10.** What does `--full-url` change?

**Q11.** What does `-v` do?

**Q12.** What does `-q` do?

**Q13.** What does `--disable-cli` do?

**Q14.** Does HTTP 200 automatically indicate a vulnerability?

**Q15.** What does HTTP 403 indicate?

**Q16.** Why should HTTP 301 responses be inspected?

**Q17.** Why should you validate the actual JSON schema before writing a parser?

**Q18.** Why is a scan report useful as assessment evidence?

**Q19.** Why should reports be reviewed before sharing them?

**Q20.** What information should be included in an assessment note?

---

## 23. Lab Completion Criteria

This lab is complete when:

- You understand why scan results should be saved.
- You can use `-o`.
- You can use `-O`.
- You understand the available output formats.
- You can generate plain-text reports.
- You can generate JSON reports.
- You can generate CSV reports.
- You can generate Markdown reports.
- You can generate HTML reports.
- You understand XML and database output options.
- You can use `--full-url`.
- You understand verbose and quiet output.
- You can generate multiple report formats.
- You can interpret HTTP status codes in a report.
- You can create an assessment evidence record.

**Expected Result:** You can save Dirsearch results in appropriate formats, interpret the generated reports, and document discovered resources in a structured assessment record.

---

## 24. Next Lab

**Lab 27 — JSON and CSV Results**

In the next lab, you will focus specifically on structured output.

You will learn how to:

- Inspect JSON data.
- Understand JSON report structure.
- Parse JSON using Python.
- Read CSV reports.
- Filter results by status code.
- Extract discovered paths.
- Generate simple statistics.
- Build a basic result-processing workflow.

---

## 25. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Options Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [JSON — RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
- [CSV Format — RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)
- [XML — W3C Recommendation](https://www.w3.org/TR/xml/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p> 