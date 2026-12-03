# Lab 15 — Raw Request File

## 1. Lab Overview

In this lab, you will learn how to provide Dirsearch with a complete HTTP request stored in a file.

Web applications sometimes require specific request structures, including custom methods, headers, cookies, and request bodies.

Instead of configuring every request component separately through command-line options, Dirsearch supports loading a raw HTTP request from a file.

You will practice:

- Understanding raw HTTP request structure.
- Creating a raw request file.
- Using the `--raw` option.
- Configuring request lines and headers.
- Working with request bodies.
- Understanding the difference between `--raw` and `--data-file`.
- Reproducing requests from a local training application.
- Troubleshooting malformed request files.

**Difficulty:** Intermediate

**Estimated Time:** 35–50 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 11 — HTTP Method Selection
- Lab 12 — Custom Headers
- Lab 13 — Cookie-Based Authentication
- Lab 14 — Authenticated Scan with Test Account

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain the structure of a raw HTTP request.
2. Identify the request line, headers, and body.
3. Create a raw HTTP request file.
4. Load a request using `--raw`.
5. Understand how the request file influences Dirsearch requests.
6. Distinguish between `--raw` and `--data-file`.
7. Reproduce a local application request.
8. Identify common raw request formatting errors.

---

## 3. Understanding Raw HTTP Requests

An HTTP request contains several components.

A simplified request looks like this:

```http
POST /login/ HTTP/1.1
Host: 127.0.0.1:8004
Content-Type: application/x-www-form-urlencoded
Content-Length: 33
Cookie: session_id=training123

username=student&password=example
```

Let's examine its structure.

### 3.1 Request Line

```http
POST /login/ HTTP/1.1
```

The request line contains:

| Component | Description |
|---|---|
| `POST` | HTTP method |
| `/login/` | Request path |
| `HTTP/1.1` | HTTP protocol version |

### 3.2 Request Headers

```http
Host: 127.0.0.1:8004
Content-Type: application/x-www-form-urlencoded
Content-Length: 33
Cookie: session_id=training123
```

Headers provide additional information about the request.

Examples include:

- `Host`
- `Content-Type`
- `Content-Length`
- `Cookie`
- `Authorization`
- `User-Agent`
- `Accept`

### 3.3 Request Body

The body contains the data submitted to the application.

Example:

```text
username=student&password=example
```

A request body is commonly used with methods such as POST and PUT.

### 3.4 Header and Body Separator

An empty line separates the request headers from the body.

This is important when creating a raw request file.

```http
POST /login/ HTTP/1.1
Host: 127.0.0.1:8004
Content-Type: application/x-www-form-urlencoded

username=student&password=example
```

Without the empty line, the request structure may not be interpreted correctly.

---

## 4. Understanding Dirsearch's `--raw` Option

Dirsearch provides:

```text
--raw
```

This option loads a complete raw HTTP request from a file.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  --raw REQUEST_FILE
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8004/ \
  --raw ~/dirsearch-labs/request.txt
```

The request file provides the request structure used by Dirsearch.

### Important

A raw request file is not simply a list of headers or request body parameters.

It represents a complete HTTP request, including its request line and headers, with an optional body.

---

## 5. Prepare a Local Request Testing Server

For this lab, create a small Python server that accepts requests and displays their contents.

The server will help you observe how Dirsearch sends requests when a raw request file is used.

### 5.1 Create the Server

Create:

```text
~/dirsearch-labs/raw_request_server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class RawRequestHandler(BaseHTTPRequestHandler):

    def handle_request(self):

        content_length = int(
            self.headers.get("Content-Length", 0)
        )

        body = self.rfile.read(content_length)

        print("\n--- Incoming Request ---")
        print("Method:", self.command)
        print("Path:", self.path)

        print("\nHeaders:")
        for name, value in self.headers.items():
            print(f"{name}: {value}")

        print("\nBody:")
        print(body.decode("utf-8", errors="replace"))

        if self.path == "/request-check/":
            self.send_response(200)
            message = b"Raw request received"
        else:
            self.send_response(404)
            message = b"Not Found"

        self.send_header(
            "Content-Type",
            "text/plain; charset=utf-8"
        )

        self.send_header(
            "Content-Length",
            str(len(message))
        )

        self.end_headers()
        self.wfile.write(message)

    def do_GET(self):
        self.handle_request()

    def do_POST(self):
        self.handle_request()

    def do_PUT(self):
        self.handle_request()

    def do_HEAD(self):

        if self.path == "/request-check/":
            self.send_response(200)
        else:
            self.send_response(404)

        self.end_headers()

    def log_message(self, format, *args):
        return


server = HTTPServer(
    ("127.0.0.1", 8005),
    RawRequestHandler
)

print("Raw Request Training Server")
print("URL: http://127.0.0.1:8005")

server.serve_forever()
```

### 5.2 Start the Server

```bash
python3 ~/dirsearch-labs/raw_request_server.py
```

Expected startup message:

```text
Raw Request Training Server
URL: http://127.0.0.1:8005
```

Keep the terminal open.

---

## 6. Create a Raw HTTP Request File

Create:

```text
~/dirsearch-labs/request.txt
```

Add the following request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8005
User-Agent: DirsearchRawLab
Accept: text/plain
X-Training-Request: RawRequestTest

```

Make sure there is an empty line after the final header.

This request contains:

- A GET request line.
- A Host header.
- A custom User-Agent.
- An Accept header.
- A custom training header.

### 6.1 Inspect the File

```bash
cat ~/dirsearch-labs/request.txt
```

Review the request structure.

Identify:

1. The HTTP method.
2. The request path.
3. The Host header.
4. The User-Agent.
5. The custom header.

---

## 7. Run Dirsearch with `--raw`

Navigate to the Dirsearch repository:

```bash
cd ~/dirsearch
```

Create a small wordlist:

```bash
cat > ~/dirsearch-labs/raw-wordlist.txt <<'EOF'
request-check/
admin/
dashboard/
EOF
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8005/ \
  -w ~/dirsearch-labs/raw-wordlist.txt \
  --raw ~/dirsearch-labs/request.txt
```

Dirsearch will use the raw request configuration while performing content discovery.

Inspect the server terminal.

Look for:

```text
User-Agent: DirsearchRawLab
Accept: text/plain
X-Training-Request: RawRequestTest
```

The exact request output may contain additional headers generated by the HTTP client.

### Important

The request path in the raw request file acts as the request template. Dirsearch uses the target and discovered candidate paths during its scanning workflow.

Do not assume that the request file is simply sent once unchanged for every candidate. The request structure is used as part of the scanning process.

---

## 8. Use a Raw POST Request

Raw request files can also contain request bodies.

For this exercise, create a POST request template.

Create:

```text
~/dirsearch-labs/post-request.txt
```

Add:

```http
POST / HTTP/1.1
Host: 127.0.0.1:8005
User-Agent: DirsearchRawLab
Content-Type: application/x-www-form-urlencoded
X-Training-Request: RawPOSTTest

username=student&action=check
```

The empty line separates the headers from the body.

### 8.1 Run the POST Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8005/ \
  -w ~/dirsearch-labs/raw-wordlist.txt \
  --raw ~/dirsearch-labs/post-request.txt
```

Inspect the server terminal.

You should be able to identify:

- The HTTP method.
- The request headers.
- The request body.
- The requested candidate path.

### Important

The body is part of the raw request template.

For a body-only configuration, use `--data` or `--data-file` instead of loading a complete raw request.

---

## 9. Understand `--raw` vs `--data-file`

These options serve different purposes.

| Feature | `--raw` | `--data-file` |
|---|---|---|
| Loads a complete HTTP request | Yes | No |
| Defines request line | Yes | No |
| Provides request headers | Yes | No |
| Provides request body | Can | Yes |
| Intended use | Reproduce a complete request structure | Load request body data |

### 9.1 Example with `--data-file`

Create a body file:

```text
~/dirsearch-labs/request-body.txt
```

Add:

```text
username=student&action=check
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8005/ \
  -w ~/dirsearch-labs/raw-wordlist.txt \
  -m POST \
  --data-file ~/dirsearch-labs/request-body.txt \
  -H "Content-Type: application/x-www-form-urlencoded"
```

This command configures:

- The HTTP method through `-m`.
- The request body through `--data-file`.
- The content type through `-H`.

It does not load a complete raw HTTP request.

### 9.2 When Should You Use Each Option?

Use `--raw` when:

- You need to reproduce a complete HTTP request.
- You have a captured request from an authorized test environment.
- You need to preserve a specific request structure.
- You need to configure the request line and headers together.

Use `--data-file` when:

- You only need to load a request body.
- You already configure the HTTP method separately.
- You want to keep body data in a separate file.

---

## 10. Common Raw Request Formatting Errors

Raw HTTP request files require careful formatting.

### 10.1 Missing Request Line

Incorrect:

```http
Host: 127.0.0.1:8005
User-Agent: DirsearchRawLab
```

Correct:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8005
User-Agent: DirsearchRawLab
```

### 10.2 Missing Header Separator

Incorrect:

```http
POST / HTTP/1.1
Host: 127.0.0.1:8005
Content-Type: application/x-www-form-urlencoded
username=student&action=check
```

Correct:

```http
POST / HTTP/1.1
Host: 127.0.0.1:8005
Content-Type: application/x-www-form-urlencoded

username=student&action=check
```

### 10.3 Incorrect Host

The Host header should correspond to the intended target host.

For this lab:

```http
Host: 127.0.0.1:8005
```

### 10.4 Incorrect Content Type

For form-encoded request bodies, use:

```http
Content-Type: application/x-www-form-urlencoded
```

For JSON request bodies, use:

```http
Content-Type: application/json
```

The content type should describe the actual body format.

### 10.5 Incorrect Content-Length

When a request body is included, its length must be consistent with the transmitted body.

If the raw request parser or HTTP client handles the body length automatically, avoid manually adding a stale `Content-Length` value.

Do not copy a Content-Length value from an unrelated request.

---

## 11. Windows PowerShell Notes

Create a raw request file:

```powershell
@"
GET / HTTP/1.1
Host: 127.0.0.1:8005
User-Agent: DirsearchRawLab
Accept: text/plain
X-Training-Request: RawRequestTest

"@ | Set-Content -Encoding ascii request.txt
```

Run Dirsearch:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8005/ `
  -w raw-wordlist.txt `
  --raw request.txt
```

For a POST request body file:

```powershell
"username=student&action=check" |
  Set-Content -Encoding ascii request-body.txt
```

Then:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8005/ `
  -w raw-wordlist.txt `
  -m POST `
  --data-file request-body.txt `
  -H "Content-Type: application/x-www-form-urlencoded"
```

---

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Missing the request line | A raw request needs a method, path, and HTTP version |
| Missing the blank separator | Headers and body must be separated |
| Using `--data-file` as a raw request | It loads only request body data |
| Incorrect Host header | The request may target an unintended host |
| Incorrect content type | The application may not parse the body correctly |
| Incorrect body formatting | The application may reject the submitted data |
| Using a nonexistent file | Dirsearch cannot load the request |
| Reusing stale Content-Length values | The declared body size may not match the actual body |
| Assuming the raw file is sent unchanged once per candidate | Dirsearch uses the request structure within its scanning workflow |

---

## 13. Practical Tasks

### Task 1 — Understand Raw HTTP Requests

- [ ] Identify the request line.
- [ ] Identify the HTTP method.
- [ ] Identify the request path.
- [ ] Identify three request headers.
- [ ] Explain the purpose of the empty line.

### Task 2 — Create a Raw GET Request

- [ ] Create `request.txt`.
- [ ] Add a GET request line.
- [ ] Add a Host header.
- [ ] Add a custom User-Agent.
- [ ] Add a custom training header.
- [ ] Inspect the file.

### Task 3 — Run a Raw Request Scan

- [ ] Start the local raw request server.
- [ ] Create `raw-wordlist.txt`.
- [ ] Run Dirsearch with `--raw`.
- [ ] Inspect the received request headers.
- [ ] Identify the candidate paths being tested.

### Task 4 — Create a Raw POST Request

- [ ] Create `post-request.txt`.
- [ ] Add a POST request line.
- [ ] Add a Content-Type header.
- [ ] Add a request body.
- [ ] Run the scan.
- [ ] Inspect the received body.

### Task 5 — Compare Request Options

- [ ] Create `request-body.txt`.
- [ ] Run a scan using `--data-file`.
- [ ] Compare it with the `--raw` workflow.
- [ ] Explain the difference between the two options.

### Task 6 — Troubleshooting

- [ ] Remove the blank separator from a test request file.
- [ ] Observe the resulting behavior.
- [ ] Restore the correct formatting.
- [ ] Explain why Content-Length must match the body when manually specified.

---

## 14. Knowledge Check

1. What is a raw HTTP request?
2. Which three components form a basic HTTP request?
3. What is the purpose of the request line?
4. Why is an empty line required between headers and the body?
5. Which Dirsearch option loads a complete raw request?
6. What is the difference between `--raw` and `--data-file`?
7. When would you use a raw POST request?
8. What does the Content-Type header describe?
9. Why can an incorrect Content-Length cause problems?
10. Why should captured raw requests be reviewed before reuse?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand raw HTTP request structure.
- You can create a raw request file.
- You can use Dirsearch's `--raw` option.
- You can configure request headers inside the file.
- You can create a raw POST request.
- You can inspect requests received by the local server.
- You understand the difference between `--raw` and `--data-file`.
- You can identify common formatting errors.

**Expected Result:** You can load and use raw HTTP request files with Dirsearch and understand when a complete request template is more appropriate than configuring individual request options.

---

## 16. Part 03 Completion

**Part 03 — HTTP and Authentication is complete.**

You have learned how to:

- Select HTTP methods.
- Configure custom request headers.
- Load headers from a file.
- Understand HTTP cookies.
- Perform cookie-based authentication.
- Use a dedicated test account.
- Compare authenticated and unauthenticated scans.
- Load complete HTTP requests using `--raw`.
- Distinguish between complete raw requests and request body files.

These skills allow you to configure Dirsearch requests according to the requirements of an authorized web application assessment.

---

## 17. Next Part

**Part 04 — Recursive Discovery and Filters**

In the next part, you will learn how to control scan depth, discover nested resources, and reduce irrelevant results.

Topics include:

- Recursive scanning.
- Recursion depth and status codes.
- Subdirectory scanning.
- HTTP status filtering.
- Response size and text filtering.
- Soft 404 and wildcard response handling.

**Next Lab:** Lab 16 — Recursive Scanning

---

## 18. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>