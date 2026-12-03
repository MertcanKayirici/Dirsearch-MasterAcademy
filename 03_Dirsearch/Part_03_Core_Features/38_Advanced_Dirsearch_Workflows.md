# Advanced Dirsearch Workflows

## 1. Overview

Dirsearch provides many individual features for web path discovery. However, effective scanning is not simply about knowing individual command-line options.

The real skill is understanding how to combine those features into a controlled and repeatable workflow.

For example, an authorized assessment may require you to:

- Scan multiple targets.
- Select appropriate wordlists and extensions.
- Discover nested directories.
- Filter irrelevant responses.
- Control request rates.
- Preserve scan progress.
- Export structured reports.
- Validate interesting findings.

This lesson combines concepts from the previous lessons into practical workflows.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Design a Dirsearch workflow based on an assessment objective.
- Combine wordlists, extensions, and filtering options.
- Configure recursive discovery.
- Control request behavior.
- Scan multiple authorized targets.
- Preserve progress and generate reports.
- Understand the trade-offs between scan speed, coverage, and reliability.
- Build repeatable scanning commands.

## 3. Think in Workflows, Not Individual Options

A common beginner mistake is to combine as many options as possible into one command.

This does not necessarily produce better results.

A better approach is to divide the assessment into stages.

A general workflow looks like this:

```text
Define Authorized Scope
          |
          v
Understand the Target
          |
          v
Select Wordlists and Extensions
          |
          v
Configure Request Behavior
          |
          v
Run Initial Discovery
          |
          v
Analyze Responses
          |
          v
Apply Recursive Discovery
          |
          v
Investigate Interesting Findings
          |
          v
Export and Review Reports
```

Each stage has a specific purpose.

The configuration should be based on the target and the assessment objective, not on the number of available options.

## 4. Workflow 1 — Basic Content Discovery

The first workflow is a controlled directory and file discovery scan.

### Objective

Identify accessible paths on a local web application.

### Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js
```

### Explanation

| Option | Purpose |
|---|---|
| `-u` | Specifies the target URL. |
| `-w` | Selects the wordlist. |
| `-e` | Specifies extensions to test. |

### When to Use It

Use this workflow when:

- You are beginning an assessment.
- You need an initial understanding of accessible paths.
- You want to establish a baseline before applying advanced options.

### Analysis Questions

After the scan, consider:

1. Which paths were discovered?
2. Which HTTP status codes appeared?
3. Were there unexpected redirects?
4. Did the application return similar responses for nonexistent paths?

The initial scan provides information for the next stage.

## 5. Workflow 2 — Controlled Recursive Discovery

Recursive discovery is useful when the application contains nested directories.

### Objective

Discover paths inside directories found during the initial scan.

### Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 3
```

### Explanation

| Option | Purpose |
|---|---|
| `-r` | Enables recursive scanning. |
| `--max-recursion-depth 3` | Limits recursion depth to three levels. |

For example, if the scanner discovers:

```text
/admin/
```

Recursive discovery can test paths under:

```text
/admin/
```

If another directory is discovered:

```text
/admin/users/
```

The scan can continue deeper, subject to the configured depth limit and recursion rules.

### Additional Control

You can configure which response status codes qualify for recursion:

```bash
--recursion-status 200-399
```

You can also exclude selected subdirectories:

```bash
--exclude-subdirs images/,media/,css/
```

### Important Consideration

Recursive scanning increases the number of requests.

Use a reasonable recursion depth and exclude irrelevant directories when appropriate.

## 6. Workflow 3 — Advanced Response Filtering

A scan may produce many results that are not useful.

For example, an application might return a similar response for every nonexistent path.

Filtering helps reduce noise.

### Objective

Focus on responses that meet selected conditions.

### Example Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --include-status 200,301,302 \
  --exclude-sizes 1234B \
  --exclude-text "Page not found"
```

### Explanation

| Option | Purpose |
|---|---|
| `--include-status` | Includes selected HTTP status codes. |
| `--exclude-sizes` | Excludes responses with selected sizes. |
| `--exclude-text` | Excludes responses containing selected text. |

The response size in this example is illustrative. Determine actual values from the target's behavior rather than copying arbitrary filters.

### Additional Filtering

Dirsearch also supports:

```bash
--exclude-regex "^Error$"
```

To exclude responses matching a redirect pattern:

```bash
--exclude-redirect "https://example.com/error/*"
```

Advanced response filters include:

```bash
--match-status 200-299
--filter-regex "not found"
--filter-header "x-cache: fallback"
```

Use the appropriate filtering options for the response characteristics you want to analyze.

### Important Consideration

Overly restrictive filters can hide valid findings.

Start with a broad understanding of the application's responses before applying aggressive filtering.

## 7. Workflow 4 — Backup Discovery

Backup discovery can help identify backup candidates associated with matched files.

### Objective

Discover additional backup filename candidates after a file has been matched.

### Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup
```

If Dirsearch matches:

```text
config.php
```

It can generate candidates such as:

```text
config.php~
config.php.bak
config.bak
```

### Why Use This Workflow?

Developers may leave backup files in publicly accessible directories.

These files can sometimes expose outdated application code or configuration information.

Remember that `--find-backup` generates candidates from matched files. It does not apply backup suffixes to every wordlist entry.

## 8. Workflow 5 — Controlled Request Behavior

A scan should not overload the target.

Dirsearch provides several controls for managing request behavior.

### Objective

Reduce request pressure and improve scan stability.

### Example Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10 \
  --retries 1 \
  --delay 0.2 \
  --max-rate 10
```

### Explanation

| Option | Purpose |
|---|---|
| `--timeout` | Sets the request timeout. |
| `--retries` | Configures retry behavior. |
| `--delay` | Adds a delay between requests. |
| `--max-rate` | Limits the request rate. |

The values above are illustrative settings for a controlled lab, not universal recommendations.

### Why Control Request Behavior?

Excessive request rates can:

- Increase server load.
- Trigger rate limiting.
- Produce more `429` responses.
- Make results less reliable.
- Interfere with other users of the application.

A slower, controlled scan is often more useful than an unnecessarily aggressive one.

## 9. Workflow 6 — Multiple Targets

Dirsearch supports scanning multiple targets.

A URL list is useful when an assessment includes several authorized applications or environments.

### Example URL List

Create a file named:

```text
targets.txt
```

Example contents:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
```

These targets are illustrative local services. Ensure both are running before testing.

### Command

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  -e php,html,js
```

### Why Use URL Lists?

URL lists make it easier to:

- Maintain a defined target scope.
- Repeat scans.
- Integrate Dirsearch into scripts.
- Organize multi-application assessments.

### Handling Rate Limits

When scanning a URL list, you can use:

```bash
--skip-on-status 429
```

This allows Dirsearch to skip a target after receiving the configured status code.

It can be useful when a target responds with `429 Too Many Requests`.

Do not treat rate limiting as an obstacle to bypass. Respect the target's restrictions and assessment rules.

## 10. Workflow 7 — Raw HTTP Request Scanning

Some applications require specific HTTP headers, cookies, or authentication context.

A raw HTTP request can help reproduce a request configuration.

### Example Request File

Create:

```text
request.txt
```

Contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: */*
```

### Command

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

The `--raw` option imports a complete HTTP request.

Use `--scheme` when the URI scheme cannot be inferred from the raw request.

### Important Distinction

These two options serve different purposes:

| Option | Purpose |
|---|---|
| `--raw` | Imports a complete HTTP request. |
| `--data-file` | Reads a request body from a file. |

Do not confuse a complete raw request with a request-body file.

## 11. Workflow 8 — Authenticated Content Discovery

Some applications expose different paths depending on the authentication state.

An authenticated scan can help assess content that is available only to authorized users.

### Objective

Discover paths using an explicitly authorized test account.

### Example Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic
```

The credentials are placeholders for a local lab account.

### Cookie-Based Authentication

You can also provide a cookie:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --cookie "session=LAB_SESSION_VALUE"
```

### Analysis

Compare the results of:

1. An unauthenticated scan.
2. An authenticated scan.

Ask:

- Did the accessible paths change?
- Did status codes change?
- Did redirects behave differently?
- Did the authenticated account expose additional application functionality?

Use only accounts and session values that you are authorized to use.

## 12. Workflow 9 — Scan Sessions and Recovery

Long-running scans may need to be interrupted.

Sessions allow you to preserve progress and continue later.

### Objective

Save progress and resume an unfinished scan.

### Workflow

Start a scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Press:

```text
CTRL+C
```

Choose the save-progress action when prompted.

List available sessions:

```bash
python3 dirsearch.py --list-sessions
```

Resume the desired session:

```bash
python3 dirsearch.py --session SESSION_ID
```

Review the session-loading prompt before continuing.

### Why This Matters

Session management is especially useful when:

- A large wordlist takes a long time to process.
- You need to stop work temporarily.
- You are testing several local environments.
- You need to preserve progress during an assessment.

## 13. Workflow 10 — Structured Reporting

A completed scan should produce results that can be reviewed and retained.

### Objective

Generate structured output for later analysis.

### JSON Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o results.json
```

### HTML Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O html \
  -o results.html
```

### Multiple Formats

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json,html,csv \
  -o "reports/{host}.{extension}"
```

### Reporting Checklist

After scanning:

- Confirm that the report was created.
- Verify that the report contains expected findings.
- Review unusual status codes and redirects.
- Separate confirmed discoveries from assumptions.
- Protect reports containing sensitive information.
- Keep scan configuration and report naming consistent.

## 14. Combining Features into a Complete Workflow

The following example combines several previously introduced features.

### Scenario

You are testing a local application that you own.

Your objectives are:

1. Discover common paths.
2. Test selected extensions.
3. Follow discovered directories.
4. Limit request pressure.
5. Generate backup candidates.
6. Save results as JSON.

### Example Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --find-backup \
  --timeout 10 \
  --retries 1 \
  --max-rate 10 \
  -O json \
  -o results.json
```

### Command Breakdown

| Configuration | Reason |
|---|---|
| Target URL | Defines the authorized local application. |
| Wordlist | Provides candidate paths. |
| Extensions | Adds selected file extensions. |
| Recursion | Explores discovered directories. |
| Maximum depth | Limits recursive expansion. |
| Backup discovery | Generates backup candidates after file matches. |
| Timeout | Limits request waiting time. |
| Retries | Controls retry behavior. |
| Maximum rate | Limits request frequency. |
| JSON output | Produces structured results. |

### Why Is This a Complete Workflow?

It combines discovery, controlled request behavior, additional candidate generation, and reporting.

However, it is not automatically the best configuration for every application.

Always adapt the command to the assessment scope, server behavior, and testing requirements.

## 15. Workflow Design Checklist

Before starting a scan, answer the following questions.

### Scope

- Is the target explicitly authorized?
- Is the target URL correct?
- Are all listed targets within scope?

### Discovery

- Is the wordlist appropriate?
- Are the selected extensions relevant?
- Is recursion necessary?
- Is backup discovery useful?

### Request Behavior

- Is the request rate reasonable?
- Is the timeout appropriate?
- Are retries necessary?
- Does the application require authentication?

### Filtering

- Are the response filters based on observed behavior?
- Could the filters hide valid results?
- Does the application use wildcard or soft-404 responses?

### Reporting

- Is output being saved?
- Is the selected format appropriate?
- Are reports stored securely?
- Is session recovery configured when necessary?

## 16. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A running local web application.
- A wordlist.
- A directory for reports.
- A terminal.

### Exercise 1 — Initial Discovery

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js
```

Record:

- Discovered paths.
- Status codes.
- Redirects.
- Response sizes.

### Exercise 2 — Recursive Discovery

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 2
```

Compare the results with Exercise 1.

Questions:

1. Were additional paths discovered?
2. Which directories triggered recursive scans?
3. Why is recursion depth important?

### Exercise 3 — Backup Discovery

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --find-backup
```

Questions:

1. Which matched files generated additional candidates?
2. Which backup candidates were accessible?
3. Why is a generated candidate not automatically a finding?

### Exercise 4 — Controlled Request Rate

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10 \
  --retries 1 \
  --max-rate 10
```

Questions:

1. What does `--max-rate` control?
2. Why should request behavior be controlled?
3. What could happen if the request rate is unnecessarily high?

### Exercise 5 — Export Results

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o final-results.json
```

Inspect the report.

Questions:

1. Was the report generated?
2. Can the findings be processed by another program?
3. What information should be recorded alongside the report?

### Exercise 6 — Design Your Own Workflow

Create a command for a local application that:

- Uses a custom wordlist.
- Tests PHP and HTML extensions.
- Enables recursion with a depth limit of two.
- Limits the request rate.
- Exports JSON results.

Write your command and explain the purpose of each option.

Do not add options simply because they exist. Every option should serve a clear objective.

## 17. Knowledge Check

### Questions

**1. What should be defined before starting an assessment?**

A. Terminal colors.

B. Authorized target scope.

C. Report font.

D. Operating system theme.

**2. Which option enables recursive discovery?**

A. `--find-backup`

B. `-r`

C. `--raw`

D. `--log`

**3. Which option limits recursive depth?**

A. `--max-recursion-depth`

B. `--max-rate`

C. `--timeout`

D. `--threads`

**4. What is the purpose of `--find-backup`?**

A. Generates backup candidates after matched files.

B. Creates a backup of the target server.

C. Saves the wordlist.

D. Restores deleted files.

**5. Which option limits request frequency?**

A. `--max-rate`

B. `--output-file`

C. `--cookie`

D. `--scheme`

**6. Which option imports a complete HTTP request from a file?**

A. `--data-file`

B. `--raw`

C. `--wordlist`

D. `--config`

**7. Which option lists saved sessions?**

A. `--list-sessions`

B. `--show-reports`

C. `--session-list`

D. `--resume-all`

**8. Which format is useful for structured programmatic processing?**

A. JSON

B. Terminal colors

C. Plain terminal output only

D. HTTP status text

**9. Why should filters be configured carefully?**

A. They can hide valid findings.

B. They automatically increase server capacity.

C. They remove the need for authorization.

D. They change the target's application code.

**10. What is the best approach to combining Dirsearch features?**

A. Enable every available option.

B. Use options based on the assessment objective.

C. Always use the highest request rate.

D. Avoid reviewing the results.

### Answer Key

1. **B** — Define the authorized scope first.
2. **B** — `-r` enables recursion.
3. **A** — `--max-recursion-depth` limits recursion depth.
4. **A** — Backup candidates are generated after matched files.
5. **A** — `--max-rate` limits request frequency.
6. **B** — `--raw` imports a complete HTTP request.
7. **A** — `--list-sessions` lists saved sessions.
8. **A** — JSON provides structured data.
9. **A** — Incorrect filters can hide valid findings.
10. **B** — Each option should have a clear purpose.

## 18. Key Takeaways

- Effective Dirsearch usage requires workflow design, not just option memorization.
- Start by defining the authorized target scope.
- Use appropriate wordlists and extensions.
- Apply recursion when nested discovery is necessary.
- Use response filters based on observed application behavior.
- Control request rates and retries.
- Use backup discovery as a secondary discovery mechanism.
- Use raw requests when a complete HTTP request must be reproduced.
- Compare authenticated and unauthenticated results when authorized.
- Save sessions when scans need to be resumed.
- Generate structured reports for later analysis.
- Every option should serve a clear assessment objective.

## 19. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Wordlist Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>