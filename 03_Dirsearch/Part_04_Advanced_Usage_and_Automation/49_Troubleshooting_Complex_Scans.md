# 49. Troubleshooting Complex Scans

## 1. Overview

A Dirsearch scan does not always behave as expected.

A scan may become unusually slow, return inconsistent results, fail to connect to the target, or stop before completing.

Troubleshooting is the process of identifying the cause of these problems and applying an appropriate solution.

Complex scan failures can originate from several layers:

- Network connectivity.
- DNS resolution.
- TLS and certificate validation.
- HTTP server behavior.
- Authentication and authorization.
- Proxy configuration.
- Rate limiting.
- Request concurrency.
- Wordlist configuration.
- Response filtering.
- Runtime and backend configuration.

This lesson introduces a systematic approach to diagnosing these problems.

### Learning Objectives

By the end of this lesson, you should be able to:

- Diagnose common connection failures.
- Investigate DNS and TLS problems.
- Understand timeouts and retries.
- Recognize rate limiting and server-side restrictions.
- Troubleshoot proxy configuration.
- Investigate slow or incomplete scans.
- Distinguish configuration problems from target-side problems.
- Build a repeatable troubleshooting workflow.

---

## 2. Start with a Systematic Diagnosis

When a scan fails, avoid changing several options simultaneously.

If you modify the timeout, proxy, threads, and wordlist at the same time, you may not know which change solved the problem.

Instead, follow a structured process.

### Recommended Troubleshooting Workflow

```text
Scan Problem
     |
     v
Check Target and Scope
     |
     v
Check DNS and Connectivity
     |
     v
Check HTTP/TLS Behavior
     |
     v
Check Authentication and Proxy
     |
     v
Check Timeout and Rate Limits
     |
     v
Check Dirsearch Configuration
     |
     v
Run a Small Controlled Test
     |
     v
Compare Results and Document
```

### First Diagnostic Questions

Before changing anything, ask:

1. Is the target correct?
2. Is the target reachable?
3. Does the problem occur with every path or only some paths?
4. Does the problem occur with another HTTP client?
5. Does the problem occur with a small wordlist?
6. Is a proxy involved?
7. Does the target respond differently after repeated requests?
8. Which request backend and runtime are being used?

These questions help narrow down the source of the problem.

---

## 3. Target and DNS Problems

A scan cannot work correctly if the target hostname cannot be resolved or the target address is incorrect.

### 3.1 Check DNS Resolution

Use:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

If DNS resolution fails, investigate:

- Incorrect hostname.
- DNS server availability.
- Local DNS configuration.
- VPN or network restrictions.
- Internal hostname resolution requirements.

For a local test environment, you can use:

```bash
nslookup localhost
```

### 3.2 Check Basic Connectivity

Try:

```bash
curl -I https://example.com
```

This sends an HTTP HEAD request and displays response headers when the request succeeds.

You can also test a local application:

```bash
curl -I http://127.0.0.1:8000
```

If the request fails, the problem may be outside Dirsearch.

For example:

- The application is not running.
- The port is incorrect.
- A firewall blocks the connection.
- The target is unreachable from the current network.

### 3.3 Check the URL

A common mistake is using an incorrect URL.

Examples:

```text
http://example.com
https://example.com
https://example.com/app/
```

These targets may behave differently.

Check:

- Scheme.
- Hostname.
- Port.
- Base path.
- Trailing slash.
- Virtual-host requirements.

Do not assume that the root URL and an application subdirectory are equivalent.

---

## 4. Connection Errors

Connection failures can happen before Dirsearch receives an HTTP response.

Common examples include:

| Error category | Possible cause |
|---|---|
| Connection refused | No service listening on the destination port |
| Connection timeout | Server or network does not respond in time |
| DNS resolution failure | Hostname cannot be resolved |
| Connection reset | Remote endpoint or intermediary closes the connection |
| Network unreachable | Routing or network connectivity problem |
| TLS handshake failure | TLS negotiation cannot complete |

### 4.1 Connection Refused

Example:

```text
Connection refused
```

Possible causes:

- The web server is stopped.
- The destination port is incorrect.
- The service listens on a different interface.
- A firewall actively rejects the connection.

For a local service, inspect whether the application is running and listening on the expected port.

### 4.2 Connection Timeout

Example:

```text
Connection timed out
```

Possible causes:

- Network latency.
- Unreachable target.
- Firewall filtering.
- Overloaded server.
- Proxy connectivity problems.

Do not immediately increase the timeout to a very large value.

First determine whether the target is reachable at all.

### 4.3 Connection Reset

A connection reset may indicate that the remote server or an intermediary terminated the connection.

Possible reasons include:

- Server overload.
- Network instability.
- Proxy interruption.
- Connection limits.
- Security controls.

Compare a small number of controlled requests before changing concurrency.

---

## 5. Timeout and Retry Configuration

Dirsearch provides options to control request timing and retries.

### 5.1 Timeout

Use:

```bash
--timeout 10
```

This configures the connection timeout value.

A timeout that is too short can cause failures against slower services.

A timeout that is unnecessarily long can make an already unreliable scan take much longer.

Choose a value appropriate for the target and network conditions.

### 5.2 Retries

Use:

```bash
--retries 2
```

Retries allow failed requests to be attempted again.

However, retries also increase the total number of requests.

For example, a large scan with repeated failures can take significantly longer when retries are configured aggressively.

### 5.3 A Controlled Diagnostic Example

For an authorized local or test environment:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --timeout 10 \
    --retries 1
```

Start with a small wordlist and observe the behavior.

Do not assume that increasing retries always improves scan reliability.

---

## 6. Rate Limiting and HTTP 429

Rate limiting is one of the most common causes of inconsistent scan behavior.

A server may restrict the number of requests accepted within a particular time window.

### 6.1 Understanding HTTP 429

HTTP status code:

```text
429 Too Many Requests
```

It indicates that the server is limiting requests.

Possible effects include:

- Increasing numbers of 429 responses.
- Temporary request rejection.
- Inconsistent response times.
- Incomplete discovery results.
- Temporary restrictions on the client.

Some servers also provide a `Retry-After` response header.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

This communicates that the client should wait before making further requests.

### 6.2 Reduce Request Pressure

Dirsearch provides:

```bash
--max-rate 5
```

This limits the maximum request rate.

It also provides:

```bash
--delay 1
```

This introduces a delay between requests.

For a controlled diagnostic test:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --max-rate 5 \
    --delay 1
```

Use conservative settings and follow the target owner's rate limits.

### 6.3 Skipping Targets Based on Status Codes

When scanning a URL list, Dirsearch supports:

```bash
--skip-on-status 429
```

This can skip a target after the specified status is encountered.

It is useful when scanning multiple authorized targets and one target begins rejecting requests.

It does not resolve the underlying rate limit.

### 6.4 Important Operational Rule

When a target returns repeated 429 responses:

1. Stop or pause the scan.
2. Review the target's rate limits.
3. Check whether the server requests a waiting period.
4. Reduce request pressure if permitted.
5. Resume only when authorized and appropriate.

Do not treat rate limiting as an obstacle to bypass.

---

## 7. Concurrency and Performance Problems

A scan can become slow or unstable when too many requests are active.

Dirsearch supports multiple runtime and request-engine configurations.

### 7.1 Asynchronous Runtime

On supported Python versions, asynchronous mode is the default runtime.

It uses coroutines for concurrent requests.

### 7.2 Synchronous Runtime

The legacy synchronous Python stack can be selected with:

```bash
--sync
```

This is useful for compatibility testing and performance comparisons.

### 7.3 Native Request Backend

Dirsearch also provides a Rust native request backend:

```bash
--request-backend native
```

The native backend has its own scheduler.

It cannot be combined with `--async` because the native backend manages its own scheduling.

### 7.4 Understanding Threads

The option:

```bash
-t 20
```

or:

```bash
--threads 20
```

controls the number of separate brute-force processes.

Do not assume this option directly controls the asynchronous scheduler.

The behavior depends on the selected runtime and request backend.

### 7.5 Diagnose Performance Problems

If a scan is slow:

1. Check whether the target responds quickly to a normal request.
2. Use a smaller wordlist.
3. Check whether DNS resolution is slow.
4. Check whether a proxy is involved.
5. Review timeout and retry settings.
6. Observe whether the server is rate limiting requests.
7. Compare supported runtime configurations in a controlled environment.

Increasing concurrency is not always the correct solution.

A slower but stable scan can produce more reliable results than an aggressive scan that overloads the target.

---

## 8. Proxy Problems

A proxy introduces another network component between Dirsearch and the target.

If the proxy is misconfigured or unavailable, requests may fail even when the target itself is reachable.

### 8.1 Basic Proxy Configuration

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --proxy http://127.0.0.1:8080
```

This example assumes a proxy is listening on the specified address and port.

### 8.2 Common Proxy Problems

| Problem | Possible explanation |
|---|---|
| Connection refused | Proxy is not listening |
| Authentication failure | Proxy credentials are incorrect |
| Timeout | Proxy cannot reach the destination |
| TLS error | HTTPS interception or certificate configuration problem |
| Unexpected response | Proxy returns its own error page |

### 8.3 Test the Proxy Independently

Use an HTTP client to verify the proxy:

```bash
curl -x http://127.0.0.1:8080 \
    -I http://127.0.0.1:8000
```

If this request fails, investigate the proxy before changing Dirsearch options.

### 8.4 Proxy Compatibility

Dirsearch supports HTTP and SOCKS proxies.

Supported proxy behavior depends on the selected request engine.

According to the current usage documentation:

| Request engine | SOCKS support |
|---|---|
| Threaded Python | SOCKS4, SOCKS4a, SOCKS5, SOCKS5h |
| Async Python | SOCKS5, SOCKS5h |
| Native | SOCKS4, SOCKS4a, SOCKS5, SOCKS5h |

Authentication capabilities also differ between engines.

When a proxy works in one runtime but fails in another, check the documented compatibility before assuming the proxy itself is broken.

---

## 9. TLS and Certificate Errors

HTTPS connections require successful TLS negotiation.

A scan may fail because of:

- Expired certificates.
- Untrusted certificate authorities.
- Hostname mismatch.
- Incomplete certificate chains.
- TLS configuration incompatibility.
- Interception by a proxy.

### 9.1 Test the HTTPS Endpoint

Use:

```bash
curl -Iv https://example.com
```

This provides detailed connection and TLS information.

### 9.2 Check the Certificate

You can inspect the certificate with:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com
```

The `-servername` option supplies the hostname for Server Name Indication.

### 9.3 Avoid Disabling Certificate Verification as a First Response

Disabling certificate verification can hide a real trust problem.

Before changing TLS verification settings:

1. Check the certificate validity.
2. Verify the hostname.
3. Inspect the certificate chain.
4. Check whether a proxy is intercepting HTTPS.
5. Confirm whether the target uses an internal certificate authority.

Only use weakened TLS verification in a controlled environment where the risk is understood and authorized.

---

## 10. Authentication Problems

A scan may produce unexpected results because the target requires authentication.

Common symptoms include:

- Repeated HTTP 401 responses.
- Redirects to a login page.
- HTTP 403 responses.
- Different results between browser and Dirsearch.

### 10.1 Basic Authentication

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --auth admin:password \
    --auth-type basic
```

Use only credentials you are authorized to test.

### 10.2 Cookie-Based Authentication

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --cookie "session=YOUR_AUTHORIZED_SESSION"
```

### 10.3 Compare Browser and Scanner Requests

If a path works in a browser but not in Dirsearch, compare:

- Authentication cookies.
- Authorization headers.
- User-Agent.
- HTTP method.
- Request body.
- Redirect behavior.
- Required custom headers.

Do not assume that a browser and Dirsearch are sending identical requests.

Never publish session cookies or credentials in logs, screenshots, or public reports.

---

## 11. Wordlist and Configuration Problems

Not every failed scan is caused by networking.

The wordlist or configuration may be incorrect.

### 11.1 Wordlist File Does Not Exist

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w missing-wordlist.txt
```

Check:

- File path.
- File permissions.
- Working directory.
- Filename spelling.

### 11.2 Wordlist Is Empty

An empty or very small wordlist may produce few results.

Inspect it:

```bash
wc -l wordlist.txt
```

Preview its contents:

```bash
head wordlist.txt
```

### 11.3 Incorrect Extensions

Example:

```bash
-e php,html,js
```

If the application uses another technology, the selected extensions may be irrelevant.

Choose wordlists and extensions based on authorized target information.

### 11.4 Configuration File Problems

Dirsearch uses `config.ini` from the project directory by default.

You can select a different configuration file with:

```bash
--config custom.ini
```

The `DIRSEARCH_CONFIG` environment variable can also select a configuration file.

When behavior differs from expectations:

1. Inspect the active configuration.
2. Check whether a custom configuration is being loaded.
3. Compare settings with the documented defaults.
4. Test with a minimal configuration.

Do not assume that command-line options are the only source of configuration.

---

## 12. Filtering Problems

A scan may complete successfully while producing no visible findings.

This does not necessarily mean that no resources were discovered.

The filtering configuration may be excluding the results.

### 12.1 Status Code Filters

Example:

```bash
-i 200
```

This includes only the specified status code.

If the target returns 301, 302, or 403 responses, they may not appear in the output.

### 12.2 Response Size Filters

Example:

```bash
--exclude-sizes 1200B
```

This excludes responses with the specified size.

A valid resource could have the same size as a generic error response.

### 12.3 Text and Regex Filters

Example:

```bash
--exclude-text "Page not found"
```

An overly broad exclusion pattern can hide legitimate results.

### 12.4 Diagnostic Approach

If results unexpectedly disappear:

1. Review all include and exclude filters.
2. Check wildcard and soft-404 calibration.
3. Run a small controlled test with simpler filtering.
4. Compare the outputs.
5. Reintroduce filters individually.

Filtering should be investigated before assuming that the target has no discoverable paths.

---

## 13. Raw Request and HTTP Method Problems

Some applications require specific request formats.

A scan may behave differently when using GET, POST, or a raw HTTP request.

### 13.1 Check the HTTP Method

Dirsearch supports:

```bash
-m GET
```

and:

```bash
-m POST
```

A target may respond differently depending on the method.

### 13.2 Check Request Bodies

Example:

```bash
-m POST -d "username=test&active=true"
```

For a body stored in a file:

```bash
-m POST --data-file body.txt
```

Remember that `--data-file` supplies a request body, not a complete HTTP request.

### 13.3 Raw HTTP Requests

Use:

```bash
--raw request.txt
```

A raw request file contains the complete HTTP request line, headers, and body.

If Dirsearch cannot infer the scheme, specify it with:

```bash
--scheme https
```

When debugging raw requests, inspect the request file carefully for:

- Incorrect request line.
- Missing Host header.
- Incorrect content type.
- Unexpected line endings.
- Incorrect body.
- Missing authentication information.

---

## 14. Interrupted or Incomplete Scans

A scan may be interrupted by:

- Manual cancellation.
- Terminal closure.
- System shutdown.
- Network interruption.
- Process termination.
- Runtime errors.

Dirsearch supports scan sessions and resuming.

### 14.1 List Available Sessions

```bash
python3 dirsearch.py --list-sessions
```

### 14.2 Select a Session

```bash
python3 dirsearch.py -s SESSION_NAME
```

### 14.3 Pause and Save Progress

When supported by the current scan workflow, pressing:

```text
CTRL+C
```

allows Dirsearch to pause and present session-related options.

The exact available choices depend on the current runtime and scan state.

Before restarting a large scan, check whether a saved session can be resumed.

### 14.4 Incomplete Reports

Current Dirsearch documentation describes recovery journals for JSON, XML, and HTML reports.

These journals are stored beside the output while a scan is active.

If an interruption leaves a hidden journal, reusing the same output path can recover pending results.

Do not delete report-related files before checking whether they contain recoverable data.

---

## 15. Backend-Specific Troubleshooting

Dirsearch currently supports different execution paths.

A problem that appears in one backend may not reproduce in another.

### 15.1 Identify the Runtime

On supported Python versions, asynchronous mode is the default.

You can explicitly select the synchronous Python stack:

```bash
--sync
```

### 15.2 Test the Native Backend

For supported scans:

```bash
--request-backend native
```

The native backend has its own scheduler and cannot be combined with `--async`.

### 15.3 Compare Carefully

When comparing backends:

- Use the same target.
- Use the same small wordlist.
- Keep authentication identical.
- Keep proxy configuration consistent.
- Compare response status and content.
- Record the runtime used.

Do not compare results from different configurations as if they were identical experiments.

If a problem only occurs in one backend, document that observation and consult the relevant version's issues and changelog.

---

## 16. Troubleshooting Checklist

Use this checklist before declaring a scan broken.

### Target and Network

- [ ] Target URL is correct.
- [ ] DNS resolution works.
- [ ] Target port is reachable.
- [ ] Web application is running.
- [ ] Network restrictions have been checked.

### HTTP and TLS

- [ ] HTTP request succeeds independently.
- [ ] Correct scheme is used.
- [ ] TLS certificate has been inspected.
- [ ] Redirect behavior is understood.
- [ ] Required HTTP method is selected.

### Authentication and Proxy

- [ ] Credentials are valid and authorized.
- [ ] Required cookies and headers are supplied.
- [ ] Proxy is reachable.
- [ ] Proxy authentication is correct.
- [ ] Proxy compatibility with the selected backend is verified.

### Performance

- [ ] Timeout is reasonable.
- [ ] Retry count is appropriate.
- [ ] Request rate respects target limits.
- [ ] Concurrency is appropriate.
- [ ] Server-side rate limiting has been considered.

### Dirsearch Configuration

- [ ] Wordlist exists and contains entries.
- [ ] Extensions are appropriate.
- [ ] Configuration file is understood.
- [ ] Filters are not hiding results.
- [ ] Runtime and backend are known.

### Reports and Sessions

- [ ] Output path is correct.
- [ ] Report file is valid.
- [ ] Existing sessions have been checked.
- [ ] Interrupted report recovery has been considered.

---

## 17. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Diagnose a Connection Problem

**Objective:** Identify whether a problem originates from the target or Dirsearch.

Use a local test application.

Run:

```bash
curl -I http://127.0.0.1:8000
```

Then run:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt
```

Tasks:

1. Compare the behavior of both tools.
2. Identify whether the target is reachable.
3. Record any connection errors.
4. Explain whether the issue is likely target-side or scanner-side.

### Lab 02 — Investigate a Slow Scan

Run a small scan with conservative settings:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --timeout 10 \
    --retries 1 \
    --max-rate 5
```

Tasks:

1. Observe scan duration.
2. Check for failed requests.
3. Compare response times.
4. Explain how timeout and retry settings affect the scan.

### Lab 03 — Diagnose a Proxy Problem

If you have an authorized local proxy, test it independently:

```bash
curl -x http://127.0.0.1:8080 \
    -I http://127.0.0.1:8000
```

Then use it with Dirsearch:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w wordlist.txt \
    --proxy http://127.0.0.1:8080
```

Tasks:

1. Confirm that the proxy is listening.
2. Test connectivity through the proxy.
3. Compare the results with a direct request.
4. Identify any proxy-specific errors.

### Lab 04 — Build a Troubleshooting Report

Create a Markdown report containing:

```text
Troubleshooting Report
----------------------

Target:
Dirsearch Version:
Python Version:
Runtime:
Request Backend:

Observed Problem:

Diagnostic Steps:

Root Cause:

Applied Solution:

Final Result:

Lessons Learned:
```

Do not include passwords, session cookies, private keys, or other secrets.

---

## 18. Knowledge Check

**Question 1:** What should you check first when Dirsearch cannot connect to a target?

A. Increase the wordlist size.  
B. Verify the target URL and basic connectivity.  
C. Enable recursion.  
D. Change all response filters.

**Question 2:** What does HTTP 429 generally indicate?

A. Resource permanently deleted.  
B. Authentication succeeded.  
C. Too many requests or rate limiting.  
D. DNS resolution failed.

**Question 3:** Which option limits the maximum request rate?

A. `--max-rate`  
B. `--max-recursion-depth`  
C. `--save-response`  
D. `--exclude-text`

**Question 4:** What does `--sync` select?

A. Native Rust backend.  
B. Legacy synchronous Python request stack.  
C. JSON report generation.  
D. Proxy authentication.

**Question 5:** Why should you test a proxy independently?

A. To increase the wordlist size.  
B. To determine whether the proxy itself is causing the failure.  
C. To disable HTTP status codes.  
D. To remove duplicate paths.

**Question 6:** What should you investigate when a scan completes but no findings appear?

A. Whether filters or calibration are excluding responses.  
B. Whether the operating system has a graphical interface.  
C. Whether the wordlist contains uppercase letters only.  
D. Whether the target supports FTP.

---

## 19. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Confirm the target and network before changing scanner settings. |
| 2 | C | HTTP 429 indicates rate limiting. |
| 3 | A | `--max-rate` controls the maximum request rate. |
| 4 | B | `--sync` selects the synchronous Python stack. |
| 5 | B | Independent testing separates proxy problems from scanner problems. |
| 6 | A | Filters and calibration can affect visible findings. |

---

## 20. Key Takeaways

- Troubleshooting should follow a systematic process.
- Verify the target and network before changing scanner settings.
- DNS, connection, TLS, and proxy errors have different causes.
- Timeouts and retries should be configured according to actual network conditions.
- HTTP 429 indicates rate limiting and should be handled responsibly.
- Increasing concurrency does not always improve performance.
- Runtime and request backend compatibility matter.
- Authentication and request differences can explain inconsistent results.
- Filters can hide findings even when the scan completes.
- Sessions and report recovery can help preserve interrupted work.
- Record diagnostic steps so that problems can be reproduced and understood.

---

## 21. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Python — asyncio Documentation](https://docs.python.org/3/library/asyncio.html)
- [curl — Official Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>