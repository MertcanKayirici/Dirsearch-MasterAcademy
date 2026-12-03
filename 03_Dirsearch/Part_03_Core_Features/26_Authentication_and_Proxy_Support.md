

# 26. Authentication and Proxy Support

## Overview

Web applications often restrict access to certain resources through authentication mechanisms. Network environments may also require requests to pass through a proxy server.

Dirsearch supports authentication and proxy configuration through several command-line options:

**Authentication:**
- `--auth`
- `--auth-type`

**Proxy configuration:**
- `-p` / `--proxy`
- `--proxies-file`
- `--proxy-auth`
- `--replay-proxy`

This lesson covers:

- HTTP authentication methods.
- Basic, Digest, Bearer, NTLM, and JWT authentication types.
- Supplying credentials to Dirsearch.
- Configuring HTTP and SOCKS proxies.
- Using multiple proxies.
- Understanding proxy authentication.
- Using an intercepting proxy during authorized testing.

> **Lab safety:** Use dedicated test accounts and authorized targets. Never use credentials or proxy infrastructure belonging to other people without permission.

## 1. Understanding HTTP Authentication

Authentication is the process of verifying the identity of a user or client.

A web application may require authentication before allowing access to protected resources.

For example:

```text
Public resources:
http://127.0.0.1:8080/

Protected resources:
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/dashboard/
```

An unauthenticated request might receive:

```http
HTTP/1.1 401 Unauthorized
```

After successful authentication, the application may return the requested resource.

Authentication can therefore affect the results of content discovery.

## 2. Authentication Options in Dirsearch

Dirsearch provides two primary options:

```bash
--auth
```

and:

```bash
--auth-type
```

### `--auth`

This option supplies authentication credentials.

### `--auth-type`

This option specifies the authentication mechanism.

The current documented authentication types include:

| Authentication type | Description |
|---|---|
| `basic` | HTTP Basic Authentication |
| `digest` | HTTP Digest Authentication |
| `bearer` | Bearer token authentication |
| `ntlm` | NT LAN Manager authentication |
| `jwt` | JSON Web Token authentication |

The authentication mechanism must match what the target application or server expects.

## 3. HTTP Basic Authentication

Basic Authentication is an HTTP authentication scheme that uses a username and password.

The credentials are represented using Base64 encoding in the HTTP Authorization header.

Example:

```http
Authorization: Basic YWRtaW46cGFzc3dvcmQ=
```

Base64 is encoding, not encryption. Basic Authentication should therefore be used over HTTPS to protect credentials in transit.

### Dirsearch example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth admin:LAB_PASSWORD \
  --auth-type basic
```

In this example:

- `admin` is the test username.
- `LAB_PASSWORD` is the test password.
- `basic` selects HTTP Basic Authentication.

Use this method only with credentials created for your authorized lab.

## 4. HTTP Digest Authentication

Digest Authentication is another HTTP authentication scheme.

Unlike Basic Authentication, Digest uses a challenge-response mechanism.

A simplified exchange looks like this:

```text
Client                         Server
  |                              |
  |------ Request -------------->|
  |                              |
  |<----- Authentication --------|
  |       Challenge              |
  |                              |
  |------ Digest Response ------>|
  |                              |
  |<----- Protected Resource ----|
```

The server provides an authentication challenge. The client then calculates a response using the challenge and authentication information.

### Dirsearch example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth admin:LAB_PASSWORD \
  --auth-type digest
```

Digest Authentication is supported when the target server uses a compatible Digest Authentication implementation.

## 5. Bearer Token Authentication

Bearer Authentication uses a token to authorize requests.

A common example is an API that expects an access token.

The HTTP request may contain:

```http
Authorization: Bearer LAB_ACCESS_TOKEN
```

The server validates the token and determines whether the request is authorized.

### Dirsearch example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth LAB_ACCESS_TOKEN \
  --auth-type bearer
```

Unlike Basic Authentication, this example supplies a token rather than a username and password.

### When is Bearer Authentication useful?

Bearer tokens are commonly used in:

- REST APIs.
- Application authentication systems.
- Service-to-service communication.
- Protected API endpoints.

A token may contain permissions, expiration information, or an identifier that the server uses to validate access.

Treat bearer tokens as sensitive credentials.

## 6. NTLM Authentication

NTLM is a challenge-response authentication protocol commonly associated with Windows environments.

It is often encountered in enterprise networks and applications integrated with Windows authentication.

A simplified authentication exchange:

```text
Client                         Server
  |                              |
  |------ Negotiate ------------>|
  |                              |
  |<----- Challenge -------------|
  |                              |
  |------ Authenticate --------->|
  |                              |
  |<----- Access Result ---------|
```

Dirsearch supports NTLM through:

```bash
--auth-type ntlm
```

### Example

```bash
python3 dirsearch.py \
  -u https://target.example \
  --request-backend native \
  --auth 'DOMAIN\username:LAB_PASSWORD' \
  --auth-type ntlm
```

The example uses a placeholder domain, username, and password.

The current documentation describes the native request backend's connection-bound NTLMv2 exchange and TLS channel binding behavior for HTTPS targets.

NTLM credentials may be provided in formats such as:

```text
DOMAIN\username
username@domain
username
```

The exact credential syntax depends on the environment.

**Important:** The documented native-backend NTLM workflow uses `--request-backend native`. Do not assume every request backend supports identical NTLM behavior.

## 7. JWT Authentication

JWT stands for JSON Web Token.

A JWT is a token format commonly used to carry claims between an application and a client.

A JWT commonly consists of three Base64URL-encoded sections:

```text
HEADER.PAYLOAD.SIGNATURE
```

For example:

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyIn0.LAB_SIGNATURE
```

This is an illustrative placeholder, not a valid authentication token.

### Dirsearch example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth LAB_JWT_TOKEN \
  --auth-type jwt
```

JWT authentication is different from simply adding an arbitrary Authorization header.

The authentication type tells Dirsearch which supported authentication mechanism to use.

## 8. Comparing Authentication Types

| Type | Credential example | Typical environment |
|---|---|---|
| Basic | `username:password` | HTTP Basic-protected resources |
| Digest | `username:password` | Digest-protected resources |
| Bearer | Access token | APIs and token-based systems |
| NTLM | Domain credentials | Windows-integrated environments |
| JWT | JWT token | JWT-based authentication systems |

The correct authentication type depends on the target.

Do not assume that changing the authentication type will make invalid credentials work.

## 9. Understanding Proxy Servers

A proxy server acts as an intermediary between a client and a destination server.

Without a proxy:

```text
Dirsearch --------------------> Target
```

With a proxy:

```text
Dirsearch --------> Proxy --------> Target
```

A proxy can be useful for:

- Inspecting HTTP requests.
- Debugging application behavior.
- Testing through an approved network gateway.
- Reproducing requests in a controlled environment.
- Routing traffic through an authorized testing proxy.

Dirsearch supports HTTP and SOCKS proxies.

## 10. Configuring a Single Proxy

Dirsearch provides:

```bash
-p
```

or:

```bash
--proxy
```

**Basic syntax:**

```bash
--proxy PROXY_URL
```

### HTTP proxy example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxy http://127.0.0.1:8888
```

This sends requests through the configured HTTP proxy.

### SOCKS5 proxy example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxy socks5://127.0.0.1:9050
```

The proxy URL identifies the proxy protocol, address, and port.

### Supported proxy types

Dirsearch documentation describes support for:

- HTTP proxies.
- SOCKS4.
- SOCKS4a.
- SOCKS5.
- SOCKS5h.

Support varies by request backend.

| Request backend | Documented SOCKS support |
|---|---|
| Async | SOCKS5 and SOCKS5h |
| Threaded Python | SOCKS4, SOCKS4a, SOCKS5, SOCKS5h |
| Native | SOCKS4, SOCKS4a, SOCKS5, SOCKS5h |

The native backend also supports username/password proxy authentication for HTTP(S) and SOCKS5.

SOCKS4 defines a user ID rather than the username/password authentication mechanism used by SOCKS5.

## 11. Using Multiple Proxies

Instead of specifying a single proxy, Dirsearch can load proxy servers from a file.

Use:

```bash
--proxies-file
```

Create a file named `proxies.txt`:

```text
http://127.0.0.1:8888
socks5://127.0.0.1:9050
http://127.0.0.1:8081
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxies-file proxies.txt
```

Dirsearch can use the configured proxy list during scanning.

The official usage documentation also discusses proxy randomization as an option when working with request-limited environments.

However, proxy rotation does not grant permission to bypass access controls or rate limits. Respect the target's testing rules and traffic limits.

## 12. Proxy Authentication

Some proxy servers require credentials before allowing clients to use them.

Dirsearch provides:

```bash
--proxy-auth
```

This option supplies proxy authentication credentials.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxy http://127.0.0.1:8888 \
  --proxy-auth LAB_USER:LAB_PASSWORD
```

There are two separate authentication contexts:

| Option | Authenticates with |
|---|---|
| `--auth` | The destination application or server |
| `--proxy-auth` | The proxy server |

Do not confuse these options.

A valid destination credential does not automatically authenticate you to the proxy, and proxy credentials do not authenticate you to the destination application.

## 13. Replay Proxy

Dirsearch also provides:

```bash
--replay-proxy
```

This option specifies a proxy used to replay requests for discovered paths.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --replay-proxy http://127.0.0.1:8888
```

This is useful when you want to inspect requests associated with discovered paths through an additional proxy workflow.

It is distinct from `--proxy`, which configures the proxy used for the scan itself.

## 14. Authentication and Proxy Together

Authentication and proxy configuration can be combined.

Example:

```bash
python3 dirsearch.py \
  -u https://target.example \
  --auth LAB_ACCESS_TOKEN \
  --auth-type bearer \
  --proxy http://127.0.0.1:8888
```

This configuration:

1. Sets the target.
2. Supplies a Bearer token.
3. Selects Bearer authentication.
4. Routes requests through the configured proxy.

The proxy controls the network route, while the authentication option supplies credentials for the destination.

## 15. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Optional local proxy:

```text
http://127.0.0.1:8888
```

Use a local application with authentication enabled and an intercepting proxy such as Burp Suite or OWASP ZAP.

### Exercise 1 — Basic Authentication

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth admin:LAB_PASSWORD \
  --auth-type basic
```

Tasks:

1. Identify the authentication type.
2. Explain the purpose of `--auth`.
3. Explain why Basic Authentication should be protected with HTTPS.

### Exercise 2 — Bearer Authentication

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth LAB_ACCESS_TOKEN \
  --auth-type bearer
```

Tasks:

1. Identify the supplied credential.
2. Explain how Bearer authentication works.
3. Describe why access tokens must be protected.

### Exercise 3 — Proxy Configuration

Start your local intercepting proxy and configure its listener on port `8888`.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxy http://127.0.0.1:8888
```

Tasks:

1. Identify the proxy address.
2. Inspect the requests in your proxy.
3. Explain how the proxy fits into the request path.

### Exercise 4 — Multiple Proxies

Create `proxies.txt`:

```text
http://127.0.0.1:8888
http://127.0.0.1:8081
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --proxies-file proxies.txt
```

Tasks:

1. Explain what the proxy file contains.
2. Identify the option used to load it.
3. Explain why every listed proxy must be available and authorized.

### Exercise 5 — Separate Authentication Contexts

Consider this command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --auth admin:LAB_PASSWORD \
  --auth-type basic \
  --proxy http://127.0.0.1:8888 \
  --proxy-auth PROXY_USER:PROXY_PASSWORD
```

Tasks:

1. Identify the destination authentication credentials.
2. Identify the proxy authentication credentials.
3. Explain why these credentials serve different purposes.

## 16. Knowledge Check

**Question 1**

Which option supplies destination authentication credentials?

A. `--proxy-auth`

B. `--auth`

C. `--proxy`

D. `--proxies-file`

**Question 2**

Which option selects the authentication mechanism?

A. `--auth-type`

B. `--user-agent`

C. `--cookie`

D. `--headers-file`

**Question 3**

Which of the following is a documented authentication type?

A. `basic`

B. `ftp`

C. `ssh`

D. `smtp`

**Question 4**

Which option configures a single proxy?

A. `--proxy-auth`

B. `--proxies-file`

C. `--proxy`

D. `--replay-proxy`

**Question 5**

Which option loads multiple proxy servers from a file?

A. `--headers-file`

B. `--proxies-file`

C. `--data-file`

D. `--auth-file`

**Question 6**

What is the purpose of `--proxy-auth`?

A. Authenticate with the destination application.

B. Authenticate with the proxy server.

C. Select the authentication type.

D. Configure a JWT token.

**Question 7**

What is the difference between `--proxy` and `--replay-proxy`?

A. They are identical.

B. `--proxy` configures the scan proxy, while `--replay-proxy` specifies a proxy for replaying requests associated with discovered paths.

C. `--replay-proxy` selects the target URL.

D. `--proxy` configures HTTP authentication.

## 17. Answer Key

1. **B** — `--auth` supplies destination authentication credentials.
2. **A** — `--auth-type` selects the authentication mechanism.
3. **A** — Basic is a supported authentication type.
4. **C** — `--proxy` configures a single proxy.
5. **B** — `--proxies-file` loads a list of proxy servers.
6. **B** — `--proxy-auth` supplies proxy authentication credentials.
7. **B** — The options have different proxy roles.

## 18. Key Takeaways

- Authentication controls access to protected application resources.
- `--auth` supplies destination credentials.
- `--auth-type` selects the authentication mechanism.
- Supported authentication types include Basic, Digest, Bearer, NTLM, and JWT.
- `--proxy` configures a single HTTP or SOCKS proxy.
- `--proxies-file` loads multiple proxy servers.
- `--proxy-auth` supplies proxy credentials.
- `--replay-proxy` is separate from the scan proxy.
- Proxy support and authentication behavior can vary by request backend.
- Credentials and tokens must be protected.

## 19. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

