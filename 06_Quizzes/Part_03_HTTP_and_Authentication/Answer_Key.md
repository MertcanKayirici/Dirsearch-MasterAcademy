

# Quiz 03 — Answer Key
## Part 03: HTTP and Authentication

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 03 — HTTP and Authentication  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | C | 5 |
| 03 | A | 5 |
| 04 | B | 5 |
| 05 | A | 5 |
| 06 | A | 5 |
| 07 | A | 5 |
| 08 | B | 5 |
| 09 | A | 5 |
| 10 | A | 5 |
| 11 | A | 5 |
| 12 | B | 5 |
| 13 | A | 5 |
| 14 | A | 5 |
| 15 | A | 5 |
| 16 | A | 5 |
| 17 | A | 5 |
| 18 | A | 5 |
| 19 | A | 5 |
| 20 | A | 5 |

---

## 2. Detailed Explanations

### Question 01 — HTTP Method Argument

**Correct Answer: B**

```bash
-m
```

The `-m` argument specifies the HTTP method used for requests.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -m GET
```

### Question 02 — HTTP GET Method

**Correct Answer: C**

GET is commonly used to retrieve resources from a web server.

During content discovery, GET requests are frequently used to check whether candidate paths return accessible resources.

### Question 03 — Request Data

**Correct Answer: A**

The `-d` argument specifies request data.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -m POST -d "test=value"
```

This allows request body data to be included when testing an application that expects it.

### Question 04 — Loading Request Data from a File

**Correct Answer: B**

```bash
--data-file
```

This option loads request body data from a file.

It is useful when the request body is too large or complex to conveniently provide directly in the command line.

### Question 05 — HTTP Method Selection

**Correct Answer: A**

Different application routes may behave differently depending on the HTTP method.

For example, a route may respond to GET but reject POST, or may require a particular method to process a request.

Selecting an appropriate method helps make the assessment more representative of the application's behavior.

### Question 06 — Custom HTTP Header Argument

**Correct Answer: A**

```bash
-H
```

The `-H` argument adds a custom HTTP request header.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -H "X-Test: Academy"
```

### Question 07 — Custom Header Command

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -H "X-Test: Academy"
```

This command adds the `X-Test` header with the value `Academy`.

Headers can influence how a web application processes requests.

### Question 08 — Header Files

**Correct Answer: B**

```bash
--headers-file
```

This option loads custom HTTP headers from a file.

It is useful when several headers are required or when the same header configuration needs to be reused.

### Question 09 — HTTP Request Header

**Correct Answer: A**

```text
X-Test: Academy
```

This is a valid HTTP header consisting of a header name and value.

By contrast, `404 Not Found` is an HTTP response status, not a request header.

### Question 10 — Why Custom Headers Matter

**Correct Answer: A**

Some applications expect specific headers to process requests correctly.

Examples include:

- Custom application headers.
- Content negotiation headers.
- API-related headers.
- Headers used by application gateways.

Custom headers should reflect the requirements of the authorized testing environment.

### Question 11 — Session Cookies

**Correct Answer: A**

A session cookie commonly identifies or maintains a user's authenticated session.

The application can use the cookie to associate incoming requests with an existing session.

### Question 12 — Cookie Argument

**Correct Answer: B**

```bash
--cookie
```

This option provides a cookie value to Dirsearch.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --cookie "session=TEST_VALUE"
```

### Question 13 — Cookie-Based Scanning

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --cookie "session=TEST_VALUE"
```

The command supplies a session cookie alongside the target URL.

The application may use this cookie to recognize the request as belonging to an authenticated session.

### Question 14 — Authenticated vs. Unauthenticated Discovery

**Correct Answer: A**

Authentication can provide access to resources that are restricted to logged-in users.

An unauthenticated scan may receive redirects or access-denied responses for these resources, while an authenticated scan may reveal additional content.

### Question 15 — Session Cookie Security

**Correct Answer: A**

Session cookies should be treated as sensitive authentication credentials.

If exposed, they may allow another person to access the associated session.

Good practices include:

- Never committing real session cookies to public repositories.
- Avoiding unnecessary logging of cookie values.
- Using dedicated test accounts.
- Removing or revoking test sessions after assessments.

### Question 16 — HTTP Authentication Credentials

**Correct Answer: A**

```bash
--auth
```

The `--auth` option provides HTTP authentication credentials.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --auth "testuser:testpassword"
```

Use only credentials belonging to an authorized test account.

### Question 17 — Authentication Type

**Correct Answer: A**

```bash
--auth-type
```

This option selects the authentication type used with HTTP authentication.

The authentication mechanism must match what the target application or server supports.

### Question 18 — Raw HTTP Request

**Correct Answer: A**

```bash
--raw
```

The `--raw` option loads a raw HTTP request from a file.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --raw request.txt
```

This is useful when a request contains specific headers, cookies, or other details that need to be reproduced.

### Question 19 — Raw Request vs. Data File

**Correct Answer: A**

These options serve different purposes:

| Option | Purpose |
|---|---|
| `--raw` | Loads a complete raw HTTP request from a file |
| `--data-file` | Loads request body data from a file |

A raw request contains the HTTP request structure, while a data file supplies the request body.

### Question 20 — Authenticated Discovery

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt --cookie "session=TEST_VALUE"
```

This command combines three important configuration elements:

- `-u`: Specifies the target URL.
- `-w`: Specifies the custom wordlist.
- `--cookie`: Supplies the session cookie.

It is appropriate for an authorized local application that requires an authenticated session.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to Part 04 |
| 80–85 | Good | Review missed questions |
| 70–75 | Pass | Review weak topics |
| 50–65 | Needs Improvement | Repeat relevant lessons and labs |
| 0–45 | Insufficient | Revisit Part 03 fundamentals |

**Important:** Understanding authentication options does not mean that every authenticated application will accept the same credentials or cookie format.

---

## 4. Recommended Review Areas

| Topic | Review Focus |
|---|---|
| HTTP methods | `-m` |
| Request data | `-d` |
| Request body files | `--data-file` |
| Custom headers | `-H` |
| Header files | `--headers-file` |
| Cookie authentication | `--cookie` |
| HTTP authentication | `--auth` |
| Authentication type | `--auth-type` |
| Raw HTTP requests | `--raw` |
| Authenticated discovery | Test-account workflows |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] HTTP method selection is understood.
- [ ] Request data configuration is understood.
- [ ] Custom headers are understood.
- [ ] Cookie-based authentication is understood.
- [ ] HTTP authentication options are understood.
- [ ] Raw request files are understood.
- [ ] The difference between `--raw` and `--data-file` is clear.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 03, continue with:

**Part 04 — Recursion and Filtering**

Next quiz:

`06_Quizzes/Part_04_Recursion_and_Filtering/Quiz_04.md`

