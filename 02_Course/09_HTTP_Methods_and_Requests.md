

# HTTP Methods and Requests

## 1. Introduction

HTTP (Hypertext Transfer Protocol) is the communication protocol used by web applications to exchange requests and responses.

Whenever Dirsearch attempts to discover a web resource, it sends an HTTP request to the target server.

The request contains information such as:

- HTTP method.
- Request path.
- HTTP headers.
- Optional request body.
- Host information.

Understanding HTTP methods and request construction is essential because different methods can produce different responses from the same endpoint.

In this lesson, you will learn:

- What HTTP requests are.
- How HTTP methods work.
- The differences between GET, HEAD, and POST.
- How to select an HTTP method in Dirsearch.
- How to provide request data.
- How to use custom headers.
- How to follow HTTP redirects.
- How to inspect and troubleshoot requests.

All practical exercises should be performed against systems you own or are explicitly authorized to test.

## 2. What Is an HTTP Request?

An HTTP request is a message sent by a client to a web server.

The client asks the server to perform an operation or return a resource.

For example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Academy-Lab
Accept: */*
```

This request contains several components:

| Component | Example | Purpose |
|---|---|---|
| Method | `GET` | Defines the requested operation |
| Path | `/admin` | Identifies the requested resource |
| HTTP Version | `HTTP/1.1` | Identifies the protocol version |
| Host | `127.0.0.1:8000` | Identifies the target host |
| User-Agent | `Academy-Lab` | Identifies the client |
| Accept | `*/*` | Describes acceptable response types |

The server processes the request and returns an HTTP response.

## 3. What Is an HTTP Method?

An HTTP method describes the intended operation of a request.

Different methods have different semantics.

For example:

- `GET` requests a resource.
- `HEAD` requests the response headers without the response body.
- `POST` submits data for processing.

Dirsearch allows you to select the HTTP method used during discovery.

### 3.1 Common HTTP Methods

| Method | General Purpose |
|---|---|
| `GET` | Retrieve a resource |
| `HEAD` | Retrieve response headers without the response body |
| `POST` | Submit data for processing |
| `PUT` | Create or replace a resource |
| `PATCH` | Apply a partial modification |
| `DELETE` | Request removal of a resource |
| `OPTIONS` | Discover communication options supported by a resource |

These methods have different meanings at the HTTP protocol level.

Not every web application supports every method.

**Important:** Learning about a method does not mean that it is appropriate to use against every endpoint. Some methods can modify application data or trigger actions.

## 4. GET Method

`GET` is used to request a resource from a server.

It is the default HTTP method used by Dirsearch.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

A corresponding Dirsearch command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m GET
```

Since GET is the default method, the following command normally has the same method behavior:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/
```

### 4.1 Why Is GET Commonly Used?

GET is commonly used for content discovery because the goal is to retrieve resources and inspect the responses.

For example, Dirsearch may request:

```text
/admin
/login
/dashboard
/backup
```

The server responds according to the application configuration.

### 4.2 GET Request Characteristics

- Commonly used to retrieve resources.
- Does not normally include a request body.
- Parameters can be included in the URL query string.
- Responses may contain HTML, JSON, files, or other content.

GET is defined as a safe and idempotent method by HTTP semantics. This describes its intended behavior, but it does not guarantee that every application implements GET without side effects.

## 5. HEAD Method

`HEAD` is similar to GET, but the server should return the response headers without sending the response body.

Example:

```http
HEAD /admin HTTP/1.1
Host: 127.0.0.1:8000
```

Dirsearch command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m HEAD
```

### 5.1 GET vs HEAD

Consider the following responses.

GET:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 512

<html>
  <body>Admin Panel</body>
</html>
```

HEAD:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 512
```

The HEAD response contains the headers but does not include the response body.

### 5.2 Why Use HEAD?

HEAD can be useful when:

- You only need response metadata.
- Large response bodies slow down a scan.
- You want to reduce response-body transfer.

However, there are important limitations:

- Some servers handle HEAD differently from GET.
- Some applications do not implement HEAD correctly.
- A resource may respond differently depending on the method.
- Response-body-based analysis is not available in the same way as GET.

The official Dirsearch usage guide also mentions HEAD as an option to consider when large server responses slow down scanning.

## 6. POST Method

`POST` is commonly used to submit data to a server.

Unlike a typical GET request, POST requests often include a request body.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

username=academy&active=true
```

In Dirsearch, you can select POST with `-m`.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST
```

This selects POST as the HTTP method.

### 6.1 POST with Request Data

Use `-d` or `--data` to provide a short request body.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST \
  -d "username=academy&active=true"
```

The request body is supplied as a string.

### 6.2 POST with a Data File

For longer or multiline request bodies, use `--data-file`.

First, create:

```text
body.txt
```

Example contents:

```text
username=academy
active=true
```

Then execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST \
  --data-file body.txt
```

Dirsearch reads the request body from the specified file.

### 6.3 Understanding the Difference

| Option | Purpose |
|---|---|
| `-m POST` | Selects the HTTP method |
| `-d "..."` | Supplies request data directly |
| `--data-file body.txt` | Reads request data from a file |

**Important:** `--data-file` is for a request body only. If a file contains the complete HTTP request line, headers, and body, use `--raw` instead.

### 6.4 Content-Type Header

The server needs to understand the format of the submitted data.

For form-encoded data, a common header is:

```http
Content-Type: application/x-www-form-urlencoded
```

For JSON data, a common header is:

```http
Content-Type: application/json
```

Example using JSON:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST \
  -d '{"username":"academy","active":true}' \
  -H "Content-Type: application/json"
```

The body format and Content-Type should match the application endpoint's expectations.

## 7. Selecting an HTTP Method in Dirsearch

Dirsearch provides the `-m` or `--http-method` option.

### 7.1 Short Form

```bash
-m POST
```

### 7.2 Long Form

```bash
--http-method POST
```

Both forms select the HTTP method.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --http-method HEAD
```

### 7.3 Default Method

If you do not specify a method, Dirsearch uses GET by default.

| Command | Selected Method |
|---|---|
| No method option | GET |
| `-m GET` | GET |
| `-m HEAD` | HEAD |
| `-m POST` | POST |

The method is applied to the discovery requests generated during the scan.

## 8. HTTP Request Headers

HTTP headers provide additional information about a request.

Examples include:

- Host.
- User-Agent.
- Accept.
- Content-Type.
- Authorization.
- Cookie.
- Referer.

A request can contain multiple headers.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Academy-Lab
Accept: text/html
X-Test: Dirsearch-Academy
```

### 8.1 Adding a Custom Header

Dirsearch uses `-H` or `--header` to add a request header.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Test: Dirsearch-Academy"
```

### 8.2 Adding Multiple Headers

You can provide multiple header options.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Test: Academy" \
  -H "Accept: application/json"
```

### 8.3 Using a Header File

Dirsearch also supports loading headers from a file with `--headers-file`.

Create:

```text
headers.txt
```

Example contents:

```http
User-Agent: Academy-Lab
Accept: */*
X-Test: Dirsearch-Academy
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --headers-file headers.txt
```

This is useful when you need to reuse the same request headers across multiple commands.

## 9. User-Agent

The User-Agent header identifies the client making an HTTP request.

Example:

```http
User-Agent: Academy-Lab
```

Dirsearch provides two relevant options.

### 9.1 Custom User-Agent

Use:

```bash
--user-agent
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --user-agent "Dirsearch-Academy"
```

### 9.2 Random User-Agent

Use:

```bash
--random-agent
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --random-agent
```

This selects a random User-Agent for requests.

**Important:** A User-Agent value is a client identification string. Changing it does not grant access or bypass authentication.

## 10. Cookies and Authentication Headers

Some web applications require a session cookie or authentication information.

A cookie can be included in an HTTP request:

```http
Cookie: session=example-session-value
```

Dirsearch supports the `--cookie` option.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --cookie "session=example-session-value"
```

You can also provide an authorization header:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "Authorization: Bearer YOUR_TOKEN"
```

For supported authentication types, Dirsearch also provides dedicated authentication options such as `--auth` and `--auth-type`.

Never commit real credentials, session cookies, or access tokens to a public repository.

Use placeholders in documentation and test with disposable credentials in controlled environments.

## 11. Following HTTP Redirects

An HTTP redirect tells the client that a resource is available at another location.

For example:

```http
HTTP/1.1 301 Moved Permanently
Location: /login
```

The response indicates that the client should access another URL.

Dirsearch provides the `-F` or `--follow-redirects` option.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -F
```

This enables redirect following.

### 11.1 Common Redirect Status Codes

| Status Code | Meaning |
|---|---|
| `301` | Moved Permanently |
| `302` | Found |
| `303` | See Other |
| `307` | Temporary Redirect |
| `308` | Permanent Redirect |

Redirect behavior can depend on the status code and HTTP method.

For example, 307 and 308 preserve the request method, while 303 directs the client to retrieve the target resource using GET.

### 11.2 Why Redirect Following Matters

A discovered path may redirect to:

- A login page.
- A canonical URL.
- Another application route.
- A different resource location.

Following redirects can provide additional information about the application.

However, it can also change the destination of requests. Review redirect behavior carefully, especially when working with multiple hosts.

## 12. Raw HTTP Requests vs Request Bodies

Dirsearch provides two different mechanisms for file-based request input.

It is important not to confuse them.

### 12.1 Request Body File

Use:

```bash
--data-file body.txt
```

This file contains only the request body.

Example:

```text
username=academy&active=true
```

### 12.2 Complete Raw Request File

Use:

```bash
--raw request.txt
```

This file contains the complete HTTP request.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=academy&active=true
```

### 12.3 Comparison

| Feature | `--data-file` | `--raw` |
|---|---|---|
| Contains request body | Yes | Yes, when present |
| Contains request line | No | Yes |
| Contains HTTP headers | No | Yes |
| Defines complete HTTP request | No | Yes |

Choose the input method based on what your file contains.

## 13. Practical Exercise

Use a local web application or a controlled lab environment.

### Exercise 1 — Inspect a GET Request

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m GET
```

Identify:

1. The HTTP method.
2. The target URL.
3. The request path.
4. The expected response type.

### Exercise 2 — Compare GET and HEAD

Run the following commands against your local test application:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m GET
```

Then:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m HEAD
```

Compare the results.

Consider:

- Are the status codes identical?
- Does the server support HEAD?
- Does the response size differ?
- Are any resources handled differently?

### Exercise 3 — Inspect POST Data

Create:

```text
body.txt
```

Add:

```text
username=academy&active=true
```

Then run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST \
  --data-file body.txt
```

Identify the method and request body source.

### Exercise 4 — Add Custom Headers

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Test: Academy" \
  -H "Accept: application/json"
```

Identify the two custom request headers.

### Exercise 5 — Compare Request Input Methods

Create two files:

`body.txt`:

```text
username=academy&active=true
```

`request.txt`:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=academy&active=true
```

Explain why the first file should be used with `--data-file` and the second with `--raw`.

## 14. Knowledge Check

**1. Which HTTP method is the default in Dirsearch?**

A. POST

B. HEAD

C. GET

D. DELETE

**2. Which option selects an HTTP method?**

A. `-e`

B. `-m`

C. `-w`

D. `-t`

**3. What does the HEAD method return?**

A. Only the response body.

B. Response headers without the response body.

C. A new database record.

D. A file upload.

**4. Which option supplies request data directly?**

A. `-d`

B. `-H`

C. `-F`

D. `-r`

**5. Which option reads a request body from a file?**

A. `--raw`

B. `--headers-file`

C. `--data-file`

D. `--urls-file`

**6. Which option adds a custom HTTP header?**

A. `-m`

B. `-H`

C. `-t`

D. `-e`

**7. Which option enables redirect following?**

A. `-F`

B. `-r`

C. `-u`

D. `-w`

**8. What is the main difference between `--data-file` and `--raw`?**

A. They perform identical operations.

B. `--data-file` reads a request body, while `--raw` loads a complete HTTP request.

C. `--raw` only reads cookies.

D. `--data-file` changes the HTTP method automatically.

## 15. Key Takeaways

- HTTP requests are messages sent from clients to servers.
- HTTP methods describe the intended operation.
- GET is the default method in Dirsearch.
- HEAD retrieves response headers without the response body.
- POST commonly submits data for processing.
- `-m` or `--http-method` selects the request method.
- `-d` or `--data` supplies request data directly.
- `--data-file` reads a request body from a file.
- `-H` or `--header` adds custom request headers.
- `--headers-file` loads headers from a file.
- `--user-agent` and `--random-agent` control the User-Agent.
- `--cookie` supplies cookies.
- `-F` or `--follow-redirects` enables redirect following.
- `--raw` loads a complete HTTP request from a file.
- Request configuration should match the behavior expected by the target application.

## 16. References

- [Dirsearch Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)

## 17. Next Lesson

Continue to:

[10 — Wordlists and Dictionary Basics](10_Wordlists_and_Dictionary_Basics.md)

In the next lesson, you will explore how wordlists work, how Dirsearch processes dictionary entries, and how wordlist quality affects web content discovery.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

