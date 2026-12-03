# Common HTTP Status Codes

## 1. Overview

HTTP status codes are three-digit numbers returned by a web server in response to an HTTP request.

They describe the result of the request and provide information about how the server handled it.

In Dirsearch, HTTP status codes are important because they help identify potentially interesting resources during directory and file discovery.

For example:

```text
https://example.com/admin       → 200 OK
https://example.com/dashboard   → 403 Forbidden
https://example.com/missing     → 404 Not Found
```

A status code alone does not prove that a resource is accessible, sensitive, or vulnerable. Always consider the response body, headers, redirect behavior, and application context.

---

## 2. HTTP Status Code Classes

The first digit identifies the general category of a status code.

| Class | Category | Meaning |
|---|---|---|
| `1xx` | Informational | Request received; processing continues |
| `2xx` | Successful | Request successfully received and processed |
| `3xx` | Redirection | Further action is required |
| `4xx` | Client Error | Request cannot be fulfilled or contains a client-side problem |
| `5xx` | Server Error | Server failed to fulfill an apparently valid request |

### 2.1 Understanding the Classes

**1xx — Informational**

These responses provide interim information about a request.

**2xx — Successful**

The request was successfully received, understood, and accepted.

**3xx — Redirection**

The client needs to take further action, usually by requesting another URL.

**4xx — Client Error**

The server indicates a problem with the request or refuses to fulfill it.

**5xx — Server Error**

The server or an intermediary failed while attempting to process the request.

---

## 3. Common 2xx Status Codes

2xx responses indicate successful request processing.

| Code | Name | Description | Dirsearch Context |
|---|---|---|---|
| `200` | OK | Request succeeded | A potentially accessible resource |
| `201` | Created | A resource was created | May indicate a resource-creation operation |
| `202` | Accepted | Request accepted for processing | Operation may still be in progress |
| `203` | Non-Authoritative Information | Response metadata may have been modified by an intermediary | Inspect the response source |
| `204` | No Content | Request succeeded without response content | Resource or endpoint may exist |
| `205` | Reset Content | Client should reset the document view | Uncommon in directory discovery |
| `206` | Partial Content | Server returned part of a resource | May occur with range requests |

### 3.1 200 OK

The most recognizable successful response.

Example:

```text
/admin                  → 200 OK
/robots.txt             → 200 OK
/configuration.php      → 200 OK
```

A `200` response can indicate that a resource is accessible.

However, some applications return `200` for:

- Custom error pages.
- Login pages.
- Generic fallback routes.
- Wildcard responses for nonexistent paths.

Therefore, a `200` response should always be validated.

### 3.2 201 Created

Indicates that the request successfully created a resource.

It is more commonly associated with API operations than ordinary directory discovery.

### 3.3 204 No Content

Indicates successful processing without response content.

A `204` response does not automatically mean that a path is unimportant.

Inspect the response headers and application behavior.

### 3.4 206 Partial Content

Indicates that the server returned only part of the requested representation.

This commonly occurs with HTTP range requests.

---

## 4. Common 3xx Status Codes

3xx responses indicate redirection or another action needed to complete a request.

| Code | Name | Description | Dirsearch Context |
|---|---|---|---|
| `300` | Multiple Choices | Multiple representations are available | Inspect the response |
| `301` | Moved Permanently | Resource has a permanent redirect | Record the destination |
| `302` | Found | Temporary redirect | Inspect the redirect target |
| `303` | See Other | Client should retrieve another resource | Follow the indicated location |
| `304` | Not Modified | Cached representation remains valid | Usually related to conditional requests |
| `307` | Temporary Redirect | Temporary redirect preserving the request method | Inspect the destination |
| `308` | Permanent Redirect | Permanent redirect preserving the request method | Inspect the destination |

### 4.1 301 Moved Permanently

Example:

```text
/admin → 301 Moved Permanently
```

The response may include:

```http
Location: https://example.com/admin/
```

This can indicate that the application uses trailing slashes or canonical URLs.

### 4.2 302 Found

A temporary redirect.

Example:

```text
/dashboard → 302 Found
```

Possible destinations include:

- Login pages.
- Authentication gateways.
- Canonical application routes.
- Another host or subdomain.

Do not assume every redirect represents an accessible protected resource.

### 4.3 307 and 308

These redirect responses preserve the original request method.

They differ from `301` and `302` in their explicitly defined method-preservation semantics.

---

## 5. Common 4xx Status Codes

4xx responses indicate client-side request problems or refusal by the server.

These codes are especially important during directory discovery.

| Code | Name | Description | Dirsearch Context |
|---|---|---|---|
| `400` | Bad Request | Server cannot process the request | Inspect request format |
| `401` | Unauthorized | Valid authentication credentials are missing or invalid | Authentication may be required |
| `403` | Forbidden | Server refuses to fulfill the request | Potentially interesting restricted resource |
| `404` | Not Found | Resource was not found or its existence is not disclosed | Common baseline response |
| `405` | Method Not Allowed | HTTP method is not supported for the resource | Inspect the `Allow` header |
| `406` | Not Acceptable | No acceptable representation is available | Review request headers |
| `407` | Proxy Authentication Required | Proxy authentication is required | Check proxy configuration |
| `408` | Request Timeout | Server did not receive a complete request in time | Investigate network conditions |
| `409` | Conflict | Request conflicts with current resource state | Application-specific behavior |
| `410` | Gone | Resource is no longer available and this is likely permanent | Potentially useful historical information |
| `411` | Length Required | Content length is required | Relevant to request-body handling |
| `413` | Content Too Large | Request content exceeds the server's accepted limit | Check request size |
| `414` | URI Too Long | Request URI is too long | Check generated URL |
| `415` | Unsupported Media Type | Request media type is unsupported | Check `Content-Type` |
| `416` | Range Not Satisfiable | Requested range cannot be provided | Relevant to range requests |
| `421` | Misdirected Request | Request was directed to an inappropriate server | Check hostname and routing |
| `422` | Unprocessable Content | Request content is understood but cannot be processed | Common in API workflows |
| `426` | Upgrade Required | Client must use a different protocol | Inspect protocol requirements |
| `429` | Too Many Requests | Client sent too many requests | Reduce request pressure |

### 5.1 400 Bad Request

The server cannot process the request because it considers the request invalid.

Possible causes include:

- Malformed request syntax.
- Invalid headers.
- Incorrect request framing.
- Application-specific validation.

When Dirsearch returns `400` responses for many paths, inspect the request configuration and target behavior.

### 5.2 401 Unauthorized

Indicates that the requested resource requires valid authentication credentials.

Example:

```text
/admin → 401 Unauthorized
```

Inspect the `WWW-Authenticate` response header.

It may indicate an authentication scheme such as Basic or Digest.

### 5.3 403 Forbidden

The server understood the request but refuses to fulfill it.

Example:

```text
/admin → 403 Forbidden
```

A `403` response can be interesting during directory discovery because it may indicate a restricted path.

However, it does not prove that the path contains sensitive information.

Possible explanations include:

- Access-control rules.
- Authentication or authorization policies.
- Web server directory restrictions.
- Firewall or WAF behavior.
- Application-specific denial responses.

### 5.4 404 Not Found

Indicates that the server did not find a current representation for the requested resource, or does not wish to disclose that one exists.

Example:

```text
/nonexistent-directory → 404 Not Found
```

Dirsearch uses response behavior to help distinguish potential findings from unsuccessful guesses.

A custom application may return `200`, `403`, or another status for nonexistent paths. This is why status-code filtering should be combined with response analysis.

### 5.5 405 Method Not Allowed

Indicates that the requested HTTP method is not supported for the resource.

The response may include:

```http
Allow: GET, HEAD
```

This header identifies methods supported by the target resource.

### 5.6 429 Too Many Requests

Indicates that the client has sent too many requests within a given period.

The response may include:

```http
Retry-After: 60
```

This indicates when the client should retry, according to the server's instructions.

When encountering `429` during Dirsearch scans:

- Stop or reduce request pressure.
- Review the configured request rate.
- Avoid increasing concurrency.
- Respect the target's rate limits.

---

## 6. Common 5xx Status Codes

5xx responses indicate server-side or intermediary failures.

| Code | Name | Description | Dirsearch Context |
|---|---|---|---|
| `500` | Internal Server Error | Unexpected server-side failure | Application or server error |
| `501` | Not Implemented | Server does not support the requested functionality | Check method or protocol support |
| `502` | Bad Gateway | Gateway received an invalid response from an upstream server | Possible proxy or upstream problem |
| `503` | Service Unavailable | Server temporarily cannot handle the request | Reduce pressure and retry later |
| `504` | Gateway Timeout | Gateway did not receive a timely upstream response | Investigate latency or upstream availability |
| `505` | HTTP Version Not Supported | Server does not support the requested HTTP version | Check protocol compatibility |

### 6.1 500 Internal Server Error

Indicates an unexpected server-side condition.

Repeated `500` responses may indicate:

- Application exceptions.
- Backend failures.
- Invalid application state.
- Server configuration problems.

Do not assume that a `500` response means a successful directory discovery result.

### 6.2 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream server.

This can indicate an issue between the web server and its backend.

### 6.3 503 Service Unavailable

The server is temporarily unable to handle the request.

Possible reasons include:

- Maintenance.
- Resource exhaustion.
- Temporary service overload.
- Application unavailability.

### 6.4 504 Gateway Timeout

An intermediary did not receive a timely response from an upstream server.

This can be caused by slow backend processing or connectivity problems.

---

## 7. Additional Status Codes Worth Recognizing

The following codes are also registered or commonly encountered in web applications.

| Code | Name | Description |
|---|---|---|
| `103` | Early Hints | Provides preliminary response information |
| `418` | Unused | Reserved as unused in RFC 9110; historically associated with the "I'm a teapot" joke |
| `428` | Precondition Required | Server requires a conditional request |
| `431` | Request Header Fields Too Large | Request headers are too large |
| `451` | Unavailable For Legal Reasons | Resource is unavailable for legal reasons |
| `511` | Network Authentication Required | Network access requires authentication |

Some additional codes come from extensions such as WebDAV and other HTTP specifications.

For the authoritative list, consult the IANA HTTP Status Code Registry.

---

## 8. Status Codes in Dirsearch

Dirsearch sends HTTP requests for generated paths and processes the responses.

A simplified example:

```text
/admin          → 200
/backup         → 403
/config         → 404
/dashboard      → 302
/api            → 401
```

Each response provides a different signal.

| Response | Initial Interpretation |
|---|---|
| `200` | Resource may be accessible |
| `301` / `302` | Redirect destination needs inspection |
| `401` | Authentication may be required |
| `403` | Access is denied |
| `404` | Resource was not found or is being concealed |
| `429` | Request rate may be too high |
| `500` | Server-side failure requires investigation |

This interpretation is only a starting point. Response bodies, sizes, headers, and redirect destinations can change the meaning of a result.

---

## 9. Filtering Status Codes

Dirsearch provides options for including or excluding HTTP status codes.

### 9.1 Include Specific Status Codes

Use `-i` or `--include-status`.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200,301,403
```

This focuses the results on the selected status codes.

### 9.2 Exclude Specific Status Codes

Use `-x` or `--exclude-status`.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -x 404,500
```

This excludes responses with the specified status codes.

### 9.3 Match Status Codes

Use `--match-status` to configure status-code matching.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --match-status 200-299,401,403
```

### 9.4 Filter Status Codes

Use `--filter-status` where supported by the advanced filtering configuration.

Example configuration:

```ini
[advanced-filtering]
filter-status = 404,500
```

The available filtering mechanisms have different purposes. Consult the CLI help and configuration reference before combining them.

---

## 10. Soft 404 and Wildcard Responses

A soft 404 occurs when a server returns a response that looks like a successful HTTP response even though the requested resource does not exist.

Example:

```text
/random-path-123 → 200 OK
/random-path-456 → 200 OK
/random-path-789 → 200 OK
```

If all nonexistent paths return similar responses, the status code alone cannot distinguish real resources.

Common indicators include:

- Identical response sizes.
- Repeated error-page text.
- Similar response headers.
- Identical redirect destinations.
- Repeated application fallback content.

Dirsearch provides automatic calibration and response filtering features to help identify wildcard behavior.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auto-calibration
```

For more information, see:

`08_Status_and_Response_Filters.md`

and:

`31_Wildcard_and_Soft_404_Calibration.md`

---

## 11. Important Interpretation Rules

1. A `200` response does not guarantee that the requested resource exists.
2. A `403` response does not prove that a sensitive resource exists.
3. A `404` response does not always reveal whether a resource exists.
4. A `401` response may indicate an authentication requirement.
5. A `3xx` response should be analyzed using its `Location` header.
6. A `429` response is a signal to reduce request pressure.
7. A `5xx` response may indicate server instability rather than a valid discovery.
8. Status codes should be interpreted alongside response size, body, headers, and redirect behavior.

---

## 12. Quick Reference

| Code | Meaning | General Class |
|---|---|---|
| `200` | OK | Success |
| `201` | Created | Success |
| `204` | No Content | Success |
| `206` | Partial Content | Success |
| `301` | Moved Permanently | Redirection |
| `302` | Found | Redirection |
| `307` | Temporary Redirect | Redirection |
| `308` | Permanent Redirect | Redirection |
| `400` | Bad Request | Client Error |
| `401` | Unauthorized | Client Error |
| `403` | Forbidden | Client Error |
| `404` | Not Found | Client Error |
| `405` | Method Not Allowed | Client Error |
| `408` | Request Timeout | Client Error |
| `409` | Conflict | Client Error |
| `410` | Gone | Client Error |
| `413` | Content Too Large | Client Error |
| `415` | Unsupported Media Type | Client Error |
| `422` | Unprocessable Content | Client Error |
| `429` | Too Many Requests | Client Error |
| `500` | Internal Server Error | Server Error |
| `501` | Not Implemented | Server Error |
| `502` | Bad Gateway | Server Error |
| `503` | Service Unavailable | Server Error |
| `504` | Gateway Timeout | Server Error |

---

## 13. Important Notes

- HTTP status codes describe the result of an HTTP request, not the security level of a resource.
- The same path can produce different status codes depending on authentication, request method, headers, and application state.
- Custom error pages and wildcard routes can make status-only discovery unreliable.
- Always validate interesting findings with additional response information.
- Use conservative request settings when encountering rate limiting or service instability.

---

## 14. Official References

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IANA — HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>