# Lab 13 — Cookie-Based Authentication

## 1. Lab Overview

In this lab, you will learn how web applications use HTTP cookies to maintain user sessions and how Dirsearch can send cookies with its HTTP requests.

Many web applications require users to authenticate before accessing certain pages. After a successful login, the application may issue a session cookie that identifies the authenticated session.

Dirsearch supports cookie-based request configuration through the `--cookie` option.

You will practice:

- Understanding HTTP cookies.
- Understanding session-based authentication.
- Identifying cookies in HTTP responses.
- Sending cookies with Dirsearch.
- Using the `--cookie` option.
- Comparing authenticated and unauthenticated requests.
- Handling session cookies securely.

**Difficulty:** Intermediate

**Estimated Time:** 35–50 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 11 — HTTP Method Selection
- Lab 12 — Custom Headers
- Basic understanding of HTTP requests and responses

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain how HTTP cookies work.
2. Describe the relationship between cookies and sessions.
3. Identify a `Set-Cookie` response header.
4. Send cookies using the `--cookie` option.
5. Compare authenticated and unauthenticated requests.
6. Understand session expiration and invalidation.
7. Recognize common cookie configuration mistakes.
8. Protect session values during security assessments.

---

## 3. Understanding HTTP Cookies

HTTP is a stateless protocol.

This means that individual HTTP requests are independent by default. A server does not automatically know that two requests came from the same user.

Cookies provide a mechanism for maintaining information between requests.

A server can issue a cookie through the `Set-Cookie` response header.

### 3.1 Example HTTP Response

```http
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session_id=abc123; Path=/; HttpOnly; SameSite=Lax

Login successful
```

The browser stores the cookie and sends it back to the server in subsequent requests when the cookie's scope and policies allow it.

### 3.2 Example HTTP Request

```http
GET /dashboard/ HTTP/1.1
Host: example.local
Cookie: session_id=abc123
```

The server can use the session identifier to locate the corresponding session.

### 3.3 Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| `Path` | Defines the URL path scope of the cookie |
| `Domain` | Defines the domain scope |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime in seconds |
| `Secure` | Restricts cookie transmission to secure connections |
| `HttpOnly` | Prevents JavaScript from accessing the cookie through `document.cookie` |
| `SameSite` | Controls cookie behavior in cross-site requests |

These attributes are configured by the server when issuing a cookie.

---

## 4. Understanding Session-Based Authentication

A common session authentication workflow looks like this:

```text
Client
  |
  | 1. Submit login credentials
  v
Web Application
  |
  | 2. Validate credentials
  v
Session Created
  |
  | 3. Set-Cookie response
  v
Client Stores Session Cookie
  |
  | 4. Send Cookie with Later Requests
  v
Protected Application Resources
```

The cookie commonly contains a session identifier rather than the user's password.

The server uses that identifier to associate incoming requests with an authenticated session.

### Important Distinction

A cookie is not necessarily proof of authentication.

Some cookies are used for:

- Preferences.
- Language selection.
- Shopping carts.
- Analytics.
- Session management.

The application determines whether a particular cookie represents an authenticated session.

---

## 5. Dirsearch Cookie Option

Dirsearch provides the following option:

```text
--cookie
```

It allows you to specify cookies that should be included in requests.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  --cookie "name=value"
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8003/ \
  --cookie "session_id=training123"
```

The request will include a cookie header similar to:

```http
Cookie: session_id=training123
```

You can also provide multiple cookie pairs:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8003/ \
  --cookie "session_id=training123; role=student"
```

The cookie argument uses the standard cookie name-value format.

Only use session values belonging to your own local training environment or an assessment you are explicitly authorized to perform.

---

## 6. Prepare a Local Cookie Authentication Server

You will create a small Python application that:

- Issues a session cookie.
- Accepts a predefined training session.
- Provides a protected endpoint.
- Rejects requests without a valid session.
- Displays the cookies received by the server.

### 6.1 Create the Server

Create:

```text
~/dirsearch-labs/cookie_server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.cookies import SimpleCookie


VALID_SESSION = "training123"


class CookieTrainingHandler(BaseHTTPRequestHandler):

    def get_session(self):
        cookie_header = self.headers.get("Cookie", "")

        cookies = SimpleCookie()
        cookies.load(cookie_header)

        session = cookies.get("session_id")

        if session:
            return session.value

        return None

    def do_GET(self):

        print("\n--- Incoming Request ---")
        print("Path:", self.path)
        print("Cookie:", self.headers.get("Cookie", "None"))

        if self.path == "/login/":

            self.send_response(200)

            self.send_header(
                "Set-Cookie",
                "session_id=training123; Path=/; HttpOnly; SameSite=Lax"
            )

            message = b"Training session issued"

        elif self.path == "/dashboard/":

            session = self.get_session()

            if session == VALID_SESSION:
                self.send_response(200)
                message = b"Authenticated dashboard"
            else:
                self.send_response(401)
                message = b"Authentication required"

        elif self.path == "/profile/":

            session = self.get_session()

            if session == VALID_SESSION:
                self.send_response(200)
                message = b"Authenticated profile"
            else:
                self.send_response(401)
                message = b"Authentication required"

        elif self.path == "/public/":

            self.send_response(200)
            message = b"Public training page"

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
    ("127.0.0.1", 8003),
    CookieTrainingHandler
)

print("Cookie Training Server running at:")
print("http://127.0.0.1:8003")

server.serve_forever()
```

### 6.2 Start the Server

```bash
python3 ~/dirsearch-labs/cookie_server.py
```

Expected startup message:

```text
Cookie Training Server running at:
http://127.0.0.1:8003
```

Keep the server running.

---

## 7. Obtain a Session Cookie

The local application provides a `/login/` endpoint that issues a training session cookie.

You do not need to submit credentials for this exercise.

Request the endpoint:

```bash
curl -i http://127.0.0.1:8003/login/
```

Expected response includes:

```http
HTTP/1.0 200 OK
Set-Cookie: session_id=training123; Path=/; HttpOnly; SameSite=Lax
```

The important part is:

```text
session_id=training123
```

This is the session cookie used by the training application.

### 7.1 Store the Cookie Automatically with curl

You can also use curl's cookie jar functionality:

```bash
curl -i \
  -c ~/dirsearch-labs/cookies.txt \
  http://127.0.0.1:8003/login/
```

The `-c` option saves received cookies to a file.

Inspect the file:

```bash
cat ~/dirsearch-labs/cookies.txt
```

This demonstrates how a client can store cookies received from a server.

For Dirsearch in this lab, you will provide the cookie explicitly with `--cookie`.

---

## 8. Test the Protected Endpoint Without a Cookie

First, request the protected endpoint without authentication:

```bash
curl -i http://127.0.0.1:8003/dashboard/
```

Expected response:

```http
HTTP/1.0 401 Unauthorized

Authentication required
```

The application rejects the request because no valid session cookie was provided.

Test the profile endpoint as well:

```bash
curl -i http://127.0.0.1:8003/profile/
```

It should also return an authentication error.

### Observation

The endpoints exist, but the application requires a valid session before returning their protected content.

This distinction is important during content discovery.

A response indicating that authentication is required does not mean the endpoint is missing.

---

## 9. Test the Protected Endpoint With a Cookie

Now provide the training session cookie:

```bash
curl -i \
  -H "Cookie: session_id=training123" \
  http://127.0.0.1:8003/dashboard/
```

Expected response:

```http
HTTP/1.0 200 OK

Authenticated dashboard
```

Test the profile endpoint:

```bash
curl -i \
  -H "Cookie: session_id=training123" \
  http://127.0.0.1:8003/profile/
```

Expected response:

```http
HTTP/1.0 200 OK

Authenticated profile
```

You have confirmed that the application accepts the session cookie.

---

## 10. Perform an Unauthenticated Dirsearch Scan

Create a wordlist:

```bash
cat > ~/dirsearch-labs/cookie-wordlist.txt <<'EOF'
login/
dashboard/
profile/
public/
admin/
EOF
```

Navigate to your Dirsearch directory:

```bash
cd ~/dirsearch
```

Run the scan without a cookie:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8003/ \
  -w ~/dirsearch-labs/cookie-wordlist.txt
```

Review the results.

The protected endpoints may return `401`, while public and login endpoints return their configured responses.

Dirsearch's displayed results depend on its active status filters.

### Important Observation

A protected endpoint can exist even when an unauthenticated request cannot access its content.

Do not interpret every authentication-related response as a missing resource.

---

## 11. Perform an Authenticated Dirsearch Scan

Now repeat the scan with the training cookie.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8003/ \
  -w ~/dirsearch-labs/cookie-wordlist.txt \
  --cookie "session_id=training123"
```

Dirsearch will send the session cookie with its requests.

The application should recognize the training session and return authenticated responses for:

- `/dashboard/`
- `/profile/`

The public and login endpoints remain accessible as configured.

### 11.1 Compare Both Scans

| Endpoint | Without Cookie | With Valid Cookie |
|---|---|---|
| `/login/` | 200 | 200 |
| `/dashboard/` | 401 | 200 |
| `/profile/` | 401 | 200 |
| `/public/` | 200 | 200 |
| `/admin/` | 404 | 404 |

The table describes the local server's expected responses. Dirsearch may display only responses matching its configured filters.

### 11.2 What Changed?

The target URL and wordlist remained the same.

The only change was the addition of:

```text
--cookie "session_id=training123"
```

This changed how the application processed requests to protected endpoints.

This is the central concept of cookie-based authenticated content discovery.

---

## 12. Understand Invalid and Expired Sessions

A valid session is not permanent.

Applications may invalidate sessions when:

- The user logs out.
- The session expires.
- The server invalidates the session.
- The user changes their password.
- Security policies require reauthentication.

Test an invalid session:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8003/ \
  -w ~/dirsearch-labs/cookie-wordlist.txt \
  --cookie "session_id=invalid123"
```

The protected endpoints should reject the invalid session.

The training application will return `401` for the protected routes.

### Important

A cookie can be syntactically valid but still represent an invalid session.

The server decides whether the session identifier is accepted.

---

## 13. Cookie Configuration and Security

Session cookies are sensitive authentication data.

Anyone who obtains a valid session cookie may be able to use it to access the corresponding account, depending on the application's session controls.

Follow these practices:

- Use only authorized session cookies.
- Avoid exposing cookie values in screenshots.
- Never commit real session cookies to Git.
- Do not share cookies in public reports.
- Use secure storage for assessment credentials.
- Invalidate temporary sessions after testing.
- Prefer HTTPS for real authenticated applications.

### Cookie vs Authorization Header

Cookies and authorization headers can both carry authentication-related information, but they are not interchangeable.

| Mechanism | Example |
|---|---|
| Cookie | `Cookie: session_id=training123` |
| Bearer authorization | `Authorization: Bearer YOUR_TEST_TOKEN` |
| Basic authorization | `Authorization: Basic BASE64_VALUE` |

Dirsearch provides separate options for cookie-based and HTTP authentication configuration.

This lab focuses specifically on cookies.

---

## 14. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting `--cookie` | Requests are sent without the intended session cookie |
| Using the wrong cookie name | The application may not recognize the supplied value |
| Using an expired session | The server may reject the session |
| Incorrect cookie formatting | Cookie pairs should use `name=value` syntax |
| Confusing `Set-Cookie` and `Cookie` | `Set-Cookie` is sent by the server; `Cookie` is sent by the client |
| Assuming every cookie authenticates a user | Many cookies are used for non-authentication purposes |
| Ignoring 401 responses | Protected resources may exist even when authentication fails |
| Exposing session values | Session cookies may provide access to authenticated accounts |
| Assuming curl's cookie jar is automatically used by Dirsearch | Dirsearch requires its own cookie configuration |

---

## 15. Practical Tasks

### Task 1 — Understand Cookies

- [ ] Explain the purpose of an HTTP cookie.
- [ ] Identify the difference between `Set-Cookie` and `Cookie`.
- [ ] Explain what a session identifier represents.
- [ ] Identify three common cookie attributes.

### Task 2 — Obtain a Training Session

- [ ] Start the local cookie training server.
- [ ] Request `/login/` using curl.
- [ ] Inspect the `Set-Cookie` response header.
- [ ] Identify the session cookie name and value.
- [ ] Save a cookie using curl's `-c` option.

### Task 3 — Test Authentication

- [ ] Request `/dashboard/` without a cookie.
- [ ] Observe the authentication response.
- [ ] Repeat the request with the valid training cookie.
- [ ] Compare the responses.
- [ ] Repeat the process with `/profile/`.

### Task 4 — Run Dirsearch Without Authentication

- [ ] Create `cookie-wordlist.txt`.
- [ ] Run Dirsearch without `--cookie`.
- [ ] Inspect the results.
- [ ] Identify endpoints that require authentication.

### Task 5 — Run Dirsearch With Authentication

- [ ] Repeat the scan with `--cookie`.
- [ ] Compare the results with the unauthenticated scan.
- [ ] Confirm that the protected endpoints return authenticated responses.
- [ ] Test an invalid session value.
- [ ] Explain why the server rejects the invalid session.

### Task 6 — Security Review

- [ ] Explain why session cookies are sensitive.
- [ ] Identify risks associated with exposing session values.
- [ ] Explain why authenticated scans should use dedicated test accounts.
- [ ] Explain why session expiration matters.

---

## 16. Knowledge Check

1. Why are cookies used in HTTP applications?
2. What is the purpose of the `Set-Cookie` response header?
3. Which header sends cookies from a client to a server?
4. What is a session identifier?
5. Which Dirsearch option sends cookies?
6. What is the difference between `401` and `404` in this lab?
7. Why can a protected endpoint exist even when an unauthenticated request is rejected?
8. What happens when an invalid session cookie is supplied?
9. Why should session cookies never be committed to a public repository?
10. What is the difference between cookie-based authentication and bearer-token authentication?

---

## 17. Lab Completion Criteria

This lab is complete when:

- You understand HTTP cookies and session-based authentication.
- You can identify a `Set-Cookie` response header.
- You can obtain a training session cookie.
- You can test protected endpoints with and without a cookie.
- You can use Dirsearch's `--cookie` option.
- You have compared authenticated and unauthenticated scans.
- You understand how invalid sessions affect application responses.
- You can handle session values securely.

**Expected Result:** You can configure Dirsearch to send session cookies and perform authenticated content discovery against an authorized web application.

---

## 18. Next Lab

**Lab 14 — Authenticated Scan with Test Account**

In the next lab, you will combine authentication and content discovery in a more complete workflow.

You will learn how to:

- Work with a dedicated test account.
- Obtain and verify an authenticated session.
- Prepare an authenticated scan.
- Compare authenticated and unauthenticated discovery results.
- Document access differences.
- Handle test credentials and session data securely.

---

## 19. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — Set-Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [MDN — Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cookie)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>