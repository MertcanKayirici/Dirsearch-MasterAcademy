# Lab 11 — HTTP Method Selection

## 1. Lab Overview

In this lab, you will learn how HTTP methods affect web requests during content discovery with Dirsearch.

An HTTP method indicates the action a client wants to perform on a resource.

Dirsearch uses `GET` by default, but you can select another method with the `-m` or `--http-method` option.

You will practice:

- Understanding common HTTP methods.
- Identifying the default Dirsearch request method.
- Selecting an HTTP method with `-m`.
- Comparing `GET`, `HEAD`, and `POST` requests.
- Sending request data with `-d`.
- Understanding how server behavior changes between methods.
- Inspecting HTTP responses.

**Difficulty:** Intermediate

**Estimated Time:** 30–40 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 05 — Basic Wordlist Usage

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what an HTTP method is.
2. Identify the default HTTP method used by Dirsearch.
3. Change the request method using `-m`.
4. Explain the difference between `GET`, `HEAD`, and `POST`.
5. Send a request body using `-d`.
6. Compare responses from different HTTP methods.
7. Recognize why method selection matters during content discovery.

---

## 3. What Is an HTTP Method?

HTTP methods describe the intended action of a request.

When a client communicates with a web server, it sends an HTTP request containing information such as:

- Request method
- Request path
- HTTP version
- Headers
- Optional request body

For example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

This request asks the server to retrieve the resource at `/admin`.

### 3.1 Common HTTP Methods

| Method | General Purpose |
|---|---|
| `GET` | Retrieve a resource |
| `POST` | Submit data or request processing |
| `HEAD` | Retrieve response headers without a response body |
| `PUT` | Create or replace a resource |
| `PATCH` | Partially modify a resource |
| `DELETE` | Request deletion of a resource |
| `OPTIONS` | Request communication options supported by a resource |

These methods have different semantics.

A server may support some methods and reject others.

**Important:** A method being technically valid does not mean an application allows it for a particular endpoint.

---

## 4. Understand the Default Dirsearch Method

Dirsearch uses:

```text
GET
```

as its default HTTP method.

You can run a basic scan without specifying a method:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/
```

In this case, Dirsearch sends requests using `GET`.

For ordinary web content discovery, `GET` is generally the most relevant starting point because it requests resources.

### 4.1 Verify the Available Option

Display the command-line help:

```bash
python3 dirsearch.py -hh
```

Find the HTTP method option:

```text
-m METHOD, --http-method=METHOD
```

The option allows you to specify the method used for requests.

---

## 5. Select an HTTP Method with `-m`

Dirsearch provides:

```text
-m
```

The long form is:

```text
--http-method
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -m METHOD
```

### Example: Explicit GET

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m GET
```

This explicitly selects the default method.

### Example: HEAD

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m HEAD
```

This sends requests using the `HEAD` method.

### Example: POST

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST
```

This sends requests using `POST`.

The server's response depends on the endpoint and its HTTP method handling.

---

## 6. Compare GET and HEAD

`GET` and `HEAD` are closely related, but they are not identical.

### 6.1 GET Request

A `GET` request asks the server to return a resource.

Example:

```http
GET /about.html HTTP/1.1
Host: 127.0.0.1:8000
```

A successful response may look like:

```http
HTTP/1.0 200 OK
Content-type: text/html
Content-Length: 120
```

The server normally includes the resource body.

### 6.2 HEAD Request

A `HEAD` request asks for response headers without the response body.

Example:

```http
HEAD /about.html HTTP/1.1
Host: 127.0.0.1:8000
```

A successful response may look like:

```http
HTTP/1.0 200 OK
Content-type: text/html
Content-Length: 120
```

The response does not include the HTML body.

### 6.3 Comparison

| Characteristic | GET | HEAD |
|---|---|---|
| Requests a resource | Yes | Yes |
| Returns response headers | Yes | Yes |
| Returns response body | Normally yes | No |
| Commonly used for content retrieval | Yes | Less commonly |
| Useful for comparing endpoint behavior | Yes | Yes |

A `HEAD` request can be useful when you want to inspect response metadata without receiving the response body.

However, some applications handle `HEAD` differently or do not support it correctly.

---

## 7. Compare Methods Against the Local Training Server

Start the local HTTP server:

```bash
cd ~/dirsearch-labs/lab-webroot
python3 -m http.server 8000 --bind 127.0.0.1
```

Open another terminal.

Navigate to your Dirsearch repository:

```bash
cd ~/dirsearch
```

Use the same wordlist for each test.

### 7.1 GET Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/general.txt \
  -m GET
```

Record the discovered paths and status codes.

### 7.2 HEAD Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/general.txt \
  -m HEAD
```

Compare the results with the `GET` scan.

### 7.3 Analyze the Difference

Consider:

- Did both scans discover the same paths?
- Were the status codes identical?
- Did the server handle `HEAD` requests?
- Were there differences in response sizes?
- Did any endpoint behave differently?

The Python development server supports both methods, but other applications may behave differently.

**Key Principle:** A path discovered with `GET` may not produce the same response when requested with `HEAD`, `POST`, or another method.

---

## 8. Understand POST Requests

`POST` is commonly used to submit data to a server.

For example, an application might accept a form submission containing:

```text
username=test&active=true
```

A request could look like:

```http
POST /submit HTTP/1.1
Host: example.local
Content-Type: application/x-www-form-urlencoded

username=test&active=true
```

Unlike a basic `GET` request, a `POST` request can include a request body.

Dirsearch supports selecting `POST` and providing request data.

### 8.1 Select POST

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST
```

This selects the `POST` method but does not provide a request body.

### 8.2 Provide Request Data with `-d`

Dirsearch provides:

```text
-d
```

The long form is:

```text
--data
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m POST \
  -d "username=test&active=true"
```

The supplied data is sent as the request body.

### Important

The local Python HTTP server is not a form-processing application.

It does not provide a realistic endpoint for testing application-specific POST behavior.

The example above demonstrates Dirsearch request configuration, not a successful form submission.

---

## 9. Prepare a Local POST Training Endpoint

To understand how POST requests behave, you can create a small local HTTP server that accepts a specific request body.

Create a file:

```bash
cat > ~/dirsearch-labs/post-server.py <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"GET health endpoint")
        else:
            self.send_response(404)
            self.end_headers()

    def do_POST(self):
        if self.path == "/submit":
            length = int(self.headers.get("Content-Length", 0))
            body = self.rfile.read(length)

            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"POST received: " + body)
        else:
            self.send_response(404)
            self.end_headers()

    def do_HEAD(self):
        if self.path == "/health":
            self.send_response(200)
            self.end_headers()
        else:
            self.send_response(404)
            self.end_headers()

server = HTTPServer(("127.0.0.1", 8001), Handler)

print("Training server running at http://127.0.0.1:8001")

server.serve_forever()
PY
```

Start the server:

```bash
python3 ~/dirsearch-labs/post-server.py
```

The training server exposes:

| Path | Method | Expected Behavior |
|---|---|---|
| `/health` | GET | Returns 200 |
| `/health` | HEAD | Returns 200 without a response body |
| `/submit` | POST | Returns 200 and echoes the submitted body |
| Other paths | Any implemented method | Returns 404, except where the base handler responds differently |

The endpoint is intentionally simple and exists only for local training.

---

## 10. Run Dirsearch Against the POST Training Endpoint

Create a small wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/method-test.txt <<'EOF'
health
submit
missing
EOF
```

### 10.1 Test with GET

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8001/ \
  -w ~/dirsearch-labs/wordlists/method-test.txt \
  -m GET
```

Expected observation:

- `/health` should return 200.
- `/submit` should not be treated as a successful GET endpoint by this training server.
- `/missing` should return 404.

### 10.2 Test with HEAD

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8001/ \
  -w ~/dirsearch-labs/wordlists/method-test.txt \
  -m HEAD
```

Expected observation:

- `/health` should return 200.
- The response body is not returned for HEAD.
- Other paths should not be discovered as successful resources.

### 10.3 Test with POST

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8001/ \
  -w ~/dirsearch-labs/wordlists/method-test.txt \
  -m POST \
  -d "username=test"
```

Expected observation:

- `/submit` should return 200.
- The server receives the supplied request body.
- Other paths return unsuccessful responses.

**Note:** The exact displayed output depends on Dirsearch's response filtering and the local server's response handling.

---

## 11. Understand Method Selection During Assessments

Choosing an HTTP method should be based on the application's behavior and the assessment objective.

Consider these examples:

| Assessment Objective | Possible Method |
|---|---|
| Discover ordinary web pages | GET |
| Inspect response headers | HEAD |
| Test a known endpoint that accepts submitted data | POST |
| Identify supported methods on a resource | OPTIONS |
| Test an explicitly authorized resource-management endpoint | PUT or DELETE |

For ordinary content discovery, start with `GET`.

Use other methods when there is a specific reason to test them.

### Important Security Consideration

Methods such as `POST`, `PUT`, `PATCH`, and `DELETE` can trigger application behavior.

Depending on the endpoint, they may:

- Create records.
- Modify existing data.
- Submit forms.
- Delete resources.
- Trigger application workflows.

Never test potentially state-changing methods against systems unless the action is explicitly authorized and the test data and consequences are understood.

---

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Assuming GET is the only useful method | Applications may expose different behavior for other methods |
| Assuming HEAD always behaves like GET | Server implementations may handle HEAD differently |
| Using POST without understanding the endpoint | The server may require a specific body or content type |
| Forgetting `-m` | Dirsearch uses GET by default |
| Confusing `-d` with a wordlist | `-d` supplies request data, not candidate paths |
| Expecting Python's static server to process forms | It is not a full application backend |
| Using state-changing methods without authorization | Requests may modify or delete application data |
| Treating a status code as complete proof | Response behavior and application context also matter |

---

## 13. Practical Tasks

### Task 1 — Identify HTTP Methods

- [ ] Explain what GET does.
- [ ] Explain what HEAD does.
- [ ] Explain what POST does.
- [ ] Identify the default Dirsearch method.
- [ ] Find the `--http-method` option in the help output.

### Task 2 — Compare GET and HEAD

- [ ] Run a GET scan against the local training server.
- [ ] Run a HEAD scan against the same target.
- [ ] Record discovered paths.
- [ ] Compare status codes and response sizes.
- [ ] Explain any differences.

### Task 3 — Test POST

- [ ] Create `post-server.py`.
- [ ] Start the local server on port 8001.
- [ ] Create `method-test.txt`.
- [ ] Run a POST scan.
- [ ] Include a request body using `-d`.
- [ ] Record the response for `/submit`.

### Task 4 — Analyze Method Behavior

Create a comparison table:

| Path | GET | HEAD | POST |
|---|---|---|---|
| `/health` | | | |
| `/submit` | | | |
| `/missing` | | | |

Fill in the results based on your scans.

### Task 5 — Assessment Planning

For each scenario, select a suitable HTTP method and explain your choice:

1. Discover publicly accessible HTML pages.
2. Inspect response headers without retrieving the body.
3. Submit test data to a known local form endpoint.
4. Test whether a resource supports additional HTTP methods.

---

## 14. Knowledge Check

1. What is an HTTP method?
2. Which HTTP method does Dirsearch use by default?
3. Which option selects a different HTTP method?
4. What is the long form of `-m`?
5. What is the primary difference between GET and HEAD?
6. Can a POST request include a body?
7. Which Dirsearch option supplies request data?
8. Why might two methods return different status codes for the same path?
9. Why should you be careful when testing PUT and DELETE?
10. Does a successful GET request guarantee that POST will also succeed?
11. Why is a local POST training endpoint useful?
12. Which method would you normally start with for content discovery?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand common HTTP methods.
- You know that GET is Dirsearch's default method.
- You have selected methods using `-m`.
- You have compared GET and HEAD responses.
- You have sent POST request data using `-d`.
- You have tested the local POST training endpoint.
- You can explain why method selection affects discovery results.
- You understand the risks of testing state-changing methods.

**Expected Result:** You can select HTTP methods in Dirsearch, provide request data when appropriate, and interpret differences in server responses.

---

## 16. Next Lab

**Lab 12 — Custom Headers**

In the next lab, you will learn how to customize HTTP request headers.

You will explore:

- The `-H` option.
- The `--headers-file` option.
- Custom User-Agent values.
- Referer headers.
- Content-Type headers.
- How headers affect server responses.

---

## 17. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>