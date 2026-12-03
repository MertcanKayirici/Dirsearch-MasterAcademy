# Lab 31 — Multi-Target Assessment

## 1. Lab Overview

A web application assessment does not always involve a single target.

Security teams may need to assess multiple authorized applications, environments, or web servers during the same engagement.

For example:

```text
Application A: http://127.0.0.1:8000/
Application B: http://127.0.0.1:8001/
Application C: http://127.0.0.1:8002/
```

Running separate commands manually for every target can become repetitive and difficult to manage.

Dirsearch supports multiple target input methods, including:

- Multiple target URLs.
- URL list files.
- Standard input.
- Target-specific assessment workflows.

In this lab, you will prepare several local training applications, create a URL list, and perform a controlled multi-target assessment.

You will also examine target skipping, request rate management, error handling, result organization, and cross-target comparison.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Target:** Multiple local training applications

**Prerequisites:**
- Lab 22 — Thread Configuration
- Lab 23 — Rate Limit and Retry Handling
- Lab 26 — Save and Interpret Reports
- Lab 27 — JSON and CSV Results
- Lab 28 — Scan Session Save and Resume
- Lab 30 — Web Application Content Assessment

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why multi-target assessments are useful.
2. Prepare a list of authorized target URLs.
3. Use Dirsearch's URL list option.
4. Understand how multiple targets are processed.
5. Reuse a common wordlist across targets.
6. Understand target-specific differences.
7. Use `--skip-on-status` appropriately.
8. Distinguish target skipping from response filtering.
9. Configure request rate controls.
10. Identify connection and target-specific errors.
11. Organize multi-target assessment results.
12. Generate reports for analysis.
13. Compare findings across multiple applications.
14. Build a repeatable multi-target workflow.

---

## 3. What Is a Multi-Target Assessment?

A multi-target assessment evaluates more than one authorized target using a consistent discovery methodology.

Targets might represent:

- Different web applications.
- Development and staging environments.
- Internal application servers.
- Different application versions.
- Separate services belonging to the same organization.

For example:

```text
targets.txt
```

```text
http://127.0.0.1:8000/
http://127.0.0.1:8001/
http://127.0.0.1:8002/
```

Instead of manually executing three separate commands, Dirsearch can read the target list and process the URLs using one invocation.

### Why Is This Useful?

Multi-target assessments help you:

- Apply consistent discovery settings.
- Reduce repetitive command execution.
- Compare application exposure.
- Organize assessment work.
- Identify differences between environments.
- Build repeatable assessment procedures.

### Important

A shared command does not mean every target behaves identically.

Each target may have different:

- Response codes.
- Authentication requirements.
- Directory structures.
- Technologies.
- Rate limits.
- Network conditions.
- Application behavior.

You must interpret results in the context of each individual target.

---

## 4. Understanding Multi-Target Input

Dirsearch supports different ways to supply target URLs.

### 4.1 Single Target

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

This scans one target.

### 4.2 URL List File

Use:

```text
-l
```

or:

```text
--url-list
```

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

Dirsearch reads the URLs from the specified file.

### 4.3 Multiple URL Arguments

Depending on the installed version, multiple target URLs can also be supplied through repeated target arguments.

Check the installed version's CLI help before relying on a particular syntax:

```bash
python3 dirsearch.py -h
```

### 4.4 Standard Input

Dirsearch also supports:

```text
--stdin
```

This allows URLs to be supplied through standard input.

Example:

```bash
cat targets.txt | python3 dirsearch.py --stdin -w wordlist.txt
```

### Comparison

| Input Method | Purpose |
|---|---|
| `-u` | Scan a specified target |
| `-l` | Read target URLs from a file |
| `--url-list` | Long form of URL list input |
| `--stdin` | Read targets from standard input |

For this lab, you will primarily use `-l`.

---

## 5. Authorization and Assessment Scope

Before scanning multiple targets, define the assessment scope.

For this lab, all targets will run on the local machine.

### Authorized Targets

| Target ID | URL | Purpose |
|---|---|---|
| APP-01 | `http://127.0.0.1:8000/` | Main training application |
| APP-02 | `http://127.0.0.1:8001/` | Secondary training application |
| APP-03 | `http://127.0.0.1:8002/` | Third training application |

### Assessment Boundaries

- Only the three listed local targets are authorized.
- Do not add public websites to the target list.
- Do not scan systems outside the defined scope.
- Do not use real user credentials.
- Keep request rates appropriate.
- Do not attempt to access real sensitive data.

### Why Is Scope Important?

A URL list can contain many targets.

A single command can therefore generate requests against every listed target.

Always inspect the target list before starting an assessment.

---

## 6. Prepare the Workspace

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/multi-target
cd ~/dirsearch-labs/multi-target
```

Create the following directories:

```bash
mkdir targets
mkdir wordlists
mkdir webroots
mkdir reports
mkdir evidence
```

Workspace structure:

```text
multi-target/
├── targets/
├── wordlists/
├── webroots/
├── reports/
└── evidence/
```

Each application will have its own webroot.

Create the directories:

```bash
mkdir webroots/app01
mkdir webroots/app02
mkdir webroots/app03
```

---

## 7. Create Three Training Applications

Each application will contain a slightly different directory structure.

This will help you understand why the same wordlist can produce different results across targets.

### Application 01

Navigate to:

```bash
cd ~/dirsearch-labs/multi-target/webroots/app01
```

Create directories:

```bash
mkdir -p admin
mkdir -p api
mkdir -p docs
mkdir -p uploads
```

Create files:

```bash
echo "Application 01" > index.html
echo "Admin dashboard" > admin/dashboard.txt
echo '{"status":"ok"}' > api/status.json
echo "Application 01 documentation" > docs/readme.txt
echo "Training upload" > uploads/example.txt
```

### Application 02

Navigate to:

```bash
cd ~/dirsearch-labs/multi-target/webroots/app02
```

Create directories:

```bash
mkdir -p dashboard
mkdir -p internal
mkdir -p reports
mkdir -p static
```

Create files:

```bash
echo "Application 02" > index.html
echo "Dashboard page" > dashboard/index.html
echo "Internal training content" > internal/notes.txt
echo "Sample report" > reports/report.txt
echo "Static resources" > static/info.txt
```

### Application 03

Navigate to:

```bash
cd ~/dirsearch-labs/multi-target/webroots/app03
```

Create directories:

```bash
mkdir -p account
mkdir -p api/v1
mkdir -p backup
mkdir -p config
```

Create files:

```bash
echo "Application 03" > index.html
echo "Account page" > account/index.html
echo '{"version":"1.0"}' > api/v1/version.json
echo "Training backup" > backup/example.bak
echo "Training configuration" > config/settings.txt
```

### Verify the Structure

Run:

```bash
find ~/dirsearch-labs/multi-target/webroots -type f
```

You should see files belonging to all three applications.

---

## 8. Start the Local Applications

Start each application on a different port.

### Application 01 — Port 8000

```bash
python3 -m http.server 8000 \
  --bind 127.0.0.1 \
  --directory ~/dirsearch-labs/multi-target/webroots/app01
```

### Application 02 — Port 8001

In another terminal:

```bash
python3 -m http.server 8001 \
  --bind 127.0.0.1 \
  --directory ~/dirsearch-labs/multi-target/webroots/app02
```

### Application 03 — Port 8002

In a third terminal:

```bash
python3 -m http.server 8002 \
  --bind 127.0.0.1 \
  --directory ~/dirsearch-labs/multi-target/webroots/app03
```

Keep all three servers running.

### Verify Connectivity

Check Application 01:

```bash
curl -I http://127.0.0.1:8000/
```

Check Application 02:

```bash
curl -I http://127.0.0.1:8001/
```

Check Application 03:

```bash
curl -I http://127.0.0.1:8002/
```

All three should respond.

### Verify Different Content

```bash
curl -s http://127.0.0.1:8000/
curl -s http://127.0.0.1:8001/
curl -s http://127.0.0.1:8002/
```

You should see different application content.

---

## 9. Create the Target URL List

Navigate to:

```bash
cd ~/dirsearch-labs/multi-target/targets
```

Create:

```bash
nano targets.txt
```

Add:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8001/
http://127.0.0.1:8002/
```

Save the file.

### Inspect the Target List

```bash
cat targets.txt
```

Count the targets:

```bash
wc -l targets.txt
```

Expected output:

```text
3 targets
```

The exact formatting of the command output may vary.

### Validate Each Target

You can test all URLs using a shell loop:

```bash
while read -r target; do
    echo "Testing: $target"
    curl -s -o /dev/null -w "%{http_code}\n" "$target"
done < targets.txt
```

This checks whether each listed target responds.

### Why Validate First?

If a target is unavailable, Dirsearch may report connection errors.

Validating the target list helps distinguish:

- Application discovery results.
- Connection failures.
- Incorrect URLs.
- Unavailable services.

---

## 10. Create a Shared Wordlist

Navigate to:

```bash
cd ~/dirsearch-labs/multi-target/wordlists
```

Create:

```bash
nano common.txt
```

Add:

```text
admin
account
api
backup
config
dashboard
docs
files
images
index
internal
login
reports
robots.txt
settings
static
status
uploads
users
version
```

Save the file.

Verify:

```bash
cat common.txt
```

### Why Use a Shared Wordlist?

A shared wordlist allows you to apply the same discovery vocabulary to each target.

This makes comparisons easier.

For example:

| Candidate | APP-01 | APP-02 | APP-03 |
|---|---|---|---|
| `admin/` | Expected | Not expected | Not expected |
| `dashboard/` | Not expected | Expected | Not expected |
| `backup/` | Not expected | Not expected | Expected |
| `api/` | Expected | Not expected | Expected |
| `docs/` | Expected | Not expected | Not expected |

The actual results should reflect the resources created in the training webroots.

---

## 11. Run Your First Multi-Target Scan

Navigate to Dirsearch:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py \
  -l ~/dirsearch-labs/multi-target/targets/targets.txt \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  --delay 0.1
```

This command uses:

| Option | Purpose |
|---|---|
| `-l` | Reads targets from a URL list file |
| `-w` | Uses the shared wordlist |
| `--delay` | Adds a delay between requests |

### Observe the Output

Dirsearch processes the targets supplied in the URL list.

Observe:

- Which target is currently being scanned.
- Which paths are discovered.
- HTTP response codes.
- Response sizes.
- Connection errors.
- Progress information.

### Expected Discoveries

Application 01 may reveal:

```text
/admin/
/api/
/docs/
/uploads/
```

Application 02 may reveal:

```text
/dashboard/
/internal/
/reports/
/static/
```

Application 03 may reveal:

```text
/account/
/api/
/backup/
/config/
```

The exact results depend on the local server's directory and file behavior.

### Important

A multi-target scan does not mean all targets share the same results.

Always associate each finding with its originating target.

---

## 12. Understand Target-Specific Results

A shared wordlist can produce different results depending on the target.

Consider:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8001/admin/
http://127.0.0.1:8002/admin/
```

The same path may:

- Exist on one target.
- Return `404` on another.
- Return `403` on another.
- Redirect to a login page.
- Return an application-specific response.

### Target Comparison Table

Use this table to record your results:

| Path | APP-01 | APP-02 | APP-03 |
|---|---|---|---|
| `/admin/` | Record result | Record result | Record result |
| `/api/` | Record result | Record result | Record result |
| `/backup/` | Record result | Record result | Record result |
| `/dashboard/` | Record result | Record result | Record result |
| `/docs/` | Record result | Record result | Record result |
| `/internal/` | Record result | Record result | Record result |

### Exercise

Identify:

1. Paths discovered on all three targets.
2. Paths unique to APP-01.
3. Paths unique to APP-02.
4. Paths unique to APP-03.
5. Paths that return unexpected response codes.

Explain why target-specific interpretation matters.

---

## 13. Use Different Extensions Across Targets

You can use extension discovery during a multi-target scan.

Example:

```bash
python3 dirsearch.py \
  -l ~/dirsearch-labs/multi-target/targets/targets.txt \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -e html,txt,json,bak \
  --delay 0.1
```

This applies the same extension configuration to the target list.

### Why Is This Useful?

Different applications may use different technologies and file naming conventions.

For example:

- Application 01 may expose `.txt` documentation.
- Application 02 may use `.html` pages.
- Application 03 may expose `.json` API resources.

### Important

A shared extension list is a common assessment configuration, not proof that every target uses those technologies.

Select extensions based on the application context whenever possible.

---

## 14. Organize Results by Target

A multi-target assessment becomes difficult to analyze if you cannot identify which target produced a result.

At minimum, preserve the target URL alongside each discovered path.

A useful assessment structure is:

```text
reports/
├── APP-01/
│   ├── results.json
│   ├── results.csv
│   └── notes.md
├── APP-02/
│   ├── results.json
│   ├── results.csv
│   └── notes.md
└── APP-03/
    ├── results.json
    ├── results.csv
    └── notes.md
```

### Separate Scans Per Target

For detailed per-target reporting, you can run separate commands.

Application 01:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -O json \
  -o ~/dirsearch-labs/multi-target/reports/APP-01-results.json
```

Application 02:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8001/ \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -O json \
  -o ~/dirsearch-labs/multi-target/reports/APP-02-results.json
```

Application 03:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8002/ \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -O json \
  -o ~/dirsearch-labs/multi-target/reports/APP-03-results.json
```

### Why Use Separate Reports?

Separate reports make it easier to:

- Review one application at a time.
- Compare application exposure.
- Assign findings to the correct owner.
- Track assessment progress.
- Re-run only one target.
- Maintain clear evidence.

### Important

The examples above deliberately run independent scans.

They are not the same as one combined URL-list invocation.

Use the URL list for a shared multi-target run, and separate commands when you need explicit per-target report files.

---

## 15. Understand `--skip-on-status`

Dirsearch provides:

```text
--skip-on-status
```

This option is particularly useful when scanning a URL list.

It allows Dirsearch to skip a target after receiving one of the configured HTTP status codes.

For example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --skip-on-status 429
```

If a target returns HTTP `429 Too Many Requests`, Dirsearch can skip that target.

### Why Is This Useful?

Imagine an assessment involving multiple applications.

One application may impose strict rate limits.

Continuing to send requests after repeated rate-limit responses may be undesirable.

Skipping the target can prevent unnecessary additional requests to that application.

### Skip vs. Exclude

These options have different purposes.

| Option | Purpose |
|---|---|
| `--skip-on-status` | Skips a target after a configured response status |
| `-x` / `--exclude-status` | Excludes selected response statuses from scan results |
| `-i` / `--include-status` | Includes selected response statuses in scan results |

### Example: Excluding 404 Responses

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  -x 404
```

This filters `404` responses from the results.

It does not mean that Dirsearch should stop scanning a target after receiving a `404`.

### Example: Skipping a Target on 429

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --skip-on-status 429
```

This is a target-level control.

### Important

Do not confuse result filtering with target skipping.

A filtered response and a skipped target represent different assessment outcomes.

---

## 16. Simulate a Rate-Limited Target

You can test target skipping by introducing a controlled response behavior in a local training server.

Create a separate training application or modify one of the local servers to return HTTP `429` for requests.

For example, a small Python server can return a rate-limit response:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class RateLimitHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(429)
        self.send_header("Content-Type", "text/plain")
        self.end_headers()
        self.wfile.write(b"Training rate limit")

server = HTTPServer(("127.0.0.1", 8003), RateLimitHandler)
print("Training rate-limit server running on port 8003")
server.serve_forever()
```

Save the script as:

```text
rate_limit_server.py
```

Start it:

```bash
python3 rate_limit_server.py
```

Verify the response:

```bash
curl -i http://127.0.0.1:8003/
```

You should receive:

```text
HTTP/1.0 429 Too Many Requests
```

### Add the Target

Create:

```text
targets-with-rate-limit.txt
```

Add:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8003/
http://127.0.0.1:8001/
```

Run:

```bash
python3 dirsearch.py \
  -l ~/dirsearch-labs/multi-target/targets/targets-with-rate-limit.txt \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  --skip-on-status 429 \
  --delay 0.1
```

### Observe the Behavior

Record:

- Which target returns `429`.
- Whether Dirsearch skips that target.
- Whether processing continues with other targets.
- Whether the target list order affects your observations.

### Important

The test server returns `429` for every requested path.

This is a controlled demonstration of target-level skipping, not a realistic production rate limiter.

---

## 17. Manage Request Rates Across Multiple Targets

Multi-target scans can generate a large number of HTTP requests.

The total workload depends on:

- Number of targets.
- Wordlist size.
- Extension count.
- Recursion.
- Request retries.
- Response time.
- Runtime mode.

### Example

Suppose you have:

```text
3 targets
1000 wordlist entries
4 extensions
```

The potential request count can grow substantially depending on extension expansion and other options.

This is why request management matters.

### Maximum Request Rate

Use:

```text
--max-rate
```

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --max-rate 5
```

### Delay

Use:

```text
--delay
```

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --delay 0.2
```

### Timeout

Use:

```text
--timeout
```

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --timeout 10
```

### Important

A global request-rate limit is not necessarily a separate rate limit for each target.

If you need strict per-application limits, assess targets separately or use an assessment workflow that enforces the required limits independently.

Do not assume a shared scan automatically provides equal request distribution across targets.

---

## 18. Handle Unavailable Targets

A multi-target list may contain targets that are unavailable.

Possible causes include:

- Incorrect URL.
- Service not running.
- Connection refused.
- DNS resolution failure.
- TLS certificate errors.
- Network interruption.
- Application timeout.

### Test Target Availability

Use:

```bash
while read -r target; do
    echo "Checking $target"
    curl -sS -o /dev/null \
      -w "HTTP %{http_code}\n" \
      --connect-timeout 3 \
      "$target"
done < targets.txt
```

A failed request should be investigated before running the full assessment.

### Check Listening Ports

```bash
ss -ltnp
```

Look for the expected local ports:

```text
8000
8001
8002
```

### Important

A failed connection is not the same as an HTTP `404` response.

| Result | Meaning |
|---|---|
| HTTP `404` | The server responded but the resource was not found |
| HTTP `403` | The server responded but access was denied |
| Connection refused | No service accepted the connection |
| Timeout | The connection or response did not complete within the configured limit |
| DNS failure | The hostname could not be resolved |

Document these outcomes separately.

---

## 19. Use Standard Input for Dynamic Target Lists

Dirsearch also supports reading target URLs from standard input.

Example:

```bash
cat targets.txt | python3 dirsearch.py \
  --stdin \
  -w wordlist.txt
```

This can be useful when target URLs are generated by another local process.

### Example: Read from a Prepared File

```bash
grep -v '^#' targets.txt | python3 dirsearch.py \
  --stdin \
  -w wordlist.txt
```

This removes lines beginning with `#` before passing the URLs to Dirsearch.

### Why Is This Useful?

Standard input can be integrated into shell workflows.

For example:

```text
Target Inventory
      |
      v
URL Validation
      |
      v
URL Filtering
      |
      v
Standard Input
      |
      v
Dirsearch
```

### Important

Only pass URLs that belong to your authorized assessment scope.

Do not use dynamically generated target lists without reviewing their contents.

---

## 20. Build a Repeatable Multi-Target Workflow

A repeatable workflow helps ensure that every target is assessed consistently.

Consider the following process:

```text
Target Inventory
      |
      v
Authorization Check
      |
      v
URL Validation
      |
      v
Shared Wordlist Selection
      |
      v
Multi-Target Scan
      |
      v
Target-Specific Review
      |
      v
Manual Verification
      |
      v
Separate Reports
      |
      v
Cross-Target Comparison
```

### Recommended Workflow

**Step 1 — Inventory**

Create a list of authorized targets.

**Step 2 — Validate**

Check whether each target is reachable.

**Step 3 — Configure**

Select the wordlist, extensions, request method, and request limits.

**Step 4 — Scan**

Run Dirsearch against the URL list.

**Step 5 — Review**

Associate every result with its target.

**Step 6 — Verify**

Manually inspect important paths.

**Step 7 — Report**

Create target-specific reports and a combined summary.

**Step 8 — Compare**

Identify differences between the applications.

---

## 21. Compare Results Across Applications

A multi-target assessment becomes more useful when you compare the results.

For example:

| Finding | APP-01 | APP-02 | APP-03 |
|---|---|---|---|
| Administrative directory | Found / Not Found | Found / Not Found | Found / Not Found |
| API directory | Found / Not Found | Found / Not Found | Found / Not Found |
| Backup directory | Found / Not Found | Found / Not Found | Found / Not Found |
| Documentation directory | Found / Not Found | Found / Not Found | Found / Not Found |
| Internal directory | Found / Not Found | Found / Not Found | Found / Not Found |
| Configuration resource | Found / Not Found | Found / Not Found | Found / Not Found |

Replace the placeholders with your actual observations.

### Questions to Investigate

- Does one application expose more resources than the others?
- Are administrative paths named consistently?
- Do applications share the same directory structure?
- Are backup files present on only one target?
- Do some targets return more restricted responses?
- Are there differences between development and production-like environments?

### Important

A larger number of discovered paths does not automatically mean a higher security risk.

The relevance of each resource depends on its content, accessibility, and intended purpose.

---

## 22. Generate and Organize Reports

A multi-target assessment should preserve enough information to identify the source of every finding.

### Combined Assessment Report

You can save the output from a URL-list scan in a single report.

Example:

```bash
python3 dirsearch.py \
  -l ~/dirsearch-labs/multi-target/targets/targets.txt \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -O json \
  -o ~/dirsearch-labs/multi-target/reports/multi-target.json
```

### Separate Per-Target Reports

For independent reports, run each target separately.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/multi-target/wordlists/common.txt \
  -O json \
  -o ~/dirsearch-labs/multi-target/reports/APP-01.json
```

Repeat for APP-02 and APP-03.

### Suggested Report Structure

```text
reports/
├── combined/
│   └── multi-target.json
├── APP-01/
│   ├── results.json
│   └── notes.md
├── APP-02/
│   ├── results.json
│   └── notes.md
└── APP-03/
    ├── results.json
    └── notes.md
```

### Important

Do not assume that every report format has the same structure.

Inspect generated JSON before writing scripts that depend on specific keys or fields.

Keep target identity attached to every finding during any later processing.

---

## 23. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Adding unauthorized URLs | Expands the assessment beyond its scope | Review the target list first |
| Using an incorrect URL list | Causes failed or unintended requests | Validate every URL |
| Assuming all targets behave identically | Applications have different response behavior | Analyze targets independently |
| Using an enormous wordlist immediately | Generates unnecessary requests | Start with a focused wordlist |
| Ignoring rate limits | May overload or disrupt an application | Configure appropriate limits |
| Confusing `--skip-on-status` with `-x` | They perform different operations | Understand target skipping vs. result filtering |
| Ignoring connection errors | Can make the assessment appear incomplete | Verify target availability |
| Mixing findings from different targets | Makes evidence difficult to trace | Preserve target identity |
| Using one report without target identification | Reduces report usefulness | Separate or clearly label findings |
| Assuming a global rate limit is per target | Can violate target-specific limits | Assess targets independently when needed |
| Treating every discovery as a vulnerability | Discovery alone does not prove impact | Verify manually |
| Reusing authentication cookies across targets | May cause invalid or unsafe requests | Use target-specific authorized credentials |

---

## 24. Practical Exercises

### Exercise 1 — Prepare Multiple Targets

- [ ] Create the assessment workspace.
- [ ] Create three separate webroots.
- [ ] Add different files and directories to each webroot.
- [ ] Start three local servers.
- [ ] Verify all three targets.

### Exercise 2 — Build the Target List

- [ ] Create `targets.txt`.
- [ ] Add all three authorized URLs.
- [ ] Count the entries.
- [ ] Validate each URL with `curl`.
- [ ] Remove invalid entries.

### Exercise 3 — Run a Multi-Target Scan

- [ ] Create a shared wordlist.
- [ ] Run Dirsearch using `-l`.
- [ ] Observe target processing.
- [ ] Record discovered paths.
- [ ] Identify which target produced each result.

### Exercise 4 — Extension Discovery

- [ ] Run a scan with selected extensions.
- [ ] Compare results with the initial scan.
- [ ] Identify newly discovered files.
- [ ] Explain why different applications may return different results.

### Exercise 5 — Target Skipping

- [ ] Start the local rate-limit server.
- [ ] Add it to a separate target list.
- [ ] Run Dirsearch with `--skip-on-status 429`.
- [ ] Observe the target-level behavior.
- [ ] Explain the difference between skipping and excluding results.

### Exercise 6 — Standard Input

- [ ] Read targets from `targets.txt`.
- [ ] Pass them through `--stdin`.
- [ ] Compare the results with the `-l` workflow.
- [ ] Explain when standard input is useful.

### Exercise 7 — Report Organization

- [ ] Generate a combined JSON report.
- [ ] Run separate scans for each target.
- [ ] Generate per-target reports.
- [ ] Compare the report organization.
- [ ] Preserve target identity.

### Exercise 8 — Cross-Target Analysis

- [ ] Compare discovered directories.
- [ ] Identify unique paths.
- [ ] Identify shared paths.
- [ ] Review unusual response codes.
- [ ] Verify important findings manually.
- [ ] Write a short comparison summary.

### Exercise 9 — Final Assessment

- [ ] Document the scope.
- [ ] Record the target inventory.
- [ ] Describe the scan configuration.
- [ ] Summarize discoveries by target.
- [ ] Document errors and limitations.
- [ ] Include verified findings.
- [ ] Write the final conclusion.

---

## 25. Knowledge Check

**Q1.** What is a multi-target assessment?

**Q2.** Why might an assessment involve multiple web applications?

**Q3.** What does the `-l` option do?

**Q4.** What is the purpose of `--url-list`?

**Q5.** What does `--stdin` allow Dirsearch to do?

**Q6.** Why should every target URL be validated before scanning?

**Q7.** Why can the same wordlist produce different results across targets?

**Q8.** What is the difference between a combined scan and separate per-target scans?

**Q9.** Why is preserving target identity important in reports?

**Q10.** What does `--skip-on-status` do?

**Q11.** What is the difference between `--skip-on-status` and `--exclude-status`?

**Q12.** Why might an HTTP `429` response be a reason to skip a target?

**Q13.** Does a global request-rate limit necessarily provide a separate rate limit for every target?

**Q14.** What is the difference between a connection error and an HTTP error response?

**Q15.** Why should target-specific errors be documented?

**Q16.** Why might separate reports be preferable for some assessments?

**Q17.** Why should a combined JSON report be inspected before automated processing?

**Q18.** What information should be included in a target inventory?

**Q19.** Why should authentication configuration be reviewed separately for each target?

**Q20.** Why is a higher number of discovered paths not automatically a higher security risk?

**Q21.** What is the purpose of cross-target comparison?

**Q22.** Why should every multi-target assessment have a clearly defined authorization scope?

---

## 26. Lab Completion Criteria

This lab is complete when:

- You understand multi-target assessment workflows.
- You can prepare a list of authorized URLs.
- You can validate target availability.
- You can use `-l` to scan a URL list.
- You understand `--stdin`.
- You can use a shared wordlist across multiple targets.
- You can interpret target-specific results.
- You understand the purpose of `--skip-on-status`.
- You can distinguish target skipping from result filtering.
- You can configure request rate controls.
- You can identify connection failures.
- You can generate combined and separate reports.
- You can compare findings across applications.
- You can document a repeatable assessment process.

**Expected Result:** You can perform a controlled multi-target content discovery assessment with Dirsearch, organize results by target, and produce a useful comparison report.

---

## 27. Part 06 Completion

You have completed all six labs in **Part 06 — Output and Real World**.

You should now be able to:

- Save and interpret scan reports.
- Export and process JSON and CSV results.
- Save and resume scan sessions.
- Discover backup file candidates.
- Perform structured web application content assessments.
- Assess multiple authorized targets.
- Validate and document discoveries.

The next part moves from individual assessment workflows toward practical training applications and security environments.

---

## 28. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>