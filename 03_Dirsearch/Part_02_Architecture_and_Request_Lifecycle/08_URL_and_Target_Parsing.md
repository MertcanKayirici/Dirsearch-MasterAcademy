# 08 — URL and Target Parsing

## 1. Overview

Before Dirsearch can test a web path, it needs to interpret the target address and determine where candidate paths should be requested.

This process involves understanding URL components, identifying the target host, determining the request scheme, and combining the target with candidate paths.

A small difference in the target URL can change the location being scanned.

This lesson focuses on URL and target concepts. Detailed input methods, such as URL lists, standard input, CIDR notation, and raw HTTP requests, are covered in Lesson 13–16.

### Learning Objectives

By the end of this lesson, you should be able to:

- Identify the main components of a URL.
- Distinguish a hostname, port, path, query string, and fragment.
- Understand the role of HTTP and HTTPS schemes.
- Explain how a base path affects candidate URLs.
- Recognize common target-formatting mistakes.
- Understand the difference between a normal target URL and a raw HTTP request.

---

## 2. Understanding URL Structure

A URL identifies a resource and describes how to access it.

Consider this example:

```text
https://example.com:8443/application/admin?mode=test#section
```

Its components are:

| Component | Value | Description |
|---|---|---|
| Scheme | `https` | Protocol used to access the resource |
| Hostname | `example.com` | Server name |
| Port | `8443` | Network port |
| Path | `/application/admin` | Resource path |
| Query | `mode=test` | Additional request parameters |
| Fragment | `section` | Client-side resource fragment |

A simplified URL structure is:

```text
scheme://hostname:port/path?query#fragment
```

Not every URL contains every component.

For example:

```text
https://example.com
```

contains a scheme and hostname, but no explicitly written port, path, query, or fragment.

---

## 3. Scheme: HTTP and HTTPS

The scheme determines the protocol used to access the target.

### HTTP

```text
http://example.com
```

HTTP does not provide transport encryption by itself.

### HTTPS

```text
https://example.com
```

HTTPS uses TLS to protect communication between the client and server.

### Why the Scheme Matters

These are different target URLs:

```text
http://example.com
https://example.com
```

They may reach different server configurations or produce different responses.

Do not assume that a service behaves identically over both protocols.

### Automatic Scheme Detection

Dirsearch can automatically detect the URI scheme when one is not supplied.

You can also configure a scheme explicitly with:

```bash
--scheme https
```

This is particularly relevant when working with raw HTTP requests, because the request file may not contain enough information to determine the intended scheme.

For predictable results, specify the complete target URL when possible.

---

## 4. Hostname and Port

### Hostname

The hostname identifies the target server.

Examples:

```text
example.com
api.example.com
admin.example.com
```

These hostnames may represent different applications or virtual hosts.

For example:

```text
https://example.com
https://admin.example.com
```

Although they share a parent domain, they are separate targets from the perspective of a web request.

### Port

A port identifies the network service endpoint.

Common examples:

| Port | Common use |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Alternative HTTP service |
| 8443 | Alternative HTTPS service |

A URL can explicitly specify a port:

```text
http://example.com:8080
```

The port is part of the target. Omitting a non-default port can cause the scanner to connect to a different service.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080
```

This targets a local service listening on port `8080`.

---

## 5. Understanding the Path

The path identifies a location within the web application.

Consider:

```text
https://example.com/application/
```

The base path is:

```text
/application/
```

If the wordlist contains:

```text
admin
backup
config
```

the conceptual candidate URLs become:

```text
https://example.com/application/admin
https://example.com/application/backup
https://example.com/application/config
```

The base path matters because a web application may not be installed at the root of the hostname.

### Root-Level Target

Target:

```text
https://example.com
```

Candidate:

```text
admin
```

Result:

```text
https://example.com/admin
```

### Application-Level Target

Target:

```text
https://example.com/application/
```

Candidate:

```text
admin
```

Result:

```text
https://example.com/application/admin
```

### Important Distinction

These two targets are not equivalent:

```text
https://example.com/
https://example.com/application/
```

The first begins discovery at the website root. The second begins within the application directory.

Always verify the intended base path before starting a scan.

---

## 6. Trailing Slashes

A trailing slash is the `/` character at the end of a URL path.

Compare:

```text
https://example.com/application
```

```text
https://example.com/application/
```

Web servers and applications can handle these paths differently.

For example, a server may redirect:

```http
HTTP/1.1 301 Moved Permanently
Location: /application/
```

A trailing slash can also affect how relative paths are interpreted by web applications.

When working with Dirsearch:

- Use a clearly defined target URL.
- Pay attention to the application's base path.
- Inspect redirects instead of assuming two URLs are equivalent.
- Verify the final requested paths in your output or logs when necessary.

Do not assume that every trailing slash is automatically added or removed in the same way across all situations.

---

## 7. Query Strings and Fragments

### Query Strings

A query string begins with `?`.

Example:

```text
https://example.com/search?q=admin&page=2
```

The query parameters are:

```text
q=admin
page=2
```

They provide additional information to the application.

A URL may contain multiple parameters:

```text
https://example.com/search?category=users&sort=name
```

Dirsearch's primary purpose is web path discovery. A query string should not be confused with a directory candidate.

When targeting a specific application endpoint, understand whether the query parameters are required for the application to behave as expected.

### Fragments

A fragment begins with `#`.

Example:

```text
https://example.com/dashboard#settings
```

The fragment identifies a location within the resource, often used by the browser for client-side navigation.

Fragments are not sent as part of the HTTP request target to the server.

Therefore, the following URLs do not represent different server-side paths merely because their fragments differ:

```text
https://example.com/dashboard#settings
https://example.com/dashboard#profile
```

---

## 8. Base URL and Candidate Path Composition

One of the most important concepts in directory discovery is the relationship between the base URL and the candidate path.

Suppose the target is:

```text
https://example.com/portal/
```

And the wordlist contains:

```text
admin
api
uploads
```

The conceptual path composition is:

```text
Base URL:       https://example.com/portal/
Candidate:      admin
Final URL:      https://example.com/portal/admin
```

Additional examples:

| Base URL | Candidate | Resulting URL |
|---|---|---|
| `https://example.com/` | `admin` | `https://example.com/admin` |
| `https://example.com/portal/` | `admin` | `https://example.com/portal/admin` |
| `http://localhost:8080/` | `api` | `http://localhost:8080/api` |
| `https://example.com/app/` | `uploads` | `https://example.com/app/uploads` |

These examples illustrate the intended relationship between a base path and a candidate. They are not a guarantee of every internal URL-normalization detail.

---

## 9. Multiple Target URLs

Dirsearch can accept multiple targets through different input mechanisms.

For example, a URL list can contain:

```text
https://example.com
https://api.example.com
https://staging.example.com
```

Each target has its own hostname and potentially its own application structure.

The same candidate may produce different results against different targets.

Example:

```text
Target A: https://example.com
Candidate: admin
Request: https://example.com/admin
```

```text
Target B: https://api.example.com
Candidate: admin
Request: https://api.example.com/admin
```

Do not assume that a path discovered on one target exists on another.

Target input methods and multi-target workflows are covered in later lessons.

---

## 10. Common URL and Target Mistakes

### Mistake 1 — Missing the Scheme

Incorrectly formatted target:

```text
example.com
```

A scheme can be detected automatically, but explicitly supplying it makes the intended protocol clearer:

```text
https://example.com
```

### Mistake 2 — Using the Wrong Port

Intended service:

```text
http://localhost:8080
```

Incorrect target:

```text
http://localhost
```

The second URL normally uses the default HTTP port rather than port `8080`.

### Mistake 3 — Ignoring the Application Base Path

Intended application:

```text
https://example.com/portal/
```

Incorrect target:

```text
https://example.com/
```

The second target begins discovery at the website root instead of the application directory.

### Mistake 4 — Confusing Query Parameters with Paths

These URLs contain different components:

```text
https://example.com/admin
https://example.com/search?query=admin
```

`/admin` is a path.

`/search` is a path, while `query=admin` is a query parameter.

### Mistake 5 — Treating Fragments as Server-Side Paths

A fragment such as:

```text
#settings
```

is not sent to the server as part of the HTTP request target.

### Mistake 6 — Assuming Similar Hostnames Are the Same Target

These may host different applications:

```text
https://example.com
https://dev.example.com
https://api.example.com
```

Verify the intended target rather than assuming they share the same resources.

---

## 11. Normal URL Input vs. Raw HTTP Request

Dirsearch supports both normal target URLs and raw HTTP request files.

They serve different purposes.

### Normal URL Input

Example:

```bash
python3 dirsearch.py -u https://example.com
```

The target is supplied as a URL.

Dirsearch prepares requests using the target and configured request options.

### Raw HTTP Request

A raw request file contains an HTTP request, including its request line and headers.

Example file: `request.txt`

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: CustomScanner/1.0
Accept: */*
```

The scan can use it with:

```bash
python3 dirsearch.py --raw request.txt
```

If Dirsearch cannot infer the intended URI scheme, specify it:

```bash
python3 dirsearch.py --raw request.txt --scheme https
```

### Do Not Confuse Raw Requests with Request Bodies

These options have different purposes:

| Option | Purpose |
|---|---|
| `--raw` | Loads a complete raw HTTP request |
| `--data-file` | Loads a request body from a file |

A file containing only form data is not a complete raw HTTP request.

Use the correct input method for the data you want to supply.

---

## 12. Practical Exercises

Perform these exercises against a local test application or a system you are explicitly authorized to assess.

### Exercise 1 — Identify URL Components

Analyze:

```text
https://shop.example.com:8443/store/products?page=2#details
```

Identify:

1. Scheme
2. Hostname
3. Port
4. Path
5. Query string
6. Fragment

### Exercise 2 — Predict Candidate URLs

Target:

```text
https://example.com/portal/
```

Wordlist:

```text
admin
api
backup
```

Write the three resulting candidate URLs.

### Exercise 3 — Compare Targets

Compare:

```text
https://example.com/
```

```text
https://example.com/app/
```

Explain why the same wordlist entry can produce different request paths.

### Exercise 4 — Inspect a Local Target

If you have a local web server running on port `8080`, identify the correct Dirsearch target command:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt
```

Explain why the port is included.

---

## 13. Knowledge Check

**Question 1**

What does the scheme identify in a URL?

**Question 2**

What is the difference between a hostname and a port?

**Question 3**

What happens to the candidate path when the target contains a base path such as `/portal/`?

**Question 4**

Are query strings and URL paths the same thing?

**Question 5**

Are URL fragments sent to the server as part of the HTTP request target?

**Question 6**

Which option loads a complete raw HTTP request from a file?

**Question 7**

What is the purpose of `--scheme` when working with a raw request?

### Answer Key

1. The protocol used to access the resource, such as HTTP or HTTPS.
2. The hostname identifies the server; the port identifies the network service endpoint.
3. Candidate paths are conceptually tested beneath that base path.
4. No. A path identifies a resource location; a query string provides additional parameters.
5. No. Fragments are handled client-side and are not sent in the HTTP request target.
6. `--raw`.
7. It specifies the intended URI scheme when it cannot be inferred from the raw request.

---

## 14. Key Takeaways

- A URL contains several distinct components.
- Scheme, hostname, and port determine how the target is accessed.
- The base path determines where candidate paths are tested.
- Trailing slashes and redirects can affect observed behavior.
- Query strings are different from paths.
- URL fragments are not sent to the server in HTTP requests.
- Multiple hostnames should be treated as separate targets.
- `--raw` loads a complete HTTP request, while `--data-file` loads a request body.
- Correct target formatting is essential for meaningful discovery results.

---

## 15. References

- [Dirsearch — Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [MDN — What is a URL?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)
- [MDN — URI Reference](https://developer.mozilla.org/en-US/docs/Web/URI)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>