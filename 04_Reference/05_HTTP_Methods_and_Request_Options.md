# HTTP Methods and Request Options

## 1. Overview

HTTP request configuration determines how Dirsearch communicates with a target web application.

By default, Dirsearch uses the `GET` method to request candidate paths. However, some applications behave differently depending on the HTTP method, request headers, cookies, and body content.

Dirsearch provides options for configuring:

- HTTP methods.
- Request body data.
- Request body files.
- Custom HTTP headers.
- Header files.
- Redirect handling.
- Request-specific behavior.

This reference explains these options and their practical usage.

## 2. HTTP Method Selection

### Option

| Option | Description |
|---|---|
| `-m` | Specify the HTTP method |
| `--http-method` | Long form of the HTTP method option |

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m METHOD
```

### Default Method

The default HTTP method is:

```http
GET
```

Example:

```bash
python3 dirsearch.py -u https://example.com
```

### Specify a Method

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m HEAD
```

### Common HTTP Methods

| Method | Purpose |
|---|---|
| `GET` | Retrieve a resource |
| `HEAD` | Retrieve response headers without the response body |
| `POST` | Submit data to a resource |
| `PUT` | Create or replace a resource |
| `PATCH` | Partially modify a resource |
| `DELETE` | Request resource deletion |
| `OPTIONS` | Discover communication options supported by a resource |

The HTTP methods above describe standard HTTP semantics. Their actual behavior depends on the target application.

### GET Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m GET
```

### HEAD Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m HEAD
```

`HEAD` can be useful when response bodies are large and only response metadata is needed. However, some applications handle `HEAD` differently from `GET`.

### POST Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST
```

### Important Notes

- The default method is `GET`.
- Use `-m` or `--http-method` to select another method.
- A method being supported by HTTP does not mean the application implements it.
- Methods that modify server-side resources should only be tested in explicitly authorized environments.
- A `HEAD` response is not always equivalent to a `GET` response.

## 3. Request Body Data

Dirsearch supports sending request body data with the `-d` or `--data` option.

### Option

| Option | Description |
|---|---|
| `-d` | Specify HTTP request body data |
| `--data` | Long form |

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d "key=value"
```

### Example: Form Data

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d "username=admin&active=true"
```

### Example: JSON Data

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d '{"username":"admin","active":true}' \
  -H "Content-Type: application/json"
```

### Important Notes

- `-d` supplies the request body.
- Select an appropriate HTTP method for the target endpoint.
- The `Content-Type` header should describe the body format when required.
- Dirsearch does not automatically determine the intended application-level meaning of the supplied data.

## 4. Request Body from a File

For longer or multiline request bodies, use `--data-file`.

### Option

```text
--data-file PATH
```

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt
```

### Example File

`body.txt`:

```text
username=admin
active=true
```

The file is sent as saved.

Dirsearch does not require a special conversion option for:

- ASCII files.
- UTF-8 files.
- Windows-encoded files.
- CRLF line endings.
- LF line endings.
- Mixed line endings.
- A final newline.

If the server requires an explicit character set, declare it in the content type.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt \
  -H "Content-Type: application/x-www-form-urlencoded; charset=windows-1252"
```

### Data File vs. Raw Request File

These options have different purposes.

| Option | Input |
|---|---|
| `--data-file` | Request body only |
| `--raw` | Complete HTTP request |

Example body file:

```text
username=admin&active=true
```

Example raw request file:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&active=true
```

Do not use `--data-file` when the file contains a complete HTTP request.

## 5. Custom HTTP Headers

Custom headers allow additional information to be included in requests.

### Option

| Option | Description |
|---|---|
| `-H` | Add a custom HTTP header |
| `--header` | Long form |

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Header-Name: Header-Value"
```

### Example: Accept Header

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json"
```

### Example: Referer Header

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Referer: https://example.com/"
```

### Example: Content-Type Header

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d '{"status":"active"}' \
  -H "Content-Type: application/json"
```

### Multiple Headers

The `-H` option can be repeated.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Referer: https://example.com/"
```

### Common HTTP Headers

| Header | Purpose |
|---|---|
| `Accept` | Indicates acceptable response media types |
| `Content-Type` | Describes the request body format |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends cookies |
| `Referer` | Identifies the referring URL |
| `Origin` | Identifies the request origin |
| `X-Requested-With` | Commonly identifies AJAX-style requests |
| `User-Agent` | Identifies the client software |

Header behavior depends on the server and application.

## 6. Headers from a File

For larger header configurations, use `--headers-file`.

### Option

```text
--headers-file PATH
```

### Example File

`headers.txt`:

```http
Accept: application/json
X-Requested-With: XMLHttpRequest
Referer: https://example.com/
Cache-Control: no-cache
```

### Execution

```bash
python3 dirsearch.py \
  -u https://example.com \
  --headers-file headers.txt
```

### When to Use

Use a header file when:

- Multiple headers are required.
- The same configuration is reused across scans.
- Headers need to be maintained separately from the command.
- The command line would otherwise become difficult to read.

## 7. Redirect Handling

HTTP redirects occur when a server responds with a redirect status and provides a destination through the `Location` header.

### Option

| Option | Description |
|---|---|
| `-F` | Follow HTTP redirects |
| `--follow-redirects` | Long form |

### Default Behavior

Redirect following is disabled by default.

### Enable Redirect Following

```bash
python3 dirsearch.py \
  -u https://example.com \
  -F
```

### Example Redirect Flow

```text
Request:
GET /admin

Response:
HTTP/1.1 301 Moved Permanently
Location: /dashboard

Follow-up:
GET /dashboard
```

When redirect following is enabled, Dirsearch follows supported redirect responses.

### Important Notes

- Redirect following can affect the final response observed by the scanner.
- The redirect destination may be on another host.
- Redirect behavior can influence filtering and result interpretation.
- Review redirect destinations when testing systems with authentication or sensitive data.

## 8. Combining Request Options

Request options can be combined in one command.

### Example: POST with JSON

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d '{"action":"search"}' \
  -H "Content-Type: application/json" \
  -H "Accept: application/json"
```

### Example: POST with Body File

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt \
  --headers-file headers.txt
```

### Example: Custom Headers and Redirects

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -F
```

## 9. Request Option Comparison

| Requirement | Option |
|---|---|
| Select HTTP method | `-m`, `--http-method` |
| Supply short request body | `-d`, `--data` |
| Load request body from a file | `--data-file` |
| Add one or more headers | `-H`, `--header` |
| Load headers from a file | `--headers-file` |
| Follow redirects | `-F`, `--follow-redirects` |
| Load a complete HTTP request | `--raw` |

## 10. Common Mistakes

### Mistake 1: Using POST Without a Body When One Is Required

Some endpoints expect request data.

**Correction:** Supply the appropriate body using `-d` or `--data-file`.

### Mistake 2: Incorrect Content-Type

A JSON body sent with an incompatible content type may not be processed as expected.

**Correction:**

```bash
-H "Content-Type: application/json"
```

### Mistake 3: Confusing Body Files and Raw Requests

`--data-file` accepts body content only.

**Correction:** Use `--raw` for a complete HTTP request.

### Mistake 4: Assuming Redirects Are Followed Automatically

Redirect following is disabled by default.

**Correction:** Add `-F` when following redirects is required.

### Mistake 5: Supplying Invalid Header Syntax

Incorrect:

```bash
-H "Accept application/json"
```

Correct:

```bash
-H "Accept: application/json"
```

### Mistake 6: Using Unsafe Request Methods

Methods such as `PUT` and `DELETE` may modify application resources.

**Correction:** Use non-destructive testing methods unless the test environment explicitly authorizes state-changing operations.

## 11. Quick Reference

```bash
# Default GET
python3 dirsearch.py -u https://example.com

# Explicit GET
python3 dirsearch.py -u https://example.com -m GET

# HEAD
python3 dirsearch.py -u https://example.com -m HEAD

# POST with body
python3 dirsearch.py -u https://example.com -m POST -d "key=value"

# POST with JSON
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d '{"key":"value"}' \
  -H "Content-Type: application/json"

# POST with body file
python3 dirsearch.py -u https://example.com -m POST --data-file body.txt

# Custom header
python3 dirsearch.py -u https://example.com -H "Accept: application/json"

# Multiple headers
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest"

# Headers from file
python3 dirsearch.py -u https://example.com --headers-file headers.txt

# Follow redirects
python3 dirsearch.py -u https://example.com -F

# Raw HTTP request
python3 dirsearch.py --raw request.txt --scheme https
```

## 12. Important Notes

- The default HTTP method is `GET`.
- Request bodies can be supplied directly or loaded from a file.
- Header options can be repeated.
- Header files make complex request configurations easier to maintain.
- `--data-file` and `--raw` serve different purposes.
- Redirect following is optional.
- Request behavior can differ between web applications.
- Always verify the effects of request methods before testing production systems.

## 13. Official References

- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Configuration Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>