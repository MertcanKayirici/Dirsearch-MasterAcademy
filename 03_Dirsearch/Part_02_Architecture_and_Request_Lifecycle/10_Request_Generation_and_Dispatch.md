# 10 — Request Generation and Dispatch

## 1. Overview

After Dirsearch processes its wordlist, it needs to turn candidate paths into HTTP requests and execute those requests against the target.

This process involves two closely related operations:

- **Request generation:** Preparing the HTTP request using the target, candidate path, and configured request options.
- **Request dispatch:** Scheduling and sending the prepared request through the selected request backend.

Understanding these operations helps explain how Dirsearch transforms a list of possible paths into actual network traffic.

This lesson focuses on request preparation and execution. Detailed response analysis is covered in Lesson 11.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain how candidate paths become HTTP requests.
- Identify the request components that Dirsearch can configure.
- Understand how HTTP methods, headers, cookies, and request bodies affect requests.
- Distinguish request generation from request dispatch.
- Explain the role of asynchronous, synchronous, and native execution modes.
- Understand the relationship between concurrency and request-rate controls.

---

## 2. From Candidate to HTTP Request

Consider this target:

```text
https://example.com
```

And this wordlist:

```text
admin
login
dashboard
```

After wordlist processing, Dirsearch has candidate paths:

```text
/admin
/login
/dashboard
```

Each candidate can be used to prepare an HTTP request.

For example:

```http
GET /admin HTTP/1.1
Host: example.com
```

The same process is repeated for other candidates.

Conceptually:

```text
Wordlist Entry
      |
      v
Candidate Path
      |
      v
Target URL + Candidate
      |
      v
Request Configuration
      |
      v
HTTP Request
      |
      v
Request Dispatch
```

This is a logical representation of the process, not a literal internal function-call diagram.

---

## 3. HTTP Request Components

An HTTP request contains several components.

Example:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: CustomScanner/1.0
Accept: */*
Cookie: session=example
```

Let's examine the components.

| Component | Example | Purpose |
|---|---|---|
| Method | `GET` | Defines the HTTP operation |
| Request target | `/admin` | Identifies the requested path |
| HTTP version | `HTTP/1.1` | Identifies the protocol version |
| Host header | `example.com` | Identifies the target host |
| User-Agent | `CustomScanner/1.0` | Identifies the client |
| Accept | `*/*` | Indicates acceptable response media types |
| Cookie | `session=example` | Sends cookie data to the server |

The exact request structure depends on the selected HTTP implementation and configuration.

---

## 4. HTTP Methods

An HTTP method describes the operation requested from the server.

Dirsearch supports configuring the HTTP method with:

```bash
-m
```

or:

```bash
--http-method
```

### GET

GET is commonly used to retrieve resources.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m GET
```

A conceptual request:

```http
GET /admin HTTP/1.1
Host: example.com
```

### HEAD

HEAD requests ask for response headers without requesting the response body in the normal way.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m HEAD
```

A conceptual request:

```http
HEAD /admin HTTP/1.1
Host: example.com
```

Some servers handle HEAD differently from GET. Therefore, a HEAD scan may produce results that differ from a GET scan.

### POST

POST sends data to the server.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST
```

A POST request may require a request body or application-specific parameters to behave meaningfully.

**Important:** Changing the method can change server behavior. Do not assume that GET, HEAD, and POST will return equivalent results.

---

## 5. Request Bodies

Some applications expect data in the body of a request.

Dirsearch provides:

```bash
-d
```

or:

```bash
--data
```

to configure request data.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d "mode=test"
```

Conceptual request:

```http
POST /admin HTTP/1.1
Host: example.com
Content-Length: 10

mode=test
```

The request body can also be loaded from a file:

```bash
--data-file body.txt
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt
```

### When Is This Useful?

Request bodies can be relevant when testing applications that require specific request data.

However, directory discovery usually focuses on identifying paths. A request body should only be supplied when it is relevant to the authorized test.

Do not confuse:

| Option | Purpose |
|---|---|
| `--data` | Supplies request body data directly |
| `--data-file` | Loads request body data from a file |
| `--raw` | Loads a complete raw HTTP request |

---

## 6. Custom Headers

Headers provide additional information to the server.

Dirsearch supports custom headers through:

```bash
-H
```

or:

```bash
--header
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "X-Training-Environment: lab"
```

A conceptual request:

```http
GET /admin HTTP/1.1
Host: example.com
X-Training-Environment: lab
```

Multiple headers can be supplied:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json" \
  -H "X-Training-Environment: lab"
```

Headers can also be loaded from a file:

```bash
--headers-file headers.txt
```

Example file:

```text
Accept: application/json
X-Training-Environment: lab
```

### Why Headers Matter

An application may behave differently depending on request headers.

For example:

- `Accept` may influence the response representation.
- `Authorization` may provide authentication information.
- `Cookie` may identify a session.
- `Host` may influence virtual-host routing.

Headers should be selected according to the application being tested.

---

## 7. Cookies and Authentication

Some resources are available only to authenticated users.

Dirsearch supports cookie configuration through:

```bash
--cookie
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "session=example"
```

A conceptual request:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session=example
```

Authentication can also be configured using:

```bash
--auth
```

and:

```bash
--auth-type
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "username:password" \
  --auth-type basic
```

Authentication configuration should be handled carefully.

- Use credentials only for systems you are authorized to test.
- Avoid placing real credentials in shell history.
- Do not commit tokens or session cookies to a repository.
- Use a dedicated test account where possible.

Detailed authentication and proxy workflows are covered in later lessons.

---

## 8. User-Agent Configuration

The User-Agent header identifies the client making the request.

Dirsearch supports a custom User-Agent:

```bash
--user-agent
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --user-agent "DirsearchTraining/1.0"
```

It also supports randomized User-Agent selection:

```bash
--random-agent
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --random-agent
```

A User-Agent can influence how a server or application handles a request.

Randomization does not guarantee anonymity or bypass security controls. It should not be treated as a substitute for authorization or responsible testing.

---

## 9. Request Dispatch

Once a request has been prepared, it must be scheduled and sent.

This is the dispatch stage.

Dirsearch supports different execution approaches.

### 9.1 Asynchronous Execution

On supported Python versions, Dirsearch uses an asynchronous runtime by default.

Asynchronous execution allows the program to manage multiple network operations without requiring a dedicated operating-system thread for every request.

Conceptually:

```text
Request A ─────── Waiting for response
Request B ──── Waiting for response
Request C ───────── Waiting for response

        Other operations can progress
        while requests are waiting.
```

This is particularly useful for network-bound workloads.

### 9.2 Synchronous Execution

Dirsearch provides:

```bash
--sync
```

This selects the synchronous execution stack.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --sync
```

Synchronous execution is an alternative runtime mode. It should not be assumed to have identical scheduling behavior to asynchronous execution.

### 9.3 Native Request Backend

Dirsearch also provides an optional native Rust request backend.

Select it with:

```bash
--request-backend native
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --request-backend native
```

The native backend has its own scheduler.

It should not be treated as simply another setting for the Python asynchronous runtime.

In particular, the native backend cannot be combined with `--async`.

### Execution Mode Comparison

| Mode | Description |
|---|---|
| Default async runtime | Asynchronous execution on supported Python versions |
| `--sync` | Synchronous execution stack |
| `--request-backend native` | Optional native Rust request backend |

The selected backend affects how requests are executed. Avoid assuming that all modes use the same concurrency implementation.

---

## 10. Concurrency and Request Rate

Concurrency and request rate are related, but they are not the same.

### Concurrency

Concurrency describes how many operations can be active at the same time.

Dirsearch provides:

```bash
-t
```

or:

```bash
--threads
```

The documented default is 25.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -t 10
```

The meaning of this setting should be interpreted in the context of the selected execution mode. Do not automatically equate it with the number of active asynchronous tasks or native scheduler operations.

### Maximum Request Rate

Dirsearch provides:

```bash
--max-rate
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-rate 10
```

This controls the maximum request rate.

### Delay

Dirsearch also supports:

```bash
--delay
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --delay 0.5
```

This introduces a delay between requests.

### Comparison

| Setting | Main purpose |
|---|---|
| `--threads` | Controls the configured thread count |
| `--max-rate` | Limits request rate |
| `--delay` | Introduces a pause between requests |

A higher concurrency setting does not necessarily produce a higher successful request rate.

Network latency, server response time, rate limiting, and backend behavior all influence actual performance.

---

## 11. Timeouts and Retries During Dispatch

Requests do not always complete successfully.

A server may be slow, a network connection may fail, or an intermediary may interrupt communication.

Dirsearch provides:

```bash
--timeout
```

to configure the request timeout.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --timeout 10
```

It also provides:

```bash
--retries
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --retries 2
```

Retries allow additional attempts when retry conditions are met.

These settings influence the execution of requests, but they do not guarantee that every request will eventually succeed.

### Responsible Configuration

For an authorized lab:

- Start with conservative concurrency.
- Use a reasonable timeout.
- Avoid unnecessary retries.
- Reduce request rate if the server returns HTTP 429.
- Stop the scan if the target becomes unstable.

---

## 12. A Complete Request Generation Example

Consider an authorized test environment:

```text
Target: http://127.0.0.1:8080
Wordlist:
    admin
    dashboard
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -m GET \
  -H "X-Training-Environment: lab" \
  --user-agent "DirsearchTraining/1.0" \
  --timeout 10 \
  --retries 1
```

For the candidate `admin`, a conceptual request could resemble:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
X-Training-Environment: lab
User-Agent: DirsearchTraining/1.0
```

The process is:

1. Dirsearch obtains the candidate `admin`.
2. It combines the candidate with the target.
3. It prepares the request using the configured method and headers.
4. The selected backend schedules and sends the request.
5. The target returns a response or an execution error occurs.
6. The response is passed to subsequent processing stages.

The next lesson examines what happens after a response is received.

---

## 13. Common Misunderstandings

### Misunderstanding 1 — Request Generation and Dispatch Are the Same

Incorrect.

Request generation prepares the request. Dispatch schedules and sends it.

### Misunderstanding 2 — Async Means One Thread Per Request

Incorrect.

Asynchronous execution can manage multiple network operations without creating a dedicated operating-system thread for each one.

### Misunderstanding 3 — More Threads Always Mean More Requests Per Second

Incorrect.

Request rate depends on several factors, including rate limits, network latency, backend behavior, and server response time.

### Misunderstanding 4 — Changing the User-Agent Makes a Scan Anonymous

Incorrect.

The User-Agent is only one request header. It does not hide the source IP address or guarantee anonymity.

### Misunderstanding 5 — A Request Body Is the Same as a Raw Request

Incorrect.

A request body contains the data sent with a request. A raw request file represents a complete HTTP request.

### Misunderstanding 6 — Retries Guarantee Success

Incorrect.

Retries only provide additional attempts. Persistent failures may still prevent a request from completing.

---

## 14. Practical Exercises

Perform these exercises only against a local lab or a system you are explicitly authorized to test.

### Exercise 1 — Inspect the Default Request

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Identify the target, candidate paths, and default request behavior.

### Exercise 2 — Change the HTTP Method

Run two separate tests:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -m GET
```

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -m HEAD
```

Compare the responses.

### Exercise 3 — Add a Custom Header

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "X-Training-Environment: lab"
```

Identify why the header is included in the request.

### Exercise 4 — Compare Execution Modes

Compare the default execution mode with:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --sync
```

Observe any differences in execution behavior.

### Exercise 5 — Configure Conservative Rate Control

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --max-rate 5 \
  --timeout 10 \
  --retries 1
```

Explain the purpose of each execution-related option.

---

## 15. Knowledge Check

**Question 1**

What is the difference between request generation and request dispatch?

**Question 2**

Which option configures the HTTP method?

**Question 3**

Which option supplies request body data directly?

**Question 4**

Which option loads request body data from a file?

**Question 5**

What is the purpose of a custom HTTP header?

**Question 6**

What does `--sync` select?

**Question 7**

Which option selects the native Rust request backend?

**Question 8**

Why should `--threads` not automatically be interpreted as the number of active asynchronous tasks?

**Question 9**

What is the difference between concurrency and request rate?

**Question 10**

Does changing the User-Agent guarantee anonymity?

### Answer Key

1. Request generation prepares the HTTP request; dispatch schedules and sends it.
2. `-m` or `--http-method`.
3. `-d` or `--data`.
4. `--data-file`.
5. It supplies additional information or instructions to the server through the request.
6. The synchronous execution stack.
7. `--request-backend native`.
8. Because the selected execution mode may use a different scheduling mechanism.
9. Concurrency controls simultaneous operations; request rate controls how frequently requests are sent.
10. No. It changes a request header but does not hide the source of the connection.

---

## 16. Key Takeaways

- Wordlist candidates are transformed into target-specific request paths.
- Request generation prepares the HTTP method, headers, body, and other settings.
- Request dispatch schedules and sends the prepared request.
- Dirsearch supports configurable HTTP methods, headers, cookies, authentication, and request bodies.
- Asynchronous, synchronous, and native execution modes have different execution characteristics.
- The native request backend has its own scheduler and cannot be combined with `--async`.
- Concurrency and request-rate controls solve different problems.
- Timeouts and retries affect request execution but do not guarantee success.
- Responsible request configuration helps prevent unnecessary load on authorized test systems.

---

## 17. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>