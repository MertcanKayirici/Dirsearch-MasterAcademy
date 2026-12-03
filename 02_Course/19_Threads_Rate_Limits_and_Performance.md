# 19. Threads, Rate Limits, and Performance

## Introduction

Directory discovery can generate a large number of HTTP requests.

The performance of a Dirsearch scan depends on several factors:

- Number of concurrent requests.
- Target server response time.
- Network latency.
- Request rate limits.
- Connection timeouts.
- Retry behavior.
- Runtime and request backend.
- Wordlist size and scan complexity.

Increasing the number of threads may reduce scan duration, but it can also increase resource consumption and place unnecessary pressure on the target server.

A responsible scan should balance performance, accuracy, and target stability.

In this lesson, we will explore how Dirsearch handles concurrency, how to control request rates, and how to configure scans for different network conditions.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain concurrency and thread counts.
- Configure Dirsearch thread settings.
- Understand asynchronous execution.
- Distinguish concurrency from requests per second.
- Configure maximum request rates.
- Introduce delays between requests.
- Understand connection timeouts and retries.
- Recognize HTTP rate limiting.
- Handle HTTP 429 responses responsibly.
- Select appropriate performance settings.
- Evaluate scan performance without overloading a target.

---

## 1. Understanding Concurrency

Concurrency means handling multiple operations during overlapping periods of time.

In directory discovery, this means Dirsearch can send multiple HTTP requests without waiting for every previous request to finish.

For example, a sequential scan might work like this:

```text
Request 1 → Response 1
Request 2 → Response 2
Request 3 → Response 3
Request 4 → Response 4
```

A concurrent scan can work like this:

```text
Request 1 ───────────────→ Response 1
Request 2 ───────→ Response 2
Request 3 ─────────────→ Response 3
Request 4 ─────→ Response 4
```

Several requests can be in progress at the same time.

### 1.1 Why Does Concurrency Matter?

Consider a target that takes 500 milliseconds to respond to each request.

Sending requests one at a time means waiting for each response before starting the next request.

Concurrency allows the scanner to make progress while other requests are waiting for responses.

This can significantly improve scanning efficiency.

### 1.2 Concurrency Is Not the Same as Request Rate

These two concepts are related, but they are not interchangeable.

| Concept | Meaning |
|---|---|
| Concurrency | Number of operations being processed simultaneously |
| Request rate | Number of requests sent per unit of time |
| Throughput | Amount of completed work over a period |
| Latency | Time required for a request to receive a response |

For example, a scan may have 20 concurrent requests but still send requests at a limited rate.

This distinction is important when configuring Dirsearch.

---

## 2. Configuring Thread Count

Dirsearch provides the following option:

- `-t`
- `--threads`

The thread count controls the number of separated brute-force processes in the threaded execution model.

### 2.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 10
```

The same command can use the long option:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --threads 10
```

### 2.2 Default Thread Count

The current official usage guide documents a default thread count of 25.

You can explicitly configure the value when necessary.

| Setting | Example |
|---|---:|
| Default | 25 |
| Low concurrency | 5 |
| Moderate concurrency | 10 |
| Higher concurrency | 20 |

These are illustrative configurations, not universal recommendations.

The appropriate value depends on the target, network conditions, and authorization scope.

### 2.3 Example: A Conservative Scan

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 5
```

A lower thread count can be useful when:

- Testing a limited-capacity application.
- Working with a slow network.
- Investigating server instability.
- Performing an initial scan.
- Avoiding excessive concurrent requests.

### 2.4 Example: A Controlled Higher-Concurrency Scan

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 20
```

Higher concurrency may improve performance when the target can handle the workload.

However, increasing thread count does not guarantee a proportional speed improvement.

### 2.5 Why Can Excessive Threads Be Harmful?

Too many concurrent requests can cause:

- Increased server CPU usage.
- Higher memory consumption.
- Connection exhaustion.
- Application slowdowns.
- Increased error rates.
- Unintended denial of service.

Dirsearch's official usage guide explicitly warns against excessive thread counts because they can cause denial of service.

**Key principle:** Use the lowest concurrency that achieves the required testing objective.

---

## 3. Understanding Dirsearch Execution Modes

Dirsearch supports different execution models.

On Python 3.11 and newer, asynchronous mode is the default runtime.

### 3.1 Asynchronous Mode

Asynchronous execution uses coroutines to manage concurrent requests.

Instead of requiring a separate operating-system thread for every concurrent operation, the runtime can manage many waiting network operations through an event loop.

This can reduce the overhead associated with thread switching.

### 3.2 Why Is Asynchronous Execution Useful?

HTTP requests spend much of their time waiting for network responses.

During this waiting period, an asynchronous runtime can continue managing other operations.

This is particularly useful for network-oriented workloads.

### 3.3 Synchronous Mode

Dirsearch also provides a synchronous Python execution stack.

Use:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --sync
```

This forces the synchronous Python stack.

It can be useful for:

- Compatibility testing.
- Performance comparisons.
- Troubleshooting runtime-specific issues.
- Investigating differences between execution models.

### 3.4 Native Request Backend

Dirsearch also provides a native request backend.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --request-backend native
```

The native backend uses a separate request scheduler and does not run in asynchronous mode by default.

The current documentation states that explicitly combining `--request-backend native` with `--async` is rejected.

### 3.5 Execution Model Comparison

| Execution model | Description |
|---|---|
| Async | Coroutine-based concurrent execution |
| Synchronous | Traditional synchronous Python request stack |
| Native | Native request backend with its own scheduler |

### 3.6 Inspect Available Options

Use:

```bash
python3 dirsearch.py -hh
```

This displays the complete option list for the installed version.

Do not assume that every option behaves identically across older releases and different request backends.

---

## 4. Understanding Request Rate Limits

A rate limit restricts how many requests a client can make within a given period.

For example, an application might allow:

```text
3 requests per second
```

If a scanner sends requests too quickly, the application may reject or delay additional requests.

### 4.1 Why Do Applications Use Rate Limits?

Rate limits help protect services against:

- Automated abuse.
- Excessive API requests.
- Resource exhaustion.
- Repeated authentication attempts.
- Uncontrolled automated scanning.

### 4.2 HTTP 429 — Too Many Requests

The HTTP status code `429 Too Many Requests` indicates that the client has exceeded a request rate limit.

Example:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 10
```

The `Retry-After` header can communicate when the client should retry.

When you encounter repeated 429 responses, do not simply increase concurrency or attempt to evade the restriction.

Review the permitted request rate and reduce the workload.

---

## 5. Limiting Requests with --max-rate

Dirsearch provides:

```text
--max-rate
```

This option limits the maximum number of requests per second.

### 5.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --max-rate 5
```

This configures a maximum request rate of 5 requests per second.

### 5.2 Example: Three Requests Per Second

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --max-rate 3
```

This is useful when the authorized testing scope specifies a maximum request rate.

### 5.3 Request Rate vs. Thread Count

Consider the following configuration:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 20 \
  --max-rate 3
```

The scan uses a higher concurrency setting while limiting its request rate.

These options control different aspects of execution.

| Option | Controls |
|---|---|
| `-t` / `--threads` | Thread count in the threaded execution model |
| `--max-rate` | Maximum requests per second |

The effective behavior also depends on the selected runtime and request backend.

### 5.4 Important Consideration

A maximum request rate is a limit, not a promise that Dirsearch will continuously send that exact number of requests.

Actual throughput depends on response times, connection availability, and other execution constraints.

---

## 6. Introducing Delays Between Requests

Dirsearch provides:

- `-s`
- `--delay`

These options configure a delay between requests.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --delay 1
```

This configures a one-second delay.

The short form is:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -s 1
```

### 6.2 Fractional Delays

A fractional value can also be used.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --delay 0.5
```

### 6.3 When Should You Use Delays?

Delays can be useful when:

- The target has a strict request policy.
- The application is sensitive to repeated requests.
- The server is responding slowly.
- You want a more conservative scan.
- You are investigating rate-limit behavior in an authorized environment.

### 6.4 Delay vs. Maximum Request Rate

| Option | Purpose |
|---|---|
| `--delay` | Introduces a delay between requests |
| `--max-rate` | Sets a maximum requests-per-second limit |

Both can influence scan speed, but they express different controls.

For explicit rate limits, `--max-rate` is generally the clearer setting.

---

## 7. Connection Timeouts

A timeout determines how long Dirsearch waits for a connection or request operation before treating it as timed out.

Dirsearch provides:

```text
--timeout
```

### 7.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --timeout 10
```

This configures a timeout of 10 seconds.

### 7.2 Why Are Timeouts Important?

Consider a server that stops responding.

Without an appropriate timeout, a scan may spend too much time waiting for requests that are unlikely to complete successfully.

Timeout configuration helps manage these situations.

### 7.3 Choosing a Timeout

| Network condition | Consideration |
|---|---|
| Stable local lab | A shorter timeout may be sufficient |
| Normal network | Use a value appropriate for expected response times |
| High-latency connection | A longer timeout may be necessary |
| Unstable target | Investigate connectivity before increasing scan intensity |

These are general guidelines, not fixed timeout values.

### 7.4 Avoid Extremely Short Timeouts

A timeout that is too short can produce false negatives.

A legitimate resource may simply need more time to respond.

The goal is to distinguish genuine connection failures from normal network latency.

---

## 8. Configuring Retries

Dirsearch provides:

```text
--retries
```

This controls the number of retries for failed requests.

### 8.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --retries 1
```

### 8.2 Why Are Retries Useful?

Network requests can fail for temporary reasons:

- Connection interruptions.
- Temporary network instability.
- Transient server errors.
- Connection timeouts.

A retry may allow a temporary failure to be recovered.

### 8.3 The Cost of Excessive Retries

More retries can also:

- Increase scan duration.
- Generate additional requests.
- Increase pressure on an unstable service.
- Repeat requests that are unlikely to succeed.

### 8.4 Retry Strategy

A reasonable approach is to start with a low retry count and investigate persistent failures.

Do not use retries as a way to repeatedly pressure a rate-limited application.

---

## 9. Handling HTTP 429 Responsibly

A rate-limited application may return repeated HTTP 429 responses.

Dirsearch provides:

```text
--skip-on-status
```

This option allows the scan to skip a target when a specified status code is encountered.

### 9.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --skip-on-status 429
```

This configures Dirsearch to skip the target when it encounters status code 429.

### 9.2 Why Is This Useful?

It can prevent a scan from continuing to send requests to a target that has indicated its rate limit has been exceeded.

### 9.3 What Should You Do After a 429?

1. Stop or allow the configured skip behavior to take effect.
2. Review the target's documented rate limit.
3. Check the `Retry-After` header when available.
4. Reduce the request rate.
5. Resume only when permitted by the testing scope.

A 429 response should be treated as a signal to respect the application's limits.

---

## 10. Understanding Performance Bottlenecks

A scan can be slow for reasons unrelated to thread count.

### 10.1 Network Latency

Long network delays increase the time required to complete requests.

### 10.2 Server Response Time

The target application may take longer to process requests.

### 10.3 Connection Problems

Unstable connections can cause timeouts and retries.

### 10.4 Large Responses

Large HTTP responses can take more time and bandwidth to transfer.

The official Dirsearch usage guide suggests considering the `HEAD` HTTP method when large server responses slow down a scan.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -m HEAD
```

However, not every application handles `HEAD` requests the same way as `GET`.

Some resources may not return equivalent results for both methods.

### 10.5 Wordlist Size

A larger wordlist produces more candidate requests.

For example:

| Wordlist size | Potential request volume |
|---|---:|
| 100 entries | 100 candidates |
| 1,000 entries | 1,000 candidates |
| 10,000 entries | 10,000 candidates |
| 100,000 entries | 100,000 candidates |

Extensions, prefixes, suffixes, and recursion can increase the number of generated candidates.

The total request count may therefore be significantly higher than the original wordlist size.

### 10.6 Performance Bottleneck Summary

| Bottleneck | Possible impact |
|---|---|
| High latency | Longer request completion times |
| Slow server | Lower effective throughput |
| Excessive concurrency | Increased server and client resource usage |
| Large responses | More transfer time and bandwidth |
| Short timeout | False negatives |
| Excessive retries | Additional requests and longer scans |
| Large wordlist | Higher total request volume |
| Rate limiting | Delayed or rejected requests |

---

## 11. Building a Balanced Scan Configuration

A good configuration should reflect the target's capabilities and the authorized testing limits.

### 11.1 Conservative Configuration

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 5 \
  --max-rate 3 \
  --timeout 10 \
  --retries 1
```

This example uses:

- A low thread count.
- A limited request rate.
- A 10-second timeout.
- One retry.

### 11.2 Configuration with an Explicit Delay

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 5 \
  --delay 1 \
  --timeout 10 \
  --retries 1
```

This introduces a delay between requests.

### 11.3 Configuration for a Local Training Lab

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -t 10 \
  --timeout 5 \
  --retries 1
```

A local lab may allow more experimentation, but resource limits still matter.

### 11.4 Choosing a Configuration

| Situation | Configuration approach |
|---|---|
| Strict rate limit | Use `--max-rate` within the permitted limit |
| Slow application | Review timeout and reduce unnecessary concurrency |
| Unstable network | Investigate connectivity and configure retries carefully |
| Large responses | Consider whether `HEAD` is appropriate |
| Repeated 429 responses | Stop or skip according to policy and reduce request rate |
| Local training environment | Experiment gradually while monitoring resource usage |

Do not copy performance settings from another target without evaluating the current environment.

---

## 12. Measuring Scan Performance

Performance tuning should be based on observations rather than assumptions.

Useful measurements include:

- Total scan duration.
- Number of candidate requests.
- Number of completed requests.
- Average response time.
- Number of timeouts.
- Number of failed requests.
- Number of HTTP 429 responses.
- Server resource consumption, when available.

### 12.1 Example Comparison

Consider two authorized lab runs:

| Metric | Run A | Run B |
|---|---:|---:|
| Threads | 5 | 15 |
| Maximum rate | 3 req/s | 3 req/s |
| Total duration | 120 seconds | 118 seconds |
| Timeouts | 0 | 2 |
| HTTP 429 responses | 0 | 0 |

In this hypothetical example, increasing the thread count produced almost no improvement because the request-rate limit remained the main constraint.

This demonstrates why concurrency and request rate should be evaluated separately.

### 12.2 Keep Testing Conditions Consistent

When comparing configurations:

- Use the same target.
- Use the same wordlist.
- Keep the same extensions.
- Avoid changing several settings simultaneously.
- Record the scan duration.
- Compare errors and server behavior.

This makes performance observations more meaningful.

---

## 13. Practical Exercise

**Lab objective:** Understand how concurrency, request rate, delays, timeouts, and retries affect Dirsearch performance.

Use a local training application or another target for which you have explicit authorization.

### Exercise 1: Run a Baseline Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -t 5
```

Record:

- Scan duration.
- Number of discovered results.
- Number of failed requests.
- Number of timeouts.

### Exercise 2: Change the Thread Count

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -t 10
```

Compare the results with Exercise 1.

### Exercise 3: Configure a Maximum Request Rate

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --max-rate 3
```

Observe the scan duration and request behavior.

### Exercise 4: Introduce a Delay

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --delay 0.5
```

Compare the execution time with the previous runs.

### Exercise 5: Change the Timeout

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --timeout 5
```

Observe whether any requests fail because of the timeout.

### Exercise 6: Configure Retries

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --retries 1
```

Record the effect on failed requests and total duration.

### Exercise 7: Test HTTP 429 Handling

If your local lab is specifically configured to return HTTP 429 responses:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --skip-on-status 429
```

Observe how Dirsearch handles the configured skip behavior.

Do not deliberately exceed the limits of a production service to perform this exercise.

### Exercise 8: Compare Runtime Modes

On a compatible installation, compare:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000
```

With:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --sync
```

Record any differences in execution time or behavior.

### Exercise 9: Complete the Performance Table

| Test | Configuration | Duration | Errors | Observations |
|---|---|---|---|---|
| Baseline | `-t 5` | | | |
| Higher concurrency | `-t 10` | | | |
| Rate limited | `--max-rate 3` | | | |
| Delayed | `--delay 0.5` | | | |
| Timeout | `--timeout 5` | | | |
| Retries | `--retries 1` | | | |
| Skip on 429 | `--skip-on-status 429` | | | |
| Synchronous | `--sync` | | | |

Explain which configuration provided the best balance between performance and target stability.

---

## 14. Knowledge Check

**1. What does concurrency mean in directory discovery?**

A. The total number of wordlist entries  
B. Handling multiple operations during overlapping periods  
C. The number of HTTP status codes  
D. The size of a response body  

**2. Which option controls the thread count?**

A. `--timeout`  
B. `--max-rate`  
C. `-t` / `--threads`  
D. `--retries`  

**3. What is Dirsearch's documented default thread count in the current usage guide?**

A. 5  
B. 10  
C. 20  
D. 25  

**4. Which execution mode is the default on Python 3.11 and newer?**

A. Asynchronous  
B. Synchronous  
C. Native-only  
D. Sequential-only  

**5. Which option limits requests per second?**

A. `--delay`  
B. `--max-rate`  
C. `--threads`  
D. `--timeout`  

**6. What does `--delay` configure?**

A. Response size  
B. A delay between requests  
C. The number of retries  
D. The wordlist location  

**7. What does HTTP 429 indicate?**

A. The resource was permanently deleted  
B. The server has exceeded its storage capacity  
C. Too many requests have been received  
D. The requested resource was successfully discovered  

**8. Which option configures request timeouts?**

A. `--timeout`  
B. `--max-rate`  
C. `--skip-on-status`  
D. `--threads`  

**9. Which option configures the number of retries?**

A. `--delay`  
B. `--retries`  
C. `--sync`  
D. `--max-rate`  

**10. Why can excessive concurrency be dangerous?**

A. It always causes incorrect URLs  
B. It can overload the target and potentially cause denial of service  
C. It disables HTTP  
D. It automatically deletes discovered resources  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. C  
3. D  
4. A  
5. B  
6. B  
7. C  
8. A  
9. B  
10. B  

</details>

---

## 15. Key Takeaways

- Concurrency allows multiple requests to be processed during overlapping periods.
- Thread count and request rate are different performance controls.
- Dirsearch documents a default thread count of 25.
- Asynchronous execution is the default on Python 3.11 and newer.
- `--sync` forces the synchronous Python stack.
- `--request-backend native` selects the native request backend.
- `-t` / `--threads` controls thread count.
- `--max-rate` limits requests per second.
- `-s` / `--delay` introduces a delay between requests.
- `--timeout` configures request timeouts.
- `--retries` controls retries for failed requests.
- `--skip-on-status 429` can stop processing a target after a rate-limit response.
- HTTP 429 should be treated as a signal to respect the target's rate limits.
- Excessive concurrency can overload an application.
- Higher thread counts do not guarantee proportionally faster scans.
- Performance tuning should consider the target, network, request volume, and authorization scope.

## 16. References

- [Dirsearch Official Usage Guide — Threads and Performance](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official Installation Guide — Execution Modes](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [RFC 6585 — Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Python Documentation — asyncio](https://docs.python.org/3/library/asyncio.html)

## Next Lesson

**Lesson 20 — Output and Reporting**

In the next lesson, we will explore Dirsearch output formats, report generation, structured results, and how to preserve scan findings for documentation and analysis.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>