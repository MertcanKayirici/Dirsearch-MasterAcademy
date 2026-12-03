# Lab 24 — Timeout and Connection Errors

## 1. Lab Overview

In this lab, you will learn how to identify and troubleshoot connection problems that can affect Dirsearch scans.

A content discovery scan depends on successful communication between the scanner and the target web server. If the connection cannot be established or the server does not respond in time, requests may fail.

Common problems include:

- Connection timeouts.
- Connection refused errors.
- DNS resolution failures.
- Connection resets.
- TLS and SSL errors.
- Temporary network interruptions.
- Server-side availability problems.

Dirsearch provides the `--timeout` option to configure the connection timeout.

You will also use `curl`, Python training servers, and controlled failure scenarios to understand where connection problems originate.

In this lab, you will:

- Understand HTTP connection failures.
- Learn how connection timeouts work.
- Configure `--timeout`.
- Identify connection refused errors.
- Investigate DNS resolution failures.
- Understand connection resets.
- Recognize TLS-related errors.
- Distinguish client-side, network-side, and server-side problems.
- Build a practical troubleshooting workflow.

**Difficulty:** Intermediate

**Estimated Time:** 45–60 minutes

**Target:** Local training applications and controlled connection tests

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 22 — Thread Configuration
- Lab 23 — Rate Limit and Retry Handling

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what a connection timeout is.
2. Understand the purpose of `--timeout`.
3. Configure different timeout values.
4. Recognize connection refused errors.
5. Identify DNS resolution problems.
6. Understand connection resets.
7. Recognize common TLS-related failures.
8. Distinguish a slow server from an unreachable server.
9. Understand how retries interact with connection failures.
10. Troubleshoot common Dirsearch connection problems.

---

## 3. Understanding the HTTP Connection Lifecycle

Before investigating connection errors, understand the basic communication process.

When Dirsearch sends an HTTP request, several operations may occur.

```text
Dirsearch
    |
    v
DNS Resolution
    |
    v
TCP Connection
    |
    v
TLS Handshake (HTTPS)
    |
    v
HTTP Request
    |
    v
Server Processing
    |
    v
HTTP Response
    |
    v
Dirsearch Processes Result
```

Not every request uses every stage.

For example:

- A request to an IP address may not require DNS resolution.
- An HTTP request does not require a TLS handshake.
- An HTTPS request normally requires TLS negotiation before HTTP communication.

A failure at any stage can prevent Dirsearch from receiving a usable response.

### Connection Stages and Possible Errors

| Stage | Possible Problem |
|---|---|
| DNS resolution | Hostname cannot be resolved. |
| TCP connection | Connection refused or connection timeout. |
| TLS handshake | Certificate or protocol error. |
| HTTP request | Server rejects or closes the request. |
| Server processing | Server responds too slowly. |
| Response transfer | Connection interrupted or reset. |

Understanding the stage where a failure occurs makes troubleshooting easier.

---

## 4. Understanding Connection Timeouts

A connection timeout occurs when a network operation does not complete within the configured time limit.

For example, imagine Dirsearch sends a request to a server that takes too long to respond.

```text
Request Sent
     |
     v
Waiting for Response
     |
     v
Timeout Limit Reached
     |
     v
Request Fails
```

A timeout helps prevent the scanner from waiting indefinitely for an unresponsive endpoint.

### Why Are Timeouts Important?

Without reasonable timeout settings:

- Slow endpoints may delay a scan.
- Unresponsive services may consume time.
- Network problems can make scans unpredictable.
- Large wordlists may take much longer to process.

### Important Distinction

A timeout is not necessarily evidence that the target is offline.

Possible explanations include:

- The server is overloaded.
- The network is slow.
- A firewall is dropping packets.
- The application is processing a request slowly.
- A proxy is not responding.
- The connection is being interrupted.

A timeout indicates that the operation did not complete within the configured period. It does not identify the root cause by itself.

---

## 5. Understanding Dirsearch `--timeout`

Dirsearch provides:

```text
--timeout
```

This option configures the connection timeout.

### Basic Syntax

```bash
--timeout SECONDS
```

### Example: 3-Second Timeout

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --timeout 3
```

### Example: 5-Second Timeout

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --timeout 5
```

### Example: 10-Second Timeout

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --timeout 10
```

### Comparing Timeout Values

| Configuration | Timeout |
|---|---:|
| `--timeout 2` | 2 seconds |
| `--timeout 3` | 3 seconds |
| `--timeout 5` | 5 seconds |
| `--timeout 10` | 10 seconds |

A shorter timeout can help prevent individual requests from waiting too long.

However, an unnecessarily short timeout may cause legitimate slow responses to be treated as failures.

A longer timeout allows more time for responses but can increase scan duration when endpoints are unresponsive.

### Choosing a Timeout

Consider:

- Expected server response time.
- Network latency.
- Whether the target is local or remote.
- Whether a proxy is involved.
- Whether the application performs expensive operations.

There is no universally correct timeout value.

---

## 6. Understanding Connection Refused

A connection refused error occurs when a connection attempt is actively rejected.

A common example is attempting to connect to a port where no service is listening.

Example:

```text
Connection refused
```

### Common Causes

- The web server is not running.
- The target port is incorrect.
- The application listens on a different interface.
- A firewall or network device actively rejects the connection.
- The service has stopped unexpectedly.

### Example

Suppose your application is expected to run at:

```text
http://127.0.0.1:8000/
```

But the server is not running.

A connection attempt to that address and port may fail with a connection refused error.

### Connection Refused vs. Timeout

| Characteristic | Connection Refused | Connection Timeout |
|---|---|---|
| Connection attempt | Actively rejected | Does not complete in time |
| Common cause | No service listening | Dropped traffic or unresponsive network |
| Typical behavior | Failure occurs quickly | Waits until timeout |
| First investigation | Check listening service | Check network and server response |

These are different failure conditions and should not be treated as identical.

---

## 7. Understanding DNS Resolution Failures

DNS translates hostnames into IP addresses.

For example:

```text
example.com
```

must be resolved to an IP address before a normal hostname-based connection can be established.

A DNS resolution failure means the hostname could not be resolved successfully.

### Common Causes

- Typographical errors in the hostname.
- Incorrect DNS configuration.
- DNS server unavailable.
- Missing DNS records.
- Temporary resolver problems.
- Invalid or nonexistent domain names.

### Example Error

```text
Name or service not known
```

Other environments may report:

```text
Temporary failure in name resolution
```

### Important

A DNS failure does not automatically mean that the web application is offline.

The problem may occur before Dirsearch even attempts to establish a TCP connection.

### DNS Troubleshooting Commands

Linux:

```bash
getent hosts example.com
```

Or:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

Windows PowerShell:

```powershell
Resolve-DnsName example.com
```

Use a hostname you are authorized to test.

---

## 8. Understanding Connection Reset

A connection reset occurs when an established connection is unexpectedly terminated.

A common error message is:

```text
Connection reset by peer
```

This usually means that the remote side, or a network device between the endpoints, forcibly closed the connection.

### Common Causes

- The server process terminates unexpectedly.
- The application closes connections under load.
- A firewall interrupts the connection.
- A proxy terminates the connection.
- The server rejects a request or connection pattern.
- Network instability interrupts communication.

### Connection Reset vs. Connection Refused

| Characteristic | Connection Refused | Connection Reset |
|---|---|---|
| Connection state | Connection establishment rejected | Existing connection terminated unexpectedly |
| Typical situation | No service listening | Connection was established or in progress |
| Possible cause | Incorrect port or stopped service | Server or network interruption |
| Troubleshooting | Check listener and port | Inspect server logs and network path |

### Important

A connection reset does not always originate from the application itself.

A firewall, reverse proxy, load balancer, or other network component may be responsible.

---

## 9. Understanding TLS and SSL Errors

HTTPS uses TLS to secure communication between a client and a server.

Before normal HTTP communication can proceed, the client and server perform a TLS handshake.

TLS-related problems can prevent the HTTP request from completing.

### Common TLS Problems

| Problem | Description |
|---|---|
| Certificate expired | The certificate is outside its validity period. |
| Certificate hostname mismatch | The certificate does not match the requested hostname. |
| Untrusted certificate | The certificate chain cannot be verified. |
| Unsupported protocol | Client and server cannot agree on a supported TLS version. |
| Handshake failure | TLS negotiation does not complete successfully. |

### Inspect a Certificate with OpenSSL

For an HTTPS service you are authorized to inspect:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

This can help you inspect:

- Certificate details.
- Certificate chain.
- TLS negotiation.
- Handshake errors.

### Inspect HTTPS with curl

```bash
curl -v https://example.com/
```

The verbose output provides information about connection establishment and TLS negotiation.

### Important

Do not disable certificate verification simply to hide a TLS problem.

First determine whether the issue is:

- A certificate trust problem.
- A hostname mismatch.
- A TLS compatibility problem.
- A server configuration problem.

A successful connection with certificate verification disabled does not prove that the original TLS configuration is correct.

---

## 10. Prepare the Training Environment

In this section, you will create a local server with endpoints that respond at different speeds.

The server will provide:

- A normal endpoint.
- A slow endpoint.
- A health endpoint.
- A simple information endpoint.
- Request logging.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/timeout-lab
cd ~/dirsearch-labs/timeout-lab
```

Create:

```text
timeout_server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import time


class TimeoutHandler(BaseHTTPRequestHandler):

    def do_GET(self):

        path = self.path.split("?")[0]

        if path == "/slow/":
            delay = 4

        elif path == "/very-slow/":
            delay = 8

        else:
            delay = 0

        print(
            f"[REQUEST] {path} | "
            f"Delay: {delay} seconds"
        )

        if delay:
            time.sleep(delay)

        if path == "/health/":
            status = 200
            message = "Application is healthy."

        elif path == "/about/":
            status = 200
            message = "Timeout Lab Training Application."

        elif path == "/slow/":
            status = 200
            message = "Slow endpoint completed."

        elif path == "/very-slow/":
            status = 200
            message = "Very slow endpoint completed."

        else:
            status = 404
            message = "Resource not found."

        body = message.encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        try:
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError):
            print(
                f"[CLIENT DISCONNECTED] {path}"
            )

    def log_message(self, format, *args):
        return


server = ThreadingHTTPServer(
    ("127.0.0.1", 8000),
    TimeoutHandler
)

print("Timeout training server running.")
print("Target: http://127.0.0.1:8000/")

server.serve_forever()
```

### Understanding the Endpoints

| Endpoint | Response | Simulated Delay |
|---|---:|---:|
| `/health/` | 200 | None |
| `/about/` | 200 | None |
| `/slow/` | 200 | 4 seconds |
| `/very-slow/` | 200 | 8 seconds |
| Other paths | 404 | None |

The server deliberately delays two endpoints to simulate slow responses.

---

## 11. Start the Training Server

Start the server:

```bash
cd ~/dirsearch-labs/timeout-lab
python3 timeout_server.py
```

Keep the server running.

Target:

```text
http://127.0.0.1:8000/
```

Open another terminal.

Test the normal endpoint:

```bash
curl -i http://127.0.0.1:8000/health/
```

Test the slow endpoint:

```bash
curl -i http://127.0.0.1:8000/slow/
```

Test the very slow endpoint:

```bash
curl -i http://127.0.0.1:8000/very-slow/
```

Observe the time required for each request.

### Measure Response Time with curl

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nTime: %{time_total}s\n" \
  http://127.0.0.1:8000/slow/
```

For the very slow endpoint:

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nTime: %{time_total}s\n" \
  http://127.0.0.1:8000/very-slow/
```

Record the results.

| Endpoint | Expected Delay | Measured Time |
|---|---:|---:|
| `/health/` | None | |
| `/slow/` | 4 seconds | |
| `/very-slow/` | 8 seconds | |

---

## 12. Prepare a Wordlist

Create:

```text
timeout-wordlist.txt
```

Add:

```text
health/
about/
slow/
very-slow/
admin/
api/
backup/
config/
dashboard/
login/
profile/
robots.txt
settings/
status/
users/
uploads/
```

Inspect the file:

```bash
cat ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt
```

The wordlist contains 16 candidates.

---

## 13. Exercise 1 — Run a Scan with a Longer Timeout

Start with a timeout that allows the slow endpoints to respond.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 10
```

Observe:

- Which endpoints return HTTP 200.
- Which endpoints return HTTP 404.
- Whether the slow endpoints complete successfully.
- Total scan duration.
- Any connection errors.

### Record Your Findings

| Observation | Result |
|---|---|
| Timeout | 10 seconds |
| `/health/` | |
| `/slow/` | |
| `/very-slow/` | |
| Total scan duration | |
| Connection errors | |

### Questions

1. Did the slow endpoints return responses?
2. Why did the longer timeout allow more time for responses?
3. Did the scan take longer than a scan containing only fast endpoints?
4. Why can a longer timeout increase scan duration?

---

## 14. Exercise 2 — Run a Scan with a Shorter Timeout

Now reduce the timeout.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 2
```

Observe the terminal output and server logs.

The `/slow/` and `/very-slow/` endpoints intentionally wait longer than two seconds.

You may observe timeout-related errors or incomplete responses.

### Record Your Findings

| Observation | Result |
|---|---|
| Timeout | 2 seconds |
| `/health/` | |
| `/slow/` | |
| `/very-slow/` | |
| Timeout-related errors | |
| Total scan duration | |

### Questions

1. What changed compared with the previous exercise?
2. Why might the slow endpoints fail to complete?
3. Does a timeout prove that the endpoint does not exist?
4. What could happen if the timeout is too short for a real application?

**Important:** The configured timeout applies to connection operations according to the selected request backend. Do not assume it is always an exact upper bound on the total time required for every complete HTTP transaction.

---

## 15. Exercise 3 — Compare Timeout Configurations

Repeat the same scan with different timeout values.

### Test A — 1 Second

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 1
```

### Test B — 3 Seconds

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 3
```

### Test C — 5 Seconds

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 5
```

### Test D — 10 Seconds

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 10
```

### Record Your Findings

| Timeout | `/slow/` | `/very-slow/` | Scan Duration |
|---:|---|---|---|
| 1 second | | | |
| 3 seconds | | | |
| 5 seconds | | | |
| 10 seconds | | | |

### Analysis

Explain:

- Why a one-second timeout may be too short.
- Why a five-second timeout may allow `/slow/` to complete.
- Why `/very-slow/` may still take longer.
- How timeout selection affects scan reliability.

---

## 16. Exercise 4 — Investigate Connection Refused

Stop the training server:

```text
CTRL+C
```

Now attempt to access the target:

```bash
curl -v http://127.0.0.1:8000/
```

Because the server is no longer listening, the connection attempt should fail.

Now run Dirsearch:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 3
```

Observe the error.

### Tasks

1. Identify the connection error.
2. Explain why the connection failed.
3. Confirm that the server is not running.
4. Restart the server.
5. Verify that the target becomes reachable again.

### Useful Commands

Linux:

```bash
ss -lntp
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8000 -ErrorAction SilentlyContinue
```

These commands help you inspect listening TCP ports.

### Questions

1. Why did the connection fail?
2. What is the difference between a stopped service and a slow service?
3. Why is checking the listening port useful?

---

## 17. Exercise 5 — Investigate DNS Resolution Failure

DNS resolution occurs before a normal hostname-based connection can be established.

Use the reserved `.invalid` domain for a controlled invalid-hostname test:

```bash
getent hosts dirsearch-lab.invalid
```

Or:

```bash
nslookup dirsearch-lab.invalid
```

The hostname is reserved for invalid-domain examples and should not resolve to a normal public service.

Now try a Dirsearch command:

```bash
python3 dirsearch.py \
  -u http://dirsearch-lab.invalid/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 3
```

Observe the error output.

### Tasks

- Identify the DNS-related error.
- Explain why the HTTP request cannot proceed normally.
- Distinguish DNS failure from connection refused.
- Explain why changing the timeout does not repair a nonexistent DNS record.

### Questions

1. At which connection stage did the failure occur?
2. Why is this different from a server returning HTTP 404?
3. What tools can help investigate DNS problems?

---

## 18. Exercise 6 — Understand Connection Reset

A connection reset happens when an established or in-progress connection is unexpectedly terminated.

You can inspect connection behavior with curl:

```bash
curl -v http://127.0.0.1:8000/health/
```

Observe:

- Connection establishment.
- Request transmission.
- Response headers.
- Connection closure.

For an additional controlled observation, stop the training server while a request is being processed.

1. Restart the training server.
2. Open a second terminal.
3. Run:

```bash
curl -v http://127.0.0.1:8000/very-slow/
```

4. While the request is waiting, stop the server with `CTRL+C`.
5. Observe the client-side error.

Depending on the operating system and timing, the client may report a connection reset, an empty response, or another connection failure.

### Questions

1. What happened to the connection?
2. Why can the exact error message differ between operating systems?
3. Why should you inspect both client output and server logs?

**Important:** This exercise demonstrates an interrupted connection. It does not guarantee that every environment will report the exact message `Connection reset by peer`.

---

## 19. Exercise 7 — Investigate TLS Errors

TLS errors occur during secure connection establishment or certificate validation.

For this exercise, inspect a trusted HTTPS service that you are authorized to access.

Use:

```bash
curl -v https://example.com/
```

Inspect the verbose output for:

- DNS resolution.
- TCP connection.
- TLS handshake.
- Certificate information.
- HTTP response.

You can also inspect the certificate using:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

### Tasks

1. Identify where TLS negotiation occurs.
2. Find the certificate information in the output.
3. Explain what certificate validation does.
4. Identify a possible hostname mismatch.
5. Explain why TLS errors are different from HTTP 404 responses.

### Questions

1. Can an HTTP request be processed if the HTTPS handshake fails?
2. Why does a valid certificate matter?
3. Why should certificate verification not be disabled as a default troubleshooting step?

---

## 20. Exercise 8 — Combine Timeout and Retry Settings

Timeout and retry settings can be used together.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/timeout-lab/timeout-wordlist.txt \
  --timeout 3 \
  --retries 1
```

This configuration:

- Sets a three-second connection timeout.
- Allows one retry for eligible failures.

### Understanding the Behavior

Conceptually:

```text
Request
   |
   v
Connection or Request Failure
   |
   v
Retry Eligible?
   |
   +---- No ----> Request Ends
   |
   +---- Yes
          |
          v
     Retry Attempt
          |
          v
       New Result
```

The actual retry behavior depends on the failure type and request backend.

### Tasks

1. Run the command.
2. Observe the server logs.
3. Identify any repeated requests.
4. Compare the results with a scan using `--retries 0`.
5. Explain whether retrying improved the result.

### Questions

1. What does `--timeout 3` control?
2. What does `--retries 1` control?
3. Why can combining timeout and retries increase scan duration?
4. Why should you investigate persistent connection failures instead of repeatedly retrying them?

---

## 21. Troubleshooting Workflow

When a Dirsearch scan encounters connection errors, follow a structured troubleshooting process.

### Step 1 — Verify the Target

Check:

- Is the URL correct?
- Is the protocol correct?
- Is the hostname correct?
- Is the port correct?
- Is the target within your authorized scope?

### Step 2 — Verify DNS

For hostname-based targets:

```bash
getent hosts example.com
```

Or:

```bash
nslookup example.com
```

If DNS resolution fails, investigate the hostname and DNS configuration.

### Step 3 — Verify the Service

For local services:

```bash
ss -lntp
```

For a specific HTTP endpoint:

```bash
curl -v http://127.0.0.1:8000/
```

Check whether the service is listening and accepting connections.

### Step 4 — Inspect the HTTP Response

Use:

```bash
curl -i http://127.0.0.1:8000/
```

Look for:

- HTTP status code.
- Response headers.
- Server response.
- Redirects.
- Connection errors.

### Step 5 — Measure Response Time

Use:

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nTime: %{time_total}s\n" \
  http://127.0.0.1:8000/
```

Compare the measured response time with your configured timeout.

### Step 6 — Configure Dirsearch

Use a reasonable timeout:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --timeout 5
```

### Step 7 — Review Retry Behavior

If temporary failures are expected:

```bash
--retries 1
```

Do not increase retries without understanding the failure.

### Step 8 — Review Logs

Inspect:

- Dirsearch terminal output.
- Application logs.
- Proxy logs, if applicable.
- DNS resolver output.
- Operating-system network information.

### Troubleshooting Decision Table

| Symptom | First Investigation |
|---|---|
| Connection refused | Check whether the service is listening. |
| Connection timeout | Inspect server availability, firewall, and network path. |
| DNS resolution failure | Verify hostname and DNS configuration. |
| Connection reset | Inspect server and intermediary network logs. |
| TLS handshake failure | Inspect certificate and TLS configuration. |
| HTTP 404 | Verify the requested path and application routing. |
| HTTP 429 | Review rate limits and request pacing. |
| HTTP 500 | Investigate the server-side application error. |

---

## 22. Common Mistakes

| Mistake | Why It Is a Problem | Correct Approach |
|---|---|---|
| Assuming every timeout means the server is offline | The server may simply be slow. | Inspect response time and network behavior. |
| Setting an extremely short timeout | Legitimate slow responses may fail. | Choose a timeout appropriate for the target. |
| Setting an unnecessarily long timeout | Unresponsive endpoints can delay the scan. | Balance reliability and scan duration. |
| Confusing connection refused with timeout | They represent different connection failures. | Identify the actual error. |
| Ignoring DNS resolution | The request may never reach the server. | Verify hostname resolution first. |
| Treating HTTP 404 as a connection error | HTTP 404 is a valid HTTP response. | Distinguish HTTP responses from transport failures. |
| Increasing retries without investigation | Repeated failures may not improve. | Identify the underlying problem. |
| Disabling TLS verification immediately | Certificate problems may remain hidden. | Inspect the certificate and TLS configuration. |
| Ignoring proxy behavior | A proxy can introduce additional connection failures. | Compare direct and proxied connectivity when authorized. |
| Assuming every timeout is a total scan-time limit | Timeout and total scan duration are different concepts. | Interpret the option according to its connection behavior. |

---

## 23. Practical Exercises

### Exercise 1 — Understand Timeout Behavior

- [ ] Start the timeout training server.
- [ ] Test `/health/`.
- [ ] Test `/slow/`.
- [ ] Test `/very-slow/`.
- [ ] Measure response times with curl.
- [ ] Explain the purpose of `--timeout`.

### Exercise 2 — Compare Timeout Values

- [ ] Run with `--timeout 1`.
- [ ] Run with `--timeout 3`.
- [ ] Run with `--timeout 5`.
- [ ] Run with `--timeout 10`.
- [ ] Record the results.
- [ ] Explain how timeout configuration affects scan reliability.

### Exercise 3 — Investigate Connection Refused

- [ ] Stop the training server.
- [ ] Run curl against the stopped service.
- [ ] Run Dirsearch against the stopped service.
- [ ] Identify the connection error.
- [ ] Restart the service.
- [ ] Verify connectivity.

### Exercise 4 — Investigate DNS Failure

- [ ] Test the reserved `.invalid` hostname.
- [ ] Use `getent`, `nslookup`, or `Resolve-DnsName`.
- [ ] Run a controlled Dirsearch request.
- [ ] Identify the DNS error.
- [ ] Explain why the request cannot proceed normally.

### Exercise 5 — Investigate Connection Interruption

- [ ] Send a request to `/very-slow/`.
- [ ] Stop the server while the request is waiting.
- [ ] Observe the client-side error.
- [ ] Inspect the server output.
- [ ] Explain why the connection was interrupted.

### Exercise 6 — Build a Troubleshooting Report

Write a short report containing:

- Target URL.
- Connection error.
- Observed behavior.
- Relevant curl output.
- Dirsearch configuration.
- Possible root cause.
- Recommended next investigation.

---

## 24. Knowledge Check

**Q1.** What is a connection timeout?

**Q2.** What does `--timeout` configure?

**Q3.** Why can an unnecessarily short timeout produce incomplete discovery results?

**Q4.** What does connection refused usually indicate?

**Q5.** What is the difference between connection refused and connection timeout?

**Q6.** What is DNS resolution?

**Q7.** Why can a DNS failure prevent an HTTP request from being sent?

**Q8.** What does connection reset mean?

**Q9.** What is the difference between connection reset and connection refused?

**Q10.** What happens during a TLS handshake?

**Q11.** Why should certificate verification not be disabled by default?

**Q12.** How can curl help diagnose connection problems?

**Q13.** Why should you inspect server logs?

**Q14.** What is the relationship between `--timeout` and `--retries`?

**Q15.** Why is a timeout not proof that a resource does not exist?

---

## 25. Lab Completion Criteria

This lab is complete when:

- You understand the HTTP connection lifecycle.
- You can explain connection timeouts.
- You can configure `--timeout`.
- You can identify connection refused errors.
- You can investigate DNS resolution failures.
- You understand connection resets.
- You can recognize TLS-related errors.
- You can measure response time with curl.
- You can distinguish transport errors from HTTP status codes.
- You understand how retries interact with connection failures.
- You can follow a structured troubleshooting workflow.
- You can document connection problems and possible causes.

**Expected Result:** You can identify common connection problems, configure Dirsearch timeouts appropriately, and investigate failures using curl, server logs, and basic network diagnostic tools.

---

## 26. Next Lab

**Lab 25 — HTTP and SOCKS Proxy**

In the next lab, you will learn how to route Dirsearch requests through HTTP and SOCKS proxies.

Topics include:

- Understanding proxy servers.
- Understanding forward proxies.
- Configuring HTTP proxies.
- Configuring SOCKS4 and SOCKS5 proxies.
- Understanding SOCKS5h.
- Using proxy authentication.
- Loading multiple proxies from a file.
- Understanding proxy-related connection failures.
- Verifying traffic through a local proxy.

---

## 27. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [curl — Manual](https://curl.se/docs/manpage.html)
- [OpenSSL — s_client Documentation](https://docs.openssl.org/master/man1/openssl-s_client/)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>