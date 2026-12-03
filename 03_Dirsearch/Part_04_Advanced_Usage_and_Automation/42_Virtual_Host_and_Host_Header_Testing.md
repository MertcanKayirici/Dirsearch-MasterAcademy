# Virtual Host and Host Header Testing

## 1. Overview

A web server can host multiple websites or applications on the same IP address.

This is commonly achieved through **virtual hosting**.

For example, one server may host:

```text
example.test
admin.example.test
api.example.test
```

Although these hostnames may resolve to the same IP address, each hostname can serve different content.

The HTTP `Host` header helps the server determine which virtual host should handle a request.

For web path discovery, understanding this behavior is important because scanning the wrong virtual host may produce misleading results.

This lesson explains virtual hosting, the relationship between target URLs and Host headers, and how to use Dirsearch to test authorized virtual-host configurations.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain virtual hosting.
- Understand name-based virtual hosting.
- Describe the purpose of the HTTP `Host` header.
- Distinguish a target URL from its Host header.
- Configure custom Host headers in Dirsearch.
- Understand DNS resolution and virtual-host routing.
- Recognize differences between HTTP and HTTPS virtual hosting.
- Compare responses from different authorized hostnames.
- Identify common configuration and testing mistakes.

## 3. What Is Virtual Hosting?

Virtual hosting allows a web server to serve multiple websites or applications.

Instead of requiring a separate physical server for every website, one server can handle requests for multiple hostnames.

Example:

<text color="secondary" size="sm">Illustrative server configuration</text>

```text
                    Web Server
                  192.0.2.10
                       |
          +------------+------------+
          |            |            |
          v            v            v
    example.test  admin.example  api.example
          |            |            |
          v            v            v
       Website      Admin App     API Service
```

The IP address is shared, but the applications are selected using hostname information.

### 3.1 Why Is Virtual Hosting Used?

Virtual hosting helps organizations:

- Host multiple websites on one server.
- Separate applications by hostname.
- Reduce infrastructure costs.
- Organize services by function.
- Manage different application configurations.

### 3.2 Types of Virtual Hosting

Two common approaches are:

| Type | Description |
|---|---|
| Name-based virtual hosting | Selects a website using the requested hostname. |
| IP-based virtual hosting | Uses different IP addresses to identify hosting configurations. |

This lesson primarily focuses on name-based virtual hosting because it is directly related to the HTTP `Host` header.

## 4. Understanding the HTTP Host Header

The `Host` header identifies the hostname and, when applicable, port requested by an HTTP/1.1 client.

Example:

```http
GET / HTTP/1.1
Host: admin.example.test
User-Agent: Dirsearch-Lab
Accept: */*
```

The server can use this information to select the appropriate virtual host.

### 4.1 Host Header Components

Consider:

```http
Host: admin.example.test:8080
```

| Component | Value |
|---|---|
| Hostname | `admin.example.test` |
| Port | `8080` |

The port is optional when the standard port for the scheme is used.

### 4.2 Why Does the Host Header Matter?

Imagine the following configuration:

```text
IP: 192.0.2.10

Host: example.test
    → Main website

Host: admin.example.test
    → Administration application

Host: api.example.test
    → API application
```

A request to the same IP address can return different content depending on its hostname.

Therefore, knowing the server IP alone is not always enough to identify the application being tested.

## 5. Target URL vs. Host Header

These two concepts are related but not identical.

### 5.1 Target URL

The target URL identifies the destination used by the scanner.

Example:

```text
http://192.0.2.10/
```

### 5.2 Host Header

The Host header identifies the virtual host requested from the web server.

Example:

```http
Host: admin.example.test
```

### 5.3 Comparison

| Target URL | Host Header | Meaning |
|---|---|---|
| `http://192.0.2.10/` | `example.test` | Request the main website. |
| `http://192.0.2.10/` | `admin.example.test` | Request the administration virtual host. |
| `http://192.0.2.10/` | `api.example.test` | Request the API virtual host. |

The examples assume the server is configured to recognize these hostnames.

A custom Host header does not automatically create a virtual host. The server must already be configured to handle it.

## 6. Configuring a Custom Host Header in Dirsearch

Dirsearch supports custom HTTP headers through:

```bash
-H
```

The long option is:

```bash
--header
```

### 6.1 Basic Example

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -H "Host: admin.example.test"
```

### 6.2 Explanation

| Option | Purpose |
|---|---|
| `-u` | Specifies the target URL. |
| `-w` | Selects the wordlist. |
| `-H` | Adds a custom HTTP header. |
| `Host:` | Identifies the requested virtual host. |

This example sends requests to the specified IP while supplying a custom hostname.

Use this approach only when the IP and hostname are within the approved assessment scope.

### 6.3 Additional Headers

You can provide more than one header:

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -H "Host: admin.example.test" \
  -H "User-Agent: Dirsearch-Lab" \
  -H "Accept: text/html"
```

Each header should have a specific purpose.

## 7. Using a Header File

For repeatable testing, you can store headers in a file.

Create:

```text
headers.txt
```

Example contents:

```text
Host: admin.example.test
User-Agent: Dirsearch-Lab
Accept: text/html
```

Run:

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  --headers-file headers.txt
```

This approach makes it easier to maintain a consistent request configuration.

It is especially useful when several scans need the same headers.

## 8. Virtual Hosting and DNS Resolution

DNS translates hostnames into IP addresses.

For example:

```text
admin.example.test → 192.0.2.10
api.example.test   → 192.0.2.10
```

Both names can resolve to the same IP address.

The web server can then distinguish the applications using the requested hostname.

### 8.1 Inspecting DNS Resolution

You can inspect a hostname using:

```bash
nslookup admin.example.test
```

Or:

```bash
dig admin.example.test
```

These commands help you understand how the hostname resolves.

### 8.2 Testing Without Public DNS

For a local lab, you can map a hostname to a local IP address using a hosts file.

Example entry:

```text
127.0.0.1 admin.lab.test
```

Then a browser or HTTP client can resolve:

```text
admin.lab.test
```

to:

```text
127.0.0.1
```

The local web server must also be configured to recognize that hostname.

## 9. HTTP vs. HTTPS Virtual Hosting

Virtual hosting behaves differently depending on the protocol and TLS configuration.

### 9.1 HTTP

For ordinary HTTP/1.1 requests, the server receives the Host header and can use it to select a virtual host.

Example:

```http
GET / HTTP/1.1
Host: admin.example.test
```

### 9.2 HTTPS

HTTPS adds a TLS handshake before HTTP application data is exchanged.

The hostname may also be communicated during the TLS handshake through **Server Name Indication (SNI)**.

SNI allows the server to select an appropriate TLS configuration or certificate for the requested hostname.

### 9.3 Why SNI Matters

Consider:

```text
admin.example.test
api.example.test
```

Both hostnames may share an IP address but use different TLS certificates.

Changing only the HTTP Host header does not necessarily change the hostname used during TLS negotiation.

This distinction can cause certificate or routing problems when testing HTTPS virtual hosts by IP address.

### 9.4 Recommended Testing Approach

When possible, use the actual authorized hostname in the target URL:

```bash
python3 dirsearch.py \
  -u https://admin.example.test \
  -w wordlist.txt
```

Use a custom Host header when the assessment specifically requires testing a different HTTP virtual-host value.

Do not assume that changing the Host header alone reproduces every aspect of a request made to another HTTPS hostname.

## 10. Comparing Virtual Hosts

When multiple authorized virtual hosts are available, compare their behavior.

Example environment:

```text
192.0.2.10

example.test
admin.example.test
api.example.test
```

### 10.1 Main Website

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -H "Host: example.test"
```

### 10.2 Administration Application

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -H "Host: admin.example.test"
```

### 10.3 API Application

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -H "Host: api.example.test"
```

### 10.4 Compare the Results

Record:

- Accessible paths.
- HTTP status codes.
- Redirect destinations.
- Response sizes.
- Application-specific response content.

Example:

| Path | Main Website | Admin App | API |
|---|---|---|---|
| `/` | `200` | `200` | `200` |
| `/login` | `404` | `200` | `404` |
| `/dashboard` | `404` | `200` | `404` |
| `/api` | `404` | `404` | `200` |

These values are illustrative. Actual results depend on the server configuration.

A path discovered on one virtual host should not automatically be assumed to exist on another.

## 11. Default Virtual Hosts

A web server may have a default virtual host.

This configuration handles requests that do not match another configured hostname.

For example:

```text
Unknown Host
     |
     v
Default Virtual Host
     |
     v
Default Website or Error Response
```

The default virtual host may return:

- A default website.
- A generic error page.
- A redirect.
- A server-specific response.

### 11.1 Why Is This Important?

If several hostnames return identical content, you should investigate whether they are actually separate applications or simply falling back to the same default virtual host.

Do not interpret every hostname response as a distinct application.

## 12. Host Header Testing and Response Analysis

A custom Host header may change the server's response.

Useful indicators include:

### 12.1 Status Code

A hostname may return:

```text
200 OK
```

while another returns:

```text
404 Not Found
```

This can indicate different virtual-host configurations.

### 12.2 Redirect Destination

One hostname may redirect to another:

```text
Location: https://admin.example.test/login
```

Redirect destinations can reveal application routing behavior.

### 12.3 Response Content

Different virtual hosts may return different:

- Page titles.
- HTML structures.
- API response formats.
- Error messages.
- Application branding.

### 12.4 Response Size

A large difference in response size may indicate different content.

However, response size alone is not proof that two virtual hosts serve different applications.

### 12.5 Duplicate Responses

If several hostnames return the same status, size, and content, they may share a default response.

Use multiple indicators before drawing conclusions.

## 13. Common Mistakes

### 13.1 Changing the Host Header Without Understanding the Target

Problem:

```bash
python3 dirsearch.py \
  -u http://192.0.2.10 \
  -H "Host: random.example.test"
```

The hostname may not exist in the server configuration.

Result:

The server may return a default response or reject the request.

Solution:

Use a hostname that is known to be part of the authorized environment.

### 13.2 Confusing DNS with HTTP Routing

DNS resolution and virtual-host routing are different operations.

DNS determines the destination IP.

The Host header helps the HTTP server select the requested virtual host.

Changing one does not automatically change the other.

### 13.3 Ignoring HTTPS SNI

Problem:

You send an HTTPS request to an IP address and only change the Host header.

The TLS handshake may still use a different server name or no hostname, depending on the client.

Solution:

Use the actual hostname in the target URL when appropriate, and understand how the client handles SNI.

### 13.4 Assuming Different Hostnames Mean Different Applications

Several hostnames may point to the same default application.

Solution:

Compare response content, redirects, headers, and application behavior.

### 13.5 Using Host Header Values Outside the Approved Scope

A server may accept arbitrary Host header values, but this does not grant permission to test unrelated virtual hosts.

Solution:

Verify the approved hostname and destination before scanning.

## 14. Practical Lab

All exercises must use a local environment or another system you own or have explicit permission to test.

### Lab Environment

Use a local web server configured with at least two virtual hosts.

Example hostnames:

```text
main.lab.test
admin.lab.test
```

Example local mapping:

```text
127.0.0.1 main.lab.test
127.0.0.1 admin.lab.test
```

Your web server must be configured to recognize both hostnames.

Requirements:

- Dirsearch installed.
- A local HTTP server.
- Two configured virtual hosts.
- A wordlist.
- Permission to test the local server.

### Exercise 1 — Understand the Host Header

Prepare a request:

```http
GET / HTTP/1.1
Host: main.lab.test
User-Agent: Dirsearch-Lab
Accept: */*
```

Questions:

1. What does the Host header identify?
2. Can two hostnames resolve to the same IP?
3. Why might the server return different content for each hostname?

### Exercise 2 — Scan the Main Virtual Host

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1 \
  -w wordlist.txt \
  -H "Host: main.lab.test"
```

Record:

- Discovered paths.
- Status codes.
- Redirect destinations.
- Response sizes.

### Exercise 3 — Scan the Administration Virtual Host

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1 \
  -w wordlist.txt \
  -H "Host: admin.lab.test"
```

Compare the results with Exercise 2.

Questions:

1. Were different paths discovered?
2. Did the status codes change?
3. Did the response content change?
4. Did both hostnames return the same default page?

### Exercise 4 — Use a Header File

Create:

```text
headers.txt
```

Contents:

```text
Host: admin.lab.test
User-Agent: Dirsearch-Lab
Accept: */*
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1 \
  -w wordlist.txt \
  --headers-file headers.txt
```

Questions:

1. Which option loads the header file?
2. Why might a header file be more convenient than multiple command-line arguments?
3. How could you verify the outgoing Host header?

### Exercise 5 — Compare Virtual-Host Results

Create a small table:

| Metric | Main Host | Admin Host |
|---|---|---|
| Accessible paths | | |
| Status codes | | |
| Redirects | | |
| Response sizes | | |
| Application content | | |

Explain which observations suggest that the two virtual hosts serve different applications.

### Exercise 6 — HTTPS and SNI Research

Research your local web server's HTTPS virtual-host configuration.

Answer:

1. What is SNI?
2. When is SNI used?
3. Why can changing only the HTTP Host header be insufficient for HTTPS virtual-host testing?
4. Why is using the actual hostname in the target URL often preferable?

Do not test external hostnames unless they are explicitly within your authorization.

## 15. Knowledge Check

### Questions

**1. What is virtual hosting?**

A. Hosting multiple websites or applications through a web server.

B. Creating multiple wordlists.

C. Encrypting HTTP responses.

D. Running multiple Dirsearch processes.

**2. What does the HTTP Host header identify?**

A. The requested hostname.

B. The response size.

C. The HTTP method.

D. The wordlist location.

**3. Which Dirsearch option adds a custom HTTP header?**

A. `-w`

B. `-H`

C. `-r`

D. `-t`

**4. Can multiple hostnames resolve to the same IP address?**

A. No.

B. Yes.

C. Only with HTTPS.

D. Only with DNS over HTTPS.

**5. What is the purpose of SNI?**

A. To identify the requested hostname during the TLS handshake.

B. To select a Dirsearch wordlist.

C. To change an HTTP status code.

D. To increase request frequency.

**6. Does changing the HTTP Host header automatically create a virtual host?**

A. Yes.

B. No.

C. Only when using POST.

D. Only when using recursion.

**7. What does a default virtual host handle?**

A. Requests that do not match another configured virtual host.

B. Only authenticated requests.

C. Only API requests.

D. Requests with invalid wordlists.

**8. Why should multiple response indicators be compared?**

A. One indicator alone may not prove that two hostnames serve different applications.

B. It automatically bypasses authentication.

C. It eliminates DNS resolution.

D. It changes the target configuration.

**9. Which option loads a file containing HTTP headers?**

A. `--headers-file`

B. `--data-file`

C. `--raw`

D. `--session`

**10. What must be verified before testing a virtual host?**

A. That the hostname and target are within the authorized scope.

B. That the hostname has a short name.

C. That the server uses a specific operating system.

D. That the wordlist contains only one entry.

### Answer Key

1. **A** — Virtual hosting allows multiple applications or websites to share a web server.
2. **A** — The Host header identifies the requested hostname.
3. **B** — `-H` adds a custom HTTP header.
4. **B** — Multiple hostnames can resolve to the same IP.
5. **A** — SNI communicates the hostname during the TLS handshake.
6. **B** — The server must already be configured for that virtual host.
7. **A** — A default virtual host handles unmatched hostnames.
8. **A** — Multiple indicators help avoid incorrect conclusions.
9. **A** — `--headers-file` loads HTTP headers from a file.
10. **A** — Always verify authorization and scope.

## 16. Key Takeaways

- Virtual hosting allows multiple websites or applications to share a web server.
- Name-based virtual hosting uses hostname information to select an application.
- The HTTP `Host` header identifies the requested hostname.
- Dirsearch supports custom headers through `-H` and `--header`.
- Header files can be loaded using `--headers-file`.
- Different hostnames can resolve to the same IP address.
- DNS resolution and HTTP virtual-host routing are separate concepts.
- HTTPS virtual hosting may also depend on SNI.
- Changing the Host header does not create a new virtual host.
- Default virtual hosts can produce identical responses for unknown hostnames.
- Compare status codes, redirects, response sizes, and content.
- Test only hostnames and destinations within the approved assessment scope.

## 17. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>