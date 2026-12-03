# Lab 22 — Thread Configuration

## 1. Lab Overview

In this lab, you will learn how Dirsearch handles concurrent requests and how to configure its thread-related settings.

Content discovery can involve thousands of HTTP requests. Sending requests sequentially can take a long time, especially when the target responds slowly.

Concurrency allows multiple requests to be processed without waiting for every previous request to finish.

Dirsearch supports different runtime models:

- Asynchronous scanning.
- Synchronous threaded scanning.
- Native request backend with its own scheduler.

The `-t` / `--threads` option controls the number of separated brute-force processes. However, it is important to understand that the default asynchronous runtime does not use threads in the same way as the legacy synchronous runtime.

In this lab, you will:

- Understand concurrency and parallel request processing.
- Learn the difference between threads and asynchronous tasks.
- Understand Dirsearch runtime modes.
- Inspect the `-t` / `--threads` option.
- Compare asynchronous and synchronous scanning.
- Observe how response time affects scan duration.
- Understand the relationship between concurrency and server load.
- Choose appropriate settings for controlled assessments.

**Difficulty:** Intermediate

**Estimated Time:** 45–60 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation
- Lab 21 — Soft 404 and Wildcard Responses

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what concurrency means.
2. Understand the difference between sequential and concurrent requests.
3. Explain how threads work at a basic level.
4. Explain asynchronous request processing.
5. Identify Dirsearch's default runtime.
6. Understand the purpose of `-t` / `--threads`.
7. Use `--sync` to select the legacy synchronous Python stack.
8. Compare scan behavior across runtime modes.
9. Understand why more concurrency does not always mean better performance.
10. Select reasonable scan settings for an authorized assessment.

---

## 3. Understanding Sequential Requests

A sequential scan sends a request and waits for its response before moving to the next request.

Imagine a wordlist containing five entries:

```text
admin/
api/
backup/
config/
dashboard/
```

A sequential process behaves conceptually like this:

```text
Request 1: admin/       → Wait for response
Request 2: api/         → Wait for response
Request 3: backup/      → Wait for response
Request 4: config/      → Wait for response
Request 5: dashboard/   → Wait for response
```

Only one request is being processed at a time.

### Example

Assume each request takes approximately one second.

For five requests:

```text
5 requests × 1 second = approximately 5 seconds
```

This is a simplified example. Real request durations vary.

### Limitations

Sequential scanning can be inefficient when:

- The target has high response latency.
- The wordlist contains many entries.
- Network communication takes longer than local processing.
- The application can safely handle multiple concurrent requests.

---

## 4. Understanding Concurrency

Concurrency allows multiple operations to make progress during overlapping periods.

Instead of waiting for one request to finish before starting another, a scanner can manage multiple requests.

Conceptual example:

```text
Request 1: admin/       ──────────────
Request 2: api/           ──────────────
Request 3: backup/          ──────────────
Request 4: config/            ──────────────
Request 5: dashboard/          ──────────────
```

The requests overlap instead of being executed strictly one after another.

### Why Is Concurrency Useful?

Concurrency can improve scan efficiency because HTTP requests often spend time waiting for:

- DNS resolution.
- TCP connection establishment.
- TLS negotiation.
- Server processing.
- Network response transfer.

During these waiting periods, other requests can make progress.

### Important

Concurrency does not mean that every request is processed by a separate CPU core.

It describes overlapping work. The implementation determines whether that work uses threads, asynchronous tasks, processes, or another scheduling mechanism.

---

## 5. Understanding Threads

A thread is an execution path within a process.

A program can use multiple threads to perform different tasks.

For example:

```text
Dirsearch Process
│
├── Thread 1 → HTTP Request A
├── Thread 2 → HTTP Request B
├── Thread 3 → HTTP Request C
└── Thread 4 → HTTP Request D
```

Each thread can perform work independently while sharing the process's memory.

### Basic Threading Characteristics

| Characteristic | Description |
|---|---|
| Execution | Multiple threads can make progress concurrently. |
| Memory | Threads within a process share process memory. |
| Overhead | Thread creation and context switching have costs. |
| Coordination | Shared resources may require synchronization. |
| Use case | Can be useful for concurrent I/O operations. |

### Thread Count

A thread count represents the number of threads configured for a threaded execution model.

For example:

```bash
-t 10
```

This configures a thread count of 10.

However, Dirsearch's current default runtime is asynchronous on supported Python versions.

Therefore, do not assume that `-t 10` means exactly ten operating-system threads are handling requests in the default asynchronous mode.

---

## 6. Understanding Asynchronous Execution

Asynchronous execution allows a program to manage multiple operations without blocking the entire execution flow while waiting for I/O.

Dirsearch uses coroutines for concurrent requests in its default asynchronous Python runtime.

Conceptually:

```text
Async Runtime
│
├── Coroutine A → Waiting for HTTP response
├── Coroutine B → Processing another request
├── Coroutine C → Waiting for network data
└── Coroutine D → Handling a completed response
```

A coroutine can pause while waiting for an operation and allow other work to continue.

### Why Use Async?

Asynchronous execution is particularly useful for network-heavy applications.

It can reduce the overhead associated with switching between operating-system threads.

### Async vs. Threads

| Characteristic | Threading | Asynchronous Execution |
|---|---|---|
| Execution model | Multiple threads | Coroutines managed by an event loop |
| Scheduling | Operating system and runtime | Async event loop |
| Waiting for I/O | Thread may block | Coroutine can yield control |
| Memory | Threads share process memory | Tasks share the same process environment |
| Overhead | Thread management and context switching | Coroutine scheduling overhead |
| Common use | Concurrent I/O and background work | High-concurrency network operations |

Neither model is universally faster.

Performance depends on the implementation, workload, server response time, network conditions, and resource limits.

---

## 7. Understanding Dirsearch Runtime Modes

Current Dirsearch versions support multiple execution models.

### Default Asynchronous Runtime

On supported Python versions, asynchronous mode is the default.

Dirsearch uses coroutines instead of threads for concurrent requests.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt
```

No additional option is required to select the default async runtime.

### Synchronous Python Stack

Dirsearch also provides the legacy synchronous Python stack.

Use:

```text
--sync
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --sync
```

This selects the synchronous Python stack.

### Runtime Comparison

| Runtime | Selection | Description |
|---|---|---|
| Async Python | Default on supported Python versions | Uses coroutines for concurrent requests. |
| Synchronous Python | `--sync` | Uses the legacy threaded Python stack. |
| Native request backend | `--request-backend native` | Uses the native backend with its own scheduler. |

### Important Compatibility Note

The native request backend has its own scheduler and does not use the async runtime in the same way as the Python async stack.

Do not combine runtime options without understanding the selected backend.

For this lab, you will focus on the default async runtime and the synchronous Python stack.

---

## 8. Understanding `-t` / `--threads`

Dirsearch provides:

```text
-t
--threads
```

The thread count controls the number of separated brute-force processes.

The documented default is:

```text
25
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -t NUMBER
```

Long form:

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --threads NUMBER
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -t 20
```

This sets the configured thread count to 20.

### Another Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  --threads 10
```

### Important Runtime Distinction

The meaning of this option must be understood in the context of the selected runtime.

- The default async runtime uses coroutines for concurrent requests.
- The synchronous Python stack uses the legacy threaded execution model.
- The native backend uses its own scheduler.

When studying the effect of thread count, use the synchronous Python stack so that you are examining the threaded execution model directly.

---

## 9. Understanding the Relationship Between Concurrency and Performance

Increasing concurrency can improve performance, but it does not guarantee a faster scan.

Consider these factors:

### 9.1 Server Response Time

A slow server can increase the time required to complete each request.

Concurrency may help keep the scanner productive while some requests are waiting.

### 9.2 Network Latency

High network latency can increase the time spent waiting for responses.

Concurrent requests can help overlap network waiting periods.

### 9.3 Server Capacity

The target server may have limited resources.

Too many concurrent requests can cause:

- Increased CPU usage.
- Increased memory consumption.
- Connection queue pressure.
- Slower application responses.
- Rate limiting.
- Temporary service disruption.

### 9.4 Client Resources

The scanning machine also has resource limits.

High concurrency can increase:

- Open connections.
- Memory usage.
- File descriptor usage.
- CPU overhead.
- Network utilization.

### 9.5 Rate Limits

Some applications restrict how many requests a client can send.

Increasing concurrency can trigger:

```text
429 Too Many Requests
```

It may also result in temporary blocking.

### Key Principle

The goal is not to use the highest possible concurrency.

The goal is to use an appropriate configuration that completes the assessment efficiently without placing unnecessary pressure on the target.

---

## 10. Prepare the Training Environment

For this lab, you will use a local HTTP server with a predictable response delay.

The delay makes it easier to observe how concurrent requests behave.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/thread-lab
cd ~/dirsearch-labs/thread-lab
```

Create:

```text
server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import time


class TrainingHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        path = self.path.split("?")[0]

        # Simulate server processing time.
        time.sleep(0.3)

        body = (
            f"<html><body>"
            f"<h1>Training Endpoint</h1>"
            f"<p>Requested path: {path}</p>"
            f"</body></html>"
        ).encode("utf-8")

        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        self.wfile.write(body)

    def log_message(self, format, *args):
        print(f"[{self.log_date_time_string()}] {self.path}")


server = ThreadingHTTPServer(
    ("127.0.0.1", 8000),
    TrainingHandler
)

print("Thread configuration lab running at http://127.0.0.1:8000")
print("Simulated response delay: 0.3 seconds")

server.serve_forever()
```

### Understanding the Server

The training server:

- Listens on `127.0.0.1:8000`.
- Accepts HTTP requests.
- Waits approximately 0.3 seconds before responding.
- Returns HTTP 200 for every requested path.
- Uses a threaded server so it can handle overlapping requests.

The artificial delay is used to make timing differences easier to observe.

This is a local training environment, not a production server.

---

## 11. Start the Training Server

Start the application:

```bash
cd ~/dirsearch-labs/thread-lab
python3 server.py
```

Keep the server running.

Target:

```text
http://127.0.0.1:8000/
```

Open another terminal.

Verify the server:

```bash
curl -i http://127.0.0.1:8000/test/
```

You should receive an HTTP 200 response.

---

## 12. Prepare a Wordlist

Create:

```text
~/dirsearch-labs/thread-wordlist.txt
```

Add:

```text
admin/
api/
backup/
config/
dashboard/
login/
logout/
profile/
register/
robots.txt
settings/
status/
users/
uploads/
assets/
images/
docs/
health/
search/
version/
```

Inspect the wordlist:

```bash
cat ~/dirsearch-labs/thread-wordlist.txt
```

The wordlist contains 20 candidates.

This is intentionally small so you can repeat scans without generating unnecessary traffic.

---

## 13. Exercise 1 — Run a Default Scan

First, run Dirsearch without specifying a thread count or runtime option.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt
```

Observe:

- The selected runtime information, if displayed.
- Scan duration.
- Number of requests.
- Number of results.

### Record Your Findings

| Observation | Result |
|---|---|
| Runtime | |
| Wordlist entries | 20 |
| Scan duration | |
| Reported results | |
| Errors | |

### Questions

1. Which runtime did Dirsearch use by default?
2. Did you explicitly configure a thread count?
3. Why can the default runtime process concurrent requests?
4. How does the artificial server delay affect the scan?

---

## 14. Exercise 2 — Inspect the Thread Option

Display the common help:

```bash
python3 dirsearch.py -h
```

For the complete option list:

```bash
python3 dirsearch.py -hh
```

Find:

```text
-t
--threads
```

Inspect the documented default.

### Tasks

- Identify the short option.
- Identify the long option.
- Record the documented default.
- Explain what the thread count controls.
- Explain why the default async runtime should not be described as one operating-system thread per request.

---

## 15. Exercise 3 — Run the Synchronous Stack

Now explicitly select the synchronous Python stack.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt \
  --sync
```

Observe the output.

Compare it with the default scan.

### Record Your Findings

| Observation | Default Runtime | Synchronous Runtime |
|---|---|---|
| Runtime | | |
| Scan duration | | |
| Number of results | | |
| Errors | | |
| Observed behavior | | |

### Questions

1. Which runtime was selected by default?
2. Which runtime was selected with `--sync`?
3. Did the result paths change?
4. Did the scan duration change?
5. Why might the two runtime modes behave differently?

Do not assume one runtime must always be faster.

---

## 16. Exercise 4 — Configure the Thread Count

Use the synchronous Python stack to study the thread option.

### Test A — 5 Threads

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt \
  --sync \
  -t 5
```

### Test B — 10 Threads

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt \
  --sync \
  -t 10
```

### Test C — 20 Threads

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt \
  --sync \
  -t 20
```

Record the results.

| Thread Configuration | Scan Duration | Results | Errors |
|---:|---:|---:|---|
| 5 | | | |
| 10 | | | |
| 20 | | | |

### Questions

1. Which configuration completed fastest?
2. Did increasing the thread count reduce scan duration?
3. Did every configuration return the same discoveries?
4. Did you observe any errors?
5. Why might performance stop improving as thread count increases?

**Important:** These values are controlled experiments, not recommended settings for every target.

---

## 17. Exercise 5 — Compare Async and Threaded Execution

Now compare the two execution models again.

### Default Async Runtime

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt
```

### Synchronous Stack with 10 Threads

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/thread-wordlist.txt \
  --sync \
  -t 10
```

### Comparison Table

| Characteristic | Async Runtime | Sync with 10 Threads |
|---|---|---|
| Runtime selection | Default | `--sync` |
| Concurrency model | Coroutines | Threads |
| Thread count behavior | Not equivalent to one thread per request | Threaded configuration |
| Main scheduling model | Async event loop | Threaded execution |
| Performance | Measure locally | Measure locally |

### Analysis

Explain:

- Why asynchronous execution can handle many waiting network operations.
- Why threads can also provide concurrent request processing.
- Why neither model is guaranteed to be faster in every environment.
- Why the runtime should be considered when interpreting thread settings.

---

## 18. Exercise 6 — Observe the Effect of Server Latency

The training server currently waits:

```python
time.sleep(0.3)
```

This simulates 300 milliseconds of server processing delay.

You can experiment with different delays.

For example:

```python
time.sleep(0.1)
```

Or:

```python
time.sleep(0.5)
```

### Procedure

1. Stop the server with `CTRL+C`.
2. Change the delay.
3. Restart the server.
4. Run the same scan.
5. Record the duration.
6. Compare the results.

Use the same wordlist and scanner configuration for each test.

### Record Your Findings

| Server Delay | Runtime | Configuration | Scan Duration |
|---:|---|---|---|
| 0.1 seconds | | | |
| 0.3 seconds | | | |
| 0.5 seconds | | | |

### Questions

1. How did increased response delay affect scan duration?
2. Did concurrency help overlap waiting time?
3. Why is server latency an important performance factor?
4. Why should you keep other scan settings constant during this experiment?

---

## 19. Understanding Why More Threads Are Not Always Better

Increasing the thread count can create additional overhead.

Consider this simplified example:

```text
5 threads
  → Lower concurrency
  → Fewer simultaneous operations

20 threads
  → Higher concurrency
  → More simultaneous operations

100 threads
  → Potentially excessive concurrency
  → Increased resource and server pressure
```

The exact outcome depends on the runtime and target.

### Potential Problems

**1. Server overload**

The target may struggle to process too many requests.

**2. Rate limiting**

The application may return HTTP 429.

**3. Connection failures**

The server or network may reject additional connections.

**4. Increased resource consumption**

The scanning machine may use more memory and network resources.

**5. Unstable scan results**

Overloaded servers may respond inconsistently or produce timeouts.

### Recommended Approach

For an authorized assessment:

1. Begin with conservative settings.
2. Observe response times.
3. Monitor errors and status codes.
4. Increase concurrency gradually when appropriate.
5. Stop increasing when performance no longer improves.
6. Respect the target's rate limits and operational constraints.

---

## 20. Practical Exercises

### Exercise 1 — Identify the Runtime

- [ ] Run Dirsearch with default settings.
- [ ] Identify the selected runtime.
- [ ] Run `python3 dirsearch.py -hh`.
- [ ] Locate the thread option.
- [ ] Explain the default async behavior.

### Exercise 2 — Run Synchronous Mode

- [ ] Run a scan with `--sync`.
- [ ] Record the scan duration.
- [ ] Record the number of results.
- [ ] Compare it with the default runtime.

### Exercise 3 — Configure Thread Counts

- [ ] Run with `--sync -t 5`.
- [ ] Run with `--sync -t 10`.
- [ ] Run with `--sync -t 20`.
- [ ] Record each duration.
- [ ] Compare the results.

### Exercise 4 — Test Different Latencies

- [ ] Use a 0.1-second server delay.
- [ ] Run the scan.
- [ ] Use a 0.3-second server delay.
- [ ] Run the scan.
- [ ] Use a 0.5-second server delay.
- [ ] Compare the durations.

### Exercise 5 — Explain Concurrency

Write a short explanation covering:

- Sequential requests.
- Concurrent requests.
- Threads.
- Coroutines.
- Async execution.
- The purpose of `--threads`.

### Exercise 6 — Choose a Configuration

Imagine you are scanning an authorized application that responds slowly and has strict rate limits.

Explain:

1. Why maximum concurrency is not necessarily appropriate.
2. Which factors you would monitor.
3. How you would adjust the configuration.
4. When you would stop increasing concurrency.

---

## 21. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Scan is slower than expected | Server latency or network delay | Inspect response times and network conditions. |
| Increasing threads does not improve performance | Another bottleneck is limiting throughput | Review server capacity and client resources. |
| HTTP 429 responses appear | Target rate limiting | Reduce request pressure and respect the target's limits. |
| Connection errors appear | Too many concurrent connections or network instability | Reduce concurrency and investigate the connection. |
| Different runtime produces different durations | Different scheduling and execution models | Repeat tests with consistent conditions. |
| Results differ between scans | Dynamic application behavior or temporary errors | Verify important paths manually. |
| `--threads` is misunderstood in async mode | Runtime models are being mixed up | Compare default async mode with `--sync`. |
| Server becomes unresponsive | Excessive request pressure | Stop the scan and reduce concurrency. |

---

## 22. Knowledge Check

**Q1.** What is sequential request processing?

**Q2.** What is concurrency?

**Q3.** What is a thread?

**Q4.** What is a coroutine?

**Q5.** What is the difference between threads and asynchronous execution?

**Q6.** Which runtime does Dirsearch use by default on supported Python versions?

**Q7.** What does `--sync` do?

**Q8.** What is the purpose of `-t` / `--threads`?

**Q9.** What is the documented default thread count?

**Q10.** Does `-t 20` mean that the default async runtime uses exactly 20 operating-system threads for requests?

**Q11.** Why can increasing concurrency improve scan performance?

**Q12.** Why can excessive concurrency cause problems?

**Q13.** How can server response latency affect scan duration?

**Q14.** Why should you monitor HTTP 429 responses?

**Q15.** Why is the highest possible thread count not always the best configuration?

---

## 23. Lab Completion Criteria

This lab is complete when:

- You understand sequential request processing.
- You understand concurrency.
- You can explain threads.
- You can explain asynchronous execution.
- You know Dirsearch's default runtime behavior.
- You understand the purpose of `-t` / `--threads`.
- You can select the synchronous stack with `--sync`.
- You can compare async and threaded execution.
- You can perform basic thread configuration experiments.
- You understand the relationship between concurrency and server load.
- You can select reasonable settings for an authorized assessment.

**Expected Result:** You can explain Dirsearch's runtime models, configure the legacy threaded execution mode, and understand how concurrency affects scan performance and target load.

---

## 24. Next Lab

**Lab 23 — Rate Limit and Retry Handling**

In the next lab, you will learn how to control request frequency and handle temporary failures.

Topics include:

- Understanding request rate.
- Configuring `--max-rate`.
- Using `--delay`.
- Understanding `--retries`.
- Handling HTTP 429 responses.
- Understanding rate limiting.
- Choosing controlled request settings.
- Avoiding unnecessary traffic.

---

## 25. Official References

- [Dirsearch — Usage Guide: Threads and Asynchronous Mode](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Installation and Runtime Options](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>