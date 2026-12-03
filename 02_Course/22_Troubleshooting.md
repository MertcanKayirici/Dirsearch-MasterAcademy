# 22. Troubleshooting

## Introduction

Troubleshooting is an essential skill when working with web discovery tools. A scan may fail before it starts, stop unexpectedly, produce incomplete results, or return responses that are difficult to interpret.

Dirsearch interacts with remote web servers through HTTP requests. Its behavior is therefore affected by several factors:

- Python environment and dependencies
- Network connectivity and DNS resolution
- HTTP and HTTPS configuration
- TLS certificates
- Proxy configuration
- Authentication and request headers
- Server-side rate limits
- Wordlist quality and response filtering
- Output and session configuration

This lesson introduces a structured approach to identifying and resolving common Dirsearch problems.

> **Authorization reminder:** Perform troubleshooting and scanning only against systems you own or have explicit permission to test.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Identify common installation and Python environment problems.
- Diagnose DNS, connection, timeout, and TLS errors.
- Troubleshoot proxy and authentication configuration.
- Understand why a scan may return incomplete or misleading results.
- Identify performance and rate-limiting problems.
- Use logs, sessions, and reports to investigate failures.
- Apply a systematic troubleshooting workflow.

---

## 1. A Systematic Troubleshooting Approach

Avoid changing multiple settings at once. A structured process makes it easier to identify the actual cause of a problem.

### Recommended workflow

```text
          Scan Problem
               |
               v
      Identify the Error
               |
               v
      Check Installation
               |
               v
      Check Target URL
               |
               v
      Verify Connectivity
               |
               v
      Inspect HTTP Response
               |
               v
      Review Configuration
               |
               v
      Adjust One Setting
               |
               v
       Test the Solution
```

### Troubleshooting checklist

| Area | What to check |
|---|---|
| Installation | Is Dirsearch installed correctly? |
| Python | Is the correct Python version being used? |
| Target | Is the URL valid and reachable? |
| DNS | Does the hostname resolve correctly? |
| Network | Can the machine establish a connection? |
| TLS | Is HTTPS certificate validation successful? |
| Proxy | Is the proxy reachable and compatible? |
| Authentication | Are credentials and session cookies valid? |
| Filtering | Are useful responses being excluded? |
| Performance | Is the server limiting or delaying requests? |
| Output | Is the report path writable? |

---

## 2. Installation and Python Environment Problems

Installation problems are often caused by using the wrong Python environment, an unsupported Python version, or an incomplete installation.

### 2.1 Python Version Problems

Current Dirsearch documentation requires Python 3.11 or newer for the supported Python installation.

Check your Python version:

```bash
python3 --version
```

On Windows:

```powershell
python --version
```

If the installed version is too old, install a supported Python version before continuing.

### 2.2 Command Not Found

Example:

```text
dirsearch: command not found
```

Possible causes:

- Dirsearch was not installed.
- The executable directory is missing from PATH.
- A virtual environment is not activated.
- The command is being executed from the wrong environment.

If you cloned the repository, execute Dirsearch directly:

```bash
python3 dirsearch.py -u https://example.com
```

If you installed it through pip, check whether the executable is available:

```bash
python3 -m pip show dirsearch
```

You can also verify the installation using:

```bash
dirsearch --version
```

### 2.3 Missing Python Dependencies

Example:

```text
ModuleNotFoundError: No module named 'example'
```

This indicates that Python cannot locate a required module.

Recommended checks:

```bash
python3 -m pip --version
python3 -m pip show dirsearch
```

When using a virtual environment, activate it before running installation commands.

Example:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install git+https://github.com/maurosoria/dirsearch.git
```

On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install git+https://github.com/maurosoria/dirsearch.git
```

**Important:** Avoid installing packages into one Python environment and executing Dirsearch through another.

---

## 3. Invalid Target and URL Problems

A malformed target URL can prevent Dirsearch from starting correctly.

### Common mistakes

| Incorrect input | Correct input |
|---|---|
| `example.com` | `https://example.com` |
| `https://` | `https://example.com` |
| `https:///admin` | `https://example.com/admin` |
| `https://example.com:invalid` | `https://example.com:443` |

### Basic validation

Start with a simple target:

```bash
python3 dirsearch.py -u https://example.com
```

Check the target independently:

```bash
curl -I https://example.com
```

If the request fails outside Dirsearch as well, the problem may be related to the target, DNS, network, or TLS configuration rather than Dirsearch itself.

---

## 4. DNS and Network Connection Errors

Dirsearch needs to resolve the target hostname and establish a network connection.

### 4.1 DNS Resolution Failure

Example:

```text
Name or service not known
```

Possible causes:

- Incorrect hostname
- DNS server problems
- Missing VPN connection
- Local DNS configuration issues
- Network restrictions

Check DNS resolution:

```bash
nslookup example.com
```

Alternative:

```bash
dig example.com
```

If DNS resolution fails, investigate the hostname and network configuration before changing Dirsearch options.

### 4.2 Connection Refused

Example:

```text
Connection refused
```

This usually means the destination actively rejected the connection.

Possible causes:

- The web server is not running.
- The requested port is closed.
- A firewall is rejecting the connection.
- The service is listening on a different port.

Check the service independently:

```bash
curl -I http://example.com
```

For HTTPS:

```bash
curl -I https://example.com
```

### 4.3 Connection Timeout

Example:

```text
Connection timed out
```

A timeout means the connection or response did not complete within the configured time.

Possible causes:

- Unreachable server
- Network instability
- Firewall filtering
- Slow server responses
- Incorrect routing
- Excessive request load

Dirsearch provides connection-related options:

| Option | Purpose |
|---|---|
| `--timeout` | Controls the connection timeout |
| `--retries` | Controls retries for failed requests |
| `--delay` | Adds a delay between requests |
| `--max-rate` | Limits requests per second |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --timeout 15 \
  --retries 2
```

Increasing the timeout may help with slow responses, but it does not fix an unreachable server.

---

## 5. SSL and TLS Errors

HTTPS connections use TLS to protect communication between the client and server.

Example errors:

```text
SSL: CERTIFICATE_VERIFY_FAILED
```

```text
SSL handshake failed
```

Possible causes include:

- Expired server certificate
- Untrusted certificate authority
- Incorrect system date or time
- Missing CA certificates
- TLS compatibility problems
- Interception by a corporate proxy

### Troubleshooting steps

1. Verify that the target uses HTTPS correctly.
2. Check the system date and time.
3. Confirm that the operating system's CA certificates are installed and updated.
4. Test the connection using another HTTP client.
5. Investigate whether a proxy or TLS inspection device is involved.

Example:

```bash
curl -Iv https://example.com
```

This command provides additional connection and TLS information.

**Security note:** Do not disable certificate verification as a routine solution. Doing so can hide certificate problems and weaken connection security.

---

## 6. Proxy Configuration Problems

A proxy introduces another network component between Dirsearch and the target.

A proxy-related failure may originate from:

- Incorrect proxy address
- Incorrect proxy port
- Proxy authentication failure
- Unsupported proxy protocol
- Proxy server downtime
- Backend compatibility limitations

### 6.1 Verify the Proxy Address

Example configuration:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080
```

For SOCKS5:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5://127.0.0.1:9050
```

### 6.2 Proxy Authentication

If the proxy requires authentication, verify the credentials and the proxy authentication configuration.

Dirsearch provides:

```text
--proxy-auth
```

### 6.3 Backend Compatibility

Dirsearch has different request backends with different proxy capabilities.

| Backend | SOCKS support |
|---|---|
| Async | SOCKS5 and SOCKS5h |
| Threaded | SOCKS4, SOCKS4a, SOCKS5 and SOCKS5h |
| Native | SOCKS4, SOCKS4a, SOCKS5 and SOCKS5h |

The native backend also supports username/password proxy authentication for HTTP(S) and SOCKS5.

If a proxy works with one backend but fails with another, investigate backend compatibility before assuming the proxy itself is broken.

**Important:** A proxy does not guarantee anonymity or remove the need for authorization.

---

## 7. Authentication and Session Problems

A scan may return unexpected results when the target requires authentication.

### Common symptoms

- HTTP 401 responses
- HTTP 403 responses
- Redirects to a login page
- Different responses for authenticated and unauthenticated requests
- Session expiration during a scan

### Troubleshooting checklist

| Check | Description |
|---|---|
| Credentials | Verify the username and password. |
| Authentication type | Confirm the required authentication mechanism. |
| Cookies | Check whether the session cookie is valid. |
| Headers | Verify required request headers. |
| Session expiration | Confirm that the session has not expired. |
| Redirects | Determine whether requests are redirected to a login page. |

Example using Basic authentication:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth admin:password \
  --auth-type basic
```

Example using a session cookie:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "SESSIONID=example-value"
```

Use test credentials only in authorized environments. Never publish real credentials or session tokens in reports or repository files.

---

## 8. Unexpected or Missing Results

A scan can complete successfully without returning the results you expected.

This does not automatically mean that Dirsearch is malfunctioning.

### 8.1 Incorrect Wordlist

A wordlist may not contain the paths used by the application.

Review:

- Whether the wordlist is relevant to the target technology
- Whether extensions are appropriate
- Whether paths use the expected capitalization
- Whether the target uses a different URL prefix

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html,js
```

### 8.2 Response Filtering

Filters may exclude responses that would otherwise appear in the output.

Relevant options include:

| Option | Purpose |
|---|---|
| `-i` / `--include-status` | Include selected status codes |
| `-x` / `--exclude-status` | Exclude selected status codes |
| `--exclude-sizes` | Exclude responses by size |
| `--exclude-text` | Exclude responses containing selected text |
| `--exclude-regex` | Exclude responses matching a regular expression |
| `--exclude-redirect` | Exclude responses matching redirect patterns |
| `--exclude-response` | Exclude responses based on a reference response |

Review your filtering configuration if expected results are missing.

### 8.3 Soft 404 Responses

Some web applications return HTTP 200 even when a requested resource does not exist.

Example:

```text
GET /this-path-does-not-exist

HTTP/1.1 200 OK
```

This behavior is known as a soft 404.

Dirsearch performs automatic wildcard and soft-404 calibration. If a target is especially noisy, you can force additional calibration:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

Do not interpret HTTP 200 as proof that a resource exists.

### 8.4 Redirect Behavior

A resource may redirect to another location instead of returning its content directly.

Inspect redirect behavior and determine whether redirects should be followed:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -F
```

The `-F` option enables redirect following.

---

## 9. Performance and Rate-Limiting Problems

A scan may become slow or unstable when the target responds slowly or limits incoming requests.

### Common symptoms

- HTTP 429 responses
- Increasing timeout errors
- Unusually slow requests
- Intermittent connection failures
- Incomplete scans

### 9.1 Reduce Request Rate

Use `--max-rate` to limit the maximum request rate.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-rate 5
```

### 9.2 Add a Delay

Use `--delay` to introduce a delay between requests.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --delay 0.5
```

### 9.3 Reduce Concurrent Requests

The `-t` / `--threads` option controls the thread count.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -t 10
```

Dirsearch uses asynchronous scanning by default on supported Python versions. The threaded count should not be confused with the number of asynchronous tasks.

### 9.4 Handle HTTP 429

HTTP 429 indicates that the server is limiting requests.

For an authorized test, reduce the request rate and follow the target owner's rate-limit policy.

Dirsearch also provides:

```text
--skip-on-status
```

For example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --skip-on-status 429
```

This option can skip a target when the specified status code is encountered during URL-list scanning.

Do not attempt to evade rate limits without explicit authorization.

---

## 10. Output and Report Problems

A scan may finish correctly but fail to save its report.

### Common causes

- Invalid output path
- Missing parent directory
- Insufficient write permissions
- Disk space limitations
- Another process locking the file
- Interrupted report generation

### Troubleshooting steps

1. Verify that the destination directory exists.
2. Confirm that the current user has write permissions.
3. Check available disk space.
4. Try a different output filename.
5. Review the application log if one was configured.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json \
  -o report.json
```

If a JSON, XML, or HTML report is interrupted, Dirsearch's recovery journal may help recover pending results. Reusing the same output path allows the report recovery mechanism to process the existing journal.

---

## 11. Interrupted Scans and Session Recovery

A scan can be interrupted by:

- Terminal closure
- Network failure
- Operating system shutdown
- Manual interruption
- Application failure

Dirsearch supports saving and resuming scan sessions.

### List saved sessions

```bash
python3 dirsearch.py --list-sessions
```

### Resume a session

```bash
python3 dirsearch.py \
  -u https://example.com \
  -s /path/to/session
```

The session path must point to the appropriate saved session.

**Important:** Loading a session can restore its saved scan options and override options supplied for the resumed execution. Review the session information before continuing.

For more details, see:

`21_Configuration_and_Sessions.md`

---

## 12. Troubleshooting Reference Table

| Problem | Possible cause | Recommended action |
|---|---|---|
| `command not found` | Executable missing from PATH | Activate environment or use the source script |
| `ModuleNotFoundError` | Missing dependency or wrong environment | Check Python environment and installation |
| DNS resolution failure | Hostname or DNS problem | Verify hostname and DNS |
| Connection refused | Service unavailable or port closed | Check target service |
| Connection timeout | Network delay or filtering | Review timeout and connectivity |
| SSL certificate error | Certificate or CA problem | Verify certificate chain and system CA certificates |
| Proxy connection failure | Invalid proxy configuration | Verify address, credentials, and backend support |
| HTTP 401 | Authentication required or invalid | Check credentials and authentication type |
| HTTP 403 | Access denied or server policy | Review authorization and response behavior |
| Unexpected HTTP 200 | Possible soft 404 | Inspect response content and calibration |
| HTTP 429 | Rate limiting | Reduce request rate and respect server policy |
| Missing results | Wordlist or filtering issue | Review wordlist, extensions, and filters |
| Report not saved | Path or permission issue | Verify output directory and permissions |
| Interrupted scan | Process or network interruption | Inspect and resume the saved session |

---

## 13. Practical Troubleshooting Workflow

Consider an authorized test environment:

```text
Target: https://lab.example.com
Problem: Dirsearch returns no useful results.
```

Follow this sequence.

### Step 1 — Verify the target

```bash
curl -I https://lab.example.com
```

Confirm that the server is reachable.

### Step 2 — Run a minimal scan

```bash
python3 dirsearch.py -u https://lab.example.com
```

Avoid adding unnecessary options during the initial test.

### Step 3 — Review the wordlist

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w wordlist.txt
```

Make sure the selected wordlist contains relevant paths.

### Step 4 — Review extensions

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -w wordlist.txt \
  -e html,js,php
```

Select extensions that match the application being tested.

### Step 5 — Review filters

Inspect the status-code and response filters. Temporarily simplify the configuration to determine whether useful responses are being excluded.

### Step 6 — Review the output

Use an appropriate report format:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -O json \
  -o troubleshooting-report.json
```

### Step 7 — Document the result

Record:

- The original problem
- The observed error
- The investigation steps
- The identified cause
- The applied solution
- The final result

This creates a reproducible troubleshooting record.

---

## 14. Practical Exercise

### Exercise 1 — Installation Verification

Verify your Dirsearch installation.

Tasks:

1. Check your Python version.
2. Check the Dirsearch version.
3. Display the basic help.
4. Identify whether you are using a virtual environment.

Useful commands:

```bash
python3 --version
dirsearch --version
python3 dirsearch.py -h
```

### Exercise 2 — Connection Diagnosis

Using an authorized lab target:

1. Test the target with `curl`.
2. Run a minimal Dirsearch scan.
3. Compare the results.
4. Determine whether the problem is related to connectivity or scanning configuration.

### Exercise 3 — Filtering Diagnosis

Create a controlled test environment that returns predictable HTTP responses.

Tasks:

1. Identify the status codes.
2. Compare filtered and unfiltered results.
3. Inspect response sizes.
4. Determine whether a soft 404 is present.

### Exercise 4 — Session Recovery

1. Start an authorized scan.
2. Pause it using `CTRL+C`.
3. Save the session when prompted.
4. List available sessions.
5. Resume the saved session.

### Exercise 5 — Troubleshooting Report

Write a short report containing:

```text
Problem:
Observed Error:
Environment:
Investigation:
Root Cause:
Solution:
Final Result:
```

---

## 15. Knowledge Check

### Question 1

What should you check first when Dirsearch reports `command not found`?

A. Increase the thread count.

B. Verify the installation and executable PATH.

C. Change the target's HTTP method.

D. Disable TLS verification.

### Question 2

Which command can help investigate DNS resolution?

A. `nslookup`

B. `dirsearch --list-sessions`

C. `python --help`

D. `--exclude-status`

### Question 3

What does HTTP 429 generally indicate?

A. Resource permanently removed.

B. Authentication succeeded.

C. Too many requests.

D. Resource not found.

### Question 4

What is a soft 404?

A. A server-side crash.

B. A nonexistent resource returning a normal-looking response, often HTTP 200.

C. A TLS certificate error.

D. A proxy authentication failure.

### Question 5

Which option controls the connection timeout?

A. `--delay`

B. `--timeout`

C. `--max-rate`

D. `--cookie`

### Question 6

What should you investigate when expected results are missing?

A. Only the terminal color settings.

B. Wordlists, extensions, response behavior, and filters.

C. Only the operating system version.

D. Only the report filename.

### Question 7

What is the safest first response to rate limiting during an authorized test?

A. Increase the request rate.

B. Ignore the server response.

C. Reduce the request rate and respect the server's policy.

D. Disable all response filtering.

---

## 16. Answer Key

<details>
<summary>Show Answers and Explanations</summary>

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | The executable may not be installed or available through PATH. |
| 2 | A | `nslookup` helps investigate hostname resolution. |
| 3 | C | HTTP 429 indicates that the client has sent too many requests. |
| 4 | B | A soft 404 can return a normal-looking response for a nonexistent resource. |
| 5 | B | `--timeout` controls the connection timeout. |
| 6 | B | Missing results can be caused by wordlists, extensions, filters, or response behavior. |
| 7 | C | Reducing request frequency is the appropriate response to rate limiting. |

</details>

---

## 17. Key Takeaways

- Troubleshooting should follow a systematic process.
- Installation and Python environment problems should be checked before scan configuration.
- DNS, network connectivity, and TLS errors can prevent successful requests.
- Proxy compatibility depends on the selected request backend.
- Authentication problems can produce misleading results.
- Wordlists and filters directly affect discovery results.
- HTTP 200 does not always indicate that a resource exists.
- HTTP 429 should be handled by respecting server-side rate limits.
- Reports and sessions help investigate interrupted scans.
- Good troubleshooting records make problems easier to reproduce and resolve.

---

## 18. References

- [Dirsearch — Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

## Next Lesson

**23 — Best Practices and Safe Usage**

The next lesson focuses on responsible scanning, authorization, operational safety, and professional usage practices.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>