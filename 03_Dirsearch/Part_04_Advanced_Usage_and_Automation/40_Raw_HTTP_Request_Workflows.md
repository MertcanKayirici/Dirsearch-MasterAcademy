# Raw HTTP Request Workflows

## 1. Overview

Dirsearch normally constructs HTTP requests using its configured target URL, HTTP method, headers, cookies, and other request options.

However, some applications require a more specific request configuration.

Examples include:

- Applications that depend on a particular `Host` header.
- Endpoints that require custom HTTP headers.
- Applications that expect specific cookies.
- Requests containing custom body data.
- Testing environments where an existing HTTP request must be reproduced.

Dirsearch supports importing a complete HTTP request from a file using:

```bash
--raw
```

This feature allows you to provide the request line, headers, and optional body in a single file.

This lesson explores raw request construction, request-file preparation, and practical scanning workflows.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain what a raw HTTP request is.
- Distinguish a complete raw request from a request-body file.
- Prepare a raw HTTP request file.
- Load a raw request into Dirsearch.
- Understand the role of the `Host` header.
- Configure the URI scheme when necessary.
- Work with headers, cookies, and request bodies.
- Recognize common raw-request configuration mistakes.
- Build repeatable raw-request workflows.

## 3. What Is a Raw HTTP Request?

An HTTP request is the message a client sends to a server.

A basic HTTP request contains:

1. Request line.
2. HTTP headers.
3. Optional request body.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: */*
```

### 3.1 Request Line

The first line identifies the HTTP method, request target, and protocol version.

```http
GET /admin HTTP/1.1
```

Its components are:

| Component | Value | Meaning |
|---|---|---|
| Method | `GET` | Requests a resource. |
| Request target | `/admin` | Identifies the requested path. |
| Protocol | `HTTP/1.1` | Specifies the HTTP version. |

### 3.2 Headers

Headers provide additional information about the request.

Example:

```http
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: */*
```

Some common request headers include:

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host. |
| `User-Agent` | Identifies the client software. |
| `Accept` | Describes acceptable response media types. |
| `Content-Type` | Describes the request body's media type. |
| `Cookie` | Sends cookies to the server. |
| `Authorization` | Provides authentication information. |

### 3.3 Request Body

Some HTTP methods include a body.

For example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=test&password=12345
```

The body contains the submitted data.

The `Content-Length` value in this illustrative example must match the actual encoded body length when manually constructing a request.

## 4. What Is the `--raw` Option?

Dirsearch provides:

```bash
--raw FILE
```

It loads a complete HTTP request from a file.

Example:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

The request file contains the request line, headers, and optional body.

### 4.1 Why Use Raw Requests?

Raw requests are useful when:

- You need to reproduce a particular HTTP request.
- The application expects custom request headers.
- You need to preserve a specific request context.
- You are testing an application with custom routing.
- You want to use a captured request as the starting point for discovery.

### 4.2 Raw Request vs. Normal Target Input

| Normal target input | Raw request input |
|---|---|
| Uses `-u` to specify a target URL. | Uses `--raw` to load a request file. |
| Request settings are configured through CLI options. | Request context is supplied in a complete HTTP request. |
| Suitable for ordinary discovery. | Useful for reproducing specialized request configurations. |

Use the simplest input method that satisfies the assessment requirements.

## 5. Preparing a Raw Request File

Create a file named:

```text
request.txt
```

Example contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: */*
Connection: close
```

Save the file using a normal text editor.

The file should contain:

- A valid HTTP request line.
- The required headers.
- A blank line separating headers from an optional body.

### 5.1 File Structure

```text
request.txt
│
├── Request line
│
├── Header 1
├── Header 2
├── Header 3
│
├── Blank line
│
└── Optional request body
```

The blank line is important because it separates the HTTP headers from the body.

### 5.2 Keep the Request Minimal

Only include headers that are required by the application or assessment.

Unnecessary headers can make a request harder to understand and troubleshoot.

## 6. Loading a Raw Request into Dirsearch

Use:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

### Option Breakdown

| Option | Purpose |
|---|---|
| `--raw request.txt` | Loads the complete HTTP request. |
| `--scheme http` | Specifies the URI scheme. |
| `-w wordlist.txt` | Selects the wordlist. |

Dirsearch can automatically detect the URI scheme in supported cases.

However, the scheme may not be inferable from the raw request alone.

Use `--scheme` when necessary.

For HTTPS:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https \
  -w wordlist.txt
```

The scheme should match the authorized target environment.

## 7. Understanding the Host Header

The `Host` header is especially important when working with virtual hosting.

Example:

```http
GET / HTTP/1.1
Host: admin.example.test
```

The server may host multiple applications or websites on the same IP address.

The `Host` header helps the server determine which virtual host should handle the request.

### 7.1 Example

Imagine a local web server hosting:

```text
example.test
admin.example.test
api.example.test
```

All three names may resolve to the same IP address.

However, they may serve different applications.

A request containing:

```http
Host: admin.example.test
```

can be routed differently from:

```http
Host: api.example.test
```

### 7.2 Important Distinction

The `Host` header does not independently establish authorization to test a virtual host.

Always verify that the hostname and destination IP are within the approved scope.

## 8. Raw Requests with Custom Headers

Applications sometimes require additional headers.

Example:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: application/json
X-Lab-Environment: development
```

This request includes a custom application-specific header.

### 8.1 When Are Custom Headers Useful?

They may be required when:

- An application distinguishes API and browser requests.
- A test environment uses custom routing headers.
- A service expects a specific content type.
- An application uses custom request metadata.

### 8.2 Avoid Arbitrary Headers

Do not assume that adding headers automatically improves discovery.

Each header should have a clear purpose.

A good testing process starts with the minimum request required to reproduce the application behavior.

## 9. Raw Requests with Cookies

Cookies are often used to maintain application sessions.

Example:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Cookie: session=LOCAL_TEST_SESSION
Accept: text/html
```

A cookie may identify an authenticated test session.

### 9.1 Why Are Cookies Important?

An application may return different content depending on whether a session cookie is present.

For example:

```text
Without session cookie:
GET /dashboard → 302 Redirect
```

```text
With valid test session:
GET /dashboard → 200 OK
```

This difference can be important during authorized authenticated-content discovery.

### 9.2 Protect Session Values

Session cookies may provide access to an account.

Therefore:

- Never publish real session tokens.
- Do not commit them to Git repositories.
- Avoid placing sensitive values in screenshots.
- Revoke exposed test sessions when appropriate.
- Use dedicated test accounts.

## 10. Raw Requests with Request Bodies

A raw request can include a body.

Example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Accept: application/json

{"query":"test"}
```

The body contains JSON data.

This can be useful when an application expects a POST request instead of a GET request.

### 10.1 Why Might a Request Body Matter?

Some applications expose routes only through specific HTTP methods.

For example:

```text
GET /api/search
```

may behave differently from:

```text
POST /api/search
```

The request body may also influence how the application processes the request.

### 10.2 Keep the Request Context Consistent

When preparing a request body:

- Use the correct content type.
- Preserve the intended encoding.
- Separate headers and body with a blank line.
- Ensure manually supplied content-length information is accurate.
- Use only test data that is authorized for the assessment.

## 11. Raw Requests vs. `--data-file`

Dirsearch provides two different approaches for file-based request input.

### 11.1 Complete Raw Request

Use:

```bash
--raw request.txt
```

The file contains:

- Request line.
- Headers.
- Optional body.

### 11.2 Request Body Only

Use:

```bash
--data-file body.txt
```

The file contains only the request body.

Example:

```text
username=test&active=true
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -m POST \
  --data-file body.txt
```

### 11.3 Comparison

| Feature | `--raw` | `--data-file` |
|---|---|---|
| Complete request line | Yes | No |
| Request headers | Yes | No |
| Request body | Optional | Yes |
| Main purpose | Import complete request | Import body data |
| Scheme option | May be needed | Normally inferred from target URL |

This distinction is important.

A file containing only JSON or form data is not a complete raw HTTP request.

## 12. Raw Requests and HTTP Method Selection

A raw request contains its own request line.

For example:

```http
POST /api/search HTTP/1.1
```

The request method is part of that line.

For ordinary requests, Dirsearch also supports:

```bash
-m POST
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -m POST \
  -d "query=test"
```

Use the request-input method that matches your workflow.

Do not assume that a raw request and separately supplied method or body options will combine in the way you expect. Verify the behavior using the current CLI documentation and a controlled local test.

## 13. Raw Requests and Proxies

A proxy can help inspect HTTP traffic during an authorized assessment.

For example, a local intercepting proxy may listen on:

```text
127.0.0.1:8081
```

A Dirsearch proxy configuration can be supplied with:

```bash
-p http://127.0.0.1:8081
```

Example:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt \
  -p http://127.0.0.1:8081
```

### 13.1 Why Use a Proxy?

A proxy can help you:

- Inspect outgoing requests.
- Observe response headers.
- Examine redirect behavior.
- Troubleshoot request configuration.
- Understand how the application responds to different paths.

### 13.2 Proxy Considerations

Make sure:

- The proxy is running.
- The proxy address is correct.
- The proxy supports the configured traffic.
- The proxy is authorized for the assessment.
- Sensitive cookies and credentials are protected.

## 14. Common Raw Request Problems

### 14.1 Missing Host Header

Problem:

```http
GET / HTTP/1.1
User-Agent: Dirsearch-Lab
```

The request may not contain the host information expected by the server.

Solution:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
```

### 14.2 Incorrect URI Scheme

Problem:

```bash
python3 dirsearch.py --raw request.txt -w wordlist.txt
```

The scheme may not be inferable from the request.

Solution:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

### 14.3 Incorrect Request Body Separation

Problem:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
{"query":"test"}
```

There is no blank line between the headers and body.

Correct structure:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json

{"query":"test"}
```

### 14.4 Incorrect Content-Length

A manually supplied `Content-Length` that does not match the encoded body length can cause request-processing problems.

When possible, avoid manually adding it unless the application or request format requires it.

### 14.5 Expired Session Cookies

An expired session cookie may cause:

- Redirects to a login page.
- `401 Unauthorized`.
- `403 Forbidden`.
- Responses that resemble unauthenticated behavior.

Use a valid test session and verify its state before scanning.

### 14.6 Wrong Virtual Host

If the `Host` header identifies the wrong application, the server may return unexpected content.

Check the intended hostname and the target's approved scope.

## 15. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A local web application.
- A text editor.
- A custom wordlist.
- Permission to inspect the application's HTTP behavior.

### Exercise 1 — Create a Raw Request

Create:

```text
request.txt
```

Add:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: */*
```

Questions:

1. What is the request method?
2. What does the request target represent?
3. Why is the `Host` header important?
4. Which line separates the headers from an optional body?

### Exercise 2 — Run Dirsearch with the Raw Request

Execute:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

Observe the results.

Questions:

1. Did Dirsearch load the request?
2. Did the target respond as expected?
3. What happens if the scheme is incorrect?
4. Which request details came from the raw file?

### Exercise 3 — Add a Custom Header

Update the request file:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Accept: application/json
X-Lab-Environment: development
```

Run the scan again.

Questions:

1. Which header did you add?
2. Why might an application use a custom header?
3. How could a proxy help verify the outgoing request?

### Exercise 4 — Add a Test Cookie

Update the request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Dirsearch-Lab
Cookie: session=LOCAL_TEST_SESSION
Accept: text/html
```

Use a valid test session only if your local application supports it.

Questions:

1. What does the cookie represent?
2. How could the response change when authentication is present?
3. Why should session values not be committed to Git?

### Exercise 5 — Compare `--raw` and `--data-file`

Create a body file:

```text
body.txt
```

Contents:

```text
query=test
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -m POST \
  --data-file body.txt
```

Compare it with a complete raw request containing a POST request line, headers, and body.

Questions:

1. Which file contains the complete request?
2. Which file contains only the body?
3. Why should these approaches not be confused?

### Exercise 6 — Inspect Traffic Through a Proxy

If you have an authorized local intercepting proxy, configure Dirsearch to use it:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt \
  -p http://127.0.0.1:8081
```

Questions:

1. Can you observe the outgoing request?
2. Are the expected headers present?
3. Does the target return the expected response?
4. What information helped you troubleshoot the request?

### Exercise 7 — Build a Complete Raw Request Workflow

Create a raw request for your local application that includes:

- A valid request line.
- The correct `Host` header.
- A descriptive User-Agent.
- An appropriate Accept header.
- A test cookie if required.

Run Dirsearch with the request file and an appropriate wordlist.

Document:

1. The request structure.
2. The purpose of each header.
3. The command used.
4. The results.
5. Any issues encountered.

Do not use real credentials or production session tokens.

## 16. Knowledge Check

### Questions

**1. Which option imports a complete HTTP request from a file?**

A. `--data-file`

B. `--raw`

C. `--headers-file`

D. `--cookie`

**2. What are the main components of an HTTP request?**

A. Request line, headers, and optional body.

B. Wordlist, extensions, and report.

C. IP address, port, and DNS record only.

D. Status code and response body only.

**3. What does the `Host` header identify?**

A. The HTTP response size.

B. The intended host for the HTTP request.

C. The wordlist location.

D. The request timeout.

**4. Which option specifies the URI scheme for a raw request when needed?**

A. `--proxy`

B. `--scheme`

C. `--data-file`

D. `--timeout`

**5. What is the difference between `--raw` and `--data-file`?**

A. They perform identical operations.

B. `--raw` loads a complete request; `--data-file` loads only the request body.

C. `--data-file` loads the target URL.

D. `--raw` loads only response headers.

**6. What separates HTTP headers from the request body?**

A. A comma.

B. A blank line.

C. A semicolon.

D. A second request line.

**7. What can a cookie provide to an application?**

A. Session information.

B. A wordlist.

C. A response-size limit.

D. A DNS record.

**8. Why might a raw request use a proxy?**

A. To inspect and troubleshoot HTTP traffic.

B. To automatically authorize a target.

C. To generate a new wordlist.

D. To remove the need for a valid request.

**9. What can happen if the `Host` header is incorrect?**

A. The request may reach an unintended virtual host.

B. The wordlist is automatically repaired.

C. The HTTP method becomes POST.

D. The request body is automatically encrypted.

**10. Which information should never be casually committed to a public repository?**

A. Example HTTP methods.

B. Real session cookies and credentials.

C. Generic header names.

D. Local lab documentation.

### Answer Key

1. **B** — `--raw` imports a complete HTTP request.
2. **A** — An HTTP request consists of a request line, headers, and an optional body.
3. **B** — The `Host` header identifies the intended host.
4. **B** — `--scheme` specifies the URI scheme when necessary.
5. **B** — `--raw` loads the complete request; `--data-file` loads only the body.
6. **B** — A blank line separates headers from the body.
7. **A** — Cookies can carry session information.
8. **A** — A proxy can help inspect and troubleshoot traffic.
9. **A** — The server may route the request to an unintended virtual host.
10. **B** — Real credentials and session tokens must be protected.

## 17. Key Takeaways

- Raw HTTP requests provide a way to import complete request configurations.
- Dirsearch uses `--raw FILE` to load a request file.
- A raw request contains a request line, headers, and an optional body.
- `--scheme` can specify the URI scheme when it cannot be inferred.
- The `Host` header is important for virtual-host routing.
- Custom headers can reproduce application-specific request behavior.
- Cookies can provide session context for authenticated discovery.
- `--data-file` loads a request body, not a complete HTTP request.
- Proxies can help inspect and troubleshoot HTTP traffic.
- Incorrect headers, schemes, body separation, and session values can cause unexpected results.
- Protect credentials and session tokens.
- Use raw-request workflows only within an authorized assessment scope.

## 18. References

- [Dirsearch — Official Usage Guide: Raw Requests](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>