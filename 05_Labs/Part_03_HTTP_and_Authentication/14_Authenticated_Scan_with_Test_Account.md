# Lab 14 — Authenticated Scan with Test Account

## 1. Lab Overview

In this lab, you will perform authenticated content discovery using a dedicated test account.

Some web applications expose different resources depending on the user's authentication state. An unauthenticated scan may reveal public pages, while an authenticated scan may discover additional resources available only to logged-in users.

You will build a local training application with a simple login workflow, obtain a session cookie, and use that cookie with Dirsearch.

You will practice:

- Understanding authenticated content discovery.
- Working with a dedicated test account.
- Obtaining a session cookie after login.
- Verifying authenticated access.
- Performing authenticated and unauthenticated scans.
- Comparing discovery results.
- Documenting access differences.
- Handling test credentials and session data securely.

**Difficulty:** Intermediate

**Estimated Time:** 45–60 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 11 — HTTP Method Selection
- Lab 12 — Custom Headers
- Lab 13 — Cookie-Based Authentication

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why authenticated content discovery is necessary.
2. Use a dedicated test account for an assessment.
3. Obtain a session cookie through a login request.
4. Verify that the session grants authenticated access.
5. Configure Dirsearch with an authenticated session.
6. Compare authenticated and unauthenticated scan results.
7. Identify resources available only to authenticated users.
8. Document authentication-related findings.
9. Protect credentials and session cookies during testing.

---

## 3. Understanding Authenticated Content Discovery

A web application may expose different resources depending on the user's authentication state.

Consider the following example:

```text
Web Application
│
├── Public Resources
│   ├── /
│   ├── /about/
│   └── /contact/
│
├── Authenticated Resources
│   ├── /dashboard/
│   ├── /profile/
│   └── /settings/
│
└── Restricted Resources
    ├── /admin/
    └── /management/
```

An unauthenticated user may access public resources but receive an authentication error when requesting protected resources.

After logging in, the application issues a session cookie.

That cookie allows subsequent requests to be associated with the authenticated session.

### 3.1 Unauthenticated Request

```http
GET /dashboard/ HTTP/1.1
Host: example.local
```

Possible response:

```http
HTTP/1.1 401 Unauthorized
```

### 3.2 Authenticated Request

```http
GET /dashboard/ HTTP/1.1
Host: example.local
Cookie: session_id=training123
```

Possible response:

```http
HTTP/1.1 200 OK
```

The difference is the authentication state associated with the request.

### Important

Authenticated content discovery does not mean bypassing authentication.

You must obtain access through an authorized account and use the session information provided by the application.

---

## 4. Prepare the Local Training Application

For this lab, create a small Python HTTP application.

It will provide:

- A login endpoint.
- A dedicated training account.
- A session cookie.
- Public resources.
- Authenticated resources.
- A restricted administrative endpoint.

The application uses predefined training credentials and an in-memory session.

**Training account:**

| Field | Value |
|---|---|
| Username | `student` |
| Password | `LabPassword123!` |
| Session cookie | `session_id` |

These credentials are intentionally created for this local exercise. Do not reuse them on real services.

### 4.1 Create the Server

Create:

```text
~/dirsearch-labs/auth_server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import parse_qs
from http.cookies import SimpleCookie
import secrets


USERNAME = "student"
PASSWORD = "LabPassword123!"

sessions = {}


class AuthTrainingHandler(BaseHTTPRequestHandler):

    def get_session(self):
        cookie_header = self.headers.get("Cookie", "")

        cookies = SimpleCookie()
        cookies.load(cookie_header)

        session_cookie = cookies.get("session_id")

        if not session_cookie:
            return None

        return sessions.get(session_cookie.value)

    def send_text(self, status, message, headers=None):

        self.send_response(status)

        self.send_header(
            "Content-Type",
            "text/plain; charset=utf-8"
        )

        self.send_header(
            "Content-Length",
            str(len(message))
        )

        if headers:
            for name, value in headers:
                self.send_header(name, value)

        self.end_headers()
        self.wfile.write(message)

    def do_GET(self):

        if self.path == "/":

            self.send_text(
                200,
                b"Public training homepage"
            )

        elif self.path == "/about/":

            self.send_text(
                200,
                b"About the training application"
            )

        elif self.path == "/login/":

            self.send_text(
                200,
                b"Submit POST credentials to /login/"
            )

        elif self.path == "/dashboard/":

            user = self.get_session()

            if user:
                self.send_text(
                    200,
                    b"Authenticated dashboard"
                )
            else:
                self.send_text(
                    401,
                    b"Authentication required"
                )

        elif self.path == "/profile/":

            user = self.get_session()

            if user:
                self.send_text(
                    200,
                    b"Authenticated profile"
                )
            else:
                self.send_text(
                    401,
                    b"Authentication required"
                )

        elif self.path == "/settings/":

            user = self.get_session()

            if user:
                self.send_text(
                    200,
                    b"Authenticated settings"
                )
            else:
                self.send_text(
                    401,
                    b"Authentication required"
                )

        elif self.path == "/admin/":

            user = self.get_session()

            if user == "admin":
                self.send_text(
                    200,
                    b"Administrative training area"
                )
            else:
                self.send_text(
                    403,
                    b"Administrative access required"
                )

        else:

            self.send_text(
                404,
                b"Not Found"
            )

    def do_POST(self):

        if self.path != "/login/":
            self.send_text(404, b"Not Found")
            return

        content_length = int(
            self.headers.get("Content-Length", 0)
        )

        body = self.rfile.read(content_length).decode(
            "utf-8",
            errors="replace"
        )

        form = parse_qs(body)

        username = form.get("username", [""])[0]
        password = form.get("password", [""])[0]

        if username == USERNAME and password == PASSWORD:

            session_id = secrets.token_urlsafe(24)
            sessions[session_id] = "student"

            self.send_text(
                200,
                b"Login successful",
                headers=[
                    (
                        "Set-Cookie",
                        f"session_id={session_id}; Path=/; HttpOnly; SameSite=Lax"
                    )
                ]
            )

        else:

            self.send_text(
                401,
                b"Invalid username or password"
            )

    def do_HEAD(self):

        if self.path == "/":
            self.send_response(200)
        elif self.path in (
            "/about/",
            "/login/",
            "/dashboard/",
            "/profile/",
            "/settings/",
            "/admin/"
        ):
            self.send_response(200)
        else:
            self.send_response(404)

        self.end_headers()

    def log_message(self, format, *args):
        return


server = HTTPServer(
    ("127.0.0.1", 8004),
    AuthTrainingHandler
)

print("Authenticated Training Application")
print("URL: http://127.0.0.1:8004")
print("Username: student")
print("Password: LabPassword123!")

server.serve_forever()
```

### 4.2 Start the Server

```bash
python3 ~/dirsearch-labs/auth_server.py
```

Expected startup message:

```text
Authenticated Training Application
URL: http://127.0.0.1:8004
Username: student
Password: LabPassword123!
```

Keep the server running.

---

## 5. Create a Login Session

The application accepts a POST request to:

```text
/login/
```

The request body must contain:

```text
username=student&password=LabPassword123!
```

### 5.1 Login with curl

Run:

```bash
curl -i \
  -X POST \
  -d "username=student&password=LabPassword123!" \
  http://127.0.0.1:8004/login/
```

Expected response:

```http
HTTP/1.0 200 OK
Content-Type: text/plain; charset=utf-8
Set-Cookie: session_id=GENERATED_SESSION_VALUE; Path=/; HttpOnly; SameSite=Lax

Login successful
```

The session value is generated dynamically.

Your actual response will contain a different value.

### 5.2 Save the Session Cookie

Use curl's cookie jar:

```bash
curl -i \
  -c ~/dirsearch-labs/auth-cookies.txt \
  -X POST \
  -d "username=student&password=LabPassword123!" \
  http://127.0.0.1:8004/login/
```

This saves the received cookie.

Inspect the file:

```bash
cat ~/dirsearch-labs/auth-cookies.txt
```

The file contains the cookie information returned by the training application.

### Important

The session is stored in the server's memory.

If you restart the training server, its session store is cleared and previously issued session cookies will no longer work.

---

## 6. Verify Authenticated Access

Before starting a Dirsearch scan, confirm that the session works.

### 6.1 Request Without Authentication

```bash
curl -i http://127.0.0.1:8004/dashboard/
```

Expected response:

```http
HTTP/1.0 401 Unauthorized

Authentication required
```

### 6.2 Request With the Saved Cookie

```bash
curl -i \
  -b ~/dirsearch-labs/auth-cookies.txt \
  http://127.0.0.1:8004/dashboard/
```

Expected response:

```http
HTTP/1.0 200 OK

Authenticated dashboard
```

The `-b` option tells curl to send cookies from the specified cookie jar.

### 6.3 Verify Other Authenticated Resources

```bash
curl -i \
  -b ~/dirsearch-labs/auth-cookies.txt \
  http://127.0.0.1:8004/profile/
```

```bash
curl -i \
  -b ~/dirsearch-labs/auth-cookies.txt \
  http://127.0.0.1:8004/settings/
```

Both endpoints should return authenticated responses.

### 6.4 Test the Administrative Endpoint

```bash
curl -i \
  -b ~/dirsearch-labs/auth-cookies.txt \
  http://127.0.0.1:8004/admin/
```

Expected response:

```http
HTTP/1.0 403 Forbidden

Administrative access required
```

The training account is authenticated but does not have administrative privileges.

This demonstrates the difference between authentication and authorization.

| Concept | Meaning |
|---|---|
| Authentication | Determines who the user is |
| Authorization | Determines what the user is allowed to access |

---

## 7. Prepare the Discovery Wordlist

Create:

```text
~/dirsearch-labs/auth-wordlist.txt
```

Add:

```text
about/
login/
dashboard/
profile/
settings/
admin/
reports/
api/
```

This dictionary contains:

- Public paths.
- Authentication-related paths.
- Authenticated application paths.
- A restricted administrative path.
- Candidates that do not exist.

The same wordlist will be used for both scans.

This makes the comparison more meaningful.

---

## 8. Perform an Unauthenticated Scan

Navigate to Dirsearch:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8004/ \
  -w ~/dirsearch-labs/auth-wordlist.txt
```

Review the results.

Expected application behavior:

| Candidate | Expected Response |
|---|---|
| `/about/` | 200 |
| `/login/` | 200 |
| `/dashboard/` | 401 |
| `/profile/` | 401 |
| `/settings/` | 401 |
| `/admin/` | 403 |
| `/reports/` | 404 |
| `/api/` | 404 |

Dirsearch's displayed results depend on its active status filters.

### Observation

The application contains authenticated endpoints, but unauthenticated requests cannot access their protected content.

Record the endpoints that require authentication.

---

## 9. Perform an Authenticated Scan

Now repeat the scan using the session cookie.

First, inspect the cookie file and identify the session value.

```bash
cat ~/dirsearch-labs/auth-cookies.txt
```

Then configure Dirsearch:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8004/ \
  -w ~/dirsearch-labs/auth-wordlist.txt \
  --cookie "session_id=YOUR_GENERATED_SESSION_VALUE"
```

Replace the placeholder with the actual session value returned by your local application.

Dirsearch will send the cookie with its requests.

### Expected Application Behavior

| Candidate | Expected Response |
|---|---|
| `/about/` | 200 |
| `/login/` | 200 |
| `/dashboard/` | 200 |
| `/profile/` | 200 |
| `/settings/` | 200 |
| `/admin/` | 403 |
| `/reports/` | 404 |
| `/api/` | 404 |

The authenticated session allows access to the dashboard, profile, and settings endpoints.

The administrative endpoint remains restricted because the test account does not have administrative privileges.

---

## 10. Compare Authenticated and Unauthenticated Results

The most important part of this lab is comparing both scans.

Use the same:

- Target URL.
- Wordlist.
- HTTP method.
- Dirsearch configuration.

Change only the authentication state.

### Comparison Table

| Endpoint | Unauthenticated | Authenticated |
|---|---:|---:|
| `/about/` | 200 | 200 |
| `/login/` | 200 | 200 |
| `/dashboard/` | 401 | 200 |
| `/profile/` | 401 | 200 |
| `/settings/` | 401 | 200 |
| `/admin/` | 403 | 403 |
| `/reports/` | 404 | 404 |
| `/api/` | 404 | 404 |

### Analysis

The comparison demonstrates three important cases.

**Case 1 — Public Resources**

The resources remain accessible regardless of authentication.

**Case 2 — Authenticated Resources**

The application returns `401` without a valid session and `200` with the training session.

**Case 3 — Restricted Resources**

The application recognizes the authenticated user but still denies access to the administrative endpoint.

### Key Lesson

Authentication does not automatically grant access to every resource.

Content discovery should consider both the authentication state and the authorization level of the account being used.

---

## 11. Document Your Findings

A useful assessment report should distinguish between resources that are:

- Publicly accessible.
- Available to authenticated users.
- Restricted by authorization.
- Not found.

Example:

```markdown
# Authenticated Content Discovery Report

## Target

http://127.0.0.1:8004/

## Authentication

Test account:
- Username: student
- Authentication: Session cookie

## Findings

| Endpoint | Unauthenticated | Authenticated |
|---|---:|---:|
| /about/ | 200 | 200 |
| /dashboard/ | 401 | 200 |
| /profile/ | 401 | 200 |
| /settings/ | 401 | 200 |
| /admin/ | 403 | 403 |

## Observations

- Public endpoints are accessible without authentication.
- Dashboard, profile, and settings require authentication.
- The test account cannot access the administrative endpoint.

## Conclusion

Authenticated scanning revealed resources that were not accessible
to unauthenticated requests.

No administrative access was obtained.
```

Do not include actual session cookie values in reports.

---

## 12. Security Considerations

Authenticated scanning requires additional care because session cookies can provide access to user accounts.

Follow these practices:

### Use Dedicated Test Accounts

Use an account created specifically for the assessment.

Avoid using personal accounts or accounts containing real user data.

### Protect Session Cookies

Session cookies should be treated as credentials.

Do not:

- Commit cookies to Git.
- Include session values in public reports.
- Share cookies through insecure channels.
- Leave temporary session files in public directories.

### Respect Account Permissions

An authenticated test account may have limited permissions.

Do not attempt to obtain higher privileges unless that activity is explicitly included in the authorized assessment scope.

### Handle Session Expiration

Sessions may expire during long-running scans.

If a scan begins returning authentication errors, verify whether the session is still valid before interpreting the results.

### Keep the Test Environment Isolated

This lab uses a local application bound to:

```text
127.0.0.1
```

Keep the exercise within your local environment.

---

## 13. Common Mistakes

| Mistake | Explanation |
|---|---|
| Using an incorrect session value | The server rejects the session |
| Restarting the training server | In-memory sessions are cleared |
| Forgetting `--cookie` | Dirsearch sends unauthenticated requests |
| Comparing different wordlists | Results may not be directly comparable |
| Confusing authentication with authorization | An authenticated user may still receive `403` |
| Treating `401` as proof of a missing endpoint | The resource may exist but require authentication |
| Exposing session cookies | Another person may reuse the session |
| Ignoring session expiration | Authentication may stop working during the scan |
| Assuming Dirsearch automatically logs in | This exercise obtains a session separately and supplies it to Dirsearch |

---

## 14. Practical Tasks

### Task 1 — Prepare the Training Application

- [ ] Create `auth_server.py`.
- [ ] Start the local server.
- [ ] Confirm that the application is available on port `8004`.
- [ ] Identify the training account credentials.

### Task 2 — Obtain an Authenticated Session

- [ ] Submit the login request using curl.
- [ ] Inspect the `Set-Cookie` response header.
- [ ] Save the session using a cookie jar.
- [ ] Inspect the saved cookie file.

### Task 3 — Verify Authentication

- [ ] Request `/dashboard/` without a cookie.
- [ ] Request `/dashboard/` with a cookie.
- [ ] Test `/profile/`.
- [ ] Test `/settings/`.
- [ ] Test `/admin/`.
- [ ] Explain why `/admin/` remains restricted.

### Task 4 — Perform Unauthenticated Discovery

- [ ] Create `auth-wordlist.txt`.
- [ ] Run Dirsearch without authentication.
- [ ] Record the observed responses.
- [ ] Identify protected endpoints.

### Task 5 — Perform Authenticated Discovery

- [ ] Reuse the same target and wordlist.
- [ ] Add the valid session cookie.
- [ ] Run the authenticated scan.
- [ ] Record the observed responses.
- [ ] Compare both scans.

### Task 6 — Document the Results

- [ ] Create a comparison table.
- [ ] Identify public resources.
- [ ] Identify authenticated resources.
- [ ] Identify restricted resources.
- [ ] Write a short assessment conclusion.
- [ ] Ensure that no session values appear in the report.

---

## 15. Knowledge Check

1. What is authenticated content discovery?
2. Why should you use a dedicated test account?
3. How does the application issue a session cookie?
4. How do you save a session cookie using curl?
5. Which Dirsearch option sends the session cookie?
6. What is the difference between authentication and authorization?
7. Why does `/admin/` return `403` for the training account?
8. Why should both scans use the same wordlist?
9. What does a `401` response indicate in this training application?
10. Why should session cookies be excluded from public reports?
11. What happens to the training sessions when the server restarts?
12. Why should authenticated and unauthenticated results be analyzed separately?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You have created the local authenticated training application.
- You have logged in using the dedicated test account.
- You have obtained a valid session cookie.
- You have verified authenticated access with curl.
- You have performed an unauthenticated Dirsearch scan.
- You have performed an authenticated Dirsearch scan.
- You have compared both sets of results.
- You understand the difference between authentication and authorization.
- You have documented the findings without exposing session data.

**Expected Result:** You can perform authenticated content discovery using a dedicated test account and explain how authentication changes the resources visible to Dirsearch.

---

## 17. Next Lab

**Lab 15 — Raw Request File**

In the next lab, you will learn how to provide Dirsearch with a complete HTTP request stored in a file.

You will explore:

- The structure of a raw HTTP request.
- The `--raw` option.
- Request lines and headers.
- Request body handling.
- The difference between `--raw` and `--data-file`.
- Reproducing requests from an authorized test environment.

---

## 18. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>