# Wildcard and Soft-404 Calibration

## 1. Overview

A web path discovery tool sends requests to candidate paths and evaluates the responses. However, not every response that looks successful represents a real resource.

Some web servers return the same response for:
- Existing paths.
- Non-existent paths.
- Random or invalid paths.
- Paths handled by a custom error page.

This behavior can produce false positives during directory and file discovery.

Dirsearch addresses this problem through automatic wildcard and soft-404 calibration. Understanding these mechanisms helps you interpret scan results more accurately.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain wildcard response behavior.
- Distinguish a soft-404 from a normal HTTP 404.
- Understand why status codes alone are insufficient.
- Explain the purpose of Dirsearch's automatic calibration.
- Understand when `--auto-calibration` is useful.
- Validate suspicious results instead of trusting every reported path.

## 3. What Is Wildcard Response Behavior?

A wildcard response occurs when a server responds similarly to many different paths, including paths that do not exist.

For example, imagine requesting these URLs:

```text
https://example.com/admin
https://example.com/dashboard
https://example.com/random-path-123
https://example.com/this-page-does-not-exist
```

The server might return HTTP 200 for every request and display the same generic page.

A discovery tool could interpret all these paths as valid resources if it relied only on the HTTP status code.

### 3.1 Why Does This Happen?

Wildcard-like behavior can result from:

- Custom application routing.
- Single-page application fallback routes.
- Reverse proxy configuration.
- Web server rewrite rules.
- Custom error handling.
- Authentication or access-control middleware.
- Catch-all routes that handle unknown paths.

The important point is that a successful HTTP response does not necessarily mean the requested resource exists.

### 3.2 Example

Consider this hypothetical response pattern:

| Requested path | HTTP status | Response body |
|---|---:|---|
| `/admin` | 200 | Generic application page |
| `/dashboard` | 200 | Generic application page |
| `/random-path` | 200 | Generic application page |
| `/not-a-real-page` | 200 | Generic application page |

A status-code-only scanner may report all four paths.

However, the response behavior suggests that the server is returning a fallback page rather than four separate resources.

## 4. What Is a Soft-404?

A soft-404 occurs when a server indicates that a resource does not exist without returning the conventional HTTP 404 status code.

For example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The response body might contain:

```html
<h1>Page Not Found</h1>
<p>The requested resource could not be found.</p>
```

The HTTP status is `200 OK`, but the content indicates that the requested page does not exist.

This is different from a conventional 404 response:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html
```

### 4.1 Normal 404 vs. Soft-404

| Characteristic | Normal 404 | Soft-404 |
|---|---|---|
| HTTP status | Usually 404 | Often 200, but may use another status |
| Resource exists | No | No |
| Error indication | Status and/or body | Usually response content or behavior |
| Status-only detection | Often possible | Unreliable |
| False-positive risk | Lower | Higher |

A soft-404 is not defined by one particular status code. Its defining characteristic is that the response indicates a missing resource even though the HTTP status does not communicate that clearly.

## 5. Why Status-Code-Only Analysis Fails

HTTP status codes describe the result of an HTTP request, but they do not always describe whether an application-level resource exists.

Consider these examples:

```text
/admin              -> 200 OK
/dashboard          -> 200 OK
/random-path        -> 200 OK
```

All three responses have the same status code.

But they might represent:

- A real administrative page.
- A real dashboard.
- A generic fallback page.

A scanner must therefore consider more than the status code.

Useful response characteristics include:

- Response body content.
- Response size.
- Redirect behavior.
- Similarity between responses.
- Headers and other observable response properties.

No single characteristic is guaranteed to identify every false positive.

## 6. How Dirsearch Handles Wildcard and Soft-404 Responses

Dirsearch performs automatic wildcard and soft-404 calibration.

The purpose of calibration is to help identify responses that resemble the target's generic or non-existent-path behavior.

Instead of treating every response as an independent discovery, Dirsearch can use calibration behavior to recognize patterns that may produce misleading results.

The current usage documentation states that this automatic behavior is normally sufficient and that users generally do not need to tune it manually.

### 6.1 Automatic Calibration

Automatic calibration is part of Dirsearch's normal scanning behavior.

Conceptually, calibration helps establish a baseline for how the target responds to paths that may not represent real resources.

The scanner can then use that information when evaluating subsequent responses.

Keep in mind:

- Calibration is not a guarantee that every result is correct.
- Some applications have inconsistent or dynamic responses.
- Authentication, routing, and session behavior can affect response patterns.
- A real resource may resemble a generic response.
- A generic response may vary between requests.

Always validate important findings.

### 6.2 The `--auto-calibration` Option

Dirsearch provides:

```bash
--auto-calibration
```

This option forces additional calibration samples from the beginning of the scan.

It is particularly useful when the target is noisy and its responses make normal automatic detection more difficult.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auto-calibration
```

The important distinction is:

| Behavior | Description |
|---|---|
| Normal automatic behavior | Dirsearch performs automatic wildcard and soft-404 calibration. |
| `--auto-calibration` | Forces extra calibration samples from the beginning. |

You do not need to enable this option for every scan.

Use it when you have a reason to suspect that the target's response behavior is especially noisy.

## 7. Inspecting and Validating Suspicious Results

Calibration improves result interpretation, but manual verification remains important.

Suppose a scan reports:

```text
/admin          200
/dashboard      200
/random-path    200
```

Do not immediately conclude that all three paths exist.

### Step 1: Request the suspicious path

Use a browser or an HTTP client to inspect the response:

```bash
curl -i http://127.0.0.1:8080/random-path
```

### Step 2: Compare it with a known missing path

```bash
curl -i http://127.0.0.1:8080/this-path-should-not-exist-12345
```

### Step 3: Compare the responses

Look at:

- HTTP status.
- Response body.
- Response size.
- Redirect location.
- Relevant response headers.

If both paths return effectively the same generic response, the reported result may be a false positive.

### Step 4: Check the application behavior

A real resource should be evaluated in its application context.

For example, a route might require authentication, a particular HTTP method, or a valid session. A response that looks generic does not automatically prove that the resource is absent.

### Step 5: Record your conclusion

Classify the result as one of the following:

- **Confirmed:** The resource has been independently verified.
- **Potential:** The response suggests a resource may exist, but further validation is required.
- **Likely false positive:** The response closely matches the target's generic missing-path behavior.
- **Inconclusive:** Available evidence is insufficient.

## 8. Practical Lab

All exercises in this section should be performed against a local application or another target you own or have explicit permission to test.

### Lab Environment

Use the following local target:

```text
http://127.0.0.1:8080
```

You will need:

- Dirsearch installed.
- A running local web application.
- A wordlist containing a few known and unknown paths.
- Permission to test the application.

### Exercise 1 — Identify a Generic Response

1. Start your local web application.
2. Request a path that you know does not exist.
3. Record its HTTP status and response body.
4. Request another random, non-existent path.
5. Compare both responses.

**Questions:**

- Do both paths return the same status?
- Are their response bodies similar?
- Could a status-code-only scanner misinterpret these responses?

### Exercise 2 — Compare Normal and Forced Calibration

Run a baseline scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Then run another scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auto-calibration
```

Compare the results.

**Questions:**

- Did the reported results change?
- Did the second scan behave differently?
- Does enabling forced calibration guarantee that every false positive will disappear?

Do not assume the results must differ. The outcome depends on the application's response behavior and the calibration samples.

### Exercise 3 — Validate a Suspicious Finding

Choose one result that you cannot confidently classify.

1. Request the path directly.
2. Request a random path that should not exist.
3. Compare the responses.
4. Record whether the result is confirmed, potential, likely false positive, or inconclusive.

**Objective:** Make a conclusion based on evidence rather than HTTP status alone.

## 9. Knowledge Check

### Questions

**1. What is wildcard response behavior?**

A. A server that blocks all HTTP requests.

B. A server that responds similarly to many different paths, including non-existent ones.

C. A server that only accepts POST requests.

D. A server that automatically redirects every request.

**2. What is a soft-404?**

A. A conventional HTTP 404 response.

B. A server-side timeout.

C. A missing-resource response that does not necessarily use HTTP 404.

D. A successful file download.

**3. Why can HTTP 200 produce false positives?**

A. HTTP 200 always means the server is misconfigured.

B. A generic fallback page can return HTTP 200 for non-existent paths.

C. HTTP 200 responses cannot contain HTML.

D. HTTP 200 disables redirects.

**4. What does `--auto-calibration` do?**

A. Disables all response filtering.

B. Forces additional calibration samples from the beginning.

C. Changes the HTTP method to POST.

D. Automatically increases the wordlist size.

**5. Should `--auto-calibration` be enabled for every scan?**

A. Yes, it is mandatory.

B. No, Dirsearch already performs automatic calibration; the option is useful when additional calibration is needed for noisy targets.

C. No, it disables wildcard detection.

D. Yes, it guarantees accurate results.

### Answer Key

1. **B** — Wildcard behavior can produce similar responses for different paths.
2. **C** — A soft-404 indicates a missing resource without necessarily returning HTTP 404.
3. **B** — Generic fallback routes can return HTTP 200 for unknown paths.
4. **B** — The option forces extra calibration samples from the beginning.
5. **B** — Normal automatic calibration is already available.

## 10. Key Takeaways

- A successful HTTP response does not prove that a resource exists.
- Wildcard behavior can make many unrelated paths appear valid.
- A soft-404 communicates a missing resource without necessarily using HTTP 404.
- Status-code-only analysis is insufficient for reliable discovery.
- Dirsearch performs automatic wildcard and soft-404 calibration.
- `--auto-calibration` forces additional calibration samples from the beginning.
- Suspicious findings should be validated against the target's actual response behavior.

## 11. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>