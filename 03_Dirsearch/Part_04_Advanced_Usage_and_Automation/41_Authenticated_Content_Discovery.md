# Authenticated Content Discovery

## 1. Overview

Not all web application content is publicly accessible.

Some resources require users to authenticate before they can access them. A web application may expose different pages, directories, and API endpoints depending on the user's authentication state.

For example:

```text
Unauthenticated user:
    /dashboard → Redirect to login

Authenticated user:
    /dashboard → Dashboard content
```

Dirsearch supports several authentication methods that allow authorized testers to perform content discovery using an existing test account or authentication context.

This lesson explains how to configure authentication, perform authenticated scans, and compare authenticated and unauthenticated results.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain authenticated content discovery.
- Understand the difference between authentication and authorization.
- Configure HTTP Basic and Digest authentication.
- Use Bearer tokens.
- Understand NTLM and JWT authentication options.
- Perform cookie-based authenticated discovery.
- Identify authentication-related response behavior.
- Compare authenticated and unauthenticated scan results.
- Protect credentials and session information.

## 3. Authentication vs. Authorization

These concepts are related but have different meanings.

### 3.1 Authentication

Authentication verifies the identity of a user or client.

For example:

```text
Username: testuser
Password: testpassword
```

The application checks whether the supplied credentials are valid.

### 3.2 Authorization

Authorization determines what an authenticated identity is allowed to access.

For example:

```text
Regular user:
    /profile       → Allowed
    /admin         → Forbidden

Administrator:
    /profile       → Allowed
    /admin         → Allowed
```

A successful login does not automatically grant access to every application resource.

### 3.3 Why This Matters for Dirsearch

During content discovery, a path may return different responses depending on the identity used for the request.

For example:

| Request context | Possible response |
|---|---|
| No authentication | `302 Found` |
| Invalid credentials | `401 Unauthorized` |
| Authenticated regular user | `403 Forbidden` |
| Authorized administrator | `200 OK` |

These are illustrative examples. Actual behavior depends on the application.

## 4. Dirsearch Authentication Options

Dirsearch provides two primary authentication options:

```bash
--auth
--auth-type
```

### 4.1 `--auth`

Specifies the authentication credential.

Example:

```bash
--auth testuser:testpassword
```

### 4.2 `--auth-type`

Specifies the authentication method.

Example:

```bash
--auth-type basic
```

### 4.3 Supported Authentication Types

The current usage documentation identifies these authentication types:

| Type | Description |
|---|---|
| `basic` | HTTP Basic authentication. |
| `digest` | HTTP Digest authentication. |
| `bearer` | Bearer token authentication. |
| `ntlm` | NTLM authentication. |
| `jwt` | JWT authentication. |

The application must support the selected authentication mechanism.

## 5. HTTP Basic Authentication

HTTP Basic authentication sends credentials using the HTTP Basic authentication scheme.

The credentials are encoded using Base64.

Conceptually:

```text
username:password
        |
        v
    Base64
        |
        v
Authorization: Basic <encoded-credentials>
```

Base64 is an encoding format, not encryption.

HTTPS should be used to protect credentials during transmission.

### 5.1 Dirsearch Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic
```

### 5.2 Option Breakdown

| Option | Purpose |
|---|---|
| `-u` | Defines the target URL. |
| `-w` | Selects the wordlist. |
| `--auth` | Supplies the credentials. |
| `--auth-type basic` | Selects HTTP Basic authentication. |

The credentials above are placeholders for a local test account.

### 5.3 When to Use Basic Authentication

Use Basic authentication when the application explicitly requires it.

Do not assume that a login form automatically uses HTTP Basic authentication. Browser-based login forms commonly use application-specific authentication workflows instead.

## 6. HTTP Digest Authentication

Digest authentication is another HTTP authentication mechanism.

Unlike Basic authentication, Digest authentication uses a challenge-response process.

A simplified flow:

```text
Client                         Server
  |                               |
  |------ Initial Request ------->|
  |                               |
  |<----- Authentication ---------|
  |         Challenge             |
  |                               |
  |------ Digest Response ------->|
  |                               |
  |<----- Server Response --------|
```

The server provides a challenge containing authentication parameters.

The client uses the challenge and credentials to construct an authentication response.

### 6.1 Dirsearch Command

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type digest
```

### 6.2 Basic vs. Digest

| Feature | Basic | Digest |
|---|---|---|
| Authentication model | Credentials encoded in Base64 | Challenge-response |
| Challenge required | No | Yes |
| HTTPS recommended | Yes | Yes |
| Application support required | Yes | Yes |

Digest authentication does not eliminate every security risk. HTTPS remains important.

## 7. Bearer Token Authentication

Bearer authentication uses a token to identify an authenticated client.

A common HTTP header looks like this:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The server validates the token and determines whether the request is authorized.

### 7.1 Dirsearch Command

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth "YOUR_ACCESS_TOKEN" \
  --auth-type bearer
```

Use a valid token issued for an authorized test account.

### 7.2 Token Characteristics

A bearer token may contain or represent:

- User identity.
- Granted permissions.
- Expiration information.
- Application-specific authorization context.

Not every bearer token is a JWT.

A bearer token is an authentication scheme; JWT is a token format.

### 7.3 Token Expiration

If a token expires, the application may return:

```text
401 Unauthorized
```

or another application-specific response.

Before scanning, verify that the token is valid and has the permissions required for the test.

## 8. JWT Authentication

JSON Web Tokens (JWTs) are commonly used in modern web applications and APIs.

A JWT commonly contains three Base64URL-encoded sections:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example structure:

```text
xxxxx.yyyyy.zzzzz
```

The token can carry claims such as:

- Subject.
- Issuer.
- Expiration time.
- Roles.
- Permissions.

### 8.1 JWT and Bearer Authentication

A JWT is frequently sent using the Bearer scheme:

```http
Authorization: Bearer <JWT>
```

Dirsearch also exposes a `jwt` authentication type.

Example:

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth "YOUR_JWT_TOKEN" \
  --auth-type jwt
```

### 8.2 Important Distinction

Do not confuse:

- A JWT token.
- The HTTP Bearer authentication scheme.

They are related but not identical concepts.

The correct authentication configuration depends on the target application's expected behavior.

If the application expects a JWT in an `Authorization: Bearer` header, use the authentication configuration supported by the current Dirsearch version and verify the outgoing request in a controlled environment.

## 9. NTLM Authentication

NTLM is a challenge-response authentication protocol commonly encountered in Windows environments.

It may be used by internal applications and services integrated with Windows authentication.

### 9.1 Dirsearch Command

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth "DOMAIN\\testuser:password" \
  --auth-type ntlm \
  --request-backend native
```

The credentials are placeholders.

### 9.2 Credential Formats

The current Dirsearch usage documentation identifies these NTLM credential formats:

```text
DOMAIN\user
user@domain
username
```

The exact credential string should follow the format required by the environment.

### 9.3 Native Backend Consideration

The current documentation describes NTLM support through the native request backend, including its connection-bound NTLMv2 exchange.

Use the current installation and backend requirements before selecting this workflow.

Do not assume every request backend provides identical NTLM behavior.

## 10. Cookie-Based Authentication

Many web applications use cookies to maintain user sessions.

After a successful login, the server may issue a session cookie.

Example:

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure
```

The browser sends the cookie with later requests.

### 10.1 Dirsearch Command

Dirsearch supports cookie input using:

```bash
--cookie
```

Example:

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  --cookie "session=YOUR_TEST_SESSION"
```

### 10.2 Multiple Cookies

A request may contain multiple cookies:

```bash
--cookie "session=VALUE; theme=dark; language=en"
```

Use the cookie format expected by the application.

### 10.3 When Is Cookie Authentication Useful?

Cookie-based authentication is useful when:

- The application uses session-based login.
- You already have a valid test session.
- The application does not use HTTP Basic or Digest authentication.
- You need to reproduce an authenticated browser session.

### 10.4 Session Expiration

Session cookies may expire or become invalid.

Possible symptoms include:

- Redirects to a login page.
- `401 Unauthorized`.
- `403 Forbidden`.
- Responses identical to unauthenticated requests.

Refresh the test session through the application's normal login process when necessary.

## 11. Custom Authentication Headers

Some applications use custom authentication headers.

For example:

```http
Authorization: Bearer TOKEN_VALUE
```

or:

```http
X-API-Key: API_KEY_VALUE
```

Dirsearch supports custom request headers through:

```bash
-H
```

Example:

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "X-API-Key: YOUR_TEST_API_KEY"
```

You can also supply headers through a file:

```bash
python3 dirsearch.py \
  -u https://127.0.0.1:8080 \
  -w wordlist.txt \
  --headers-file headers.txt
```

Example `headers.txt`:

```text
X-API-Key: YOUR_TEST_API_KEY
Accept: application/json
```

Use custom headers when the application explicitly requires them.

Protect API keys in the same way as passwords and session tokens.

## 12. Authenticated vs. Unauthenticated Discovery

One of the most useful authenticated discovery techniques is comparing two scans.

### 12.1 Unauthenticated Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o unauthenticated.json
```

### 12.2 Authenticated Scan

For a test application using HTTP Basic authentication:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic \
  -O json \
  -o authenticated.json
```

### 12.3 Compare the Results

Review:

- Newly accessible paths.
- Changed HTTP status codes.
- Redirect differences.
- Response-size differences.
- Different application content.
- Access restrictions.

Example comparison:

| Path | Unauthenticated | Authenticated |
|---|---|---|
| `/login` | `200` | `200` |
| `/dashboard` | `302` | `200` |
| `/profile` | `302` | `200` |
| `/admin` | `403` | `403` |

These results are illustrative.

A changed status code does not automatically prove a security issue. Investigate the actual response and the permissions assigned to the test account.

## 13. Understanding Authentication-Related Responses

Authentication-related HTTP responses can help interpret scan results.

| Status | Common meaning | Possible interpretation |
|---|---|---|
| `200 OK` | Request succeeded | Content may be accessible. |
| `301 Moved Permanently` | Permanent redirect | Resource redirects elsewhere. |
| `302 Found` | Temporary redirect | May redirect to a login page. |
| `401 Unauthorized` | Authentication required or failed | Credentials may be missing or invalid. |
| `403 Forbidden` | Access denied | Identity may lack permission. |
| `404 Not Found` | Resource not found | Path may not exist or may be hidden. |

The status code alone is not sufficient to determine the application's security behavior.

Always inspect the response context.

## 14. Authentication Troubleshooting

### 14.1 Incorrect Authentication Type

Problem:

You provide valid credentials but receive an authentication error.

Possible cause:

The application expects a different authentication mechanism.

Solution:

Verify whether the application uses Basic, Digest, Bearer, NTLM, JWT, cookies, or custom headers.

### 14.2 Expired Token

Problem:

An authenticated scan unexpectedly behaves like an unauthenticated scan.

Possible cause:

The token has expired.

Solution:

Obtain a fresh token through the normal authorized authentication process.

### 14.3 Missing Cookie

Problem:

The application redirects to the login page.

Possible cause:

The required session cookie was not included.

Solution:

Verify the cookie name, value, and expiration state.

### 14.4 Insufficient Permissions

Problem:

Authentication succeeds, but selected paths still return `403`.

Possible cause:

The test account does not have the required authorization.

Solution:

Confirm the account's intended role and permissions.

Do not attempt to bypass access restrictions outside the approved assessment scope.

### 14.5 Incorrect Header Format

Problem:

The application rejects a custom authentication header.

Possible cause:

The header name or value does not match the application's expected format.

Solution:

Inspect the application's documented API requirements or a known-good request from your authorized test session.

### 14.6 Backend Compatibility

Problem:

An authentication method behaves differently across request backends.

Possible cause:

The selected backend does not support the required authentication behavior in the same way.

Solution:

Check the current Dirsearch documentation and backend-specific requirements.

## 15. Credential and Session Security

Authentication data is sensitive.

A scan configuration may contain:

- Passwords.
- API keys.
- Bearer tokens.
- JWTs.
- Session cookies.
- NTLM credentials.

Follow these practices:

1. Use dedicated test accounts.
2. Avoid real production credentials whenever possible.
3. Never commit secrets to a public repository.
4. Do not paste live tokens into public issue trackers.
5. Store sensitive values outside version-controlled files.
6. Restrict access to scan logs and reports.
7. Revoke exposed credentials or sessions.
8. Use HTTPS for sensitive authentication traffic.

For example, avoid committing commands like:

```bash
python3 dirsearch.py \
  -u https://internal.example.test \
  --auth administrator:REAL_PASSWORD
```

Use placeholders in documentation:

```bash
python3 dirsearch.py \
  -u https://internal.example.test \
  --auth testuser:TEST_PASSWORD
```

The example should never contain a real secret.

## 16. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A local application with an authentication mechanism.
- A dedicated test account.
- A wordlist.
- A directory for scan reports.

### Exercise 1 — Basic Authentication

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic
```

Questions:

1. Which option supplies the credentials?
2. Which option selects Basic authentication?
3. What response might indicate invalid credentials?

### Exercise 2 — Cookie-Based Authentication

Obtain a test session through the local application's normal login process.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --cookie "session=LOCAL_TEST_SESSION"
```

Questions:

1. What does the session cookie represent?
2. How can an expired cookie affect results?
3. Why should the cookie remain private?

### Exercise 3 — Custom Header Authentication

Create a header file:

```text
headers.txt
```

Contents:

```text
X-API-Key: LOCAL_TEST_API_KEY
Accept: application/json
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --headers-file headers.txt
```

Questions:

1. Which option loads the header file?
2. Why might an API use a custom key?
3. How can you verify that the header is being sent?

### Exercise 4 — Compare Authentication States

Run an unauthenticated scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -O json \
  -o unauthenticated.json
```

Run an authenticated scan using the appropriate method:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --auth testuser:testpassword \
  --auth-type basic \
  -O json \
  -o authenticated.json
```

Compare the reports.

Questions:

1. Which paths became accessible?
2. Which status codes changed?
3. Did any paths remain forbidden?
4. Does a successful authentication result mean the account has administrator permissions?

### Exercise 5 — Authentication Troubleshooting

Use a deliberately invalid test credential in your local environment.

Observe the response.

Then investigate:

- Authentication status.
- Redirect behavior.
- Response content.
- Differences from a valid test session.

Do not use this exercise against accounts or services you do not control.

### Exercise 6 — Document Your Authentication Workflow

Write a short report containing:

- Authentication mechanism.
- Dirsearch command.
- Test account role.
- Authentication-related response behavior.
- Newly accessible paths.
- Remaining access restrictions.
- Security considerations.

Do not include actual passwords, cookies, API keys, or tokens.

## 17. Knowledge Check

### Questions

**1. What is authentication?**

A. Determining which resources a user can access.

B. Verifying the identity of a user or client.

C. Selecting a wordlist.

D. Filtering HTTP responses.

**2. What is authorization?**

A. Determining what an authenticated identity is allowed to access.

B. Encoding credentials with Base64.

C. Selecting an HTTP method.

D. Resolving DNS records.

**3. Which option specifies authentication credentials?**

A. `--cookie`

B. `--auth`

C. `--scheme`

D. `--timeout`

**4. Which option selects the authentication mechanism?**

A. `--auth-type`

B. `--request-backend`

C. `--headers-file`

D. `--output-file`

**5. Which authentication type is associated with HTTP Basic authentication?**

A. `digest`

B. `ntlm`

C. `basic`

D. `jwt`

**6. What is a Bearer token commonly sent through?**

A. The `Authorization` header.

B. The `Host` header.

C. The `Content-Length` header.

D. The `Accept` header.

**7. Which option provides cookie data?**

A. `--auth-type`

B. `--cookie`

C. `--raw`

D. `--find-backup`

**8. What does HTTP `403 Forbidden` commonly indicate?**

A. The resource is always public.

B. Access is denied.

C. The server is offline.

D. The wordlist is empty.

**9. Does a successful login automatically grant administrator permissions?**

A. Yes.

B. No.

C. Only when using JWT.

D. Only when using cookies.

**10. Why should authentication secrets not be committed to Git?**

A. They can expose accounts and application access.

B. They make wordlists larger.

C. They change HTTP methods.

D. They disable recursion.

### Answer Key

1. **B** — Authentication verifies identity.
2. **A** — Authorization determines permitted access.
3. **B** — `--auth` supplies credentials.
4. **A** — `--auth-type` selects the authentication method.
5. **C** — `basic` selects HTTP Basic authentication.
6. **A** — Bearer tokens are commonly sent in the `Authorization` header.
7. **B** — `--cookie` supplies cookie data.
8. **B** — `403` commonly indicates access is denied.
9. **B** — Authentication does not automatically grant administrator privileges.
10. **A** — Exposed secrets can compromise accounts and applications.

## 18. Key Takeaways

- Authenticated content discovery examines paths using an authorized identity.
- Authentication verifies identity; authorization determines permissions.
- Dirsearch provides `--auth` and `--auth-type`.
- Supported authentication types include Basic, Digest, Bearer, NTLM, and JWT.
- Cookie-based authentication is available through `--cookie`.
- Custom authentication headers can be supplied through `-H` or `--headers-file`.
- Compare authenticated and unauthenticated results to identify differences.
- `401` and `403` responses have different meanings.
- Successful authentication does not guarantee access to every resource.
- Backend compatibility can matter for some authentication methods.
- Never expose passwords, API keys, tokens, or session cookies.
- Perform authenticated discovery only with explicitly authorized accounts and targets.

## 19. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [RFC 7617 — HTTP Basic Authentication](https://www.rfc-editor.org/rfc/rfc7617)
- [RFC 7616 — HTTP Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc7616)
- [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>