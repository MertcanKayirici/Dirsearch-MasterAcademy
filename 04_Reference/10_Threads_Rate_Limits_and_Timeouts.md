# Threads, Rate Limits, and Timeouts

## 1. Overview

Dirsearch provides several controls for managing scan performance and network behavior.

These controls determine:

- How many requests can be processed concurrently.
- Which execution model is used.
- How quickly requests are sent.
- How long a request can take before timing out.
- How many times failed requests are retried.
- How long a scan can run against a target.

Choosing appropriate values is important for scan stability, accuracy, and responsible resource usage.

> **Important:** Only scan systems you own or have explicit authorization to test. High concurrency and aggressive request rates can overload services.

---

## 2. Quick Reference

| Option | Description |
|---|---|
| `-t`, `--threads` | Controls the number of separated brute-force processes |
| `--async` | Enables asynchronous execution |
| `--sync` | Uses the synchronous Python stack |
| `--request-backend` | Selects the request backend |
| `--max-rate` | Limits the maximum request rate |
| `--delay` | Adds a delay between requests |
| `--timeout` | Sets the request timeout |
| `--retries` | Configures the number of retries |
| `--max-time` | Limits the maximum runtime per target |
| `--exit-on-error` | Controls termination after errors |
| `--skip-on-status` | Skips targets returning specified status codes |

For the exact option syntax and defaults supported by your installed version, inspect:

```bash
python3 dirsearch.py -hh
```

---

## 3. Understanding Concurrency

Concurrency allows Dirsearch to process multiple requests without waiting for every previous request to finish.

For example, imagine a wordlist containing 1,000 entries. Processing requests concurrently can reduce the time required to complete the scan.

However, concurrency does not mean that every request is guaranteed to finish immediately. Network latency, server response time, connection limits, and request failures all affect performance.

### 3.1 Thread Count

Use `-t` or `--threads` to configure the number of separated brute-force processes.

```bash
python3 dirsearch.py -u https://example.com -t 20
```

The documented default thread count is 25.

**Important distinction:** The thread count should not be interpreted as a universal concurrency setting for every execution mode. The default asynchronous runtime uses coroutines rather than relying on the legacy threaded request stack.

### 3.2 Asynchronous Execution

Asynchronous execution is the default runtime on Python 3.11 and newer.

It uses coroutines to handle concurrent requests.

Example:

```bash
python3 dirsearch.py -u https://example.com --async
```

Potential advantages include:

- Efficient handling of network-bound operations.
- Reduced thread-context switching.
- Improved pause behavior when interrupting a scan.

### 3.3 Synchronous Execution

Use `--sync` to select the legacy synchronous Python stack.

```bash
python3 dirsearch.py -u https://example.com --sync
```

This mode is useful for compatibility testing and comparing execution behavior.

### 3.4 Request Backend Selection

Dirsearch provides different request execution backends.

| Backend | Description |
|---|---|
| Python async | Default asynchronous Python runtime |
| Python synchronous | Legacy threaded Python runtime |
| Native | Rust-based request backend with its own scheduler |

Select the native backend with:

```bash
python3 dirsearch.py -u https://example.com --request-backend native
```

The native backend has its own scheduler. It cannot be combined with explicitly enabled asynchronous mode using `--async`.

The native backend also has installation and compatibility requirements. Consult the official installation documentation before selecting it.

---

## 4. Request Rate Control

Concurrency and request rate are related, but they are not the same thing.

- **Concurrency:** How many operations can be in progress simultaneously.
- **Request rate:** How frequently requests are sent.
- **Delay:** An intentional waiting period between requests.

### 4.1 Maximum Request Rate

Use `--max-rate` to limit the maximum request rate.

Example:

```bash
python3 dirsearch.py -u https://example.com --max-rate 5
```

This requests a maximum rate of approximately five requests per second.

Rate limiting is useful when:

- The application has request-rate restrictions.
- You want to reduce server load.
- You need more predictable scan behavior.
- You are testing an environment with limited resources.

### 4.2 Request Delay

Use `--delay` to introduce a delay between requests.

Example:

```bash
python3 dirsearch.py -u https://example.com --delay 0.5
```

This configures a half-second delay.

A delay can reduce request pressure, but it also increases the total scan duration.

### 4.3 Maximum Rate vs. Delay

| Feature | `--max-rate` | `--delay` |
|---|---|---|
| Main purpose | Limit request frequency | Introduce waiting time |
| Configuration | Maximum rate | Delay duration |
| Typical use | Rate-controlled scanning | Slower, deliberate scanning |

Use the option that best matches the behavior you need. Do not assume that setting a delay automatically establishes an exact requests-per-second limit under every execution mode.

---

## 5. Request Timeouts

A timeout determines how long Dirsearch waits for a request before treating it as timed out.

Example:

```bash
python3 dirsearch.py -u https://example.com --timeout 10
```

This sets the request timeout to 10 seconds.

### 5.1 Why Timeouts Matter

Without suitable timeout handling, slow or unresponsive targets can significantly delay a scan.

Timeouts are particularly relevant when:

- The target server responds slowly.
- Network connectivity is unstable.
- You are scanning a large list of authorized targets.
- Some hosts are unavailable or unreachable.

### 5.2 Choosing Timeout Values

| Environment | Consideration |
|---|---|
| Local lab | Shorter timeouts may be sufficient |
| Stable internal network | Moderate timeout values |
| Remote web application | Account for network latency |
| Unstable network | Allow additional response time |

These are general considerations, not fixed recommended values.

A timeout that is too short can cause valid but slow responses to be missed.

---

## 6. Retry Configuration

Retries determine how many times Dirsearch attempts a request again after a failure condition.

Example:

```bash
python3 dirsearch.py -u https://example.com --retries 2
```

Retries can help when temporary network failures occur.

However, increasing retries can also:

- Extend the scan duration.
- Generate additional traffic.
- Repeat requests to an already overloaded service.

For large CIDR scans or unstable networks, reducing retries may improve overall execution time.

Example:

```bash
python3 dirsearch.py -u https://example.com --timeout 3 --retries 1
```

Use conservative values only when they are appropriate for the target's response characteristics.

---

## 7. Maximum Scan Duration

Use `--max-time` to limit the maximum runtime per target.

Example:

```bash
python3 dirsearch.py -u https://example.com --max-time 360
```

This configures a maximum runtime of 360 seconds for the target.

This option is useful when:

- A scan must fit within a time window.
- You are processing multiple targets.
- Some targets are unusually slow.
- You want to prevent one target from consuming excessive scan time.

**Important:** Maximum runtime is a scan-level time constraint, while `--timeout` applies to individual requests. They solve different problems.

---

## 8. Error Handling and Target Skipping

Not every request or target will behave as expected.

Common problems include:

- Connection failures.
- DNS resolution errors.
- TLS or certificate errors.
- Request timeouts.
- HTTP rate limiting.
- Temporary server failures.

### 8.1 Skipping Targets by Status Code

Use `--skip-on-status` to skip a target when it returns a specified HTTP status code.

Example:

```bash
python3 dirsearch.py -l targets.txt --skip-on-status 429
```

This is particularly useful when scanning a URL list.

For example, if a target returns HTTP 429 (Too Many Requests), Dirsearch can skip that target instead of continuing to send requests to it.

### 8.2 Exit on Error

The `--exit-on-error` option is available for controlling error-related scan termination.

Check the complete help output for the exact behavior and supported values in your installed version:

```bash
python3 dirsearch.py -hh
```

Do not assume that all network errors, HTTP error responses, and target failures are treated identically.

---

## 9. Practical Command Examples

All examples below assume an authorized testing environment.

### 9.1 Conservative Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-rate 2 \
  --delay 0.5 \
  --timeout 10 \
  --retries 1
```

Purpose:

- Limits request frequency.
- Introduces an additional delay.
- Uses a moderate request timeout.
- Limits retry attempts.

### 9.2 Asynchronous Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  --async \
  --max-rate 10
```

Purpose:

- Uses asynchronous execution.
- Applies a maximum request rate.

### 9.3 Synchronous Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  --sync \
  -t 10
```

Purpose:

- Uses the legacy synchronous Python stack.
- Configures its brute-force process count.

### 9.4 Time-Limited Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-time 300 \
  --timeout 10
```

Purpose:

- Limits runtime per target.
- Prevents individual requests from waiting indefinitely.

### 9.5 URL List with Rate-Limit Protection

```bash
python3 dirsearch.py \
  -l targets.txt \
  --skip-on-status 429 \
  --max-rate 5 \
  --timeout 5 \
  --retries 1
```

Purpose:

- Processes multiple targets.
- Skips targets returning HTTP 429.
- Controls request frequency.
- Uses limited retries.

---

## 10. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Increasing threads without considering server capacity | Can overload the target |
| Treating `-t` as the async concurrency limit | Thread count and async scheduling are different concepts |
| Setting an extremely short timeout | Can cause valid responses to be missed |
| Increasing retries excessively | Adds traffic and scan duration |
| Confusing delay with maximum rate | They control different aspects of request timing |
| Combining native backend with `--async` | These execution modes cannot be combined |
| Ignoring HTTP 429 responses | Continuing against a rate-limited target can worsen the situation |
| Using aggressive settings by default | Can reduce reliability and affect target availability |

---

## 11. Quick Reference

| Objective | Option |
|---|---|
| Configure brute-force processes | `-t`, `--threads` |
| Enable asynchronous execution | `--async` |
| Use synchronous Python execution | `--sync` |
| Select the native backend | `--request-backend native` |
| Limit request rate | `--max-rate` |
| Add request delay | `--delay` |
| Set request timeout | `--timeout` |
| Configure retries | `--retries` |
| Limit runtime per target | `--max-time` |
| Skip targets by HTTP status | `--skip-on-status` |
| View all CLI options | `-hh` |

---

## 12. Important Notes

1. Start with conservative request settings.
2. Increase concurrency only when the target environment can handle it.
3. Remember that asynchronous execution is the default on supported Python versions.
4. Do not confuse thread count with request rate.
5. Use timeouts and retries according to network conditions.
6. Treat HTTP 429 as a signal to reduce request pressure or stop testing the affected target.
7. Always verify option availability and behavior against the installed Dirsearch version.

---

## 13. Official References

- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch CLI Help](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>