

# HTTP and HTTPS

## 1. Introduction

HTTP and HTTPS are fundamental protocols used for communication between web clients and servers.

Dirsearch relies on HTTP communication to discover web content. It sends requests to a target server and analyzes the responses to identify accessible paths and resources.

Understanding HTTP and HTTPS is essential because:

- Every Dirsearch request uses an HTTP-based communication protocol.
- HTTP methods determine the type of operation requested.
- Response status codes provide information about server behavior.
- Request headers can influence how a server processes requests.
- HTTPS protects communication through TLS encryption.
- Redirects can move requests between HTTP and HTTPS.

In this lesson, you will learn:

- What HTTP is and how it works.
- How HTTP requests and responses are structured.
- Common HTTP methods.
- What HTTPS means.
- How TLS protects web communication.
- What happens during a TLS handshake.
- How HTTP and HTTPS affect web content discovery.

## 2. What Is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

HTTP allows clients to request resources and servers to return responses.

These resources may include:

- HTML documents.
- CSS files.
- JavaScript files.
- Images.
- Videos.
- API responses.
- Other web resources.

HTTP follows a client-server communication model.

The client initiates a request, and the server returns a response.

### 2.1 Basic HTTP Communication

```text
+----------------------+
|        Client        |
|   Browser / Tool     |
+----------+-----------+
           |
           | HTTP Request
           |
           v
+----------------------+
|        Server        |
|                      |
|   Process Request    |
+----------+-----------+
           |
           | HTTP Response
           |
           v
+----------------------+
|        Client        |
|   Process Response   |
+----------------------+
```

For example, when a browser visits:

```text
http://example.com/
```

It sends an HTTP request to the server.

The server processes the request and returns an HTTP response.

Dirsearch follows the same basic communication model, but it automates requests to discover web resources.

## 3. How HTTP Works

HTTP communication can be understood through a sequence of operations.

### Step 1 — Establish Communication

The client establishes communication with the target server.

For traditional HTTP/1.1 connections, this commonly involves establishing a TCP connection.

### Step 2 — Send an HTTP Request

The client sends a request containing information such as:

- HTTP method.
- Requested path.
- HTTP version.
- Request headers.
- Optional request body.

Example:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: ExampleClient/1.0
Accept: */*
```

### Step 3 — Server Processes the Request

The server receives the request and determines how to handle it.

It may:

- Return a requested file.
- Execute application logic.
- Redirect the client.
- Reject access.
- Return an error.

### Step 4 — Server Sends an HTTP Response

The server returns a response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<!DOCTYPE html>
<html>
<head>
    <title>Example</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

### Step 5 — Client Processes the Response

The client interprets the response.

A browser may display the returned HTML, while Dirsearch analyzes response information to determine whether the requested path should be reported.

**Important:** HTTP is stateless by design. Each request is independent at the protocol level, although cookies and session mechanisms allow applications to maintain user state across multiple requests.

## 4. Structure of an HTTP Request

An HTTP request contains several important components.

Consider this example:

```http
GET /products?id=25 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

Let's examine each component.

### 4.1 HTTP Method

The method describes the intended operation.

Examples:

```text
GET
POST
HEAD
OPTIONS
PUT
DELETE
PATCH
```

### 4.2 Request Target

The request target identifies the resource being requested.

Example:

```text
/products?id=25
```

It contains:

- Path: `/products`
- Query parameter: `id=25`

### 4.3 HTTP Version

The HTTP version indicates the protocol version used for the message.

Examples:

```text
HTTP/1.0
HTTP/1.1
```

HTTP/2 and HTTP/3 use different wire formats, so they should not be interpreted as simply textual HTTP/1.1 messages.

### 4.4 Request Headers

Headers provide additional information about the request.

Examples:

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host in HTTP/1.1 |
| `User-Agent` | Identifies the client software |
| `Accept` | Describes acceptable response media types |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends stored cookies |
| `Content-Type` | Describes the request body format |
| `Referer` | Identifies the referring resource when provided |

### 4.5 Request Body

Some HTTP requests include a body.

For example, a form submission may use POST:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=admin&password=test
```

The request body contains the submitted data.

Not every HTTP method requires a body.

## 5. Structure of an HTTP Response

An HTTP response is sent by the server after processing a request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 85
Server: nginx

<html>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

An HTTP response contains the following components.

### 5.1 Status Line

The status line contains:

- HTTP version.
- Status code.
- Reason phrase.

Example:

```http
HTTP/1.1 200 OK
```

### 5.2 Response Headers

Response headers provide metadata about the response.

Examples:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the response body format |
| `Content-Length` | Indicates the body size in bytes |
| `Server` | May identify server software |
| `Location` | Identifies a redirect destination |
| `Set-Cookie` | Sends cookies to the client |
| `Cache-Control` | Defines caching behavior |
| `Content-Encoding` | Indicates response content encoding |

### 5.3 Response Body

The response body contains the returned resource or data.

It may contain:

- HTML.
- JSON.
- Images.
- Files.
- Error messages.
- Other application data.

Some responses do not contain a response body.

For example, a HEAD request returns response headers without the representation body.

## 6. HTTP Request Methods

HTTP methods describe what the client wants the server to do.

The most important methods to understand at this stage are GET, POST, HEAD, OPTIONS, PUT, DELETE, and PATCH.

| Method | Purpose |
|---|---|
| `GET` | Retrieve a resource |
| `POST` | Submit data for processing |
| `HEAD` | Retrieve response headers without the response body |
| `OPTIONS` | Discover communication options supported by a resource |
| `PUT` | Create or replace a resource representation |
| `DELETE` | Delete a specified resource |
| `PATCH` | Apply partial modifications to a resource |

### 6.1 GET

GET is commonly used to retrieve resources.

Example:

```http
GET /admin HTTP/1.1
Host: example.com
```

This requests the `/admin` resource.

GET is especially important for directory and file discovery because Dirsearch commonly uses GET requests to check candidate paths.

### 6.2 POST

POST submits data to a resource for processing.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=test&password=test123
```

POST may be used for:

- Login forms.
- Registration forms.
- Search submissions.
- API operations.
- Other application actions.

### 6.3 HEAD

HEAD is similar to GET, but the server does not return the response body.

Example:

```http
HEAD /robots.txt HTTP/1.1
Host: example.com
```

HEAD can be useful when checking response metadata without downloading the full resource.

However, a server may handle HEAD differently from GET, so the results are not always interchangeable.

### 6.4 OPTIONS

OPTIONS requests information about the communication options available for a resource.

Example:

```http
OPTIONS /api/users HTTP/1.1
Host: example.com
```

A response may contain:

```http
HTTP/1.1 204 No Content
Allow: GET, POST, OPTIONS
```

The `Allow` header indicates methods supported by the resource.

### 6.5 Other Methods

PUT, DELETE, and PATCH are commonly associated with resource modification.

These methods are important when studying APIs and application behavior.

**Safety note:** Do not experiment with state-changing HTTP methods against systems you do not own or have explicit permission to test.

## 7. Important HTTP Concepts

### 7.1 Statelessness

HTTP is a stateless protocol.

This means that the protocol itself does not automatically remember previous requests.

For example:

```text
Request 1: GET /login
Request 2: GET /dashboard
```

The second request does not automatically inherit the application state of the first request.

Applications commonly use cookies and session identifiers to maintain user state.

### 7.2 Cookies

Cookies are small pieces of data stored by a client and sent to a server through subsequent requests when applicable.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure
```

The client may later send:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

Cookies are commonly used for:

- Authentication sessions.
- User preferences.
- Shopping carts.
- Application state.

You will study cookies and authentication in more detail in a later lesson.

### 7.3 Redirects

A redirect tells the client to request another resource.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/
```

Common redirect status codes include:

- `301 Moved Permanently`
- `302 Found`
- `303 See Other`
- `307 Temporary Redirect`
- `308 Permanent Redirect`

Redirects are important when interpreting Dirsearch results because a discovered path may redirect to another location.

### 7.4 HTTP Is Extensible

HTTP supports additional functionality through headers and other protocol mechanisms.

For example, authentication, caching, content negotiation, and session management use HTTP features.

This flexibility allows different clients and servers to exchange information in a standardized way.

## 8. What Is HTTPS?

HTTPS stands for **Hypertext Transfer Protocol Secure**.

HTTPS is HTTP communication protected by Transport Layer Security (TLS).

It provides protection for data exchanged between the client and server.

The primary security properties are:

1. **Confidentiality:** Protects transmitted data from being read by unauthorized parties.
2. **Integrity:** Helps detect unauthorized modification of transmitted data.
3. **Authentication:** Allows the client to verify the server's identity through its digital certificate.

HTTPS is especially important when transmitting:

- Login credentials.
- Session cookies.
- Personal information.
- Payment information.
- Application data.

### HTTP vs. HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Full name | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| TLS protection | No | Yes |
| Encryption in transit | Not provided by HTTP itself | Provided by TLS |
| Data integrity protection | Not provided by HTTP itself | Provided by TLS |
| Server authentication | Not provided by HTTP itself | Supported through TLS certificates |
| Default port | 80 | 443 |
| URL scheme | `http://` | `https://` |

HTTPS protects communication, but it does not guarantee that the website itself is trustworthy or free from vulnerabilities.

## 9. Understanding TLS

TLS stands for **Transport Layer Security**.

It is a cryptographic protocol that protects communication over an untrusted network.

TLS is used by HTTPS to secure HTTP requests and responses.

### 9.1 TLS Security Properties

| Property | Explanation |
|---|---|
| Encryption | Protects transmitted data from being read by unauthorized parties |
| Integrity | Helps detect unauthorized changes to transmitted data |
| Authentication | Verifies the identity of the server through certificate validation |

### 9.2 TLS Certificates

A TLS certificate is a digital certificate used to establish the identity of a server.

A certificate contains information such as:

- The domain names associated with the certificate.
- The server's public key.
- The certificate issuer.
- The certificate validity period.
- The certificate's digital signature.

Browsers and other clients validate certificates according to their trust configuration.

Certificate validation may fail when:

- The certificate has expired.
- The certificate is issued for a different domain.
- The certificate chain cannot be trusted.
- The certificate is otherwise invalid.

A self-signed certificate may be appropriate in a controlled development environment, but clients may not trust it automatically.

### 9.3 TLS Handshake

Before exchanging protected application data, the client and server perform a TLS handshake.

A simplified handshake process:

```text
+----------------------+       +----------------------+
|        Client        |       |        Server        |
+----------+-----------+       +-----------+----------+
           |                               |
           | ClientHello                   |
           |------------------------------>|
           |                               |
           | ServerHello                   |
           | Certificate / Key Exchange    |
           |<------------------------------|
           |                               |
           | Certificate Validation       |
           | Key Establishment             |
           |                               |
           | Finished Messages             |
           |<----------------------------->|
           |                               |
           | Encrypted HTTP Communication |
           |<=============================>|
```

This is a conceptual representation, not a complete TLS 1.3 packet sequence.

During the handshake, the client and server negotiate security parameters, authenticate the server, and establish shared keys.

After the handshake succeeds, HTTP communication is protected by TLS.

### 9.4 TLS Versions

TLS has evolved over time.

Important versions include:

| Version | Notes |
|---|---|
| TLS 1.0 | Obsolete |
| TLS 1.1 | Obsolete |
| TLS 1.2 | Still widely supported |
| TLS 1.3 | Modern TLS version |

SSL is the predecessor of TLS. The term "SSL certificate" is still commonly used, but modern HTTPS communication should use TLS rather than obsolete SSL protocols.

## 10. HTTP and HTTPS in Dirsearch

Dirsearch can send requests to targets using either HTTP or HTTPS.

Examples:

HTTP target:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

HTTPS target:

```bash
python3 dirsearch.py -u https://127.0.0.1/
```

The target URL determines the scheme used for communication.

### 10.1 HTTP Discovery

When using HTTP:

```text
http://127.0.0.1:8000/admin
```

The request is sent without TLS protection.

### 10.2 HTTPS Discovery

When using HTTPS:

```text
https://127.0.0.1/admin
```

The client establishes a TLS-protected connection before exchanging HTTP application data.

### 10.3 Certificate Validation Problems

A local development server may use a self-signed certificate.

In that situation, a client may reject the certificate because it cannot establish trust.

This can cause the HTTPS connection to fail before Dirsearch can analyze the HTTP response.

For authorized testing environments, certificate validation behavior may need to be configured appropriately.

Do not disable certificate verification against public targets simply to bypass certificate warnings. Understand the certificate problem first.

### 10.4 Redirects Between HTTP and HTTPS

A server may redirect HTTP requests to HTTPS.

Example:

```http
GET /admin HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/admin
```

The client may then request the HTTPS destination.

When analyzing discovery results, pay attention to:

- Redirect status codes.
- Redirect destinations.
- Whether the destination uses HTTP or HTTPS.
- Whether multiple redirects occur.

## 11. Why HTTP Knowledge Matters for Web Content Discovery

Dirsearch does not simply check whether a URL exists.

It sends HTTP requests and interprets the responses.

Understanding HTTP helps you answer important questions:

- Was the request accepted?
- Did the server redirect the request?
- Was access denied?
- Did the server return a custom error page?
- Did the server require authentication?
- Did the connection fail before an HTTP response was received?
- Was the response returned through HTTP or HTTPS?

For example, consider these responses:

```http
HTTP/1.1 200 OK
```

```http
HTTP/1.1 403 Forbidden
```

```http
HTTP/1.1 404 Not Found
```

Each response communicates different information.

However, a status code alone does not provide complete proof about the existence or accessibility of a resource.

You will study HTTP status codes in detail in a later lesson.

## 12. Practical Exercise

All exercises in this section should be performed against a local application or another system you are explicitly authorized to test.

### Exercise 1 — Identify HTTP Request Components

Analyze this request:

```http
GET /dashboard?id=15 HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: AcademyClient/1.0
Accept: text/html
Cookie: session_id=demo123
```

Identify:

1. The HTTP method.
2. The requested path.
3. The query parameter.
4. The HTTP version.
5. The Host header.
6. The User-Agent header.
7. The Cookie header.

### Exercise 2 — Analyze an HTTP Response

Analyze the following response:

```http
HTTP/1.1 302 Found
Location: https://127.0.0.1:8000/login
Set-Cookie: session_id=demo123; HttpOnly; Secure
Content-Length: 0
```

Answer:

1. What does the status code indicate?
2. Where is the client being redirected?
3. What is the purpose of the `Set-Cookie` header?
4. Does this response contain a message body?

### Exercise 3 — Compare HTTP and HTTPS

Complete the following table:

| Question | HTTP | HTTPS |
|---|---|---|
| Uses TLS? | ? | ? |
| Default port? | ? | ? |
| Encrypts communication through TLS? | ? | ? |
| Provides TLS-based server authentication? | ? | ? |

### Exercise 4 — Observe a Local HTTP Response

If you have a local web server running on port 8000, you can inspect its response using:

```bash
curl -i http://127.0.0.1:8000/
```

The `-i` option displays response headers along with the response body.

For a local HTTPS service:

```bash
curl -i https://127.0.0.1:8000/
```

If the local service uses a self-signed certificate, the request may fail certificate validation. For a controlled local test only, you can use:

```bash
curl -k -i https://127.0.0.1:8000/
```

The `-k` option disables certificate verification. Do not use this as a general practice against public systems.

Observe the differences between the HTTP and HTTPS responses.

## 13. Knowledge Check

**1. What does HTTP stand for?**

A. Hypertext Transfer Protocol

B. High Transfer Text Protocol

C. Hyperlink Transmission Process

D. Host Transfer Technology Protocol

**2. Which HTTP method is commonly used to retrieve a resource?**

A. POST

B. DELETE

C. GET

D. PATCH

**3. What does HTTPS use to protect HTTP communication?**

A. FTP

B. TLS

C. DNS

D. HTML

**4. Which security property helps prevent unauthorized reading of transmitted data?**

A. Encryption

B. Redirection

C. Caching

D. Routing

**5. What does the HTTP `Location` response header commonly indicate?**

A. The server's database name.

B. The client's IP address.

C. A redirect destination.

D. The request body format.

**6. What is the primary purpose of a TLS certificate?**

A. Store website HTML files.

B. Help authenticate the server's identity.

C. Replace HTTP methods.

D. Automatically discover directories.

**7. What happens during a TLS handshake?**

A. The client downloads every file from the server.

B. The server deletes temporary files.

C. The client and server negotiate security parameters and establish protected communication.

D. The browser changes its DNS configuration.

## 14. Key Takeaways

- HTTP is an application-layer protocol used for client-server communication.
- HTTP communication consists of requests and responses.
- Requests contain methods, paths, versions, headers, and sometimes bodies.
- Responses contain status codes, headers, and sometimes bodies.
- GET is commonly used to retrieve web resources.
- HTTP is stateless at the protocol level.
- Cookies can help applications maintain session state.
- HTTPS is HTTP protected by TLS.
- TLS provides confidentiality, integrity, and authentication.
- Certificates help clients verify server identity.
- Dirsearch relies on HTTP communication to discover web content.
- Understanding redirects, headers, and connection errors helps interpret discovery results.

## 15. References

- [MDN Web Docs — Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN Web Docs — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN Web Docs — HTTP Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference)
- [MDN Web Docs — Transport Layer Security (TLS)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security)
- [MDN Web Docs — TLS Configuration](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/TLS)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)

## 16. Next Lesson

Continue to:

[04 — URLs, Paths, and Resources](04_URLs_Paths_and_Resources.md)

In the next lesson, you will explore URL components, paths, query parameters, file extensions, and how web resources are identified.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>