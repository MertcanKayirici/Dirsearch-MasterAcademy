# 15. Authentication and Sessions

## Introduction

Many web applications restrict access to certain resources through authentication.

A user may be able to access a public page without logging in, while administrative panels, dashboards, API endpoints, and account-related resources require an authenticated session.

This creates an important consideration during web path discovery:

**The same URL can produce different responses depending on the authentication state of the request.**

For example:

```text
GET /admin/
```

An unauthenticated request might return:

```http
HTTP/1.1 401 Unauthorized
```

An authenticated request might return:

```http
HTTP/1.1 200 OK
```

Dirsearch supports authentication credentials, cookies, and custom HTTP headers. These features allow authorized assessments to discover resources under the appropriate authentication context.

This lesson explains authentication methods, session cookies, authentication headers, and how to use them with Dirsearch.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain authentication and session management.
- Understand the difference between authentication and authorization.
- Recognize common HTTP authentication mechanisms.
- Configure authentication credentials with `--auth`.
- Select an authentication method with `--auth-type`.
- Use session cookies with `--cookie`.
- Send authentication headers with `-H`.
- Understand how authentication changes HTTP responses.
- Distinguish application sessions from Dirsearch scan sessions.
- Handle credentials securely during authorized assessments.

---

## 1. Authentication vs. Authorization

Authentication and authorization are related concepts, but they serve different purposes.

### 1.1 Authentication

Authentication verifies the identity of a user or client.

It answers:

> Who are you?

Examples:

- Username and password.
- API tokens.
- Bearer tokens.
- Client certificates.
- Session cookies.

### 1.2 Authorization

Authorization determines which resources an authenticated identity is allowed to access.

It answers:

> What are you allowed to do?

For example:

| User | Resource | Possible result |
|---|---|---|
| Anonymous visitor | Public homepage | Allowed |
| Anonymous visitor | Admin dashboard | Denied |
| Normal user | Personal dashboard | Allowed |
| Normal user | Admin dashboard | Denied |
| Administrator | Admin dashboard | Allowed |

### 1.3 Why Does This Matter for Dirsearch?

A discovery scan performed without authentication may identify only public resources.

An authenticated scan may reveal additional resources available to the supplied account.

However, authentication does not automatically grant administrative privileges.

The results depend on the permissions associated with the identity being used.

---

## 2. How Authentication Affects HTTP Requests

Authentication information is commonly transmitted through HTTP headers, cookies, or other request mechanisms.

Consider a request without authentication:

```http
GET /dashboard/ HTTP/1.1
Host: lab.example
```

The server may reject it:

```http
HTTP/1.1 401 Unauthorized
```

Now consider a request with a session cookie:

```http
GET /dashboard/ HTTP/1.1
Host: lab.example
Cookie: session=example_session_value
```

The server may recognize the authenticated session:

```http
HTTP/1.1 200 OK
```

The exact response depends on the application's authentication implementation and authorization rules.

### 2.1 Authentication Flow

A simplified session-based authentication flow:

```text
┌───────────────────┐
│ Client            │
└─────────┬─────────┘
          │
          │ 1. Submit login credentials
          ▼
┌───────────────────┐
│ Web Application   │
└─────────┬─────────┘
          │
          │ 2. Verify credentials
          ▼
┌───────────────────┐
│ Authentication   │
│ System            │
└─────────┬─────────┘
          │
          │ 3. Create session
          ▼
┌───────────────────┐
│ Session Store     │
└─────────┬─────────┘
          │
          │ 4. Return session cookie
          ▼
┌───────────────────┐
│ Client            │
└─────────┬─────────┘
          │
          │ 5. Send cookie with requests
          ▼
┌───────────────────┐
│ Protected Resource│
└───────────────────┘
```

### 2.2 Common Authentication-Related Responses

| Status code | Meaning | Possible authentication context |
|---|---|---|
| 200 | OK | Request accepted |
| 302 | Found | May redirect to a login page |
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | Resource does not exist or is intentionally concealed |

Do not assume that every `401` or `403` response has the same meaning across applications.

---

## 3. Common Authentication Methods

Dirsearch supports several authentication types through `--auth` and `--auth-type`.

The currently documented authentication types are:

| Authentication type | Description |
|---|---|
| `basic` | HTTP Basic Authentication |
| `digest` | HTTP Digest Authentication |
| `bearer` | Bearer token authentication |
| `ntlm` | NTLM authentication |
| `jwt` | JSON Web Token authentication |

The authentication mechanism must match what the target application expects.

### 3.1 HTTP Basic Authentication

Basic Authentication sends credentials using the HTTP Authorization header.

The credentials are represented as a Base64-encoded value.

Conceptually:

```text
username:password
```

Be aware that Base64 encoding is not encryption. Basic Authentication should be protected by HTTPS.

Dirsearch example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth admin:password123 \
  --auth-type basic
```

### 3.2 HTTP Digest Authentication

Digest Authentication is a challenge-response authentication mechanism.

Instead of sending the password directly as a Basic Authentication value, the client participates in a challenge-response exchange.

Dirsearch example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth admin:password123 \
  --auth-type digest
```

The server must support the authentication scheme being requested.

### 3.3 Bearer Token Authentication

Bearer authentication uses a token to authorize requests.

A common HTTP header looks like this:

```http
Authorization: Bearer example_token_value
```

Dirsearch example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth example_token_value \
  --auth-type bearer
```

Bearer tokens are sensitive credentials. Anyone who obtains a valid token may be able to use it until it expires or is revoked.

### 3.4 JSON Web Token (JWT)

JWT is a token format commonly used in modern authentication systems.

A JWT commonly consists of three Base64URL-encoded sections:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example structure:

```text
xxxxx.yyyyy.zzzzz
```

The token may contain claims such as:

- Subject identifier.
- Issuer.
- Expiration time.
- Roles or permissions.

Dirsearch example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth example.jwt.token \
  --auth-type jwt
```

A JWT is not automatically encrypted. Its payload may be readable even when its signature protects its integrity.

Never expose real JWTs in public repositories, screenshots, or reports.

### 3.5 NTLM Authentication

NTLM is an authentication protocol commonly encountered in Windows and enterprise environments.

Dirsearch documentation describes NTLM authentication with the native request backend.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --request-backend native \
  --auth 'DOMAIN\username:password' \
  --auth-type ntlm
```

Supported credential formats documented for NTLM include:

```text
DOMAIN\user
user@domain
username
```

The complete credential must also include the password where required.

The native backend performs the connection-bound NTLMv2 exchange.

---

## 4. Configuring Authentication with Dirsearch

Dirsearch uses two main options for credential-based authentication.

### 4.1 The `--auth` Option

Specifies the authentication credential.

General syntax:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth 'username:password'
```

### 4.2 The `--auth-type` Option

Specifies the authentication mechanism.

General syntax:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth 'username:password' \
  --auth-type basic
```

### 4.3 Combining Authentication with Discovery Options

Authentication can be combined with wordlists, extensions, and recursive discovery.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -e php,html \
  --auth 'testuser:testpassword' \
  --auth-type basic \
  -r \
  --max-recursion-depth 2
```

This command:

- Targets the specified application.
- Uses a custom wordlist.
- Tests PHP and HTML extensions.
- Sends Basic Authentication credentials.
- Enables recursive discovery.
- Limits recursion depth to two.

---

## 5. Session-Based Authentication

Many web applications use session-based authentication.

Instead of sending a username and password with every request, the application creates a session after successful login.

The client receives a session identifier, commonly stored in a cookie.

### 5.1 What Is a Session?

A session represents an authenticated interaction between a client and an application.

A simplified example:

```text
1. User submits login credentials.
2. Server validates the credentials.
3. Server creates a session.
4. Server returns a session identifier.
5. Client stores the session cookie.
6. Client sends the cookie with later requests.
7. Server identifies the session.
```

### 5.2 What Is a Session Cookie?

A cookie is a small piece of data stored by the client and sent to the server through HTTP requests.

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure
```

A later request may contain:

```http
Cookie: session_id=abc123
```

The server uses the cookie value to identify the associated session.

### 5.3 Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents ordinary JavaScript access to the cookie |
| `Secure` | Restricts transmission to secure connections |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Limits the URL paths where the cookie is sent |
| `Domain` | Controls the cookie's domain scope |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime in seconds |

These attributes affect browser cookie behavior. When manually supplying a cookie to a command-line tool, the tool is not automatically reproducing every browser cookie policy.

---

## 6. Using Cookies with Dirsearch

Dirsearch provides `--cookie` to specify cookies for HTTP requests.

### 6.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123"
```

### 6.2 Multiple Cookies

Multiple cookies can be included in the same cookie string:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123; preference=dark; language=en"
```

### 6.3 Combining Cookies with a Wordlist

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  -e php,html \
  --cookie "session_id=abc123"
```

### 6.4 Combining Cookies with Recursive Discovery

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --cookie "session_id=abc123" \
  -r \
  --max-recursion-depth 2
```

This performs recursive discovery while supplying the specified cookie.

### 6.5 Session Expiration

Session cookies may stop working when:

- The session expires.
- The user logs out.
- The server invalidates the session.
- The account is disabled.
- The session is revoked.
- The application rotates its session identifier.

If Dirsearch starts returning authentication-related responses during a scan, check whether the supplied session is still valid.

---

## 7. Authentication Through Custom Headers

Not every application uses the same authentication mechanism.

Some applications expect custom headers rather than standard Basic or Bearer authentication.

Dirsearch provides `-H` or `--header` to add HTTP request headers.

### 7.1 Basic Header Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Authorization: Bearer example_token"
```

This manually supplies an Authorization header.

### 7.2 Custom API Headers

Some applications require additional headers:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "X-API-Key: example_api_key" \
  -H "Accept: application/json"
```

Multiple `-H` options can be supplied.

### 7.3 Cookie Header Alternative

A cookie can also be supplied as a regular HTTP header:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -H "Cookie: session_id=abc123"
```

For ordinary cookie-based authentication, `--cookie` is the dedicated option.

### 7.4 Headers File

For multiple custom headers, Dirsearch also supports `--headers-file`.

Example file:

```text
Authorization: Bearer example_token
X-API-Key: example_api_key
Accept: application/json
```

Use it with:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --headers-file headers.txt
```

This is useful when a request requires several headers.

Treat the file as sensitive if it contains real authentication credentials.

---

## 8. Authentication Troubleshooting

An authenticated scan does not guarantee that every request will succeed.

Incorrect credentials, insufficient permissions, expired sessions, and application-specific behavior can all affect results.

### 8.1 Common Problems

| Problem | Possible cause | What to check |
|---|---|---|
| 401 Unauthorized | Missing or invalid credentials | Authentication type and credential |
| 403 Forbidden | Insufficient permissions | Account role and resource permissions |
| Redirect to login | Session not recognized | Cookie value and expiration |
| Unexpected 200 response | Login page or soft-404 | Response body and redirect behavior |
| Session stops working | Session expired or revoked | Obtain a new authorized session |
| API returns an error | Required header missing | API-specific request headers |

### 8.2 Compare Authenticated and Unauthenticated Responses

An effective troubleshooting method is to compare two requests.

Without authentication:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt
```

With authentication:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -w wordlist.txt \
  --cookie "session_id=abc123"
```

Compare:

- HTTP status codes.
- Response sizes.
- Redirect locations.
- Response content.
- Newly discovered paths.

This helps determine whether authentication changes the application's behavior.

### 8.3 Watch for Login Pages Returned with HTTP 200

Some applications redirect unauthenticated users to a login page.

Other applications return the login page directly with status `200 OK`.

For example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The response may still contain:

```html
<h1>Please sign in</h1>
```

Therefore, a `200` response does not necessarily mean that authentication succeeded.

Always analyze the response content and behavior.

---

## 9. Application Sessions vs. Dirsearch Scan Sessions

There is an important distinction between two different concepts.

### 9.1 Application Session

An application session represents a user's authenticated state on the target website.

Examples:

```text
session_id=abc123
```

It is generally managed by the web application.

Dirsearch can send an application session cookie using:

```bash
--cookie "session_id=abc123"
```

### 9.2 Dirsearch Scan Session

A Dirsearch scan session stores information related to the progress and state of a discovery scan.

It is used for scan management, interruption, and resumption.

Dirsearch provides options such as:

- `--session`
- `--session-id`
- `--list-sessions`
- `--sessions-dir`

These options are not substitutes for website login cookies.

### 9.3 Comparison

| Feature | Application session | Dirsearch scan session |
|---|---|---|
| Purpose | Maintain authenticated application state | Preserve scan progress |
| Managed by | Target web application | Dirsearch |
| Example | Session cookie | Saved scan state |
| Used for login? | Yes, when accepted by the application | No |
| Used for scan resumption? | No | Yes |

Understanding this distinction prevents confusion when working with authenticated scans and resumable discovery sessions.

---

## 10. Secure Credential Handling

Authentication credentials and session tokens are sensitive information.

They should be handled carefully during security assessments.

### 10.1 Avoid Committing Credentials

Do not commit files containing:

- Real usernames and passwords.
- API keys.
- JWTs.
- Session cookies.
- Authentication headers.
- Private client certificates or keys.

For example, avoid adding a real credential to:

```text
headers.txt
```

if that file will be uploaded to a public repository.

### 10.2 Be Careful with Command History

Commands containing credentials may be stored in shell history.

For example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --auth admin:real_password \
  --auth-type basic
```

This may expose the password to someone who can access the shell history or process information.

Use controlled environments and approved secret-handling practices.

### 10.3 Protect Session Cookies

A valid session cookie can act like a temporary authentication credential.

Anyone who obtains it may be able to use the associated session.

Do not:

- Share session cookies publicly.
- Include them in screenshots.
- Upload them to GitHub.
- Store them in unprotected reports.
- Reuse another person's session without authorization.

### 10.4 Use HTTPS

Authentication information should be transmitted over HTTPS whenever the application supports it.

HTTPS protects data in transit through encryption and server authentication.

It does not make a leaked token safe, so credential storage and access controls remain important.

---

## 11. Practical Exercise

**Lab objective:** Understand how authentication changes the results of web path discovery.

Use a local training application or another environment for which you have explicit authorization.

### Exercise 1: Perform an Unauthenticated Scan

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Record the discovered paths and response codes.

### Exercise 2: Test Basic Authentication

Use test credentials provided by your local lab:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic
```

Compare the results with Exercise 1.

### Exercise 3: Test Cookie Authentication

Use a valid session cookie created by your own lab account:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --cookie "session_id=your_test_session"
```

Observe whether additional resources become accessible.

### Exercise 4: Test Custom Headers

Create a local file named `headers.txt`:

```text
X-API-Key: test-api-key
Accept: application/json
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --headers-file headers.txt
```

Observe how the application responds.

### Exercise 5: Compare Authentication States

Complete the following table:

| Test | Authentication | Status codes | Newly discovered paths |
|---|---|---|---|
| Initial scan | None | | |
| Basic Authentication | Username/password | | |
| Cookie authentication | Session cookie | | |
| Custom header | API key | | |

### Exercise 6: Investigate Session Expiration

If your lab supports session expiration:

1. Authenticate using your test account.
2. Run a scan with the valid cookie.
3. Allow the session to expire or revoke it through the lab.
4. Run the same scan again.
5. Compare the responses.

Explain how the session state affected discovery.

---

## 12. Knowledge Check

**1. What is authentication?**

A. Determining which resources a user can access  
B. Verifying the identity of a user or client  
C. Scanning directories recursively  
D. Filtering HTTP responses  

**2. Which Dirsearch option specifies authentication credentials?**

A. `--cookie`  
B. `--auth`  
C. `--header-file`  
D. `--session-id`  

**3. Which option specifies the authentication mechanism?**

A. `--auth-type`  
B. `--http-method`  
C. `--request-backend`  
D. `--scheme`  

**4. Which authentication type is used for HTTP Basic Authentication?**

A. `--auth-type bearer`  
B. `--auth-type jwt`  
C. `--auth-type basic`  
D. `--auth-type ntlm`  

**5. Which option supplies cookies to Dirsearch?**

A. `--cookie`  
B. `--auth-type`  
C. `--session`  
D. `--data-file`  

**6. What does a session cookie commonly represent?**

A. A wordlist entry  
B. An application's session identifier  
C. A response status code  
D. A DNS record  

**7. Which option adds a custom HTTP header?**

A. `-w`  
B. `-e`  
C. `-H`  
D. `-r`  

**8. What does HTTP 401 commonly indicate?**

A. Successful authentication  
B. Missing or invalid authentication  
C. A successful redirect  
D. A server-side timeout  

**9. What is the difference between an application session and a Dirsearch scan session?**

A. They are identical  
B. An application session maintains website authentication, while a Dirsearch session stores scan state  
C. A Dirsearch session is always a JWT  
D. An application session stores wordlists  

**10. Why should session cookies be treated as sensitive information?**

A. They contain HTTP status codes  
B. They may allow access to an authenticated application session  
C. They automatically expire every second  
D. They cannot be transmitted over HTTPS  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. A  
4. C  
5. A  
6. B  
7. C  
8. B  
9. B  
10. B  

</details>

---

## 13. Key Takeaways

- Authentication verifies identity; authorization determines access permissions.
- Authentication can change the responses returned by a web application.
- Dirsearch supports Basic, Digest, Bearer, NTLM, and JWT authentication types.
- `--auth` specifies authentication credentials.
- `--auth-type` specifies the authentication mechanism.
- `--cookie` supplies application cookies.
- `-H` or `--header` adds custom HTTP headers.
- `--headers-file` loads multiple request headers from a file.
- A session cookie may provide access to an authenticated application session.
- A `200 OK` response does not necessarily mean authentication succeeded.
- Application sessions and Dirsearch scan sessions are different concepts.
- Credentials, API keys, JWTs, and session cookies must be protected.
- Authenticated discovery should always remain within the permissions and scope of the assessment.

## 14. References

- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)

## Next Lesson

**Lesson 16 — Headers, Cookies, and User Agents**

In the next lesson, we will examine HTTP request headers, cookie handling, User-Agent identification, and how these request properties influence web path discovery.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>