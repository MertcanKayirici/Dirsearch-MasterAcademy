# 16. Headers, Cookies, and User Agents

## Introduction

Every HTTP request contains information that helps a web server understand and process the request.

This information is transmitted through HTTP headers.

Headers can describe the client, specify the expected response format, provide authentication information, identify the referring page, and communicate application-specific data.

Cookies are also transmitted through HTTP requests, commonly to maintain application sessions and user preferences.

Another important request property is the User-Agent. It identifies the client software making the request.

During directory and file discovery, these request properties can influence how a web application responds.

For example, a server may return different responses depending on:

- The User-Agent value.
- The presence of authentication cookies.
- The requested content type.
- Custom application headers.
- The client's accepted response formats.

Dirsearch provides several options for controlling these request properties.

This lesson explores how headers, cookies, and User-Agent values work and how to configure them during authorized discovery.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain the role of HTTP request headers.
- Understand common HTTP headers.
- Add custom headers with `-H`.
- Load headers from a file.
- Configure cookies with `--cookie`.
- Understand the purpose of the User-Agent header.
- Set a custom User-Agent with `--user-agent`.
- Use `--random-agent`.
- Recognize how request properties affect server responses.
- Troubleshoot problems related to headers and cookies.
- Handle sensitive request information securely.

---

## 1. Understanding HTTP Headers

HTTP headers are metadata fields transmitted with HTTP requests and responses.

They provide additional information about the communication between a client and a server.

A basic HTTP request might look like this:

```http
GET /admin/ HTTP/1.1
Host: lab.example
User-Agent: ExampleBrowser/1.0
Accept: text/html
Connection: keep-alive
```

The request contains:

| Component | Purpose |
|---|---|
| `GET` | HTTP method |
| `/admin/` | Requested resource |
| `HTTP/1.1` | HTTP protocol version |
| `Host` | Target host |
| `User-Agent` | Client identification |
| `Accept` | Preferred response media types |
| `Connection` | Connection-related behavior |

Headers allow the client and server to exchange information beyond the requested URL.

### 1.1 Request Headers vs. Response Headers

HTTP headers can appear in both requests and responses.

**Request example:**

```http
GET /dashboard/ HTTP/1.1
Host: lab.example
Accept: application/json
Authorization: Bearer example_token
```

**Response example:**

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 128
Cache-Control: no-cache
```

The distinction is important:

| Header type | Direction | Example |
|---|---|---|
| Request header | Client → Server | `User-Agent` |
| Response header | Server → Client | `Content-Type` |
| Request header | Client → Server | `Authorization` |
| Response header | Server → Client | `Set-Cookie` |

Dirsearch can customize request headers and analyze responses returned by the server.

---

## 2. Common HTTP Request Headers

Understanding common headers helps when investigating how applications process requests.

### 2.1 Host

Identifies the target host.

```http
Host: lab.example
```

It is especially important when multiple websites share the same IP address.

### 2.2 User-Agent

Identifies the client software making the request.

```http
User-Agent: Mozilla/5.0
```

Applications may use this value to adapt responses or identify clients.

### 2.3 Accept

Specifies which response media types the client can process.

```http
Accept: text/html,application/json
```

Examples:

| Value | Meaning |
|---|---|
| `text/html` | HTML content |
| `application/json` | JSON content |
| `application/xml` | XML content |
| `*/*` | Any media type |

### 2.4 Accept-Language

Indicates preferred languages for the response.

```http
Accept-Language: en-US,en;q=0.9
```

A multilingual application may return different content depending on this header.

### 2.5 Accept-Encoding

Indicates which content encodings the client supports.

```http
Accept-Encoding: gzip, deflate
```

The server may compress the response using a supported encoding.

### 2.6 Referer

Indicates the page from which a request originated.

```http
Referer: https://lab.example/login
```

Some applications use this information for navigation, analytics, or application-specific validation.

The Referer header is not a reliable security boundary by itself.

### 2.7 Authorization

Carries authentication credentials.

```http
Authorization: Bearer example_token
```

Other authentication schemes may use different Authorization header formats.

### 2.8 Content-Type

Describes the media type of the request body.

```http
Content-Type: application/json
```

This is particularly relevant when sending POST requests containing JSON or form data.

### 2.9 Cookie

Contains cookies previously issued by the server.

```http
Cookie: session_id=abc123
```

Cookies are frequently used to maintain authenticated sessions.

### 2.10 Header Reference Table

| Header | Main purpose |
|---|---|
| `Host` | Identifies the target host |
| `User-Agent` | Identifies the client |
| `Accept` | Specifies acceptable response types |
| `Accept-Language` | Specifies preferred languages |
| `Accept-Encoding` | Specifies supported content encodings |
| `Referer` | Indicates the referring page |
| `Authorization` | Carries authentication information |
| `Content-Type` | Describes the request body format |
| `Cookie` | Sends stored cookies |

---

## 3. Adding Custom Headers with Dirsearch

Dirsearch provides `-H` or `--header` to add custom HTTP request headers.

### 3.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Header-Name: Header-Value"
```

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Accept: application/json"
```

This adds an Accept header to the requests.

### 3.2 Multiple Headers

Dirsearch supports multiple header arguments.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Accept: application/json" \
  -H "Accept-Language: en-US" \
  -H "X-Custom-Header: training"
```

This is useful when an application expects multiple request headers.

### 3.3 Custom API Headers

Some APIs require application-specific headers.

For example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "X-API-Key: example_api_key" \
  -H "Accept: application/json"
```

The application may use the API key to identify or authorize the client.

A custom header is not automatically an authentication mechanism. Its meaning depends on the server-side implementation.

### 3.4 Authorization Header

You can also provide an Authorization header manually:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Authorization: Bearer example_token"
```

For supported authentication schemes, Dirsearch also provides dedicated authentication options.

Use the appropriate method for the target application's authentication requirements.

---

## 4. Loading Headers from a File

When several headers are required, placing them in a separate file can make commands easier to manage.

Dirsearch supports `--headers-file`.

### 4.1 Create a Header File

Create a file named:

```text
headers.txt
```

Example contents:

```text
Accept: application/json
Accept-Language: en-US
X-Custom-Header: training
```

### 4.2 Use the File

Run:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --headers-file headers.txt
```

Dirsearch loads the HTTP request headers from the specified file.

### 4.3 When Is a Header File Useful?

Header files are useful when:

- Multiple custom headers are required.
- The same request configuration is reused.
- Commands would otherwise become difficult to read.
- A test environment requires consistent request metadata.

### 4.4 Header File vs. Individual Header Arguments

| Method | Option | Best use |
|---|---|---|
| Individual header | `-H` | A small number of custom headers |
| Header file | `--headers-file` | Multiple reusable headers |

Keep sensitive credentials out of files that may be committed to public repositories.

---

## 5. Understanding Cookies

Cookies are small pieces of data stored by a client and transmitted to a server through HTTP requests.

They are commonly used for:

- Session management.
- Authentication.
- User preferences.
- Shopping cart information.
- Application state.

### 5.1 How Cookies Work

A simplified cookie exchange:

**Step 1 — Server sends a cookie:**

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure
```

**Step 2 — Client stores the cookie.**

**Step 3 — Client sends the cookie in another request:**

```http
GET /dashboard/ HTTP/1.1
Host: lab.example
Cookie: session_id=abc123
```

**Step 4 — Server processes the cookie.**

The server may use the session identifier to identify the associated application session.

### 5.2 Set-Cookie vs. Cookie

These headers serve different purposes.

| Header | Direction | Purpose |
|---|---|---|
| `Set-Cookie` | Server → Client | Instructs the client to store a cookie |
| `Cookie` | Client → Server | Sends stored cookie values |

Example:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly
```

The corresponding request may contain:

```http
Cookie: session_id=abc123
```

The cookie attributes are not normally repeated in the Cookie request header.

---

## 6. Using Cookies with Dirsearch

Dirsearch provides `--cookie` to supply cookies with requests.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123"
```

### 6.2 Multiple Cookies

Multiple cookie values can be supplied in the same string:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123; language=en; theme=dark"
```

### 6.3 Combining Cookies with Other Options

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -e php,html \
  --cookie "session_id=abc123" \
  -r
```

This combines:

- A custom wordlist.
- Extension discovery.
- Cookie-based requests.
- Recursive discovery.

### 6.4 Cookie Expiration

Cookies and the sessions they represent may become invalid.

Possible reasons include:

- Session expiration.
- Logout.
- Session revocation.
- Account changes.
- Server-side session invalidation.

If an authenticated scan unexpectedly starts returning login pages, check whether the supplied session is still valid.

---

## 7. Understanding the User-Agent

The User-Agent is an HTTP request header that identifies the client software.

A browser might send:

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36
```

A command-line tool may send a different User-Agent.

Servers can use this information for:

- Analytics.
- Compatibility decisions.
- Content adaptation.
- Logging.
- Client classification.
- Application-specific request handling.

### 7.1 Why Does User-Agent Matter?

Some web applications return different responses depending on the User-Agent.

For example:

```text
Request A:
User-Agent: BrowserClient

Response:
200 OK
```

```text
Request B:
User-Agent: CommandLineClient

Response:
403 Forbidden
```

This is an illustrative example, not a universal server behavior.

A User-Agent value is client-supplied metadata. It should not be treated as reliable proof of a client's identity.

### 7.2 User-Agent and Discovery Results

A different User-Agent may affect:

- Response status codes.
- Redirect behavior.
- Response content.
- Application compatibility.
- Server-side filtering.

If discovery results appear inconsistent, comparing requests with different User-Agent values can help identify application behavior.

---

## 8. Setting a Custom User-Agent

Dirsearch provides `--user-agent` to specify a custom User-Agent string.

### 8.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --user-agent "Mozilla/5.0 TrainingClient/1.0"
```

### 8.2 Example Browser-Like User-Agent

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
```

The value is sent as the User-Agent request header.

### 8.3 When Should You Use a Custom User-Agent?

A custom User-Agent can be useful when:

- Testing application compatibility.
- Comparing responses between clients.
- Reproducing a specific request.
- Investigating application behavior based on client identification.

Use a meaningful and documented value during controlled testing.

---

## 9. Random User-Agent Selection

Dirsearch also supports `--random-agent`.

### 9.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --random-agent
```

This instructs Dirsearch to select a random User-Agent for each request.

### 9.2 Custom vs. Random User-Agent

| Feature | `--user-agent` | `--random-agent` |
|---|---|---|
| Behavior | Uses a specified value | Selects a random value for each request |
| Consistency | Consistent across requests | May vary between requests |
| Main use | Reproducing specific client behavior | Testing behavior across different User-Agent values |

### 9.3 Important Considerations

Random User-Agent selection does not:

- Guarantee anonymity.
- Hide your source IP address.
- Bypass authentication.
- Guarantee access to restricted resources.
- Replace appropriate authorization.

It only changes the User-Agent value sent with requests.

### 9.4 When Is Random Selection Useful?

It can be useful when evaluating whether an application responds differently to different User-Agent values.

For reproducible testing, a fixed User-Agent is often easier to analyze.

---

## 10. Combining Headers, Cookies, and User-Agent

Dirsearch allows these request properties to be combined.

Consider an application that expects:

- A valid session cookie.
- A JSON response preference.
- A specific User-Agent.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -H "Accept: application/json" \
  --cookie "session_id=abc123" \
  --user-agent "TrainingClient/1.0"
```

This command sends the configured request metadata during discovery.

### 10.1 Complete Example with a Header File

Suppose `headers.txt` contains:

```text
Accept: application/json
Accept-Language: en-US
X-Environment: training
```

Run:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  --headers-file headers.txt \
  --cookie "session_id=abc123" \
  --user-agent "TrainingClient/1.0"
```

### 10.2 Configuration Comparison

| Request property | Dirsearch option |
|---|---|
| Custom request header | `-H` |
| Header file | `--headers-file` |
| Cookie | `--cookie` |
| Custom User-Agent | `--user-agent` |
| Random User-Agent | `--random-agent` |

These options configure different parts of the HTTP request. They can be used independently or together.

---

## 11. Troubleshooting Headers and Cookies

Incorrect or missing request metadata can cause unexpected results.

### 11.1 Common Problems

| Problem | Possible cause | What to check |
|---|---|---|
| 401 Unauthorized | Missing or invalid authentication | Authorization header or session cookie |
| 403 Forbidden | Insufficient permissions or application restrictions | Account permissions and request requirements |
| Unexpected redirect | Session not recognized | Cookie validity and redirect destination |
| Different response content | Header-dependent application behavior | Accept and User-Agent values |
| API error | Required header missing | API documentation and required headers |
| Session stops working | Expired or revoked session | Obtain a new authorized session |

### 11.2 Compare User-Agent Values

Run a scan using a custom User-Agent:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --user-agent "TrainingClient/1.0"
```

Then compare it with:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --user-agent "Mozilla/5.0"
```

Observe differences in:

- HTTP status codes.
- Response sizes.
- Redirects.
- Response content.

### 11.3 Compare Cookie States

Without a cookie:

```bash
python3 dirsearch.py \
  -u https://lab.example
```

With a valid test cookie:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123"
```

Compare the returned responses.

### 11.4 Avoid Misinterpreting Results

A different response does not automatically indicate a vulnerability.

For example:

- A `403` response may be an intentional access restriction.
- A `200` response may contain a login page.
- A redirect may be part of normal application behavior.
- A User-Agent-dependent response may be a compatibility feature.

Interpret the complete HTTP response rather than relying on one status code.

---

## 12. Secure Request Configuration

Headers and cookies can contain sensitive information.

Treat them as part of the assessment's sensitive data.

### 12.1 Protect Authentication Headers

Avoid committing files containing:

```text
Authorization: Bearer real_token
```

or:

```text
X-API-Key: real_api_key
```

Use dedicated test credentials and keep secret files outside public repositories.

### 12.2 Protect Session Cookies

A session cookie may provide access to an authenticated account.

Do not expose real session values in:

- GitHub repositories.
- Screenshots.
- Public documentation.
- Shared command examples.
- Unprotected reports.

### 12.3 Use HTTPS

When sending authentication information, use HTTPS whenever supported by the application.

HTTPS protects request data in transit.

It does not prevent credential leakage from local shell history, logs, screenshots, or reports.

### 12.4 Use Consistent Test Conditions

When comparing User-Agent or header behavior:

1. Keep the target URL unchanged.
2. Keep the wordlist unchanged.
3. Keep the extensions unchanged.
4. Change only the request property being tested.
5. Compare the responses.

This makes the results easier to interpret.

---

## 13. Practical Exercise

**Lab objective:** Understand how request headers, cookies, and User-Agent values influence web path discovery.

Use a local training application or another environment for which you have explicit authorization.

### Exercise 1: Run a Default Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000
```

Record the discovered paths and response codes.

### Exercise 2: Add a Custom Header

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -H "Accept: application/json"
```

Observe whether the response behavior changes.

### Exercise 3: Add Multiple Headers

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -H "Accept: application/json" \
  -H "Accept-Language: en-US" \
  -H "X-Environment: training"
```

Compare the results with Exercise 2.

### Exercise 4: Use a Header File

Create `headers.txt`:

```text
Accept: application/json
Accept-Language: en-US
X-Environment: training
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --headers-file headers.txt
```

Compare the configuration with the individual header arguments.

### Exercise 5: Set a Custom User-Agent

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --user-agent "TrainingClient/1.0"
```

Record the responses.

### Exercise 6: Test Random User-Agent Selection

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --random-agent
```

Observe whether the application responds differently.

### Exercise 7: Test Cookie Authentication

Use a valid session cookie from your own training account:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --cookie "session_id=your_test_session"
```

Compare the results with the unauthenticated scan.

### Exercise 8: Combine Request Properties

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -H "Accept: application/json" \
  --cookie "session_id=your_test_session" \
  --user-agent "TrainingClient/1.0"
```

Observe the combined behavior.

### Exercise 9: Document Your Findings

Complete the table:

| Test | Request configuration | Observation |
|---|---|---|
| Default request | No custom configuration | |
| Custom header | `Accept: application/json` | |
| Multiple headers | Three custom headers | |
| Header file | `--headers-file` | |
| Custom User-Agent | `--user-agent` | |
| Random User-Agent | `--random-agent` | |
| Cookie | `--cookie` | |
| Combined request | Headers + cookie + User-Agent | |

Explain which request properties affected the results.

---

## 14. Knowledge Check

**1. What is the primary purpose of HTTP headers?**

A. Store website files  
B. Exchange metadata about HTTP communication  
C. Replace HTTP methods  
D. Generate wordlists  

**2. Which Dirsearch option adds a custom HTTP header?**

A. `-H`  
B. `-w`  
C. `-r`  
D. `-e`  

**3. Which option loads request headers from a file?**

A. `--cookie`  
B. `--headers-file`  
C. `--user-agent`  
D. `--auth-type`  

**4. Which header identifies the client software?**

A. `Accept`  
B. `Host`  
C. `User-Agent`  
D. `Content-Type`  

**5. Which Dirsearch option sets a custom User-Agent?**

A. `--random-agent`  
B. `--user-agent`  
C. `--header-file`  
D. `--cookie`  

**6. What does `--random-agent` do?**

A. Changes the target IP address  
B. Selects a random User-Agent for each request  
C. Generates random cookies  
D. Randomizes the wordlist  

**7. What is the purpose of the Cookie request header?**

A. Send stored cookie values to the server  
B. Specify the HTTP method  
C. Define the response encoding  
D. Identify the target port  

**8. What is the difference between `Set-Cookie` and `Cookie`?**

A. They are identical  
B. `Set-Cookie` is sent by the server, while `Cookie` is sent by the client  
C. `Cookie` is only used in HTTPS  
D. `Set-Cookie` identifies the User-Agent  

**9. Does a random User-Agent guarantee anonymity?**

A. Yes  
B. No  
C. Only when using HTTPS  
D. Only when using cookies  

**10. Why should authentication headers and cookies be protected?**

A. They may contain credentials or session information  
B. They always contain public information  
C. They change the target URL  
D. They prevent HTTP requests  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. A  
3. B  
4. C  
5. B  
6. B  
7. A  
8. B  
9. B  
10. A  

</details>

---

## 15. Key Takeaways

- HTTP headers provide metadata about HTTP requests and responses.
- Request headers and response headers have different roles.
- `-H` or `--header` adds custom request headers.
- `--headers-file` loads headers from a file.
- Cookies commonly maintain application sessions and user state.
- `--cookie` supplies cookies to Dirsearch requests.
- `User-Agent` identifies the client software.
- `--user-agent` sets a custom User-Agent value.
- `--random-agent` selects a random User-Agent for each request.
- Different request properties can produce different application responses.
- A random User-Agent does not provide anonymity or bypass access controls.
- Authentication headers and session cookies must be protected.
- Controlled comparisons help identify which request property affects discovery results.

## 16. References

- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent)

## Next Lesson

**Lesson 17 — Proxy and Request Routing**

In the next lesson, we will examine how HTTP and SOCKS proxies work, how Dirsearch routes requests through a proxy, and how proxy configuration affects network communication during authorized assessments.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>