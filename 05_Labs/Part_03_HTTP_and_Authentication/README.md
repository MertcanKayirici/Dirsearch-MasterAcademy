# Part 03 — HTTP and Authentication

## Overview

This part focuses on configuring HTTP requests and handling authentication during content discovery with Dirsearch.

You will learn how HTTP methods, custom headers, cookies, authentication credentials, and raw HTTP requests affect web application enumeration.

The labs use local training applications to demonstrate request behavior in a controlled environment.

**Difficulty:** Intermediate

**Labs:** 11–15

**Main Focus:** HTTP Requests, Headers, Cookies, Authentication, Raw Requests

---

## Learning Objectives

By completing this part, you will be able to:

- Select HTTP methods for Dirsearch scans.
- Understand how request methods affect server responses.
- Configure custom HTTP headers.
- Load headers from an external file.
- Understand cookie-based authentication.
- Perform authenticated scans using a test account.
- Inspect and reproduce complete HTTP requests.
- Distinguish between raw HTTP requests and request body files.
- Analyze how authentication affects discovered resources.

---

## Lab List

| Lab | Title | Description |
|---|---|---|
| 11 | [HTTP Method Selection](11_HTTP_Method_Selection.md) | Select HTTP methods and understand how GET, HEAD, and POST affect requests. |
| 12 | [Custom Headers](12_Custom_Headers.md) | Configure custom HTTP headers and load headers from a file. |
| 13 | [Cookie-Based Authentication](13_Cookie_Based_Authentication.md) | Use session cookies to access protected resources. |
| 14 | [Authenticated Scan with Test Account](14_Authenticated_Scan_with_Test_Account.md) | Perform content discovery using a dedicated training account. |
| 15 | [Raw Request File](15_Raw_Request_File.md) | Load complete HTTP requests from external files using `--raw`. |

---

## Topics Covered

### 1. HTTP Method Selection

Learn how to configure the HTTP method used during a scan.

Important options:

```bash
-m GET
--http-method POST
```

You will compare different HTTP methods and understand how the selected method influences server responses.

### 2. Custom HTTP Headers

Learn how to add custom headers to requests.

Important options:

```bash
-H "X-Training-Client: DirsearchLab"
--headers-file headers.txt
```

You will practice configuring headers individually and loading them from a file.

### 3. Cookie-Based Authentication

Learn how web applications use cookies to maintain authenticated sessions.

Important option:

```bash
--cookie "session_id=training123"
```

You will compare requests with and without session cookies.

### 4. Authenticated Scanning

Learn how to perform content discovery using a dedicated test account.

You will:

- Authenticate against a local training application.
- Obtain a session cookie.
- Reuse the session cookie in Dirsearch.
- Compare public and protected resources.
- Understand the difference between authentication and authorization.

### 5. Raw HTTP Requests

Learn how to load a complete HTTP request from a file.

Important option:

```bash
--raw request.txt
```

You will inspect request lines, headers, and request bodies, then compare raw requests with body-only configuration using `--data-file`.

---

## Required Knowledge

Before continuing, make sure you understand:

- Basic HTTP request and response structure.
- HTTP methods and status codes.
- Request headers.
- Cookies and session management.
- Basic command-line operations.
- How to run a local Python HTTP server.

If you need to review these concepts, revisit the relevant lessons in Parts 01–03.

---

## Lab Environment

The practical exercises use local training applications.

Previously created lab environments include:

| Lab | Local Target | Purpose |
|---|---|---|
| Lab 11 | `http://127.0.0.1:8001` | HTTP method testing |
| Lab 12 | `http://127.0.0.1:8002` | Custom header testing |
| Lab 13 | `http://127.0.0.1:8003` | Cookie-based authentication |
| Lab 14 | `http://127.0.0.1:8004` | Authenticated scanning |
| Lab 15 | `http://127.0.0.1:8005` | Raw HTTP request testing |

These applications are intended for local training.

**Important:** Only use authentication credentials, cookies, and request captures that belong to your own test environment or an assessment you are explicitly authorized to perform.

---

## Completion Checklist

Use this checklist to track your progress.

- [ ] Lab 11 — HTTP Method Selection
- [ ] Lab 12 — Custom Headers
- [ ] Lab 13 — Cookie-Based Authentication
- [ ] Lab 14 — Authenticated Scan with Test Account
- [ ] Lab 15 — Raw Request File

---

## Part Completion Criteria

Part 03 is complete when you can:

1. Configure the HTTP method used by Dirsearch.
2. Add custom headers to HTTP requests.
3. Load headers from an external file.
4. Explain how session cookies work.
5. Perform a scan using an authenticated session.
6. Distinguish authentication from authorization.
7. Load a complete HTTP request using `--raw`.
8. Explain the difference between `--raw` and `--data-file`.

You should now understand how to adapt Dirsearch requests to web applications that require specific HTTP methods, headers, or authentication information.

---

## Next Part

**Part 04 — Recursive Discovery and Filters**

In the next part, you will explore how Dirsearch discovers nested resources and controls which responses are included in scan results.

Topics include:

- Recursive scanning.
- Maximum recursion depth.
- Recursion status codes.
- Subdirectory scanning.
- HTTP status filtering.
- Response size and text filtering.
- Soft 404 and wildcard responses.

**Next Lab:** [Lab 16 — Recursive Scanning](../Part_04_Recursive_Discovery_and_Filters/16_Recursive_Scanning.md)

---

## Official References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [MDN — HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>