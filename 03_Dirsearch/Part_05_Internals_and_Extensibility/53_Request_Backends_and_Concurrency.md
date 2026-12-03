# 53. Request Backends and Concurrency

## 1. Overview

Dirsearch needs to send many HTTP requests while performing web path discovery.

For example, a scan might test these paths:

```text
/admin
/login
/dashboard
/api
/backup
```

Sending every request sequentially can make a scan unnecessarily slow.

To improve performance, Dirsearch supports different request execution models.

The current implementation provides three important runtime choices:

1. **Asynchronous Python backend** — the default runtime on Python 3.11 and newer.
2. **Synchronous Python stack** — the legacy threaded execution model.
3. **Native Rust backend** — an optional backend with its own scheduler.

Understanding these models is essential when investigating performance, compatibility, concurrency, and request behavior.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between sequential and concurrent execution.
- Understand asynchronous execution.
- Understand the legacy threaded Python stack.
- Identify the native Rust request backend.
- Understand how Dirsearch selects a backend.
- Interpret the role of `--threads`.
- Understand rate limiting and request scheduling.
- Investigate backend compatibility and performance.
- Choose an appropriate execution model for an authorized scan.

---

## 2. Sequential vs. Concurrent Requests

Before exploring Dirsearch's backends, we need to understand concurrency.

### 2.1 Sequential Execution

Sequential execution sends one request and waits for its completion before sending the next request.

```text
Request 1 ──────────> Response 1
                          |
Request 2 ────────────────> Response 2
                                  |
Request 3 ────────────────────────> Response 3
```

Conceptual Python example:

```python
for path in paths:
    response = send_request(path)
    process_response(response)
```

Advantages:

- Simple execution model.
- Easier to reason about.
- Naturally limits simultaneous requests.

Disadvantages:

- Network waiting time accumulates.
- Slow responses delay subsequent requests.
- Large wordlists can take a long time to process.

### 2.2 Concurrent Execution

Concurrent execution allows multiple requests to be in progress during overlapping periods.

```text
Request 1 ───────────────>
Request 2    ───────────────>
Request 3       ───────────────>
Request 4          ───────────────>
```

The requests do not need to finish in the same order they were started.

Advantages:

- Better utilization of network waiting time.
- More efficient scanning under suitable conditions.
- Less time spent waiting for one request at a time.

Disadvantages:

- More complex scheduling.
- Increased resource consumption.
- Greater pressure on the target.
- More complicated interruption and result handling.

**Important:** Concurrency does not automatically mean that every request is executed simultaneously. The scheduler, rate controls, available resources, and backend implementation determine how much work can be active.

---

## 3. The Three Request Execution Models

Dirsearch provides different execution models for compatibility and performance.

| Model | Technology | Selection |
|---|---|---|
| Async Python | Python coroutines | Default on Python 3.11+ |
| Synchronous Python | Legacy threaded stack | `--sync` |
| Native | Rust request backend | `--request-backend native` |

These models should not be treated as interchangeable implementations with identical capabilities.

They have different runtime behavior and compatibility characteristics.

---

## 4. Asynchronous Python Backend

<badge color="success">Default runtime</badge>

On Python 3.11 and newer, asynchronous mode is the default runtime.

Instead of relying on a separate thread for every concurrent operation, asynchronous code uses coroutines.

### 4.1 What Is Asynchronous Programming?

Asynchronous programming allows a program to suspend an operation while waiting for an external event and continue other available work.

Consider an HTTP request:

1. Dirsearch sends a request.
2. The remote server takes time to respond.
3. The request operation waits for network activity.
4. Other scheduled operations can make progress.
5. The original request resumes when its response becomes available.

This is particularly useful for network applications because much of their execution time can be spent waiting for remote systems.

### 4.2 A Simple Python Example

The following example demonstrates the basic concept using Python's `asyncio` library.

```python
import asyncio


async def perform_request(number):
    print(f"Starting request {number}")

    await asyncio.sleep(2)

    print(f"Completed request {number}")


async def main():
    tasks = [
        perform_request(1),
        perform_request(2),
        perform_request(3),
    ]

    await asyncio.gather(*tasks)


asyncio.run(main())
```

This example uses `asyncio.sleep()` to simulate waiting.

It does not send HTTP requests.

The important concepts are:

- `async def` defines a coroutine function.
- `await` suspends the current coroutine until an operation completes.
- `asyncio.gather()` schedules multiple awaitable operations.
- `asyncio.run()` starts the asynchronous program.

### 4.3 Why Async Is Useful for Dirsearch

Directory discovery is heavily dependent on network operations.

A scanner frequently waits for:

- DNS resolution.
- TCP connections.
- TLS negotiation.
- HTTP responses.
- Redirect handling.
- Response processing.

Asynchronous execution can make better use of time spent waiting for network operations.

The official Dirsearch documentation also highlights lower CPU overhead compared with switching between thread contexts.

### 4.4 Selecting Async Mode

On supported Python versions, async is already the default.

You can explicitly select it with:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --async
```

Use this against a local test service or another explicitly authorized target.

---

## 5. Synchronous Python Stack

<badge color="warning">Legacy compatibility mode</badge>

Dirsearch also retains its synchronous Python stack.

This is the legacy threaded execution model.

You can select it with:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --sync
```

### 5.1 What Is a Thread?

A thread is an execution unit within a process.

A process can contain multiple threads that execute concurrently.

Conceptually:

```text
Python Process
│
├── Thread 1
│   └── Request A
│
├── Thread 2
│   └── Request B
│
├── Thread 3
│   └── Request C
│
└── Thread 4
    └── Request D
```

This diagram illustrates a generic threaded architecture, not an exact representation of Dirsearch's internal thread allocation.

### 5.2 Why Keep a Threaded Backend?

A legacy execution model can remain useful for:

- Compatibility.
- Benchmarking.
- Comparing runtime behavior.
- Investigating backend-specific problems.
- Supporting environments where a particular async behavior is unsuitable.

The presence of a synchronous mode does not mean it is always preferable.

For new scans on supported Python versions, the async runtime is the documented default.

---

## 6. Native Rust Request Backend

<badge color="info">Optional native backend</badge>

Dirsearch also supports a native request backend implemented in Rust.

It is selected with:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --request-backend native
```

The native backend is designed to perform supported HTTP scanning operations using native code.

### 6.1 Why Rust?

Rust provides:

- Compiled execution.
- Memory-safety guarantees.
- Native networking libraries.
- Efficient concurrent execution primitives.

The Dirsearch native implementation uses technologies including:

- PyO3 for Python integration.
- `reqwest` for HTTP operations.
- `tokio` for asynchronous execution.

These are implementation technologies, not additional CLI options.

### 6.2 Native Backend Responsibilities

The native backend includes functionality for:

- Batch HTTP GET requests.
- Native request scheduling.
- Supported response filtering.
- Returning result events to the Python application.

The native implementation can also evaluate supported matching and filtering operations.

The Python application remains responsible for important application-level behavior.

### 6.3 Native Backend Has Its Own Scheduler

This is an important architectural distinction.

The native backend owns its scheduler.

Therefore, it does not use the Python async scheduler as its execution model.

The following combination is rejected:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --request-backend native \
    --async
```

Do not combine the native backend with `--async`.

### 6.4 Native Backend Compatibility

The native backend is not a universal replacement for every Python request workflow.

Its supported request features and compatibility limitations should be checked in the current native backend documentation.

For example, the current documentation describes native scanning for supported GET requests.

Do not assume that every authentication type, request body, proxy configuration, or advanced feature behaves identically across all backends.

---

## 7. Understanding `--threads`

One of the most important details in the current Dirsearch implementation is the meaning of the thread option.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -t 20
```

The `-t` or `--threads` option controls the number of separate brute-force processes.

Its documented default is:

```text
25
```

### 7.1 Important Distinction

Do not automatically interpret `--threads` as the exact number of concurrent asynchronous HTTP requests.

The current async runtime uses coroutines rather than threads for concurrent requests.

Therefore:

- Thread count and coroutine concurrency are different concepts.
- The async scheduler controls asynchronous request execution.
- The native backend has its own scheduler.
- The legacy synchronous stack uses the threaded Python execution model.

This distinction matters when analyzing performance.

### 7.2 Example

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --sync \
    -t 10
```

This selects the synchronous Python stack and specifies the thread/process-related setting.

Always inspect the documentation for the selected runtime before assuming how a numeric setting affects concurrency.

---

## 8. Request Rate Control

Concurrency and request rate are related, but they are not the same thing.

### 8.1 Concurrency

Concurrency describes how much work can be in progress during overlapping periods.

### 8.2 Request Rate

Request rate describes how frequently requests are sent.

For example:

```text
Maximum rate: 5 requests per second
```

This is a rate limit, not a statement that only five requests can ever be active.

### 8.3 Using `--max-rate`

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --max-rate 5
```

This sets a maximum request rate.

### 8.4 Using `--delay`

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --delay 0.5
```

This introduces a delay between requests according to the option's documented behavior.

### 8.5 Why Rate Control Matters

Uncontrolled request volume can:

- Overload a server.
- Trigger rate limiting.
- Produce HTTP 429 responses.
- Distort performance measurements.
- Interfere with other users.
- Cause an assessment to exceed its authorized operational limits.

Always respect the target's approved request rate.

---

## 9. Backend Selection

Choosing a backend depends on the objective and compatibility requirements.

### 9.1 Default Async Runtime

Use the default runtime for ordinary scanning on supported Python versions.

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000
```

### 9.2 Synchronous Python Runtime

Use the legacy stack when testing compatibility or comparing execution behavior.

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --sync
```

### 9.3 Native Backend

Use the native backend when its supported feature set matches your requirements.

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --request-backend native
```

### 9.4 Comparison

| Consideration | Async Python | Synchronous Python | Native Rust |
|---|---|---|---|
| Execution model | Coroutines | Threaded stack | Native scheduler |
| Default on Python 3.11+ | Yes | No | No |
| Selection | Default or `--async` | `--sync` | `--request-backend native` |
| Scheduler | Python async runtime | Threaded execution | Native scheduler |
| Compatibility | Python backend features | Legacy Python stack | Supported native feature set |
| Main purpose | General concurrent scanning | Compatibility and comparison | Native request execution |

---

## 10. Troubleshooting Backend Problems

When a scan behaves unexpectedly, identify the selected backend before investigating further.

### 10.1 Async and Native Conflict

**Symptom:** The application rejects a combination of `--request-backend native` and `--async`.

**Cause:** The native backend has its own scheduler.

**Resolution:** Remove `--async` when selecting the native backend.

### 10.2 Unexpected Performance

**Symptom:** Increasing `-t` does not produce the expected performance improvement.

**Possible causes:**

- You are using the async runtime.
- The server is responding slowly.
- DNS or connection setup is the bottleneck.
- The request rate is limited.
- The target is applying rate limits.
- The network path is unstable.

**Investigation:**

1. Identify the selected backend.
2. Inspect the current rate and delay settings.
3. Check server response times.
4. Compare a controlled test with another backend.
5. Keep the target and wordlist identical during comparisons.

### 10.3 Native Backend Installation Problems

**Symptom:** Dirsearch cannot load its native module.

**Possible causes:**

- The native extension was not installed.
- The Python version is incompatible.
- Build dependencies are missing.
- The native module was built for a different environment.

The official installation documentation describes the requirements for native builds, including Python 3.14, Rust, Python development headers, and a C compiler for the documented native build path.

Do not assume that installing the Python-only package automatically provides the native backend.

### 10.4 Proxy Compatibility

Proxy support differs by backend.

The current usage documentation describes:

- Threaded and native engines supporting SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h.
- Async engine support for SOCKS5 and SOCKS5h.
- Native support for username/password proxy authentication with HTTP(S) and SOCKS5.

If a proxy does not work, check the proxy protocol and selected backend before changing unrelated settings.

---

## 11. Performance Benchmarking

A benchmark is useful only when the comparison is controlled.

Do not compare two backends using different targets, wordlists, or request conditions.

### 11.1 Benchmark Variables

Record the following:

| Variable | Example |
|---|---|
| Target | Local test server |
| Wordlist | Same file for each run |
| Backend | Async Python |
| Runtime | Same Python version |
| Timeout | Same value |
| Retries | Same value |
| Request rate | Same limit |
| Result count | Record observed results |
| Duration | Record elapsed time |

### 11.2 Example Test Plan

Run an authorized local scan with the default async runtime:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    --timeout 5 \
    --retries 1 \
    --max-rate 5 \
    -o async-results.txt
```

Run a comparable synchronous scan:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    --sync \
    -t 5 \
    --timeout 5 \
    --retries 1 \
    --max-rate 5 \
    -o sync-results.txt
```

If the native backend is installed and the test request type is supported:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    --request-backend native \
    --timeout 5 \
    --retries 1 \
    --max-rate 5 \
    -o native-results.txt
```

Use the same target conditions and wordlist for all runs.

Do not infer that one backend is universally faster from a single measurement.

### 11.3 Calculate Requests per Second

If a scan sends 500 requests in 20 seconds:

\[
\text{Requests per second} =
\frac{500}{20} = 25
\]

This is an observed average throughput.

It is not necessarily the configured maximum rate.

### 11.4 Benchmarking Checklist

- [ ] Same target.
- [ ] Same wordlist.
- [ ] Same request method.
- [ ] Same timeout.
- [ ] Same retry policy.
- [ ] Same rate limit.
- [ ] Same network conditions.
- [ ] Backend recorded.
- [ ] Duration recorded.
- [ ] Results checked for completeness.

---

## 12. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Identify the Default Runtime

**Objective:** Verify the default request execution model.

Tasks:

1. Check your Python version.
2. Open the official usage documentation.
3. Identify the default runtime for Python 3.11 and newer.
4. Run `python3 dirsearch.py -h`.
5. Locate the `--async` and `--sync` options.
6. Write down the differences.

### Lab 02 — Compare Async and Synchronous Modes

**Objective:** Observe the two Python execution models.

Use an authorized local test service.

Run:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt
```

Then:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    --sync
```

Record:

- Runtime mode.
- Duration.
- Result count.
- Errors.
- Any differences in output.

Do not assume that the faster result is automatically the better result.

### Lab 03 — Investigate the Native Backend

**Objective:** Understand the native implementation.

Tasks:

1. Open the `native/` directory.
2. Read `native/README.md`.
3. Identify the role of PyO3.
4. Identify the role of `reqwest`.
5. Identify the role of `tokio`.
6. Find the documented native build requirements.
7. Explain why the native backend has its own scheduler.

If you do not have the required build environment, source inspection is sufficient for this exercise.

### Lab 04 — Understand Rate Control

**Objective:** Distinguish concurrency from request rate.

Run a controlled local scan with:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    --max-rate 2
```

Then repeat with a different approved rate.

Record the elapsed time and observed request behavior.

Do not exceed the limits of your local test environment.

### Lab 05 — Trace Backend Selection

**Objective:** Follow backend selection through the source.

Tasks:

1. Search for `request-backend`.
2. Find the option declaration.
3. Find the default value.
4. Find the code that selects the execution path.
5. Identify where the native backend is initialized.
6. Identify where the async and synchronous paths diverge.
7. Record the relevant files and functions.

Use:

```bash
grep -RIn "request-backend" lib/
```

and:

```bash
grep -RIn "async" lib/
```

The exact implementation may change between versions, so document what you actually find.

---

## 13. Knowledge Check

**Question 1:** What is the default runtime on Python 3.11 and newer?

A. Native Rust  
B. Asynchronous Python  
C. Sequential Python  
D. Multiprocessing only

**Question 2:** Which option selects the legacy synchronous Python stack?

A. `--native`  
B. `--threads`  
C. `--sync`  
D. `--sequential`

**Question 3:** Which option selects the native request backend?

A. `--request-backend native`  
B. `--async native`  
C. `--rust`  
D. `--backend-thread`

**Question 4:** Why can't the native backend be combined with `--async`?

A. Native requests do not support HTTP.  
B. The native backend has its own scheduler.  
C. Python cannot import Rust modules.  
D. Async execution requires Windows.

**Question 5:** What does `--threads` control according to the current usage documentation?

A. The exact number of async coroutines.  
B. The number of separate brute-force processes.  
C. The number of DNS servers.  
D. The maximum response size.

**Question 6:** What does `--max-rate` control?

A. Maximum response size.  
B. Maximum request rate.  
C. Maximum recursion depth.  
D. Maximum number of wordlists.

**Question 7:** Which technology is used for asynchronous execution in the native implementation?

A. Flask  
B. Django  
C. Tokio  
D. SQLite

**Question 8:** What is the correct approach to comparing backends?

A. Use different targets and wordlists.  
B. Increase every setting until one backend wins.  
C. Keep test conditions controlled and record the results.  
D. Compare only the first few requests.

---

## 14. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Async Python is the default on Python 3.11 and newer. |
| 2 | C | `--sync` selects the legacy synchronous Python stack. |
| 3 | A | `--request-backend native` selects the native backend. |
| 4 | B | The native backend owns its scheduler. |
| 5 | B | `--threads` controls separate brute-force processes. |
| 6 | B | `--max-rate` limits request rate. |
| 7 | C | The native implementation uses Tokio. |
| 8 | C | Controlled conditions are necessary for meaningful comparisons. |

---

## 15. Key Takeaways

- Dirsearch supports asynchronous Python, synchronous Python, and native Rust request execution.
- Async Python is the default runtime on Python 3.11 and newer.
- `--sync` selects the legacy threaded Python stack.
- `--request-backend native` selects the Rust native request backend.
- The native backend has its own scheduler and cannot be combined with `--async`.
- `--threads` controls separate brute-force processes; do not equate it with async coroutine concurrency.
- Concurrency and request rate are different concepts.
- `--max-rate` and `--delay` provide request pacing controls.
- Backend capabilities and proxy compatibility differ.
- Meaningful performance comparisons require controlled test conditions.

---

## 16. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Installation](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch — Native Backend README](https://github.com/maurosoria/dirsearch/blob/master/native/README.md)
- [Dirsearch — Building](https://github.com/maurosoria/dirsearch/blob/master/docs/building.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Python — asyncio](https://docs.python.org/3/library/asyncio.html)
- [Tokio — Official Documentation](https://tokio.rs/)
- [Reqwest — Rust HTTP Client](https://docs.rs/reqwest/latest/reqwest/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>