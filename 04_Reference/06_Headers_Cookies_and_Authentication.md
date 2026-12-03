# Headers, Cookies, and Authentication

## 1. Overview

HTTP headers, cookies, and authentication mechanisms influence how a web application processes incoming requests.

During authorized web path discovery, some resources may only be accessible to authenticated users or requests containing specific headers.

Dirsearch provides several options for configuring request identity and authentication:

- Custom HTTP headers.
- Header files.
- Cookies.
- HTTP authentication.
- Authentication types.
- Client-side certificates.
- Custom User-Agent values.

This reference explains these options and their practical usage.

## 2. Quick Reference

| Option | Description |
|---|---|
| `-H`, `--header` | Add a custom HTTP header |
| `--headers-file` | Load HTTP headers from a file |
| `--cookie` | Specify cookies |
| `--auth` | Specify authentication credentials |
| `--auth-type` | Select an authentication mechanism |
| `--user-agent` | Specify a custom User-Agent |
| `--random-agent` | Randomize the User-Agent |
| `--cert-file` | Specify a client certificate |
| `--key-file` | Specify a client certificate private key |

## 3. Custom HTTP Headers

### 3.1 Add a Single Header

Use `-H` or `--header` to add a custom HTTP header.

Syntax:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Header-Name: Header-Value"
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json"
```

### 3.2 Add Multiple Headers

The header option can be repeated.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Cache-Control: no-cache"
```

### 3.3 Common Headers

| Header | Purpose |
|---|---|
| `Accept` | Indicates acceptable response formats |
| `Content-Type` | Describes the request body format |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends cookies to the server |
| `Referer` | Identifies the referring URL |
| `Origin` | Identifies the request origin |
| `User-Agent` | Identifies the client software |
| `X-Requested-With` | Commonly identifies AJAX-style requests |

### 3.4 Header Syntax

Correct:

```http
Accept: application/json
```

Incorrect:

```http
Accept application/json
```

A header normally consists of a field name, a colon, and a field value.

## 4. Headers from a File

The `--headers-file` option loads custom HTTP headers from a file.

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  --headers-file headers.txt
```

### Example File

`headers.txt`:

```http
Accept: application/json
X-Requested-With: XMLHttpRequest
Referer: https://example.com/
Cache-Control: no-cache
```

### When to Use

Header files are useful when:

- Several custom headers are required.
- The same header configuration is reused.
- Commands become difficult to read.
- Request configuration should be maintained separately.

### Header File vs. Command-Line Headers

| Method | Example |
|---|---|
| Command-line header | `-H "Accept: application/json"` |
| Header file | `--headers-file headers.txt` |

Both methods configure request headers.

## 5. Cookie Configuration

Cookies allow a client to send application state information to a server.

They are commonly used for:

- Session management.
- Authentication.
- User preferences.
- Application state.

### 5.1 Cookie Option

| Option | Description |
|---|---|
| `--cookie` | Specify cookies to send with requests |

### Syntax

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "SESSIONID=value"
```

### 5.2 Multiple Cookies

Multiple cookies can be supplied in a single cookie string, separated by semicolons.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "SESSIONID=abc123; theme=dark; language=en"
```

### 5.3 Example: Authenticated Session

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "session=authorized-session-value"
```

The server may recognize the supplied session and return content available to that authenticated session.

### 5.4 Cookie Header Alternative

Cookies can also be supplied through a custom header:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -H "Cookie: SESSIONID=abc123"
```

Prefer `--cookie` when configuring cookies directly.

### 5.5 Important Cookie Considerations

- Session cookies may expire.
- Invalid cookies may result in redirects to login pages.
- Cookies may be scoped to specific domains or paths.
- Applications may require additional CSRF-related headers or tokens.
- A successful HTTP response does not necessarily prove that authentication succeeded.

Never publish real session cookies in documentation, screenshots, logs, or public repositories.

## 6. Authentication Configuration

Dirsearch supports authentication through the `--auth` and `--auth-type` options.

### 6.1 Authentication Option

| Option | Description |
|---|---|
| `--auth` | Specify authentication credentials |
| `--auth-type` | Select the authentication type |

### 6.2 Basic Authentication

Basic authentication sends credentials using HTTP Basic authentication.

Syntax:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "username:password" \
  --auth-type basic
```

The credentials are encoded using Base64 as part of the HTTP authentication mechanism.

**Important:** Base64 is encoding, not encryption. Use HTTPS to protect credentials in transit.

### 6.3 Digest Authentication

Digest authentication uses a challenge-response mechanism.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "username:password" \
  --auth-type digest
```

The server provides an authentication challenge, and the client calculates a response using the challenge parameters.

### 6.4 Bearer Authentication

Bearer authentication uses a token as the authentication credential.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "YOUR_BEARER_TOKEN" \
  --auth-type bearer
```

Bearer authentication commonly uses an HTTP header similar to:

```http
Authorization: Bearer YOUR_BEARER_TOKEN
```

Do not use real production tokens in examples or shared command history.

### 6.5 NTLM Authentication

NTLM is a challenge-response authentication protocol commonly encountered in Windows environments.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "username:password" \
  --auth-type ntlm
```

### 6.6 JWT Authentication

JSON Web Tokens (JWTs) can be used as authentication credentials.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "YOUR_JWT_TOKEN" \
  --auth-type jwt
```

JWT is a token format. Its use as an authentication mechanism depends on the application's implementation.

### 6.7 Supported Authentication Types

| Type | Description |
|---|---|
| `basic` | HTTP Basic authentication |
| `digest` | HTTP Digest authentication |
| `bearer` | Bearer token authentication |
| `ntlm` | NTLM authentication |
| `jwt` | JWT authentication |

The supported values should be verified against the installed version's complete CLI help.

## 7. Authentication vs. Cookies

Authentication credentials and cookies are related but different concepts.

| Feature | Authentication | Cookies |
|---|---|---|
| Purpose | Establish or prove identity | Send stored application state |
| Common format | Username/password or token | Name-value pairs |
| Typical location | Authorization header | Cookie header |
| Example | Basic authentication | Session cookie |
| Configuration | `--auth` | `--cookie` |

### Example: Authentication

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "admin:password" \
  --auth-type basic
```

### Example: Cookie-Based Session

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "SESSIONID=abc123"
```

Some applications support both mechanisms, while others require only one.

## 8. Client Certificate Authentication

Some applications require mutual TLS (mTLS), where the client presents a certificate during the TLS handshake.

Dirsearch provides client certificate options.

| Option | Description |
|---|---|
| `--cert-file` | Specify the client certificate file |
| `--key-file` | Specify the client certificate private key |

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cert-file client.crt \
  --key-file client.key
```

### Important Notes

- The certificate must be trusted by the target server.
- The private key must correspond to the certificate.
- The private key used by this option must be unencrypted.
- Protect private key files from unauthorized access.

## 9. Combining Headers, Cookies, and Authentication

Different authentication configurations can be combined when the application requires them.

### Example: Cookie and Custom Headers

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cookie "SESSIONID=authorized-session" \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest"
```

### Example: Basic Authentication and Headers

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "testuser:testpassword" \
  --auth-type basic \
  -H "Accept: application/json"
```

### Example: Bearer Token and Custom Header

```bash
python3 dirsearch.py \
  -u https://example.com \
  --auth "YOUR_TOKEN" \
  --auth-type bearer \
  -H "Accept: application/json"
```

### Example: Client Certificate and Authentication

```bash
python3 dirsearch.py \
  -u https://example.com \
  --cert-file client.crt \
  --key-file client.key \
  --auth "testuser:testpassword" \
  --auth-type basic
```

Use only the authentication mechanisms required by the target application.

## 10. User-Agent Configuration

The User-Agent identifies the client making an HTTP request.

### 10.1 Custom User-Agent

Option:

```text
--user-agent
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --user-agent "Mozilla/5.0 CustomTestClient/1.0"
```

### 10.2 Random User-Agent

Option:

```text
--random-agent
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --random-agent
```

This selects a random User-Agent for each request.

### Comparison

| Option | Behavior |
|---|---|
| `--user-agent` | Uses a specified User-Agent |
| `--random-agent` | Randomizes the User-Agent for requests |

User-Agent changes do not provide authentication or guarantee that a request will bypass security controls.

## 11. Troubleshooting

### 11.1 Authentication Always Fails

Possible causes:

- Incorrect credentials.
- Unsupported authentication type.
- Expired token.
- Missing required headers.
- Incorrect authentication scope.

Check the authentication mechanism required by the application.

### 11.2 Redirected to the Login Page

Possible causes:

- Expired session cookie.
- Invalid session.
- Missing authentication token.
- Application-specific access restrictions.

Verify the session independently before scanning.

### 11.3 Authenticated Requests Return Unexpected Results

Possible causes:

- The application requires additional headers.
- The supplied cookie belongs to another domain.
- The account does not have sufficient permissions.
- A CSRF token is required.
- The server returns a different response based on the HTTP method.

Compare a known authorized browser request with the configured Dirsearch request.

### 11.4 Certificate Authentication Fails

Check:

- Certificate file path.
- Private key file path.
- Certificate and key correspondence.
- Certificate validity.
- Server trust configuration.

### 11.5 Sensitive Credentials Appear in Command History

Credentials supplied directly on the command line may be stored in shell history or exposed through process inspection.

Use dedicated test credentials and follow your environment's secret-handling procedures. Avoid placing real credentials in scripts or public repositories.

## 12. Quick Reference

```bash
# Custom header
python3 dirsearch.py -u https://example.com \
  -H "Accept: application/json"

# Multiple headers
python3 dirsearch.py -u https://example.com \
  -H "Accept: application/json" \
  -H "Cache-Control: no-cache"

# Headers from a file
python3 dirsearch.py -u https://example.com \
  --headers-file headers.txt

# Cookie
python3 dirsearch.py -u https://example.com \
  --cookie "SESSIONID=abc123"

# Basic authentication
python3 dirsearch.py -u https://example.com \
  --auth "username:password" \
  --auth-type basic

# Digest authentication
python3 dirsearch.py -u https://example.com \
  --auth "username:password" \
  --auth-type digest

# Bearer authentication
python3 dirsearch.py -u https://example.com \
  --auth "YOUR_TOKEN" \
  --auth-type bearer

# NTLM authentication
python3 dirsearch.py -u https://example.com \
  --auth "username:password" \
  --auth-type ntlm

# JWT authentication
python3 dirsearch.py -u https://example.com \
  --auth "YOUR_JWT_TOKEN" \
  --auth-type jwt

# Client certificate
python3 dirsearch.py -u https://example.com \
  --cert-file client.crt \
  --key-file client.key

# Custom User-Agent
python3 dirsearch.py -u https://example.com \
  --user-agent "CustomTestClient/1.0"

# Random User-Agent
python3 dirsearch.py -u https://example.com \
  --random-agent
```

## 13. Security Considerations

- Only use credentials provided for authorized testing.
- Never commit real passwords, tokens, cookies, or private keys to Git.
- Use HTTPS when transmitting sensitive credentials.
- Avoid sharing terminal output containing authentication information.
- Use dedicated test accounts instead of personal or production accounts.
- Verify that authentication succeeded before interpreting discovered paths as authenticated content.
- Treat session cookies and bearer tokens as secrets.

## 14. Important Notes

- Headers modify request metadata.
- Cookies commonly maintain application sessions.
- Authentication options provide credentials through supported mechanisms.
- Client certificates are used for certificate-based client authentication.
- User-Agent configuration changes the client identification string.
- Authentication requirements vary between applications.
- The installed Dirsearch version's complete help output is the authoritative reference for available options.

## 15. Official References

- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>