# Threads, Retries, and Rate Control

## 1. Overview

Dirsearch can send many HTTP requests during a single scan. Managing how those requests are executed is important for performance, reliability, and responsible testing.

Three concepts are particularly important:

- **Concurrency:** How many operations can be in progress at the same time.
- **Retries:** How many additional attempts are made when requests fail.
- **Rate control:** How quickly requests are sent.

These concepts are related, but they are not interchangeable.

This lesson explores Dirsearch's thread, retry, and rate-control options, including how its asynchronous runtime affects concurrency.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between threads and asynchronous execution.
- Understand the purpose of `--threads`.
- Configure retries with `--retries`.
- Control request frequency with `--max-rate`.
- Introduce delays with `--delay`.
- Understand the relationship between concurrency and request rate.
- Choose conservative settings for an authorized scan.

## 3. Understanding Concurrency

Concurrency allows a program to handle multiple operations without waiting for every operation to finish sequentially.

Consider a scan containing 100 candidate paths.

### 3.1 Sequential Execution

In a simplified sequential workflow:

```text
Request 1 → Response 1
Request 2 → Response 2
Request 3 → Response 3
Request 4 → Response 4
```

The next request begins after the previous operation finishes.

This approach is straightforward but can be slow when network responses take a long time.

### 3.2 Concurrent Execution

With concurrent execution, multiple requests can be in progress:

```text
Request 1 ────────────── Response 1
Request 2 ─────── Response 2
Request 3 ───────── Response 3
Request 4 ───────────── Response 4
```

This can improve scanning performance, especially when the application spends significant time waiting for network responses.

However, increasing concurrency also increases the potential load on the target.

## 4. Threads in Dirsearch

Dirsearch provides the following option:

```bash
-t 20
```

Or its long form:

```bash
--threads 20
```

The current usage documentation describes this setting as controlling the number of separate brute-force processes.

The documented default is:

```text
25
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --threads 10
```

This sets the thread-related concurrency configuration to 10.

### 4.1 Important: Threads Are Not the Same as Async Tasks

Current Dirsearch versions support multiple execution models.

| Execution model | Description |
|---|---|
| Asynchronous runtime | Uses coroutines for concurrent requests. |
| Synchronous Python runtime | Uses the legacy threaded request stack. |
| Native request backend | Uses a separate native scheduler. |

On supported Python versions, asynchronous execution is the default.

This means you should not automatically interpret `--threads 25` as exactly 25 simultaneous HTTP requests in every execution mode.

The execution model matters.

### 4.2 Forcing Synchronous Mode

Dirsearch provides:

```bash
--sync
```

This forces the synchronous Python stack.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --sync
```

This can be useful when comparing execution models or when compatibility requires the legacy stack.

### 4.3 Native Request Backend

Dirsearch also provides:

```bash
--request-backend native
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --request-backend native
```

The native backend has its own scheduler.

It cannot be combined with `--async` because the native backend manages its own scheduling.

Do not assume that thread settings have identical effects across all three execution models.

## 5. Retries

Network requests can fail for several reasons:

- Temporary connection problems.
- Network interruptions.
- Server timeouts.
- Unstable intermediate network components.
- Temporary service failures.

A retry allows the scanner to attempt a failed request again.

Dirsearch provides:

```bash
--retries
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --retries 2
```

This configures two retries.

### 5.1 Why Are Retries Useful?

Imagine a request fails because of a temporary network interruption.

Without another attempt, the corresponding path might not receive a usable response.

Retries can improve reliability when failures are temporary.

However, retries also have costs:

- Additional network traffic.
- Longer scan duration.
- More load on the target.
- Repeated requests to an already struggling service.

### 5.2 Avoid Excessive Retries

More retries do not automatically produce better results.

If a target is consistently unavailable, repeatedly retrying requests may only increase the workload.

For controlled testing, start with a small retry count and increase it only when the observed network conditions justify doing so.

## 6. Rate Control

Concurrency determines how operations overlap.

Rate control determines how quickly requests are sent.

A scanner can have several concurrent operations while still limiting its request frequency.

Dirsearch provides two important options:

- `--max-rate`
- `--delay`

## 7. The `--max-rate` Option

The `--max-rate` option limits the maximum request rate.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --max-rate 5
```

This configures a maximum rate of five requests per second.

### 7.1 When Is It Useful?

Rate limits are useful when:

- Testing a service with a known request-per-second limit.
- Avoiding unnecessary load.
- Performing controlled tests against shared infrastructure.
- Keeping scan traffic within an agreed testing scope.

For example, if an authorized test environment permits no more than three requests per second, configure:

```bash
--max-rate 3
```

The configured limit is a ceiling, not a guarantee that the scanner will achieve that rate.

Actual throughput can be lower because of network latency, server response time, retries, and other execution constraints.

## 8. The `--delay` Option

Dirsearch also provides:

```bash
--delay
```

This option introduces a delay between requests.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --delay 0.5
```

This configures a delay of 0.5 seconds.

### 8.1 Understanding the Difference

| Option | Purpose |
|---|---|
| `--max-rate` | Sets a maximum request rate. |
| `--delay` | Introduces a delay between requests. |

These settings are not identical.

A maximum request rate expresses a rate limit, while a delay expresses a time interval.

For example, a simple sequential process with a delay of 0.5 seconds would have a theoretical rate of approximately two requests per second, excluding request processing time.

With concurrent execution, do not assume that this simple calculation describes the total scan rate. Use `--max-rate` when you need to configure an explicit maximum request rate.

## 9. Understanding the Relationship Between the Options

The four options control different aspects of scanning:

| Option | Controls | Main purpose |
|---|---|---|
| `--threads` | Thread-related execution configuration | Concurrency configuration |
| `--retries` | Additional attempts | Reliability |
| `--max-rate` | Maximum request frequency | Rate limitation |
| `--delay` | Delay between requests | Request pacing |

### 9.1 Example Configuration

Consider an authorized local test where you want conservative settings:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --threads 5 \
  --retries 1 \
  --max-rate 3
```

This configures:

- Thread-related concurrency: 5.
- Retries: 1.
- Maximum request rate: 3 requests per second.

Remember that the actual execution behavior depends on the selected request backend.

### 9.2 Choosing Settings Based on the Environment

| Environment | Recommended approach |
|---|---|
| Small local lab | Start with conservative defaults and observe performance. |
| Shared development server | Use a low maximum request rate. |
| Authorized production assessment | Follow the agreed testing limits. |
| Unstable network | Consider a small retry count. |
| Slow or sensitive service | Reduce request frequency and avoid unnecessary retries. |

There is no universally optimal configuration.

The correct settings depend on the target, network conditions, execution model, and testing agreement.

## 10. Practical Lab

All exercises must be performed against a local application or a target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

You will need:

- Dirsearch installed.
- A running local web application.
- A small wordlist.

### Exercise 1 — Observe Default Behavior

Run a basic scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Observe:

- Total scan duration.
- Number of discovered paths.
- Whether requests complete successfully.
- Any network errors.

Record your observations.

### Exercise 2 — Change Thread Configuration

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --threads 5
```

Compare it with the previous scan.

Questions:

- Did the scan duration change?
- Did the number of results change?
- Can you conclude that five threads means exactly five simultaneous HTTP requests?

The final question is important because Dirsearch supports different execution models.

### Exercise 3 — Configure Retries

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --retries 1
```

Questions:

- What does the retry setting control?
- Why might retries increase scan duration?
- Should you increase retries when the target is consistently unavailable?

### Exercise 4 — Limit Request Rate

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --max-rate 2
```

Observe the scan duration.

Questions:

- What does the value `2` represent?
- Does this option guarantee that Dirsearch will always send exactly two requests per second?
- Why might actual throughput be lower?

### Exercise 5 — Compare Rate Control and Delay

Run the following commands separately:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --max-rate 2
```

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --delay 0.5
```

Compare their behavior.

**Objective:** Understand why a request-rate limit and a delay between requests are different controls.

## 11. Knowledge Check

### Questions

**1. What does `--threads` configure?**

A. The number of wordlist entries.

B. The number of separate brute-force processes.

C. The HTTP timeout.

D. The maximum response size.

**2. What is the default thread count documented by Dirsearch?**

A. 5

B. 10

C. 25

D. 100

**3. What is the purpose of `--retries`?**

A. Repeat failed requests.

B. Increase the wordlist size.

C. Change the HTTP method.

D. Disable response filtering.

**4. What does `--max-rate 5` configure?**

A. Five threads.

B. Five retries.

C. A maximum rate of five requests per second.

D. A five-second timeout.

**5. What does `--delay 0.5` configure?**

A. A 0.5-second delay between requests.

B. A maximum of 0.5 requests per second.

C. Half a thread.

D. A 0.5-second retry count.

**6. Why should you not assume that `--threads 25` always means 25 simultaneous HTTP requests?**

A. Dirsearch does not support concurrency.

B. Dirsearch supports asynchronous and native execution models with different scheduling behavior.

C. The option only changes the wordlist.

D. Threads are disabled by default.

### Answer Key

1. **B** — The documented thread setting controls separate brute-force processes.
2. **C** — The documented default is 25.
3. **A** — Retries allow failed requests to be attempted again.
4. **C** — The value configures a maximum request rate of five per second.
5. **A** — The option introduces a 0.5-second delay between requests.
6. **B** — Different execution models handle concurrency differently.

## 12. Key Takeaways

- Concurrency and request rate are different concepts.
- Dirsearch documents a default thread count of 25.
- Asynchronous execution is the default on supported Python versions.
- `--sync` forces the legacy synchronous Python stack.
- The native request backend uses its own scheduler.
- `--retries` controls additional attempts for failed requests.
- `--max-rate` limits request frequency.
- `--delay` introduces a delay between requests.
- Excessive concurrency and retries can increase target load.
- Always respect the authorized testing scope and agreed traffic limits.

## 13. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch — Rate Limit Discussion](https://github.com/maurosoria/dirsearch/discussions/1177)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>