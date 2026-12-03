# Lab 12 — Custom Headers

## 1. Lab Overview

In this lab, you will learn how to add custom HTTP headers to Dirsearch requests.

HTTP headers provide additional information about a request. Web applications may use them to identify clients, determine accepted content types, validate requests, or manage application behavior.

Dirsearch allows you to specify custom headers directly through the command line or load them from a file.

You will practice:

- Understanding HTTP request headers.
- Adding custom headers with `-H`.
- Sending multiple headers in one scan.
- Loading headers from a file with `--headers-file`.
- Inspecting requests received by a local web server.
- Understanding how custom headers affect application responses.
- Recognizing common header configuration mistakes.

**Difficulty:** Beginner–Intermediate

**Estimated Time:** 30–45 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 11 — HTTP Method Selection
- Basic understanding of HTTP requests and responses

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain the purpose of HTTP request headers.
2. Add a custom header using `-H`.
3. Configure multiple custom headers.
4. Load headers from a text file.
5. Explain the difference between `-H` and `--headers-file`.
6. Identify headers received by a local application.
7. Troubleshoot incorrectly formatted headers.
8. Use custom headers in an authorized content discovery assessment.

---

## 3. Understanding HTTP Headers

HTTP headers are metadata fields exchanged between clients and servers.

A typical HTTP request may look like this:

```http
GET /admin/ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
Accept: text/html
X-Training-Client: DirsearchLab

```

In this example:

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host |
| `User-Agent` | Identifies the client software |
| `Accept` | Indicates acceptable response content types |
| `X-Training-Client` | Custom application-specific header |

Headers can influence how an application processes a request.

For example, a training application might check whether a particular custom header exists before returning a protected training page.

### 3.1 Common HTTP Request Headers

| Header | Description |
|---|---|
| `User-Agent` | Identifies the client |
| `Accept` | Specifies acceptable response media types |
| `Content-Type` | Describes the request body format |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends stored cookies to the server |
| `Referer` | Identifies the referring page |
| `Origin` | Indicates the origin of a request |
| `Accept-Language` | Specifies preferred response languages |

Not every application requires custom headers.

Use them when the target application's behavior or assessment requirements justify them.

---

## 4. Dirsearch Header Options

Dirsearch provides two main options for custom request headers.

| Option | Description |
|---|---|
| `-H` / `--header` | Adds a custom HTTP request header |
| `--headers-file` | Loads HTTP request headers from a file |

### Basic Syntax — Single Header

```bash
python3 dirsearch.py \
  -u TARGET \
  -H "Header-Name: Header-Value"
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Training-Client: DirsearchLab"
```

This adds the following header to requests:

```http
X-Training-Client: DirsearchLab
```

### Important

Header names and values must be separated by a colon.

Use quotation marks around the complete header argument, especially when the value contains spaces or special characters.

---

## 5. Prepare a Local Header Testing Server

For this lab, create a small Python HTTP server that displays the headers received from Dirsearch.

The server will also contain a training endpoint that responds differently depending on whether a custom header is present.

This makes it possible to observe the effect of custom headers without using an external target.

### 5.1 Create the Server

Create a file:

```text
~/dirsearch-labs/header_server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class HeaderTrainingHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        print("\n--- Incoming Request ---")
        print("Path:", self.path)

        print("\nReceived Headers:")
        for name, value in self.headers.items():
            print(f"{name}: {value}")

        if self.path == "/header-required/":
            training_header = self.headers.get(
                "X-Training-Client"
            )

            if training_header == "DirsearchLab":
                self.send_response(200)
                message = b"Custom header accepted"
            else:
                self.send_response(403)
                message = b"Required custom header missing"

        elif self.path == "/public/":
            self.send_response(200)
            message = b"Public training endpoint"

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

    def log_message(self, format, *args):
        return


server = HTTPServer(
    ("127.0.0.1", 8002),
    HeaderTrainingHandler
)

print("Header Training Server running at:")
print("http://127.0.0.1:8002")

server.serve_forever()
```

### 5.2 Start the Server

```bash
python3 ~/dirsearch-labs/header_server.py
```

Expected startup message:

```text
Header Training Server running at:
http://127.0.0.1:8002
```

Keep this terminal open.

### 5.3 Test the Server Without a Custom Header

Open another terminal:

```bash
curl -i http://127.0.0.1:8002/header-required/
```

Expected response:

```http
HTTP/1.0 403 Forbidden

Required custom header missing
```

The endpoint returns `403` because the required training header was not supplied.

### 5.4 Test the Server With a Custom Header

```bash
curl -i \
  -H "X-Training-Client: DirsearchLab" \
  http://127.0.0.1:8002/header-required/
```

Expected response:

```http
HTTP/1.0 200 OK

Custom header accepted
```

You have confirmed that the application checks the custom header.

---

## 6. Add a Custom Header with Dirsearch

Now use Dirsearch to send the same header.

Navigate to your Dirsearch directory:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8002/ \
  -w ~/dirsearch-labs/header-wordlist.txt \
  -H "X-Training-Client: DirsearchLab"
```

Before running the command, create the wordlist:

```bash
cat > ~/dirsearch-labs/header-wordlist.txt <<'EOF'
public/
header-required/
admin/
dashboard/
EOF
```

Dirsearch will add the custom header to its requests.

The local application will check the header when `/header-required/` is requested.

### Expected Behavior

| Candidate | Expected Server Response |
|---|---|
| `/public/` | 200 |
| `/header-required/` | 200 when the required header is present |
| `/admin/` | 404 |
| `/dashboard/` | 404 |

Dirsearch's displayed results depend on its active status and response filters.

Check the server terminal to confirm which headers arrived.

---

## 7. Send Multiple Custom Headers

You can provide multiple `-H` options in the same command.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8002/ \
  -w ~/dirsearch-labs/header-wordlist.txt \
  -H "X-Training-Client: DirsearchLab" \
  -H "Accept: text/plain" \
  -H "Accept-Language: en-US"
```

The requests will include the configured headers.

### 7.1 Verify the Headers

Look at the server terminal.

You should see entries similar to:

```text
X-Training-Client: DirsearchLab
Accept: text/plain
Accept-Language: en-US
```

The exact output may also include automatically generated headers, such as `Host` and `User-Agent`.

### Important

You do not need to manually specify every standard HTTP header.

Only add headers that are relevant to the target application's behavior or your assessment.

---

## 8. Load Headers from a File

When a scan requires several custom headers, writing every header directly in the command can become inconvenient.

Dirsearch supports:

```text
--headers-file
```

This option loads request headers from a file.

### 8.1 Create a Header File

Create:

```text
~/dirsearch-labs/custom-headers.txt
```

Add:

```http
X-Training-Client: DirsearchLab
Accept: text/plain
Accept-Language: en-US
```

Each header should be on its own line.

### 8.2 Run Dirsearch with the Header File

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8002/ \
  -w ~/dirsearch-labs/header-wordlist.txt \
  --headers-file ~/dirsearch-labs/custom-headers.txt
```

Dirsearch will load the headers from the specified file.

### 8.3 Verify the Result

Inspect the server terminal.

Confirm that the custom headers appear in the incoming requests.

Compare this result with the previous scan using repeated `-H` options.

---

## 9. Compare `-H` and `--headers-file`

Both options configure custom request headers, but they are useful in different situations.

| Feature | `-H` | `--headers-file` |
|---|---|---|
| Configuration | Command line | Text file |
| Single header | Yes | Yes |
| Multiple headers | Repeated option | Multiple lines |
| Reusability | Requires repeating command arguments | Reuse the same file |
| Best use | Short commands and quick tests | Larger or reusable configurations |

### Practical Recommendation

Use `-H` when:

- You need one or two custom headers.
- You are testing a header quickly.
- You want the configuration visible in the command.

Use `--headers-file` when:

- You need several custom headers.
- You reuse the same configuration.
- You want to separate request configuration from scan commands.

---

## 10. Understand Header Conflicts and Security

Custom headers can affect application behavior, but incorrect configuration may produce unexpected results.

### 10.1 Duplicate Headers

Avoid defining the same header multiple times unless the application explicitly requires it.

For example:

```bash
-H "Accept: application/json" \
-H "Accept: text/html"
```

The server or HTTP client may interpret repeated headers differently depending on the header and implementation.

Prefer a single clear value when possible.

### 10.2 Incorrect Header Formatting

Incorrect:

```text
X-Training-Client DirsearchLab
```

Correct:

```text
X-Training-Client: DirsearchLab
```

A colon separates the header name from its value.

### 10.3 Sensitive Header Values

Headers may contain sensitive information.

For example:

```http
Authorization: Bearer YOUR_TEST_TOKEN
Cookie: session=YOUR_TEST_SESSION
```

Do not:

- Commit real credentials to Git repositories.
- Share session tokens in screenshots.
- Store production credentials in training files.
- Include secrets in public logs or reports.

Use disposable training credentials and remove sensitive values after completing the exercise.

### 10.4 Header Values Do Not Automatically Grant Access

Adding a header does not guarantee that a protected endpoint becomes accessible.

The application must actually recognize and accept the supplied value.

A header such as:

```http
X-Training-Client: DirsearchLab
```

only works in this exercise because the local training server explicitly checks for it.

---

## 11. Windows PowerShell Notes

If you are using Windows PowerShell, create the header file with:

```powershell
@"
X-Training-Client: DirsearchLab
Accept: text/plain
Accept-Language: en-US
"@ | Set-Content -Encoding ascii custom-headers.txt
```

Run Dirsearch:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8002/ `
  -w header-wordlist.txt `
  --headers-file custom-headers.txt
```

You can also provide a header directly:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8002/ `
  -H "X-Training-Client: DirsearchLab"
```

PowerShell uses the backtick character for line continuation.

---

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting the colon | Header names and values require a colon separator |
| Using an incorrect header value | The application may reject the request |
| Forgetting quotation marks | Special characters or spaces may cause command parsing problems |
| Specifying a nonexistent header file | Dirsearch cannot load the requested file |
| Using incorrect file formatting | Header lines may not be interpreted as intended |
| Repeating conflicting headers | The application may process duplicate values unexpectedly |
| Assuming a header bypasses authentication | The server must explicitly recognize and accept the header |
| Exposing sensitive values | Tokens and cookies can grant access to accounts or sessions |
| Forgetting to inspect server output | You may not know which headers were actually received |

---

## 13. Practical Tasks

### Task 1 — Understand HTTP Headers

- [ ] Identify the purpose of `Host`.
- [ ] Explain what `User-Agent` does.
- [ ] Explain the difference between `Accept` and `Content-Type`.
- [ ] Identify an example of an application-specific header.

### Task 2 — Test a Custom Header with curl

- [ ] Start the local header training server.
- [ ] Request `/header-required/` without a custom header.
- [ ] Observe the response.
- [ ] Repeat the request with `X-Training-Client`.
- [ ] Compare the two responses.

### Task 3 — Use Dirsearch with `-H`

- [ ] Create `header-wordlist.txt`.
- [ ] Run Dirsearch without the custom header.
- [ ] Run Dirsearch with `-H`.
- [ ] Inspect the server terminal.
- [ ] Compare the requests and responses.

### Task 4 — Send Multiple Headers

- [ ] Add an `Accept` header.
- [ ] Add an `Accept-Language` header.
- [ ] Send all headers in one scan.
- [ ] Confirm that the server receives them.

### Task 5 — Use a Header File

- [ ] Create `custom-headers.txt`.
- [ ] Add at least three headers.
- [ ] Run Dirsearch with `--headers-file`.
- [ ] Verify the received headers.
- [ ] Compare file-based configuration with repeated `-H` options.

### Task 6 — Review Security Practices

- [ ] Identify which headers may contain sensitive information.
- [ ] Explain why real session tokens should not be committed to Git.
- [ ] Explain why custom headers do not automatically bypass authentication.

---

## 14. Knowledge Check

1. What is the purpose of an HTTP request header?
2. Which Dirsearch option adds a custom header directly?
3. Can you provide multiple `-H` options in one command?
4. What does `--headers-file` do?
5. How should headers be formatted inside a header file?
6. What is the difference between `Accept` and `Content-Type`?
7. Why might an application return `403` when a required header is missing?
8. Does adding an arbitrary custom header automatically bypass authentication?
9. Why should duplicate headers be avoided unless required?
10. Why should authorization tokens and session cookies be protected?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand the purpose of HTTP request headers.
- You can add a custom header with `-H`.
- You can send multiple headers in one scan.
- You can create and use a header file.
- You can use `--headers-file`.
- You have verified received headers using the local training server.
- You understand common header formatting mistakes.
- You understand the security implications of sensitive header values.

**Expected Result:** You can configure custom HTTP headers in Dirsearch and use them to reproduce the request requirements of an authorized web application assessment.

---

## 16. Next Lab

**Lab 13 — Cookie-Based Authentication**

In the next lab, you will explore how web applications use cookies to maintain user sessions.

You will learn how to:

- Understand HTTP cookies.
- Identify session cookies in HTTP responses.
- Send cookies with Dirsearch.
- Use the `--cookie` option.
- Test authenticated and unauthenticated requests in a local training environment.
- Handle session values safely.

---

## 17. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>