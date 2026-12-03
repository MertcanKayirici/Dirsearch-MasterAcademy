# 07 — Request Lifecycle

## 1. Overview

Every directory or file discovery operation in Dirsearch involves an HTTP request and a sequence of processing stages.

Understanding the request lifecycle helps you understand how Dirsearch transforms a wordlist entry into an HTTP request, sends it to a target, evaluates the response, and records the result.

This lesson presents a conceptual model of that lifecycle. It describes observable behavior and documented capabilities without assuming that every stage corresponds to a specific internal class or function.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between a request lifecycle and a complete scan lifecycle.
- Identify the major stages of an HTTP request.
- Understand where concurrency, rate control, timeouts, and retries fit.
- Explain how redirects and HTTP errors affect request processing.
- Understand why an HTTP status code alone does not determine whether a resource exists.

---

## 2. Request Lifecycle vs. Scan Lifecycle

These two concepts are related but describe different levels of operation.

### Request Lifecycle

The request lifecycle describes what happens when Dirsearch processes one candidate resource.

For example, suppose the wordlist contains:

```text
admin
```

Dirsearch may construct and send a request similar to:

```http
GET /admin HTTP/1.1
Host: example.com
```

The lifecycle follows that request from candidate processing to result handling.

### Scan Lifecycle

The scan lifecycle describes the complete operation:

1. Accepting target configuration.
2. Loading and processing wordlists.
3. Generating candidate paths.
4. Scheduling requests.
5. Processing responses.
6. Handling recursion and additional candidates.
7. Producing reports.
8. Saving or updating session information.

A scan can contain thousands of individual request lifecycles.

**Key distinction:** A request lifecycle describes one request operation; a scan lifecycle describes the overall discovery process.

---

## 3. Conceptual Request Lifecycle

The following diagram represents the major logical stages of a request.

```text
          Candidate Input
                 |
                 v
       URL and Path Composition
                 |
                 v
        HTTP Request Construction
                 |
                 v
       Backend Scheduling/Transport
                 |
                 v
          HTTP Response
                 |
                 v
       Response Normalization
                 |
                 v
       Filtering and Classification
                 |
                 v
          Result Handling
                 |
                 v
        Reporting / Further Work
```

This is a conceptual workflow, not a literal source-code call graph.

### Stage 1 — Candidate Input

A candidate is a possible directory or file path derived from the wordlist and scan configuration.

Example wordlist:

```text
admin
backup
config
dashboard
```

Each entry represents a potential resource to test.

The candidate may also be affected by extension handling, prefixes, suffixes, and other wordlist transformations.

For example:

```text
admin
admin.php
admin.html
```

These are separate candidate paths.

The detailed candidate-generation process is covered in the upcoming Wordlist Processing lesson.

### Stage 2 — URL and Path Composition

The candidate is combined with the target URL.

Target:

```text
https://example.com
```

Candidate:

```text
admin
```

Resulting URL:

```text
https://example.com/admin
```

The final URL depends on the target structure and scan configuration.

Important considerations include:

- URL scheme.
- Hostname.
- Port.
- Base path.
- Candidate path.
- Trailing slash behavior.

URL and target parsing will be examined separately in Lesson 08.

### Stage 3 — HTTP Request Construction

Dirsearch prepares the HTTP request using the configured request options.

These may include:

- HTTP method.
- Request headers.
- Cookies.
- Authentication.
- User-Agent.
- Request body.
- Redirect behavior.

For example:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: CustomScanner/1.0
Accept: */*
```

A request may also include authentication information or cookies when explicitly configured.

Example command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -H "X-Custom-Header: Training"
```

The request-generation process is covered in Lesson 10.

### Stage 4 — Backend Scheduling and Transport

After request preparation, the request must be scheduled and transmitted.

Dirsearch supports different execution approaches.

Depending on the selected runtime and backend, request execution can involve:

- The asynchronous runtime.
- The synchronous execution mode.
- The optional native Rust request backend.

On supported Python versions, asynchronous execution is the default behavior. The `--sync` option selects the synchronous execution stack.

The native backend is selected with:

```bash
--request-backend native
```

It has its own scheduling behavior. The native backend should not be treated as identical to the Python asynchronous runtime.

#### Concurrency

Concurrency determines how many operations can be in progress at the same time.

Dirsearch also provides the `-t` / `--threads` option, whose documented default is 25.

Do not assume that the thread count describes the exact execution mechanism of every backend. The selected runtime and backend matter.

#### Rate Control

Concurrency and request rate are different concepts.

| Concept | Meaning |
|---|---|
| Concurrency | Number of operations allowed to run simultaneously |
| Rate control | Limits how frequently requests are sent |
| Delay | Introduces a configured pause between requests |
| Timeout | Limits how long an operation can wait |
| Retry | Attempts another operation after certain failures |

Relevant options include:

```bash
--max-rate 10
--delay 0.5
--timeout 10
--retries 2
```

Use conservative settings in authorized environments. High concurrency does not automatically mean better scanning.

### Stage 5 — HTTP Response Acquisition

The target server receives the request and may return an HTTP response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

A response commonly contains:

- HTTP status code.
- Response headers.
- Response body.
- Redirect information, when applicable.
- Transfer and connection information.

Possible responses include:

| Status | General meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

These status codes provide useful information, but they do not independently prove whether a resource is interesting or accessible.

### Stage 6 — Redirect and Error Handling

Not every request produces a straightforward response.

#### Redirects

A server may respond with:

```http
HTTP/1.1 301 Moved Permanently
Location: /dashboard/
```

This indicates that the requested resource has been redirected.

Dirsearch provides:

```bash
-F
```

or:

```bash
--follow-redirects
```

to enable redirect following.

Redirect handling can affect the final response observed by the scanner. Therefore, when interpreting results, distinguish the original response from the response reached after following a redirect.

#### Timeouts

A request may take too long to complete.

Example:

```bash
--timeout 10
```

This configures the request timeout.

#### Retries

Some failures may trigger another attempt.

Example:

```bash
--retries 2
```

Retries can help with temporary network problems, but they can also increase traffic. They should be configured carefully.

#### Rate Limiting

A server may respond with:

```http
HTTP/1.1 429 Too Many Requests
```

This indicates that the server is limiting requests.

Do not respond by blindly increasing concurrency. Reduce the request rate or stop the scan when required by the target's rules.

### Stage 7 — Response Normalization and Analysis

After a response is obtained, Dirsearch can evaluate information such as:

- Status code.
- Response size.
- Response headers.
- Response content.
- Redirect destination.
- Other response characteristics.

This information helps determine whether a response should be displayed, filtered, or treated as a potential discovery.

Consider these two responses:

```text
GET /admin

HTTP/1.1 200 OK
Content-Length: 450
```

```text
GET /random-path

HTTP/1.1 200 OK
Content-Length: 450
```

Both requests return the same status and size.

The second response may be a soft 404: the server returns HTTP 200 even though the requested resource does not exist.

This is why response analysis must consider more than the status code.

Detailed response processing is covered in Lesson 11.

### Stage 8 — Filtering and Classification

After response analysis, configured filters and classification rules help determine which results should be retained or displayed.

Examples of filtering criteria include:

- Included status codes.
- Excluded status codes.
- Response sizes.
- Response text.
- Regular expressions.
- Redirect destinations.
- Wildcard response behavior.

For example:

```bash
-i 200,301,403
```

This configures Dirsearch to include the specified status codes.

Filtering is not the same as proving that a resource is valid. A response that passes a filter still requires interpretation.

Wildcard and soft-404 behavior can also affect classification.

The detailed classification process is covered in Lesson 12.

### Stage 9 — Result Handling and Further Work

A response that qualifies as a discovery can be handled by the scan.

Depending on the configuration, this may involve:

- Displaying the result.
- Writing it to an output report.
- Saving response information.
- Adding further candidates through recursive scanning.
- Updating session or checkpoint information.

For example, if recursion is enabled and a directory is discovered, Dirsearch may schedule additional candidates beneath that directory.

A simplified example:

```text
/admin
    |
    +-- /admin/config
    |
    +-- /admin/users
    |
    +-- /admin/backup
```

These additional paths create new request lifecycles.

---

## 4. A Complete Example

Consider an authorized test target:

```text
https://example.com
```

Wordlist:

```text
admin
backup
dashboard
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html \
  --timeout 10 \
  --retries 1 \
  -i 200,301,302,403
```

A simplified conceptual execution might look like this:

| Candidate | Constructed path | Example response |
|---|---|---|
| admin | `/admin` | 301 |
| admin.php | `/admin.php` | 404 |
| admin.html | `/admin.html` | 200 |
| backup | `/backup` | 403 |
| backup.php | `/backup.php` | 404 |
| dashboard | `/dashboard` | 200 |

The table is illustrative, not a prediction of actual `example.com` responses.

The process is:

1. Read a candidate from the wordlist.
2. Apply configured transformations and extensions.
3. Construct the target URL.
4. Prepare the HTTP request.
5. Schedule and send the request.
6. Receive or handle the response.
7. Analyze its characteristics.
8. Apply configured filters.
9. Record qualifying results.
10. Continue with the remaining candidates.

---

## 5. Common Misunderstandings

### Misunderstanding 1: Every HTTP 200 Response Is a Valid Discovery

Incorrect.

A server may return HTTP 200 for nonexistent paths. This behavior is commonly associated with soft 404 responses.

### Misunderstanding 2: More Threads Always Mean Faster Scanning

Incorrect.

Performance depends on the target, network, selected backend, rate limits, server behavior, and resource availability.

Increasing concurrency can cause server overload or trigger rate limiting.

### Misunderstanding 3: A Timeout Means the Resource Does Not Exist

Incorrect.

A timeout means the request did not complete within the configured time. It does not establish whether the resource exists.

### Misunderstanding 4: Redirects and Successful Responses Are the Same

Incorrect.

A redirect is a separate HTTP response that points to another location. Following it can produce a different final response.

### Misunderstanding 5: Filtering Happens Before the Request

Not necessarily.

Status-code and response-content filters depend on information that becomes available only after a response has been received.

---

## 6. Practical Exercises

Perform these exercises only against systems you own or are explicitly authorized to test.

### Exercise 1 — Observe a Basic Scan

Run:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --timeout 10
```

Observe:

- How candidates are processed.
- Which responses are displayed.
- How the scan reports completion.

### Exercise 2 — Compare Request Settings

Run a small authorized test with:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  --delay 0.5 \
  --timeout 10 \
  --retries 1
```

Identify the purpose of each option.

### Exercise 3 — Investigate Redirect Behavior

Compare these two configurations:

```bash
python3 dirsearch.py -u https://example.com -w wordlist.txt
```

```bash
python3 dirsearch.py -u https://example.com -w wordlist.txt -F
```

Observe whether following redirects changes the reported behavior.

Do not assume the target will return redirects; the result depends on the server.

---

## 7. Knowledge Check

**Question 1**

What is the difference between a request lifecycle and a scan lifecycle?

**Question 2**

Which stage combines a candidate path with the target URL?

**Question 3**

What is the difference between concurrency and rate control?

**Question 4**

Does an HTTP 200 response always mean that a resource exists?

**Question 5**

What does the `--timeout` option control?

**Question 6**

What does `-F` enable?

**Question 7**

Why can retries increase the total traffic generated by a scan?

### Answer Key

1. A request lifecycle describes one request operation; a scan lifecycle describes the complete scanning process.
2. URL and path composition.
3. Concurrency controls simultaneous operations; rate control limits how frequently requests are sent.
4. No. A server may return a soft 404 with HTTP 200.
5. The maximum time allowed for a request operation to complete.
6. Redirect following.
7. Failed operations may be attempted again, generating additional requests.

---

## 8. Key Takeaways

- A Dirsearch scan consists of many individual request lifecycles.
- Candidate input is transformed into a target URL and an HTTP request.
- The selected backend determines how requests are scheduled and transported.
- Concurrency and rate control are different mechanisms.
- Responses must be analyzed rather than judged by status code alone.
- Redirects, timeouts, retries, and server-side rate limits affect execution.
- Filtering and classification determine how responses are handled.
- Recursive discovery can generate additional request lifecycles.

---

## 9. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>