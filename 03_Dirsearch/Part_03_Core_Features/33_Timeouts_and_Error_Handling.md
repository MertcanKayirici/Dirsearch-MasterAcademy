# Timeouts and Error Handling

## 1. Overview

During a web path discovery scan, Dirsearch communicates with a target through HTTP requests. Not every request will receive a response successfully.

Some requests may take too long, while others may fail because of network interruptions, connection problems, TLS errors, or server-side conditions.

Understanding timeouts and errors is essential for distinguishing between:

- A resource that does not exist.
- A server that is temporarily unavailable.
- A request that took too long.
- A connection that could not be established.
- A response that was received but could not be processed as expected.

This lesson explains how Dirsearch handles request timeouts and common failure scenarios.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain what a request timeout is.
- Configure the `--timeout` option.
- Understand how timeouts affect scan duration.
- Recognize common network and HTTP errors.
- Understand the relationship between timeouts and retries.
- Troubleshoot common connection problems.
- Distinguish request failures from negative discovery results.

## 3. What Is a Request Timeout?

A timeout is a limit on how long a program waits for an operation before treating it as unsuccessful.

Consider a request to:

```text
http://127.0.0.1:8080/admin
```

The client sends an HTTP request, but the server does not respond within the configured time.

Instead of waiting indefinitely, the client stops waiting after the timeout limit is reached.

### 3.1 Example

Imagine a request with a configured timeout of five seconds.

```text
0 seconds  → Request sent
1 second   → Waiting for response
2 seconds  → Waiting for response
3 seconds  → Waiting for response
4 seconds  → Waiting for response
5 seconds  → Timeout reached
```

The request did not produce a usable response within the configured limit.

This does not prove that the requested resource is missing.

The server might simply be slow or temporarily unavailable.

## 4. The `--timeout` Option

Dirsearch provides:

```bash
--timeout
```

This option controls the connection timeout.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 5
```

The example configures a timeout value of five seconds.

### 4.1 Why Configure a Timeout?

Timeout configuration is useful when:

- The target responds slowly.
- The network connection is unstable.
- Some requests take significantly longer than others.
- You need to avoid waiting excessively for unresponsive connections.
- You are testing a large number of targets within an authorized scope.

### 4.2 Choosing a Timeout Value

A very short timeout may cause requests to fail even when the server would eventually respond.

A very long timeout can make scans take considerably longer when connections are unresponsive.

Consider these general examples:

| Timeout | Possible use |
|---|---|
| 3 seconds | A responsive local or controlled environment |
| 5 seconds | A moderate starting point |
| 10 seconds | A target with slower response characteristics |
| 20 seconds | An environment where longer connection waits are expected |

These are illustrative values, not universal recommendations.

The appropriate setting depends on the target and network conditions.

## 5. Common Request and Connection Errors

A failed request can have several causes.

Understanding the category of failure helps you decide what to investigate.

### 5.1 Connection Refused

A connection-refused error generally means that the destination actively rejected the connection.

Possible causes:

- The web server is not running.
- The target port is incorrect.
- No service is listening on the destination port.
- A firewall or network component is rejecting the connection.

Example:

```text
Connection refused
```

Troubleshooting:

1. Verify the target address.
2. Verify the port.
3. Confirm that the web application is running.
4. Check whether the service is listening on the expected interface.

For a local target:

```bash
curl -i http://127.0.0.1:8080
```

If the application is not running, Dirsearch cannot discover its paths.

### 5.2 Connection Timeout

A connection timeout occurs when the connection cannot be established within the permitted time.

Possible causes:

- Network connectivity problems.
- An unreachable destination.
- Firewall filtering.
- Routing problems.
- An unresponsive service.

A timeout should not be interpreted as evidence that a particular path does not exist.

### 5.3 Read or Response Timeout

A connection may be established successfully, but the server might take too long to provide the expected response.

Possible causes:

- Server overload.
- Slow application processing.
- Large or expensive operations.
- Network congestion.

A request timeout can therefore occur even when the destination is reachable.

### 5.4 DNS Resolution Failure

Before connecting to a hostname, the client generally needs to resolve it to an IP address.

If resolution fails, the request cannot reach the intended destination.

Possible causes:

- Incorrect hostname.
- DNS server problems.
- Temporary DNS resolution failure.
- Local DNS configuration issues.

Check hostname resolution independently before changing scan settings.

### 5.5 TLS and SSL Errors

HTTPS connections require a successful TLS negotiation.

Errors may occur because of:

- Certificate validation problems.
- Expired or invalid certificates.
- Hostname mismatches.
- Unsupported TLS configurations.
- Interrupted TLS negotiation.

A TLS error is different from an HTTP 404 response. The client may never receive an HTTP response at all.

## 6. Understanding HTTP Errors vs. Request Failures

It is important to distinguish an HTTP error response from a request that failed before receiving a usable HTTP response.

| Situation | What happened? |
|---|---|
| HTTP 404 | The server returned an HTTP response indicating that the resource was not found. |
| HTTP 403 | The server returned an HTTP response indicating that access was forbidden. |
| HTTP 500 | The server returned an internal server error response. |
| Connection refused | The connection attempt was rejected. |
| Connection timeout | The connection could not be established within the allowed time. |
| TLS error | The secure connection encountered a problem. |
| Response timeout | The request did not receive a response within the configured limit. |

An HTTP status code means that an HTTP response was received.

A connection failure or timeout may mean that no usable HTTP response was received.

This distinction matters when interpreting scan results.

## 7. Retries and Timeouts

Dirsearch provides two separate options:

```bash
--timeout
--retries
```

They solve different problems.

- `--timeout` limits how long a request waits.
- `--retries` configures the number of additional attempts for failed requests.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 5 \
  --retries 1
```

This configures:

- A five-second connection timeout.
- One retry for failed requests.

### 7.1 Why Combine Them?

Imagine a temporary network interruption.

The first request fails, but the next attempt succeeds.

Retries can help recover from temporary failures.

However, retries cannot guarantee success.

If the destination is consistently unavailable, repeated attempts only consume more time and network resources.

### 7.2 Understanding the Time Cost

Consider a simplified sequential example:

- Timeout: 5 seconds.
- Retries: 2.
- All attempts time out.

The request may spend approximately 15 seconds waiting across three attempts.

```text
Attempt 1 → 5 seconds → Timeout
Attempt 2 → 5 seconds → Timeout
Attempt 3 → 5 seconds → Timeout
```

This is an illustrative calculation. Actual scan duration depends on the execution model, scheduling, connection behavior, and other overhead.

When scanning many paths, repeated failures can significantly increase total scan duration.

## 8. Troubleshooting Workflow

When Dirsearch reports connection problems, do not immediately increase retries or timeout values.

First identify the underlying problem.

### Step 1 — Verify the Target

Check the URL:

```bash
curl -i http://127.0.0.1:8080
```

Confirm that the service is reachable.

### Step 2 — Verify the Application

If the connection is refused, confirm that the local application is running and listening on port `8080`.

### Step 3 — Check DNS or Network Connectivity

For hostname-based targets, verify that the hostname resolves correctly.

For network problems, check the relevant routing, firewall, and connectivity configuration.

### Step 4 — Inspect TLS Problems

For HTTPS targets, verify the certificate and hostname configuration.

Do not treat a TLS failure as a missing resource.

### Step 5 — Adjust the Timeout

If the service is reachable but responds slowly, consider a longer timeout.

Example:

```bash
--timeout 10
```

### Step 6 — Adjust Retries Carefully

If failures appear temporary, consider a small retry count.

Example:

```bash
--retries 1
```

### Step 7 — Run a Small Test

Use a small wordlist and observe whether the problem continues.

This helps separate a target-wide connectivity problem from an issue affecting particular requests.

## 9. Practical Lab

Perform these exercises against your own local application.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A local HTTP server.
- A small wordlist.

### Exercise 1 — Verify Connectivity

Run:

```bash
curl -i http://127.0.0.1:8080
```

Then answer:

1. Did the connection succeed?
2. Did the server return an HTTP response?
3. What status code did you receive?
4. What would happen if the application were not running?

### Exercise 2 — Configure a Timeout

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 5
```

Observe:

- Whether requests complete.
- Whether any timeout errors appear.
- Whether the scan finishes successfully.

### Exercise 3 — Combine Timeout and Retries

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 5 \
  --retries 1
```

Questions:

1. What does the timeout value control?
2. What does the retry value control?
3. Why might the scan take longer when requests repeatedly fail?

### Exercise 4 — Investigate a Connection Failure

With permission to control your local environment, stop the local web server and attempt a request:

```bash
curl -i http://127.0.0.1:8080
```

Observe the result.

Then answer:

1. Did the server return HTTP 404?
2. Was the connection established?
3. Would increasing the wordlist help solve this problem?
4. What should you check before starting another scan?

Restart the local application after the exercise.

## 10. Knowledge Check

### Questions

**1. What is a request timeout?**

A. A response indicating that a file does not exist.

B. A limit on how long an operation waits before being treated as unsuccessful.

C. A method for increasing the wordlist size.

D. A command for changing the HTTP method.

**2. Which Dirsearch option controls the connection timeout?**

A. `--delay`

B. `--max-rate`

C. `--timeout`

D. `--retries`

**3. What does a connection-refused error usually indicate?**

A. The server returned HTTP 404.

B. The connection attempt was rejected.

C. The requested directory exists.

D. The wordlist is empty.

**4. What is the purpose of `--retries`?**

A. Configure additional attempts for failed requests.

B. Increase the connection timeout.

C. Change the request rate.

D. Disable TLS.

**5. Does a connection timeout prove that a requested path does not exist?**

A. Yes.

B. No.

**6. What should you investigate first when the local target refuses connections?**

A. Increase the wordlist size.

B. Enable recursive scanning.

C. Verify that the application is running and listening on the expected port.

D. Change the response-size filter.

### Answer Key

1. **B** — A timeout limits how long an operation waits.
2. **C** — `--timeout` configures the connection timeout.
3. **B** — The connection attempt was rejected.
4. **A** — Retries provide additional attempts for failed requests.
5. **B** — A timeout does not establish whether a resource exists.
6. **C** — Verify the application and listening port before changing scan options.

## 11. Key Takeaways

- A timeout means an operation did not complete within the permitted time.
- `--timeout` controls the connection timeout.
- `--retries` controls additional attempts for failed requests.
- Connection refusal, connection timeout, DNS failure, and TLS errors are different problems.
- HTTP error responses are not the same as connection failures.
- A failed request does not prove that a resource is missing.
- Excessive timeout values and retries can increase scan duration.
- Diagnose connectivity before changing scanning parameters.

## 12. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>