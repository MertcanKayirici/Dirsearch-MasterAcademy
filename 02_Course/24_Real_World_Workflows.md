# 24. Real World Workflows

## Introduction

Understanding individual Dirsearch options is only the first step toward using the tool effectively.

In real-world security assessments, multiple techniques must be combined into a structured workflow. A professional assessment begins with authorization and scope definition, continues with controlled discovery and response analysis, and ends with verification and reporting.

This lesson brings together the concepts covered throughout Dirsearch Master Academy.

We will explore practical workflows for:

- Basic web path discovery
- Technology-specific discovery
- Recursive directory enumeration
- Authenticated discovery
- Response filtering and analysis
- Multiple target assessments
- Session recovery and reporting

> **Important:** All workflows in this lesson are intended for systems you own or have explicit permission to assess. Example domains are placeholders.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Design a structured Dirsearch assessment.
- Combine wordlists, extensions, and request options.
- Perform controlled recursive discovery.
- Configure authenticated scans.
- Analyze and filter HTTP responses.
- Manage multiple authorized targets.
- Save and resume scan sessions.
- Generate useful assessment reports.
- Build a reproducible end-to-end workflow.

---

## 1. The Complete Assessment Lifecycle

A professional web path discovery assessment can be divided into six stages.

```text
       1. Preparation
              |
              v
       2. Configuration
              |
              v
       3. Discovery
              |
              v
       4. Analysis
              |
              v
       5. Verification
              |
              v
       6. Reporting
```

### Stage 1 — Preparation

Before starting:

- Confirm authorization.
- Define the target scope.
- Identify the application technology.
- Select suitable wordlists.
- Establish request limits.
- Determine where reports will be stored.

### Stage 2 — Configuration

Configure:

- Target URL
- Wordlist
- Extensions
- HTTP method
- Request headers
- Authentication
- Timeout and retries
- Request rate
- Output format

### Stage 3 — Discovery

Execute the scan using the selected configuration.

### Stage 4 — Analysis

Review:

- HTTP status codes
- Response sizes
- Redirect destinations
- Response content
- Potential soft 404 responses
- Interesting paths

### Stage 5 — Verification

Determine whether discovered paths represent actual resources and whether they are relevant to the assessment.

### Stage 6 — Reporting

Document:

- Scan configuration
- Discovered paths
- Verified observations
- Limitations
- Recommendations

---

## 2. Workflow 1 — Basic Web Path Discovery

This is the starting point for most Dirsearch assessments.

### Scenario

You have permission to assess:

```text
https://lab.example.com
```

Your objective is to identify common directories and files.

### Step 1 — Verify the Target

Check whether the application is reachable:

```bash
curl -I https://lab.example.com
```

### Step 2 — Run a Basic Scan

```bash
python3 dirsearch.py -u https://lab.example.com
```

This uses the default wordlist and configuration.

### Step 3 — Select Extensions

If the application uses common web technologies:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js
```

### Step 4 — Use a Custom Wordlist

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w wordlist.txt \
  -e php,html,js
```

### Step 5 — Save the Results

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w wordlist.txt \
  -e php,html,js \
  -O json \
  -o basic-scan.json
```

### Expected outcome

You should have:

- A completed discovery scan
- A list of interesting paths
- HTTP response information
- A JSON report for later analysis

**When to use this workflow:** Initial discovery against a single authorized web application.

---

## 3. Workflow 2 — Technology-Specific Discovery

Different applications expose different types of resources.

Selecting extensions based on the application's technology can improve discovery relevance.

### Scenario

An authorized lab application is known to use PHP.

### Step 1 — Select Relevant Extensions

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js
```

### Step 2 — Use a Suitable Wordlist

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w php-wordlist.txt \
  -e php,html,js
```

### Step 3 — Understand Extension Generation

Dirsearch replaces `%EXT%` in wordlist entries with the selected extensions.

Example wordlist:

```text
index.%EXT%
config.%EXT%
login.%EXT%
```

With:

```bash
-e php,html
```

The generated candidates include:

```text
index
index.php
index.html
config
config.php
config.html
login
login.php
login.html
```

For wordlists without `%EXT%`, consider `-f` / `--force-extensions` when extension generation is appropriate.

### Step 4 — Review the Results

Pay attention to:

- Application entry points
- Static resources
- Configuration-related paths
- Login-related resources
- Unexpected file extensions

A discovered filename does not automatically indicate that its contents are exposed.

**When to use this workflow:** Applications whose technology or file types are already known within the authorized scope.

---

## 4. Workflow 3 — Recursive Directory Discovery

Recursive discovery continues searching inside discovered directories.

### Scenario

Your initial scan identifies a directory:

```text
/admin/
```

You want to investigate its contents within the approved scope.

### Step 1 — Enable Recursion

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -r
```

### Step 2 — Set a Maximum Depth

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2
```

### Step 3 — Control Recursive Status Codes

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --recursion-status 200-399
```

### Step 4 — Exclude Unnecessary Directories

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --exclude-subdirs media/,images/,css/
```

### Important considerations

Recursive discovery can increase request volume significantly.

Use it only when it supports the assessment objective. Monitor server behavior and follow the approved request limits.

**When to use this workflow:** Authorized assessments where discovered directories need further enumeration.

---

## 5. Workflow 4 — Authenticated Discovery

Some applications expose different resources depending on whether a user is authenticated.

### Scenario

You have been provided with a dedicated test account for an authorized assessment.

### Step 1 — Identify the Authentication Method

Determine whether the application uses:

- HTTP Basic authentication
- Digest authentication
- Bearer tokens
- JWT authentication
- NTLM authentication
- Application session cookies

### Step 2 — Configure Authentication

Example using Basic authentication:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --auth testuser:testpassword \
  --auth-type basic
```

### Step 3 — Use a Session Cookie

If the authorized test environment provides a session cookie:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --cookie "SESSIONID=example-value"
```

### Step 4 — Compare Results

Perform separate authorized scans:

| Scan | Authentication |
|---|---|
| Scan A | Anonymous |
| Scan B | Authenticated test account |

Compare:

- Discovered paths
- HTTP status codes
- Redirect behavior
- Response sizes
- Accessible application areas

### Security considerations

- Use dedicated test credentials.
- Do not publish credentials in reports.
- Avoid storing session tokens in public repositories.
- Do not test accounts outside the authorized scope.

**When to use this workflow:** Applications where authenticated and anonymous users have different access levels.

---

## 6. Workflow 5 — Response Filtering and False Positive Analysis

A discovery scan can produce noisy results.

A professional workflow must distinguish meaningful responses from generic application behavior.

### Scenario

The target returns HTTP 200 for many nonexistent paths.

This may indicate soft 404 behavior.

### Step 1 — Observe the Baseline

Request a path that should not exist in your authorized test environment:

```bash
curl -i https://lab.example.com/this-path-should-not-exist
```

Record:

- Status code
- Response size
- Response content
- Redirect behavior

### Step 2 — Run Dirsearch

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js
```

### Step 3 — Review Response Sizes

If the application returns similar responses for nonexistent paths, response-size filtering may help:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  --exclude-sizes 243KB
```

The size above is illustrative. Use a value established from your own baseline observations.

### Step 4 — Exclude Known Response Text

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --exclude-text "Page not found"
```

### Step 5 — Force Additional Calibration if Needed

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --auto-calibration
```

Dirsearch normally performs automatic wildcard and soft-404 calibration. This option forces additional calibration samples from the beginning.

### Step 6 — Verify Interesting Results

Do not classify a path as a confirmed resource based on one status code.

Compare the response against the baseline and inspect the actual behavior.

**When to use this workflow:** Applications with custom error pages, wildcard routing, or repetitive response bodies.

---

## 7. Workflow 6 — Controlled Multi-Target Assessment

Dirsearch supports scanning multiple URLs through a URL list.

This is useful when an assessment includes several authorized applications.

### Scenario

You have permission to assess these lab applications:

```text
https://lab.example.com
https://staging.example.com
https://dev.example.com
```

### Step 1 — Create a URL List

Create:

```text
targets.txt
```

Contents:

```text
https://lab.example.com
https://staging.example.com
https://dev.example.com
```

### Step 2 — Execute the Scan

```bash
python3 dirsearch.py \
  -l targets.txt \
  -e php,html,js
```

### Step 3 — Save the Results

```bash
python3 dirsearch.py \
  -l targets.txt \
  -e php,html,js \
  -O json \
  -o multi-target-report.json
```

### Step 4 — Review Each Target Separately

Record:

- Target URL
- Scan completion status
- Discovered paths
- Response behavior
- Errors
- Relevant findings

### Important considerations

A URL list does not automatically establish authorization for every listed target.

Verify that every entry is explicitly within the assessment scope before executing the scan.

**When to use this workflow:** Authorized assessments covering multiple applications or environments.

---

## 8. Workflow 7 — Session Recovery and Long-Running Scans

Large wordlists and recursive discovery can take time.

Dirsearch supports saving and resuming scan sessions.

### Step 1 — Start a Scan

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w large-wordlist.txt \
  -e php,html,js
```

### Step 2 — Pause the Scan

Press:

```text
CTRL+C
```

Dirsearch provides an interruption prompt. Select the option to save progress when appropriate.

### Step 3 — List Available Sessions

```bash
python3 dirsearch.py --list-sessions
```

### Step 4 — Resume the Session

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -s /path/to/session
```

Review the session information before continuing because loading a session restores saved scan options and can override options supplied for the resumed execution.

### Best practices

- Keep session directories organized.
- Record the original scan configuration.
- Avoid deleting session data before verification.
- Check whether the report already contains previous results.
- Protect session data if it contains sensitive assessment information.

**When to use this workflow:** Long-running authorized scans that may need to be paused or resumed.

---

## 9. Workflow 8 — Structured Reporting

A scan is not complete when the terminal displays results.

Findings must be documented and communicated.

### Step 1 — Select an Output Format

Dirsearch supports:

| Format | Typical use |
|---|---|
| `simple` | Compact result output |
| `plain` | Plain-text reports |
| `json` | Programmatic processing |
| `xml` | Structured report exchange |
| `md` | Markdown documentation |
| `csv` | Spreadsheet analysis |
| `html` | Browser-readable reports |
| `sqlite` | Database storage |
| `mysql` | MySQL database output |
| `postgresql` | PostgreSQL database output |

### Step 2 — Generate a Report

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -O html \
  -o assessment.html
```

### Step 3 — Save Additional Evidence When Authorized

Dirsearch provides response-capture options:

```text
--save-response
--save-response-jsonl
```

These options can be useful when response bodies or structured response records are needed for further analysis.

Use them only when permitted. Response bodies may contain sensitive information.

### Step 4 — Prepare a Summary

A useful assessment report should include:

- Assessment objective
- Authorization and scope
- Target information
- Tool version
- Wordlist and extensions
- Request configuration
- Discovered paths
- Verified observations
- Limitations
- Recommendations

### Example report structure

```text
Assessment/
├── README.md
├── reports/
│   ├── assessment.html
│   └── assessment.json
├── configuration/
│   └── scan-settings.txt
└── notes/
    └── findings.md
```

---

## 10. Putting Everything Together

The following example combines several concepts into one controlled workflow.

### Scenario

You are conducting an authorized assessment of a staging application.

Your objectives:

1. Discover common paths.
2. Search for relevant PHP and HTML resources.
3. Use a custom wordlist.
4. Apply conservative request settings.
5. Enable limited recursion.
6. Save a JSON report.

### Complete command

```bash
python3 dirsearch.py \
  -u https://staging.lab.example.com \
  -w wordlist.txt \
  -e php,html,js \
  -r \
  --max-recursion-depth 2 \
  --max-rate 5 \
  --timeout 10 \
  --retries 1 \
  -O json \
  -o staging-assessment.json
```

### Command breakdown

| Option | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Selects the custom wordlist |
| `-e` | Specifies extensions |
| `-r` | Enables recursive discovery |
| `--max-recursion-depth` | Limits recursion depth |
| `--max-rate` | Limits requests per second |
| `--timeout` | Sets the connection timeout |
| `--retries` | Sets the retry count |
| `-O` | Selects the output format |
| `-o` | Specifies the output file |

The values are examples only. Actual settings must follow the assessment authorization and the target owner's operational limits.

### Expected deliverables

```text
staging-assessment.json
```

Along with:

- A record of the scan configuration
- A list of discovered paths
- An analysis of interesting responses
- A summary of verified observations

---

## 11. Practical Capstone Project

<badge color="success">Final Course Exercise</badge>

### Project: Complete an Authorized Dirsearch Assessment

Your task is to conduct a complete web path discovery assessment against a local application or an explicitly authorized training environment.

### Phase 1 — Preparation

- Identify the target.
- Confirm authorization.
- Define the testing scope.
- Identify the application technology.
- Select an appropriate wordlist.

### Phase 2 — Initial Discovery

- Run a basic scan.
- Identify interesting paths.
- Review status codes.
- Record response behavior.

### Phase 3 — Focused Discovery

- Select relevant extensions.
- Use a custom wordlist.
- Apply appropriate request settings.
- Enable limited recursion if necessary.

### Phase 4 — Analysis

- Identify possible soft 404 responses.
- Review redirects.
- Examine response sizes.
- Separate verified findings from unconfirmed observations.

### Phase 5 — Reporting

- Export results in JSON or HTML.
- Document scan configuration.
- Summarize relevant findings.
- Include assessment limitations.
- Remove sensitive information.

### Required project deliverables

```text
Dirsearch-Capstone/
├── README.md
├── configuration/
│   └── scan-settings.md
├── reports/
│   ├── results.json
│   └── results.html
└── findings/
    └── assessment-summary.md
```

### Assessment criteria

| Criterion | Expected result |
|---|---|
| Authorization | Clearly defined |
| Scope | Documented |
| Wordlist | Appropriate for the target |
| Extensions | Relevant |
| Request settings | Controlled |
| Discovery | Completed |
| Analysis | Findings reviewed |
| Verification | Unsupported assumptions excluded |
| Reporting | Clear and reproducible |
| Data handling | Sensitive information protected |

---

## 12. Knowledge Check

### Question 1

What should happen before the first scan in a professional assessment?

A. Enable deep recursion.

B. Confirm authorization and define scope.

C. Increase the thread count.

D. Export an HTML report.

### Question 2

Which option enables recursive discovery?

A. `-r`

B. `-O`

C. `-H`

D. `-q`

### Question 3

Which option limits recursion depth?

A. `--max-rate`

B. `--timeout`

C. `--max-recursion-depth`

D. `--exclude-sizes`

### Question 4

What is the purpose of `--auto-calibration`?

A. Automatically increases request rate.

B. Forces additional wildcard and soft-404 calibration samples.

C. Disables all response filters.

D. Saves a scan session.

### Question 5

Which option specifies a custom wordlist?

A. `-e`

B. `-w`

C. `-t`

D. `-o`

### Question 6

Which option selects the report format?

A. `-O`

B. `-u`

C. `-r`

D. `-m`

### Question 7

What is the purpose of a saved session?

A. To change the target's configuration.

B. To store and resume scan progress.

C. To bypass authentication.

D. To disable response analysis.

### Question 8

Why should scan findings be verified?

A. Because every HTTP response confirms a real resource.

B. Because status codes alone may be misleading.

C. Because JSON reports cannot contain useful results.

D. Because wordlists always contain false paths.

---

## 13. Answer Key

<details>
<summary>Show Answers and Explanations</summary>

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Authorization and scope must be established before testing. |
| 2 | A | `-r` enables recursive discovery. |
| 3 | C | `--max-recursion-depth` limits recursive depth. |
| 4 | B | It forces additional calibration samples for noisy targets. |
| 5 | B | `-w` specifies a custom wordlist. |
| 6 | A | `-O` selects the output format. |
| 7 | B | Sessions allow scan progress to be saved and resumed. |
| 8 | B | Status codes can be misleading because of redirects, soft 404s, and custom application behavior. |

</details>

---

## 14. Key Takeaways

- A professional assessment follows a structured lifecycle.
- Authorization and scope definition come first.
- Wordlists and extensions should match the assessment objective.
- Recursive discovery must be controlled.
- Authenticated scans require dedicated and authorized test accounts.
- Response filtering helps reduce noise but must be configured carefully.
- Multiple targets should be explicitly checked against the approved scope.
- Sessions support long-running assessments.
- Reports should be reproducible and protect sensitive information.
- Discovery results must be analyzed and verified before being reported.

---

## 15. Course Completion

Congratulations! You have completed the **Dirsearch Master Academy — Core Course**.

Throughout this course, you studied the fundamentals of web discovery, HTTP communication, Dirsearch installation, command structure, wordlists, extensions, response analysis, recursion, authentication, proxies, filtering, performance, reporting, configuration, troubleshooting, and responsible usage.

### Skills Covered

| Area | Topics |
|---|---|
| Foundations | Web architecture, HTTP, URLs |
| Tool Fundamentals | Installation, architecture, command structure |
| Discovery | Targets, wordlists, extensions |
| HTTP Analysis | Methods, status codes, response behavior |
| Advanced Usage | Recursion, authentication, headers, proxies |
| Optimization | Filtering, concurrency, rate limits |
| Operations | Reports, configuration, sessions |
| Professional Practice | Troubleshooting, safety, workflows |

### Recommended Next Steps

1. Complete the capstone project.
2. Practice with authorized web security labs.
3. Review the cheat sheet regularly.
4. Build your own documented scan configurations.
5. Study the official Dirsearch documentation.
6. Explore advanced web security testing methodologies.

**Remember:** Mastery comes from understanding the requests, interpreting the responses, and knowing the limitations of the tool — not simply memorizing commands.

---

## 16. References

- [Dirsearch — Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>