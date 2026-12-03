# 12. HTTP Status Codes

## Introduction

HTTP status codes are one of the most important indicators when analyzing web application responses.

Whenever Dirsearch sends an HTTP request, the web server or an intermediary component returns a response. The response includes a status code that describes the result of processing the request.

For example:

```http
GET /admin HTTP/1.1
Host: lab.example
```

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The `200` status code indicates that the request was successfully handled.

However, not every interesting resource returns `200 OK`. A directory may return `301`, an existing resource may return `403`, and an application may return `500` because of an internal error.

Understanding these responses is essential for interpreting Dirsearch results correctly.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain the purpose of HTTP status codes.
- Understand the five HTTP status-code classes.
- Identify commonly encountered codes during directory discovery.
- Distinguish successful responses from redirects, client errors, and server errors.
- Understand why `403 Forbidden` can be interesting.
- Recognize false positives and misleading responses.
- Use Dirsearch status-code inclusion and exclusion options.
- Interpret status codes in combination with response content and behavior.

---

## 1. What Are HTTP Status Codes?

An HTTP status code is a three-digit number returned in an HTTP response.

It communicates the general result of the server's attempt to process a request.

Example:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html
```

In this response:

- `HTTP/1.1` identifies the HTTP protocol version.
- `404` is the status code.
- `Not Found` is the reason phrase.

The status code is the primary indicator. The reason phrase is descriptive text and should not be treated as the complete explanation of the response.

### 1.1 The Five Status-Code Classes

HTTP status codes are divided into five major classes.

| Class | Range | Meaning |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Successful |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client error |
| 5xx | 500–599 | Server error |

Each class describes a different category of HTTP response.

### 1.2 Status-Code Overview

```text
                    HTTP Response
                          |
          +---------------+---------------+
          |               |               |
        1xx             2xx             3xx
    Informational     Successful      Redirection
          |
          +---------------+---------------+
                          |
                       4xx / 5xx
                    Error Responses
```

Understanding these categories helps you interpret the results of a discovery scan.

---

## 2. 1xx — Informational Responses

Informational responses indicate that the request has been received and that the server is continuing the process.

Common examples:

| Code | Name | Description |
|---|---|---|
| 100 | Continue | The server received the initial request information |
| 101 | Switching Protocols | The server agrees to switch protocols |

These responses are generally not the primary results you investigate during directory discovery.

They may appear as part of a larger HTTP communication process.

---

## 3. 2xx — Successful Responses

The 2xx class indicates that the request was successfully received, understood, and accepted or processed.

Common examples:

| Code | Name | Description |
|---|---|---|
| 200 | OK | The request succeeded |
| 201 | Created | A resource was created |
| 202 | Accepted | The request was accepted for processing |
| 204 | No Content | The request succeeded without response content |
| 206 | Partial Content | The server returned part of the requested resource |

### 3.1 200 OK

`200 OK` is one of the most commonly encountered responses during directory discovery.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

A request to:

```text
https://lab.example/admin
```

might return `200 OK`.

This suggests that the server successfully handled the request.

However, it does not automatically prove that `/admin` is a real administrative page.

Why?

Some applications return the same homepage or fallback page for every unknown path.

For example:

```text
/admin          -> 200 OK
/random-path    -> 200 OK
/does-not-exist -> 200 OK
```

This behavior is commonly associated with custom error handling and Single Page Applications (SPAs).

Therefore, inspect response content, size, redirects, and behavior before treating a `200` response as a confirmed discovery.

### 3.2 201 Created

`201 Created` indicates that a request successfully created a resource.

It is more commonly associated with operations that create resources, such as certain API requests.

Example:

```http
HTTP/1.1 201 Created
Location: /api/users/42
```

During a typical GET-based directory scan, this response is less common.

### 3.3 202 Accepted

`202 Accepted` indicates that the server accepted the request for processing, but the processing may not be complete.

It can appear in applications that use asynchronous processing.

### 3.4 204 No Content

`204 No Content` indicates that the request succeeded but the response does not contain a message body.

This response can still be meaningful during discovery.

For example, an API endpoint may exist and respond with `204` because it does not return content for the requested operation.

### 3.5 206 Partial Content

`206 Partial Content` indicates that the server is returning only part of the requested representation, usually in response to a range request.

It is not a typical directory-discovery response, but understanding it helps when analyzing unusual HTTP behavior.

---

## 4. 3xx — Redirection Responses

The 3xx class indicates that additional action is needed to complete the request, commonly by following a redirect.

Common examples:

| Code | Name | Description |
|---|---|---|
| 301 | Moved Permanently | The resource has a permanent new location |
| 302 | Found | The resource is temporarily available at another location |
| 303 | See Other | The client should retrieve another resource |
| 304 | Not Modified | The cached representation remains valid |
| 307 | Temporary Redirect | Temporary redirect preserving the request method |
| 308 | Permanent Redirect | Permanent redirect preserving the request method |

### 4.1 301 Moved Permanently

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://lab.example/admin/
```

This response indicates that the resource has a permanent new location.

A common example is a redirect from a directory path without a trailing slash to the same path with one.

```text
/admin -> /admin/
```

The redirect target may be worth investigating.

### 4.2 302 Found

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

This may indicate that access to a requested resource requires authentication.

For example:

```text
/dashboard -> /login
```

This is useful information because it suggests that the application may have a protected area.

However, redirects can also be generated by generic application routing, maintenance pages, or other server rules.

### 4.3 307 and 308

These status codes are important because they preserve the HTTP method during redirection.

| Code | Redirect type | Method behavior |
|---|---|---|
| 301 | Permanent | Clients may change POST to GET |
| 302 | Temporary | Clients may change POST to GET |
| 307 | Temporary | Method must be preserved |
| 308 | Permanent | Method must be preserved |

When analyzing a redirect, inspect the `Location` response header.

### 4.4 Why Redirects Matter in Dirsearch

A redirect can reveal:

- A directory's canonical URL.
- An authentication requirement.
- An application routing rule.
- A different hostname or application location.
- A resource that should be investigated further.

Do not assume that every redirect indicates a valid directory. Analyze the destination and the behavior of the target.

---

## 5. 4xx — Client Error Responses

The 4xx class indicates that the server received the request but encountered a problem with the request or cannot fulfill it.

Common examples:

| Code | Name | Description |
|---|---|---|
| 400 | Bad Request | The server considers the request invalid |
| 401 | Unauthorized | Valid authentication credentials are required |
| 403 | Forbidden | The server refuses to fulfill the request |
| 404 | Not Found | The requested resource was not found |
| 405 | Method Not Allowed | The HTTP method is not supported for the resource |
| 408 | Request Timeout | The server did not receive the complete request in time |
| 409 | Conflict | The request conflicts with the current resource state |
| 410 | Gone | The resource is no longer available |
| 429 | Too Many Requests | The client has sent too many requests |

### 5.1 400 Bad Request

Example:

```http
HTTP/1.1 400 Bad Request
Content-Type: text/html
```

The server considers the request invalid.

Possible causes include:

- Invalid request syntax.
- Malformed headers.
- Invalid request data.
- Application-specific validation.

During discovery, a `400` response may indicate that a candidate path triggered request validation or security rules.

### 5.2 401 Unauthorized

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted Area"
```

A `401` response indicates that valid authentication credentials are required.

This can reveal an authentication-protected resource.

It is important to distinguish:

- `401`: Authentication is required or has failed.
- `403`: The server refuses access to the requested resource.

A `401` response does not necessarily mean that the path is invalid.

### 5.3 403 Forbidden

Example:

```http
HTTP/1.1 403 Forbidden
Content-Type: text/html
```

A `403` response indicates that the server refuses to fulfill the request.

This can be particularly interesting during directory discovery.

Why?

The server may recognize the requested resource but deny access to it.

For example:

```text
/admin       -> 403 Forbidden
/backup      -> 403 Forbidden
/private     -> 403 Forbidden
```

These responses deserve investigation.

However, a `403` response does not prove that a resource exists. Security middleware, WAF rules, access policies, or generic server configurations may produce the same response for nonexistent paths.

**Important:** A forbidden response is a signal to investigate, not proof of a valid resource.

### 5.4 404 Not Found

Example:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html
```

The server indicates that the requested resource was not found.

In directory discovery, `404` is commonly treated as an uninteresting response.

However, not every application handles missing resources consistently.

Some applications return custom error pages with a `200` response instead of a real `404`.

This is why response analysis is necessary.

### 5.5 405 Method Not Allowed

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

The requested resource does not support the HTTP method used in the request.

The `Allow` header can provide information about the methods supported by that resource.

This may be useful when investigating APIs and application endpoints.

### 5.6 410 Gone

Example:

```http
HTTP/1.1 410 Gone
```

The server indicates that the resource is no longer available and that the condition is likely permanent.

This differs from `404`, which does not explicitly indicate whether a resource was previously available.

### 5.7 429 Too Many Requests

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

The server indicates that the client has sent too many requests within a given period.

During a directory scan, this can indicate:

- Rate limiting.
- Automated-request detection.
- API usage restrictions.
- Temporary traffic restrictions.

When you encounter `429`, do not attempt to bypass the restriction. Stop or reduce activity according to the authorization and testing rules.

---

## 6. 5xx — Server Error Responses

The 5xx class indicates that the server failed to fulfill an apparently valid request.

Common examples:

| Code | Name | Description |
|---|---|---|
| 500 | Internal Server Error | An unexpected server-side error occurred |
| 501 | Not Implemented | The server does not support the required functionality |
| 502 | Bad Gateway | A gateway received an invalid response from an upstream server |
| 503 | Service Unavailable | The server is temporarily unable to handle the request |
| 504 | Gateway Timeout | A gateway did not receive a timely upstream response |

### 6.1 500 Internal Server Error

Example:

```http
HTTP/1.1 500 Internal Server Error
```

This indicates an unexpected server-side failure.

Possible causes include:

- Application exceptions.
- Database connectivity problems.
- Invalid application state.
- Backend processing errors.

A `500` response may reveal that a request reached application logic, but it does not automatically prove that the requested path exists.

### 6.2 502 Bad Gateway

Example:

```http
HTTP/1.1 502 Bad Gateway
```

A gateway or proxy received an invalid response from an upstream server.

This can indicate an issue between application components.

### 6.3 503 Service Unavailable

Example:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 120
```

The server is temporarily unable to process the request.

Possible causes include:

- Maintenance.
- Overload.
- Temporary service failure.
- Infrastructure problems.

### 6.4 504 Gateway Timeout

A `504` response indicates that a gateway did not receive a timely response from an upstream server.

Repeated 5xx responses during a scan should be treated as a reason to investigate target health and reduce activity if necessary.

---

## 7. Status Codes in Dirsearch

Dirsearch displays HTTP response information for discovered paths.

Example output:

```text
[22:15:10] 200 -  1KB - /admin
[22:15:11] 301 -    0B - /dashboard
[22:15:12] 403 -  250B - /backup
[22:15:13] 404 -  150B - /random
```

The output includes information such as:

- HTTP status code.
- Response size.
- Requested path.

The exact display format can vary depending on the Dirsearch version and output settings.

### 7.1 Interpreting Example Results

| Path | Status | Initial interpretation |
|---|---:|---|
| `/admin` | 200 | Successful response; inspect content |
| `/dashboard` | 301 | Redirect; inspect destination |
| `/backup` | 403 | Access denied; investigate carefully |
| `/random` | 404 | Resource not found according to the response |

Do not classify a resource based on status code alone.

A reliable interpretation considers multiple response characteristics.

---

## 8. Filtering Status Codes

Dirsearch provides options to include or exclude HTTP status codes.

### 8.1 Include Status Codes

Use `-i` or `--include-status`.

Example:

```bash
python3 dirsearch.py -u https://lab.example -i 200,301,403
```

This selects the specified status codes for inclusion in the output.

You can also specify ranges:

```bash
python3 dirsearch.py -u https://lab.example -i 200-299,301,403
```

### 8.2 Exclude Status Codes

Use `-x` or `--exclude-status`.

Example:

```bash
python3 dirsearch.py -u https://lab.example -x 404,500-599
```

This excludes the specified response status codes from the results.

### 8.3 Including and Excluding Together

Example:

```bash
python3 dirsearch.py -u https://lab.example \
  -i 200,301,302,401,403 \
  -x 429,500-599
```

Use these options to focus the output on responses relevant to your assessment.

Remember that filtering affects what is displayed. It does not change the actual HTTP response generated by the server.

### 8.4 Include vs. Exclude

| Option | Purpose |
|---|---|
| `-i` | Include specified status codes |
| `--include-status` | Long form of `-i` |
| `-x` | Exclude specified status codes |
| `--exclude-status` | Long form of `-x` |

---

## 9. Why Status Codes Are Not Enough

One of the most important concepts in web discovery is that the same status code can represent different situations.

Consider these responses:

```text
/admin       -> 200 OK
/random      -> 200 OK
/backup      -> 200 OK
```

At first glance, all three paths appear successful.

However, suppose all three return the same homepage.

In that case, the responses may be caused by a fallback route rather than three real resources.

### 9.1 False Positives

A false positive occurs when a scan reports a result that appears interesting but does not represent the resource you intended to discover.

Examples:

- Every unknown path returns `200 OK`.
- Every unknown path redirects to `/login`.
- Every unknown path returns the same `403` page.
- A reverse proxy generates generic error responses.
- An application returns a custom fallback page.

### 9.2 False Negatives

A false negative occurs when a potentially valid resource is not identified by the scan.

Possible causes include:

- The resource requires authentication.
- The server responds differently depending on headers.
- The application uses an unexpected extension.
- The resource is accessible only through a particular HTTP method.
- A filtering rule removes a relevant response.

### 9.3 A Better Analysis Method

For each interesting response, consider:

1. HTTP status code.
2. Response size.
3. Response body.
4. Redirect destination.
5. Response headers.
6. Behavior of known nonexistent paths.
7. Authentication requirements.

The objective is to understand the response, not simply collect status codes.

---

## 10. Practical Exercise

**Lab objective:** Observe how different HTTP status codes appear during directory discovery.

Use a local training application or a target for which you have explicit authorization.

### Exercise 1: Run a Basic Scan

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Record the status codes returned by the application.

### Exercise 2: Include Selected Status Codes

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -i 200,301,302,403
```

Observe which results are displayed.

### Exercise 3: Exclude Error Responses

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -x 404,500-599
```

Compare the output with the first scan.

### Exercise 4: Test Status-Code Ranges

```bash
python3 dirsearch.py -u http://127.0.0.1:8000 -i 200-299,300-399
```

Observe how ranges can simplify status-code selection.

### Exercise 5: Investigate a 403 Response

If your lab produces a `403` response:

1. Record the requested path.
2. Inspect the response headers.
3. Compare the response body with a known nonexistent path.
4. Determine whether the server uses a generic forbidden page.
5. Explain why the status code alone is insufficient to confirm the resource.

### Exercise 6: Investigate a Redirect

If your lab produces a `301` or `302` response:

1. Record the original path.
2. Inspect the `Location` header.
3. Identify the redirect destination.
4. Determine whether the redirect is related to authentication, canonical URL formatting, or application routing.

---

## 11. Knowledge Check

**1. What does the HTTP status-code class 2xx represent?**

A. Informational responses  
B. Successful responses  
C. Redirection responses  
D. Server errors  

**2. Which status code indicates that a resource was not found?**

A. 200  
B. 301  
C. 403  
D. 404  

**3. What does `403 Forbidden` generally indicate?**

A. The server refuses to fulfill the request  
B. The resource was successfully created  
C. The server permanently moved the resource  
D. The request was processed successfully  

**4. Which status code commonly indicates a temporary redirect?**

A. 200  
B. 302  
C. 404  
D. 500  

**5. What does `401 Unauthorized` commonly indicate?**

A. Authentication is required or has failed  
B. The server is unavailable  
C. The resource has been permanently deleted  
D. The request succeeded without content  

**6. Which status code indicates too many requests?**

A. 400  
B. 403  
C. 429  
D. 503  

**7. Which Dirsearch option includes selected HTTP status codes?**

A. `-x`  
B. `-i`  
C. `-e`  
D. `-w`  

**8. Which Dirsearch option excludes selected HTTP status codes?**

A. `-x`  
B. `-i`  
C. `-m`  
D. `-H`  

**9. Why is a `200 OK` response not always proof that a resource exists?**

A. HTTP does not support successful responses  
B. Every server returns 200 for all requests  
C. Applications may return fallback pages for nonexistent paths  
D. Dirsearch cannot process 200 responses  

**10. What should you inspect in addition to the status code?**

A. Only the filename  
B. Response size, content, headers, and redirect behavior  
C. Only the target's domain name  
D. Only the HTTP version  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. D  
3. A  
4. B  
5. A  
6. C  
7. B  
8. A  
9. C  
10. B  

</details>

---

## 12. Key Takeaways

- HTTP status codes describe the result of an HTTP request.
- Status codes are divided into five classes: 1xx, 2xx, 3xx, 4xx, and 5xx.
- `200 OK` indicates success but does not guarantee that the requested resource is real.
- `301` and `302` indicate redirects that should be investigated.
- `401` commonly indicates an authentication requirement.
- `403` indicates denied access but does not independently prove resource existence.
- `404` indicates that the resource was not found.
- `429` indicates rate limiting and should be treated carefully.
- `5xx` responses indicate server-side or gateway errors.
- Dirsearch uses `-i` to include and `-x` to exclude status codes.
- Reliable discovery requires analyzing response content and behavior in addition to status codes.

## 13. References

- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)

## Next Lesson

**Lesson 13 — Response Analysis**

In the next lesson, we will go beyond status codes and examine response sizes, response content, headers, redirects, and techniques for identifying misleading results.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>