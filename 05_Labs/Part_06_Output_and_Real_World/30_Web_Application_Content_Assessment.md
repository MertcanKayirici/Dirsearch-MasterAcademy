# Lab 30 — Web Application Content Assessment

## 1. Lab Overview

Web application content assessment is the process of identifying publicly accessible resources, directories, files, and application endpoints.

During an assessment, a tester uses controlled discovery techniques to understand how a web application is structured and which resources are exposed.

Dirsearch supports this process through:

- Directory and file discovery.
- Wordlist-based enumeration.
- Extension handling.
- HTTP method selection.
- Custom headers and cookies.
- Recursive scanning.
- Response filtering.
- Backup file discovery.
- Output generation and reporting.

In this lab, you will combine these capabilities into a structured assessment workflow.

Instead of focusing on one individual command, you will perform a complete assessment against a local training application.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 05 — Basic Wordlist Usage
- Lab 07 — Extension Discovery
- Lab 11 — HTTP Method Selection
- Lab 12 — Custom Headers
- Lab 13 — Cookie-Based Authentication
- Lab 16 — Recursive Scanning
- Lab 19 — Status Code Filtering
- Lab 21 — Soft 404 and Wildcard Responses
- Lab 26 — Save and Interpret Reports
- Lab 27 — JSON and CSV Results
- Lab 29 — Backup File Discovery

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Prepare an authorized web application assessment.
2. Identify the target's base URL and application structure.
3. Select appropriate wordlists.
4. Configure extension discovery.
5. Inspect HTTP response behavior.
6. Perform directory and file enumeration.
7. Configure authenticated discovery when required.
8. Use recursive scanning responsibly.
9. Apply status and response filters.
10. Identify backup file candidates.
11. Validate discovered resources manually.
12. Export structured assessment results.
13. Prioritize findings based on their relevance.
14. Produce a concise assessment report.

---

## 3. What Is a Web Application Content Assessment?

A web application content assessment identifies resources that may be accessible through HTTP but are not necessarily linked from the application's visible interface.

For example, a website may contain:

```text
/
├── admin/
├── api/
├── assets/
├── backup/
├── config/
├── dashboard/
├── docs/
├── files/
├── images/
├── internal/
├── login/
├── reports/
└── uploads/
```

Some of these paths may be publicly accessible.

Others may require authentication, return an error, or not exist.

The purpose of content discovery is to identify and verify these resources.

### Content Assessment vs. Vulnerability Assessment

These activities are related but different.

| Activity | Purpose |
|---|---|
| Content discovery | Identifies directories and files. |
| Authentication assessment | Examines access behavior for authorized accounts. |
| Configuration assessment | Identifies potentially exposed configuration resources. |
| Response analysis | Examines HTTP status codes, headers, and response bodies. |
| Vulnerability assessment | Evaluates whether a weakness can affect security. |

A discovered directory is not automatically a vulnerability.

You must investigate its behavior and determine whether it exposes something that should be restricted.

---

## 4. Assessment Methodology

A structured assessment helps prevent unnecessary requests and makes findings easier to reproduce.

Use the following workflow:

```text
Authorization and Scope
        |
        v
Target Validation
        |
        v
Manual HTTP Inspection
        |
        v
Wordlist Selection
        |
        v
Initial Content Discovery
        |
        v
Extension Discovery
        |
        v
Recursive Enumeration
        |
        v
Authentication Testing
        |
        v
Filtering and Response Analysis
        |
        v
Backup File Discovery
        |
        v
Manual Verification
        |
        v
Report Generation
        |
        v
Final Assessment
```

### Why Follow This Order?

Starting with a large recursive scan can produce unnecessary traffic and difficult-to-interpret results.

A better approach is to:

1. Understand the target.
2. Establish normal response behavior.
3. Perform a small initial scan.
4. Expand discovery based on actual results.
5. Verify findings.
6. Document the evidence.

---

## 5. Authorization and Scope

Before performing any assessment, establish what you are allowed to test.

For this lab, the authorized target is:

```text
http://127.0.0.1:8000/
```

The target is a local training application.

### Assessment Scope

| Item | Value |
|---|---|
| Target | `127.0.0.1` |
| Protocol | HTTP |
| Port | `8000` |
| Base URL | `http://127.0.0.1:8000/` |
| Assessment Type | Content discovery |
| Environment | Local training environment |
| Authorization | Explicitly authorized |

### Rules

- Do not change the target to a public website.
- Do not scan systems outside the defined scope.
- Do not attempt to bypass authentication.
- Use only training credentials.
- Keep request rates appropriate for the local application.
- Do not access or collect real user data.

---

## 6. Prepare the Training Environment

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/content-assessment
cd ~/dirsearch-labs/content-assessment
```

Create the following directories:

```bash
mkdir wordlists
mkdir webroot
mkdir reports
mkdir evidence
```

Workspace structure:

```text
content-assessment/
├── wordlists/
├── webroot/
├── reports/
└── evidence/
```

### Create Training Directories

Navigate to the webroot:

```bash
cd webroot
```

Create application directories:

```bash
mkdir -p admin
mkdir -p api/v1
mkdir -p assets
mkdir -p docs
mkdir -p files
mkdir -p internal
mkdir -p uploads
```

Create files:

```bash
touch index.html
touch login.php
touch admin/dashboard.php
touch api/v1/status.json
touch docs/README.txt
touch files/manual.pdf
touch internal/notes.txt
touch uploads/example.txt
touch config.php.bak
```

Create a robots file:

```bash
nano robots.txt
```

Add:

```text
User-agent: *
Disallow: /admin/
Disallow: /internal/
Disallow: /backup/
```

Create a simple index page:

```bash
nano index.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Training Application</title>
</head>
<body>
    <h1>Local Training Application</h1>
    <p>Content discovery assessment environment.</p>
    <a href="/login.php">Login</a>
    <a href="/docs/">Documentation</a>
</body>
</html>
```

Create a simple PHP file:

```bash
nano login.php
```

Add:

```php
<?php

echo "Training login page";

?>
```

Create the remaining sample content:

```bash
echo "Administrative dashboard" > admin/dashboard.php
echo '{"status":"ok"}' > api/v1/status.json
echo "Training documentation" > docs/README.txt
echo "Example file" > files/manual.pdf
echo "Internal training notes" > internal/notes.txt
echo "Example upload" > uploads/example.txt
echo "<?php echo 'training'; ?>" > config.php.bak
```

The files are intentionally simple and contain no real credentials or sensitive information.

### Note About the Sample PDF

The `manual.pdf` file above is only a filename placeholder, not a valid PDF document.

It is included to demonstrate content discovery and extension handling. Do not use it for PDF parsing exercises.

---

## 7. Start the Local Web Application

From the `content-assessment` directory, start a local PHP server:

```bash
php -S 127.0.0.1:8000 -t webroot
```

Keep this terminal open.

In another terminal, verify the target:

```bash
curl -i http://127.0.0.1:8000/
```

Check the robots file:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

Check a known directory:

```bash
curl -i http://127.0.0.1:8000/docs/
```

Check a known file:

```bash
curl -i http://127.0.0.1:8000/api/v1/status.json
```

### What Are You Looking For?

Record:

- Whether the server is reachable.
- The HTTP status codes.
- The response headers.
- The response body.
- Whether the target redirects.
- Whether directories return directory listings or application responses.

These observations will help you interpret the scan results.

---

## 8. Prepare Wordlists

A wordlist determines which paths Dirsearch attempts to discover.

A good assessment uses wordlists that are relevant to the target rather than selecting the largest available dictionary automatically.

### Create a General Wordlist

Navigate to:

```bash
cd ~/dirsearch-labs/content-assessment/wordlists
```

Create:

```bash
nano general.txt
```

Add:

```text
admin
administrator
api
assets
backup
config
dashboard
docs
files
images
index
internal
login
logs
private
profile
reports
robots.txt
settings
static
status
uploads
users
```

### Create a Focused Wordlist

Create:

```bash
nano focused.txt
```

Add:

```text
admin
api
config
dashboard
docs
internal
login
robots.txt
uploads
```

### Compare the Wordlists

| Wordlist | Purpose |
|---|---|
| `general.txt` | Broader content discovery |
| `focused.txt` | Smaller, targeted assessment |

### Important Considerations

Wordlist quality matters more than wordlist size alone.

Consider:

- Application technology.
- Known naming conventions.
- Publicly visible application features.
- Relevant file extensions.
- Expected directory structure.
- Assessment scope.

---

## 9. Establish a Manual Baseline

Before running Dirsearch, inspect several paths manually.

Check the root:

```bash
curl -i http://127.0.0.1:8000/
```

Check a known path:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Check a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/does-not-exist/
```

Check a nonexistent file:

```bash
curl -i http://127.0.0.1:8000/does-not-exist.php
```

Record the results.

| Request | Expected Observation |
|---|---|
| `/` | Existing index page |
| `/admin/` | Existing directory |
| `/does-not-exist/` | Missing resource or server-dependent response |
| `/does-not-exist.php` | Missing file or server-dependent response |

### Why Is This Important?

A baseline helps you distinguish real findings from application behavior.

For example, some applications return HTTP `200` for nonexistent paths.

Without checking a known nonexistent URL, you may incorrectly report many false positives.

---

## 10. Initial Content Discovery

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Run a focused scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  --delay 0.1 \
  -O simple \
  -o ~/dirsearch-labs/content-assessment/reports/initial-scan.txt
```

### What Should You Observe?

Dirsearch should attempt the entries in your focused wordlist.

Possible discoveries include:

```text
/admin/
/api/
/config.php.bak
/docs/
/internal/
/login.php
/robots.txt
/uploads/
```

The exact results depend on the server configuration and the response behavior.

### Record the Results

Create an assessment note:

```text
Initial Assessment
------------------
Target: http://127.0.0.1:8000/
Wordlist: focused.txt
Scan Type: Basic content discovery

Discovered Paths:
- Record confirmed results here

Potential Findings:
- Record interesting resources here

Notes:
- Record response behavior here
```

Do not classify every discovered path as a vulnerability.

---

## 11. Perform Extension Discovery

Directories are not the only useful discovery targets.

Applications may expose files with different extensions.

Examples:

```text
login.php
config.php
status.json
README.txt
backup.zip
```

Run an extension-focused scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  -e php,html,txt,json \
  --delay 0.1 \
  -O simple \
  -o ~/dirsearch-labs/content-assessment/reports/extension-scan.txt
```

### Understanding the Command

| Option | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Selects the wordlist |
| `-e` | Specifies extensions |
| `--delay` | Adds a delay between requests |
| `-O` | Selects the report format |
| `-o` | Defines the output file |

### Analyze the Results

Look for:

- Files discovered through extension handling.
- Different response codes.
- Files with unexpected extensions.
- Results that were not visible in the initial scan.

### Exercise

Compare:

```text
initial-scan.txt
extension-scan.txt
```

Answer:

1. Which scan discovered more files?
2. Did extension handling identify additional resources?
3. Were all discovered files relevant?
4. Did any result require manual verification?

---

## 12. Inspect HTTP Request Behavior

Dirsearch allows you to configure HTTP request options.

These settings can affect how the application responds.

### HTTP Method

The default method is generally `GET`.

You can explicitly select it:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  -m GET
```

You can also test `HEAD`:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  -m HEAD
```

### Important

Different HTTP methods can produce different responses.

A `HEAD` request returns headers without the response body.

Some applications handle `HEAD` differently from `GET`.

Do not assume that a resource is inaccessible merely because one HTTP method does not return the expected result.

### Custom Header

You can add a request header:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  -H "X-Assessment: Dirsearch-Lab"
```

This demonstrates how to include a custom header in requests.

### Exercise

Perform the following tests:

- [ ] Run a scan using `GET`.
- [ ] Run a scan using `HEAD`.
- [ ] Compare the results.
- [ ] Add a custom header.
- [ ] Explain why HTTP method selection can affect discovery.

---

## 13. Authentication-Aware Content Discovery

Some application resources are available only after authentication.

A normal unauthenticated scan may not reveal the same content as an authenticated scan.

For this lab, you can simulate an authentication-aware workflow using a local training application and a test account if your environment provides one.

### Cookie-Based Authentication

Dirsearch supports cookie configuration:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  --cookie "session=TRAINING_SESSION"
```

The cookie value above is a placeholder.

Replace it only with a valid session cookie generated by your own local training application.

### Why Is This Useful?

Consider the following resources:

```text
/public/
/dashboard/
/profile/
/admin/
```

Some may be accessible without authentication.

Others may require a valid session.

An authenticated assessment helps determine which resources are available to an authorized user.

### Important

- Use only accounts you own or are explicitly authorized to test.
- Never place real session cookies in public reports.
- Do not share session identifiers.
- Avoid testing administrative privileges unless explicitly included in scope.

### Exercise

If your local training application supports authentication:

1. Run an unauthenticated scan.
2. Log in with the training account.
3. Obtain the session cookie.
4. Run an authenticated scan.
5. Compare the results.
6. Document the differences.

If your local server does not implement authentication, record this exercise as not applicable.

---

## 14. Recursive Content Discovery

Recursive scanning allows Dirsearch to discover content inside directories that have already been identified.

For example:

```text
/docs/
/docs/api/
/docs/api/v1/
```

A non-recursive scan may identify `/docs/` without automatically enumerating its contents.

Enable recursion:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/focused.txt \
  -r \
  --max-recursion-depth 2 \
  --delay 0.1
```

### Understanding the Options

| Option | Purpose |
|---|---|
| `-r` | Enables recursive scanning |
| `--max-recursion-depth` | Limits recursion depth |
| `--recursion-status` | Controls which status codes trigger recursion |
| `--deep-recursive` | Enables deeper recursive behavior |
| `--force-recursive` | Forces recursive behavior under additional conditions |

### Why Limit Recursion?

Recursive discovery can significantly increase the number of requests.

A depth limit helps control the scope of the assessment.

For this training environment, start with a small depth.

### Exercise

Run:

1. A non-recursive scan.
2. A recursive scan with depth 1.
3. A recursive scan with depth 2.

Compare the results.

Record:

- Newly discovered paths.
- Number of additional requests.
- Whether recursion revealed useful content.
- Whether deeper recursion produced unnecessary results.

---

## 15. Analyze HTTP Status Codes

HTTP status codes provide useful information about how the application handles requests.

Common examples:

| Status | Meaning | Assessment Interpretation |
|---|---|---|
| `200` | OK | Resource returned successfully |
| `301` | Moved Permanently | Redirect response |
| `302` | Found | Temporary redirect |
| `401` | Unauthorized | Authentication may be required |
| `403` | Forbidden | Access is denied |
| `404` | Not Found | Resource was not found |
| `405` | Method Not Allowed | HTTP method is not accepted |
| `429` | Too Many Requests | Request rate may be restricted |
| `500` | Internal Server Error | Application or server error |

### Include Selected Status Codes

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  -i 200,301,302,401,403
```

### Exclude Selected Status Codes

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  -x 404
```

### Important

Filtering changes what is displayed or retained in the scan output.

It does not prove that excluded resources do not exist.

For example, a `403 Forbidden` response may indicate that a resource exists but access is restricted.

Do not automatically discard such responses.

---

## 16. Identify Soft 404 and Wildcard Responses

A soft 404 occurs when an application returns a response that looks successful even though the requested resource does not exist.

For example:

```text
GET /random-path/
HTTP/1.1 200 OK
```

The response body may contain:

```text
The requested page could not be found.
```

This can make ordinary status-code filtering unreliable.

### Test a Random Path

```bash
curl -i http://127.0.0.1:8000/random-path-12345/
```

Compare it with a known directory:

```bash
curl -i http://127.0.0.1:8000/docs/
```

Compare:

- Status code.
- Response size.
- Response body.
- Headers.
- Redirect behavior.

### Auto Calibration

Dirsearch provides:

```text
--auto-calibration
```

This can help identify responses associated with nonexistent paths and reduce false positives.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  --auto-calibration
```

### Manual Response Filtering

You can also use options such as:

```text
--exclude-sizes
--min-response-size
--max-response-size
--exclude-text
--exclude-regex
--exclude-redirect
```

Choose filters based on observed response behavior.

Do not copy arbitrary filter values from another target.

---

## 17. Perform Backup File Discovery

Backup files can reveal information about application implementation and configuration.

Enable dynamic backup discovery:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  --find-backup
```

### What Should You Observe?

Look for backup candidates associated with matched files.

Examples include:

```text
config.php.bak
config.php.old
config.php~
```

The actual results depend on which files Dirsearch matches and which candidates are generated.

### Verify a Candidate

If a candidate appears in the results:

```bash
curl -i http://127.0.0.1:8000/config.php.bak
```

Inspect the response body.

Determine whether the file is:

- A genuine backup.
- A normal application response.
- A soft 404.
- An inaccessible resource.
- A file containing sensitive information.

### Important

Do not assume that every backup candidate represents an exposed vulnerability.

Verify the contents and impact.

---

## 18. Configure Scan Performance

Assessment quality is not determined by request volume.

A controlled scan is easier to reproduce and less likely to disrupt the application.

### Delay

Use:

```text
--delay
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  --delay 0.2
```

### Maximum Rate

Use:

```text
--max-rate
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  --max-rate 5
```

### Timeout

Use:

```text
--timeout
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  --timeout 10
```

### Threads and Runtime Modes

Current Dirsearch versions use asynchronous request handling by default on supported Python versions.

The `-t` / `--threads` option is associated with the legacy synchronous execution stack and should not automatically be interpreted as the async scheduler's concurrency limit.

You can explicitly select the synchronous mode with:

```text
--sync
```

For this assessment, keep the scan configuration simple and use conservative request settings.

### Exercise

Run two scans against the local application:

- [ ] One with a small delay.
- [ ] One with a lower maximum request rate.

Compare execution time and server behavior.

Record why controlled request rates matter.

---

## 19. Generate Assessment Reports

A complete assessment should preserve its findings.

Dirsearch supports multiple output formats.

Common formats include:

- `simple`
- `plain`
- `json`
- `xml`
- `md`
- `csv`
- `html`
- `sqlite`

### Generate a JSON Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  -O json \
  -o ~/dirsearch-labs/content-assessment/reports/assessment.json
```

### Generate a CSV Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  -O csv \
  -o ~/dirsearch-labs/content-assessment/reports/assessment.csv
```

### Generate a Markdown Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/content-assessment/wordlists/general.txt \
  -O md \
  -o ~/dirsearch-labs/content-assessment/reports/assessment.md
```

### Why Use Different Formats?

| Format | Useful For |
|---|---|
| Simple | Quick terminal-style review |
| JSON | Automated processing |
| CSV | Spreadsheet analysis |
| Markdown | Human-readable documentation |
| HTML | Browser-based review |
| SQLite | Structured local storage |

### Important

Report structure can vary between versions and formats.

Inspect the generated report before writing scripts that assume particular field names.

---

## 20. Manually Validate Important Findings

A scan result should be treated as a candidate that requires investigation.

Select interesting paths from your results.

For each path, perform a manual HTTP request.

Example:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Inspect:

1. HTTP status.
2. Response headers.
3. Response body.
4. Redirect behavior.
5. Authentication requirements.
6. Whether the response matches the expected resource.

### Validation Table

| Discovered Path | Status | Manual Verification | Conclusion |
|---|---|---|---|
| `/docs/` | Record result | Inspect response | Record conclusion |
| `/admin/` | Record result | Inspect response | Record conclusion |
| `/robots.txt` | Record result | Inspect response | Record conclusion |
| `/config.php.bak` | Record result | Inspect response | Record conclusion |

### Prioritize Relevant Findings

Not every discovered path has the same importance.

Consider:

| Finding | Why It May Matter |
|---|---|
| Public documentation | May reveal internal implementation details |
| Administrative endpoint | May expose restricted functionality |
| Backup file | May contain old application data |
| Configuration file | May expose operational settings |
| Internal directory | May reveal resources not intended for public access |
| API endpoint | May expose application functionality or data |

The impact depends on what is actually accessible and the application's intended security model.

---

## 21. Evidence Collection

Good assessment evidence makes findings reproducible.

For each important discovery, record:

- Target URL.
- Discovered path.
- HTTP method.
- HTTP status code.
- Response headers.
- Response size.
- Timestamp.
- Manual verification result.
- Relevant response evidence.

### Example Evidence Record

```text
Finding ID: DIR-001

Target:
http://127.0.0.1:8000/

Path:
/config.php.bak

Method:
GET

Status:
200

Verification:
Manually requested with curl.

Observation:
The response returned the contents of the training backup file.

Impact:
Training-only example. Real impact depends on the content exposed.

Recommendation:
Store backup files outside the public webroot.
```

### Save Response Evidence

Dirsearch supports response-saving options:

```text
--save-response
--save-response-jsonl
```

These can be useful when you need to preserve response evidence for later analysis.

Before saving responses, consider:

- Storage requirements.
- Sensitive information.
- File permissions.
- Evidence handling rules.
- Whether the response is necessary for the report.

Do not save unnecessary sensitive response data.

---

## 22. Build the Final Assessment Report

A professional assessment report should explain what was tested, what was discovered, and how the results were verified.

Use the following structure.

### 22.1 Executive Summary

Briefly describe:

- Assessment purpose.
- Target.
- Scope.
- General outcome.
- Important findings.

### 22.2 Scope and Authorization

Document:

- Authorized target.
- Assessment boundaries.
- Testing period.
- Excluded resources.
- Authorization status.

### 22.3 Methodology

Describe:

- Wordlist selection.
- Extension discovery.
- HTTP request configuration.
- Recursive scanning.
- Authentication testing, if applicable.
- Response filtering.
- Backup discovery.
- Manual verification.

### 22.4 Findings

For each finding, include:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short finding name |
| Target | Affected application |
| Path | Discovered resource |
| Evidence | Verified HTTP response |
| Impact | Security relevance |
| Recommendation | Suggested remediation |

### 22.5 Limitations

Record anything that affected the assessment:

- Unavailable authentication.
- Incomplete wordlists.
- Request restrictions.
- Server errors.
- Unavailable application functionality.
- Time constraints.

### 22.6 Conclusion

Summarize:

- Confirmed discoveries.
- Unverified candidates.
- Important limitations.
- Recommended next steps.

---

## 23. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Scanning before verifying the target | Requests may go to the wrong system | Confirm the target first |
| Using an enormous wordlist immediately | Creates unnecessary traffic and noise | Begin with a focused wordlist |
| Ignoring the baseline | Makes false positives harder to identify | Test known existing and nonexistent paths |
| Assuming `200` means a valid file | Soft 404 behavior can mislead | Inspect response content |
| Ignoring `403` | May hide useful access-control information | Record and verify restricted responses |
| Enabling recursion without limits | Can create excessive requests | Set a reasonable depth |
| Using authentication cookies from another account | Can create security and authorization problems | Use only approved training credentials |
| Ignoring backup discovery | May miss exposed backup candidates | Use `--find-backup` where appropriate |
| Treating every result as a vulnerability | Discovery does not prove impact | Validate manually |
| Saving reports without reviewing them | Important findings may be missed | Inspect the generated output |
| Sharing raw response evidence | May disclose sensitive information | Sanitize evidence |
| Reporting unverified paths | Reduces report reliability | Distinguish confirmed and unconfirmed results |

---

## 24. Practical Exercises

### Exercise 1 — Scope and Preparation

- [ ] Confirm the local target.
- [ ] Create the assessment workspace.
- [ ] Build the training webroot.
- [ ] Start the local server.
- [ ] Verify connectivity.
- [ ] Record the assessment scope.

### Exercise 2 — Baseline Inspection

- [ ] Request the root URL.
- [ ] Request a known directory.
- [ ] Request a known file.
- [ ] Request a nonexistent path.
- [ ] Record status codes and response sizes.
- [ ] Identify possible soft-404 behavior.

### Exercise 3 — Initial Discovery

- [ ] Create a focused wordlist.
- [ ] Run a basic Dirsearch scan.
- [ ] Save the results.
- [ ] Identify discovered directories.
- [ ] Identify discovered files.
- [ ] Compare results with the baseline.

### Exercise 4 — Extension Discovery

- [ ] Select relevant extensions.
- [ ] Run an extension scan.
- [ ] Compare it with the initial scan.
- [ ] Identify additional files.
- [ ] Explain whether the new results are useful.

### Exercise 5 — HTTP and Authentication

- [ ] Run a `GET` scan.
- [ ] Run a `HEAD` scan.
- [ ] Add a custom header.
- [ ] Perform an authenticated scan if supported.
- [ ] Compare the results.

### Exercise 6 — Recursive Discovery

- [ ] Run a non-recursive scan.
- [ ] Run a recursive scan.
- [ ] Limit recursion depth.
- [ ] Compare discovered paths.
- [ ] Record additional requests and findings.

### Exercise 7 — Response Analysis

- [ ] Inspect HTTP status codes.
- [ ] Test a nonexistent path.
- [ ] Identify possible soft-404 responses.
- [ ] Apply appropriate filters.
- [ ] Verify important candidates manually.

### Exercise 8 — Backup Discovery

- [ ] Enable `--find-backup`.
- [ ] Identify generated backup candidates.
- [ ] Request a candidate manually.
- [ ] Inspect the response body.
- [ ] Determine whether it is a genuine backup.

### Exercise 9 — Report Generation

- [ ] Generate a JSON report.
- [ ] Generate a CSV report.
- [ ] Generate a Markdown report.
- [ ] Inspect each report.
- [ ] Record confirmed findings.
- [ ] Document limitations.

### Exercise 10 — Final Assessment

- [ ] Write an executive summary.
- [ ] Document scope and methodology.
- [ ] List confirmed findings.
- [ ] Include sanitized evidence.
- [ ] Provide remediation recommendations.
- [ ] Write a final conclusion.

---

## 25. Knowledge Check

**Q1.** What is a web application content assessment?

**Q2.** What is the difference between content discovery and vulnerability assessment?

**Q3.** Why should you define the assessment scope before scanning?

**Q4.** Why is manual HTTP inspection useful before running Dirsearch?

**Q5.** What is the purpose of a baseline scan?

**Q6.** Why does wordlist selection affect assessment quality?

**Q7.** What does the `-e` option configure?

**Q8.** Why might `GET` and `HEAD` produce different results?

**Q9.** Why might authenticated discovery reveal additional resources?

**Q10.** What does the `-r` option enable?

**Q11.** Why should recursion depth be controlled?

**Q12.** What is the difference between `-i` and `-x`?

**Q13.** What is a soft 404 response?

**Q14.** What is the purpose of `--auto-calibration`?

**Q15.** What does `--find-backup` do?

**Q16.** Why should backup candidates be manually verified?

**Q17.** Why are request delays and rate limits useful?

**Q18.** What is the difference between a JSON report and a scan session?

**Q19.** Why should generated reports be inspected before automated processing?

**Q20.** What information should a security finding contain?

**Q21.** Why is a `403 Forbidden` response worth recording?

**Q22.** Why should sensitive response evidence be sanitized?

**Q23.** What is the difference between a discovered candidate and a confirmed finding?

**Q24.** Why should assessment limitations be documented?

---

## 26. Lab Completion Criteria

This lab is complete when:

- You can define and document an authorized assessment scope.
- You can prepare a local training target.
- You can establish a manual HTTP baseline.
- You can select relevant wordlists.
- You can perform basic content discovery.
- You can perform extension discovery.
- You understand HTTP request configuration.
- You can perform authenticated discovery when supported.
- You can configure recursive scanning.
- You can analyze status codes and response behavior.
- You can identify soft-404 responses.
- You can use backup file discovery.
- You can manually validate interesting results.
- You can generate structured reports.
- You can document findings and limitations.

**Expected Result:** You can conduct a structured web application content assessment with Dirsearch, validate the discovered resources, and produce a reproducible assessment report.

---

## 27. Next Lab

**Lab 31 — Multi-Target Assessment**

In the next lab, you will learn how to perform content discovery against multiple authorized targets.

You will explore:

- URL list preparation.
- Multi-target input.
- Target-specific scan configuration.
- Shared and separate wordlists.
- Per-target result organization.
- Error handling.
- Rate limiting.
- Skipping targets after selected HTTP statuses.
- Report organization.
- Comparing results across multiple applications.

The goal is to understand how Dirsearch can be used in a repeatable assessment involving more than one target.

---

## 28. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>