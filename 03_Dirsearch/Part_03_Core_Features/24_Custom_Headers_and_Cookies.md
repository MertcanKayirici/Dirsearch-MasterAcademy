

# 24. Custom Headers and Cookies

## Overview

HTTP headers provide additional information about a request or the client sending it. Cookies allow web applications to maintain state between requests, commonly for authentication and session management.

Dirsearch supports custom headers and cookies through several command-line options:

- `-H` / `--header`
- `--headers-file`
- `--cookie`

These options are useful when testing applications that expect specific request metadata or require an authenticated session.

This lesson covers:

- Understanding HTTP request headers.
- Adding custom headers.
- Loading headers from a file.
- Sending cookies.
- Understanding session cookies.
- Combining headers and cookies in a Dirsearch scan.

> **Lab safety:** Use only your own applications, test accounts, and authorized environments. Never expose real session tokens or credentials in public repositories.

## 1. Understanding HTTP Headers

HTTP headers are metadata fields sent alongside an HTTP request or response.

A basic HTTP request might look like this:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

Each header provides information to the server.

Common request headers include:

| Header | Purpose |
|---|---|
| Host | Identifies the requested host |
| User-Agent | Identifies the client software |
| Accept | Indicates acceptable response media types |
| Content-Type | Describes the request body format |
| Authorization | Carries authentication credentials |
| Cookie | Sends cookies to the server |
| Referer | Identifies the referring URL |
| Origin | Identifies the request origin |

Applications may use these headers to determine how a request should be processed.

For example, an application may:

- Require an Authorization header.
- Use cookies to identify a logged-in user.
- Validate the Origin header.
- Return different content depending on the Accept header.

## 2. Adding Custom Headers with `-H`

Dirsearch supports custom request headers through:

```bash
-H
```

or:

```bash
--header
```

**Basic syntax:**

```bash
-H "Header-Name: Header-Value"
```

### Example: Custom User-Agent

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "User-Agent: Academy-Lab-Client"
```

This adds a custom User-Agent header to requests.

### Example: Multiple Headers

Dirsearch supports multiple `-H` flags.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "User-Agent: Academy-Lab-Client" \
  -H "Accept: application/json" \
  -H "X-Lab-Environment: Development"
```

The request includes the specified custom headers.

### Example: Authorization Header

Some applications accept bearer tokens through the Authorization header.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "Authorization: Bearer LAB_TOKEN"
```

`LAB_TOKEN` is a placeholder, not a real credential.

For authentication workflows, Dirsearch also provides dedicated authentication options. These are covered in a later lesson.

## 3. Loading Headers from a File

When several custom headers are required, writing every header directly in the command can become inconvenient.

Dirsearch provides:

```bash
--headers-file
```

This option loads request headers from a file.

### Step 1 — Create a header file

Create a file named `headers.txt`:

```text
User-Agent: Academy-Lab-Client
Accept: application/json
X-Lab-Environment: Development
```

### Step 2 — Run Dirsearch

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --headers-file headers.txt
```

Dirsearch reads the headers from the specified file and uses them in its requests.

### When should you use a headers file?

A separate file is useful when:

- You need several custom headers.
- You reuse the same request configuration.
- You want to keep long commands manageable.
- You need to maintain different configurations for different lab environments.

### Important considerations

- Keep the header file in a location accessible to Dirsearch.
- Use valid HTTP header syntax.
- Avoid placing real credentials in files that may be committed to Git.
- Protect files containing sensitive authentication information.

## 4. Understanding Cookies

Cookies are small pieces of data exchanged between a browser or client and a web application.

A server can send a cookie using the `Set-Cookie` response header:

```http
HTTP/1.1 200 OK
Set-Cookie: SESSIONID=abc123; HttpOnly; Secure
```

The client can send that cookie in later requests:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
Cookie: SESSIONID=abc123
```

Applications commonly use cookies for:

- Session identification.
- Authentication state.
- User preferences.
- Application state management.

### Session cookies

A session cookie may identify a logged-in user.

For example:

```text
SESSIONID=abc123
```

The application may use this value to associate incoming requests with an existing authenticated session.

A valid session cookie can therefore change which resources an application makes available.

However, having a cookie does not automatically mean the request is authenticated. The server must recognize and accept it.

## 5. Sending Cookies with Dirsearch

Dirsearch provides:

```bash
--cookie
```

This option sends cookie data with requests.

**Basic syntax:**

```bash
--cookie "NAME=VALUE"
```

### Example: Single Cookie

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --cookie "SESSIONID=LAB_SESSION"
```

### Example: Multiple Cookies

Multiple cookies can be supplied in the same cookie string, separated by semicolons.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --cookie "SESSIONID=LAB_SESSION; theme=dark"
```

The request contains:

```http
Cookie: SESSIONID=LAB_SESSION; theme=dark
```

### When is this useful?

Consider an authorized application with two areas:

```text
Public area:
http://127.0.0.1:8080/

Authenticated area:
http://127.0.0.1:8080/dashboard/
```

An unauthenticated request may receive a login page or an access-denied response.

A request carrying a valid test session cookie may receive authenticated content.

This allows you to compare public and authenticated discovery results.

## 6. Combining Headers and Cookies

Dirsearch allows you to combine custom headers and cookies in the same command.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "Accept: application/json" \
  -H "X-Lab-Environment: Development" \
  --cookie "SESSIONID=LAB_SESSION"
```

This configuration:

1. Sets the target URL.
2. Adds an Accept header.
3. Adds a custom environment header.
4. Sends a session cookie.

The server receives requests containing the configured metadata.

### Example: Authenticated JSON Request

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer LAB_TOKEN" \
  --cookie "SESSIONID=LAB_SESSION"
```

This is an illustrative configuration. Whether the server accepts these credentials depends on its authentication implementation.

## 7. Headers vs. Cookies vs. Authentication Options

These mechanisms are related, but they are not interchangeable.

| Mechanism | Purpose |
|---|---|
| `-H` | Adds custom HTTP request headers |
| `--headers-file` | Loads custom HTTP request headers from a file |
| `--cookie` | Sends cookie data |
| `--auth` | Supplies authentication credentials |
| `--auth-type` | Selects the authentication type |

For example:

- Use `-H` when an application requires a custom header.
- Use `--headers-file` when several reusable headers are needed.
- Use `--cookie` when testing with a session cookie.
- Use `--auth` when using a supported authentication mechanism.

Dedicated authentication options are covered in **26. Authentication and Proxy Support**.

## 8. Security Considerations

Headers and cookies can contain sensitive information.

Examples include:

```text
Authorization: Bearer ...
Cookie: SESSIONID=...
X-API-Key: ...
```

Treat these values as credentials.

### Recommended practices

1. Use dedicated test accounts.
2. Never publish real session cookies.
3. Do not commit authentication tokens to Git.
4. Use environment-specific configuration files.
5. Remove expired or unnecessary credentials.
6. Do not reuse another person's session.
7. Keep testing within the authorized scope.

A session cookie may grant access to an account without requiring the account password. Protect it accordingly.

## 9. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local application that supports custom headers and test sessions.

### Exercise 1 — Add a custom header

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "X-Lab-Environment: Development"
```

Tasks:

1. Identify the custom header.
2. Explain the purpose of `-H`.
3. Describe how an application might use a custom header.

### Exercise 2 — Add multiple headers

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "User-Agent: Academy-Lab-Client" \
  -H "Accept: application/json" \
  -H "X-Lab-Environment: Development"
```

Tasks:

1. Identify all three headers.
2. Explain why multiple `-H` flags are useful.
3. Describe the role of the Accept header.

### Exercise 3 — Use a headers file

Create `headers.txt`:

```text
User-Agent: Academy-Lab-Client
Accept: application/json
X-Lab-Environment: Development
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --headers-file headers.txt
```

Tasks:

1. Explain what the headers file contains.
2. Identify the option used to load it.
3. Compare this approach with using multiple `-H` flags.

### Exercise 4 — Send a test cookie

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --cookie "SESSIONID=LAB_SESSION"
```

Tasks:

1. Explain what the cookie represents.
2. Describe how an application may use a session cookie.
3. Explain why a cookie should be treated as sensitive information.

### Exercise 5 — Combine headers and cookies

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -H "Accept: application/json" \
  -H "X-Lab-Environment: Development" \
  --cookie "SESSIONID=LAB_SESSION"
```

Tasks:

1. Identify the headers being sent.
2. Identify the cookie being sent.
3. Explain how this configuration could help with authenticated content discovery.

## 10. Knowledge Check

**Question 1**

Which option adds a custom HTTP header?

A. `-e`

B. `-H`

C. `-w`

D. `-m`

**Question 2**

Which option loads request headers from a file?

A. `--data-file`

B. `--headers-file`

C. `--raw`

D. `--config-file`

**Question 3**

Which option sends cookie data?

A. `--cookie`

B. `--auth-type`

C. `--header-file`

D. `--user-agent`

**Question 4**

What does the `Accept` header communicate?

A. The client's preferred response media types.

B. The user's password.

C. The server's IP address.

D. The HTTP method.

**Question 5**

What is a common purpose of a session cookie?

A. Selecting a wordlist.

B. Identifying an application session.

C. Changing the target port.

D. Selecting file extensions.

**Question 6**

Why should session cookies be protected?

A. They always contain public information.

B. They may grant access to an authenticated session.

C. They automatically expire every second.

D. They are used only for styling websites.

## 11. Answer Key

1. **B** — `-H` / `--header` adds custom HTTP headers.
2. **B** — `--headers-file` loads headers from a file.
3. **A** — `--cookie` sends cookie data.
4. **A** — Accept communicates which response media types the client can accept.
5. **B** — Session cookies commonly identify application sessions.
6. **B** — A valid session cookie may provide access to an authenticated session.

## 12. Key Takeaways

- HTTP headers provide additional information about requests.
- `-H` / `--header` adds custom headers.
- Multiple `-H` flags can be used in one command.
- `--headers-file` loads headers from a separate file.
- `--cookie` sends cookie data with requests.
- Session cookies can change the content available to a request.
- Headers and cookies can be combined.
- Authentication credentials and session cookies must be protected.

## 13. References

- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

