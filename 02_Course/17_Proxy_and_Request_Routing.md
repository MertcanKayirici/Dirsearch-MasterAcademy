# 17. Proxy and Request Routing

## Introduction

When Dirsearch performs a discovery scan, it sends HTTP requests to the target web application.

By default, these requests travel through the network connection available to the machine running Dirsearch.

However, some testing environments require requests to pass through an intermediary server called a **proxy**.

A proxy receives requests from a client and forwards them to another server. It can also provide traffic inspection, request logging, network routing, or access to a controlled testing environment.

During web security assessments, proxies are commonly used to:

- Inspect HTTP requests and responses.
- Route traffic through a testing environment.
- Connect to services accessible through a specific network path.
- Record requests for later analysis.
- Integrate automated tools with interception proxies.

Dirsearch supports HTTP and SOCKS proxies through command-line options.

This lesson explains proxy fundamentals, supported proxy types, proxy configuration, proxy lists, proxy authentication, and request routing.

## Learning Objectives

By the end of this lesson, you should be able to:

- Explain what a proxy server does.
- Understand the difference between HTTP and SOCKS proxies.
- Understand how proxy routing changes the request path.
- Configure a proxy using `--proxy`.
- Use multiple proxies with `--proxies-file`.
- Understand proxy authentication.
- Recognize the role of `--replay-proxy`.
- Understand proxy compatibility with Dirsearch request engines.
- Troubleshoot common proxy connection problems.
- Use proxies responsibly during authorized assessments.

---

## 1. What Is a Proxy Server?

A proxy server acts as an intermediary between a client and another server.

Without a proxy, a request normally travels directly from the client to the destination through the available network route.

With a proxy, the client sends the request to the proxy, which forwards it to the destination.

### 1.1 Direct Connection

```text
┌──────────────────┐
│ Dirsearch Client │
└────────┬─────────┘
         │
         │ HTTP Request
         ▼
┌──────────────────┐
│ Target Web Server│
└──────────────────┘
```

The client communicates with the target through its normal network route.

### 1.2 Connection Through a Proxy

```text
┌──────────────────┐
│ Dirsearch Client │
└────────┬─────────┘
         │
         │ HTTP Request
         ▼
┌──────────────────┐
│  Proxy Server    │
└────────┬─────────┘
         │
         │ Forwarded Request
         ▼
┌──────────────────┐
│ Target Web Server│
└──────────────────┘
```

The proxy receives and forwards the request.

The target generally sees the network connection coming from the proxy rather than the client's direct network connection.

The exact behavior depends on the proxy configuration and protocol.

### 1.3 Why Use a Proxy?

A proxy can provide several useful capabilities:

| Purpose | Explanation |
|---|---|
| Traffic inspection | Observe requests and responses |
| Request logging | Record HTTP communication |
| Network routing | Reach targets through a specific network |
| Testing integration | Connect tools to an interception proxy |
| Access control | Restrict which destinations can be reached |
| Centralized monitoring | Monitor traffic through a shared intermediary |

A proxy is a networking component, not automatically a security or anonymity solution.

---

## 2. Understanding Proxy Types

Dirsearch supports HTTP and SOCKS proxies.

Although both can forward traffic, they operate differently.

### 2.1 HTTP Proxy

An HTTP proxy understands HTTP communication and can forward HTTP requests.

For HTTPS destinations, clients commonly establish a tunnel using the HTTP `CONNECT` method.

Example:

```http
CONNECT lab.example:443 HTTP/1.1
Host: lab.example:443
```

After a successful tunnel is established, TLS communication can take place through that connection.

### 2.2 SOCKS Proxy

SOCKS is a proxy protocol that operates at a lower networking level than an HTTP-specific proxy.

It can forward connections without needing to interpret the application-level HTTP request.

Common SOCKS versions include:

| Protocol | Description |
|---|---|
| SOCKS4 | Earlier SOCKS protocol |
| SOCKS4a | SOCKS4 extension supporting hostname resolution through the proxy |
| SOCKS5 | Supports multiple authentication and addressing methods |
| SOCKS5h | Common client notation for SOCKS5 with hostname resolution through the proxy |

### 2.3 HTTP vs. SOCKS

| Feature | HTTP Proxy | SOCKS Proxy |
|---|---|---|
| Main purpose | Forward HTTP traffic | Forward network connections |
| HTTP awareness | Yes | No application-level HTTP awareness |
| HTTPS support | Commonly through CONNECT | Through forwarded connections |
| Protocol scope | Primarily HTTP | More general connection forwarding |
| Example URL | `http://127.0.0.1:8080` | `socks5://127.0.0.1:1080` |

### 2.4 Which One Should You Use?

Choose the proxy type according to your testing environment.

Examples:

- An HTTP interception proxy for inspecting web requests.
- A SOCKS proxy for routing connections through a controlled network.
- A corporate proxy when access to external services requires it.

Always confirm which protocol the proxy service supports.

---

## 3. Configuring a Proxy in Dirsearch

Dirsearch provides `--proxy` to specify a proxy server.

The option also supports the short form `-p`.

### 3.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy http://127.0.0.1:8080
```

This configures Dirsearch to route requests through the HTTP proxy at `127.0.0.1:8080`.

### 3.2 Using the Short Option

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -p http://127.0.0.1:8080
```

Both forms configure the proxy.

### 3.3 Proxy Without an Explicit Scheme

A proxy can also be specified as a host and port:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy 127.0.0.1:8080
```

When possible, use an explicit scheme so that the intended proxy protocol is clear.

### 3.4 When Is This Useful?

A proxy can be useful when:

- The target is accessible only through a specific network.
- An interception proxy is being used for analysis.
- The assessment requires centralized traffic logging.
- A controlled testing environment provides a proxy endpoint.

---

## 4. Using a SOCKS Proxy

Dirsearch supports SOCKS proxies.

The proxy URL identifies the protocol, address, and port.

### 4.1 SOCKS5 Example

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy socks5://127.0.0.1:1080
```

This configures a SOCKS5 proxy.

### 4.2 SOCKS5h Example

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy socks5h://127.0.0.1:1080
```

The `socks5h` scheme indicates that hostname resolution is performed through the proxy.

This can matter when DNS resolution must occur from the proxy side rather than locally.

### 4.3 SOCKS4 Example

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy socks4://127.0.0.1:1080
```

SOCKS4 has more limited capabilities than SOCKS5.

In particular, SOCKS4 does not provide the same hostname-resolution and authentication capabilities as SOCKS5.

### 4.4 Important Backend Compatibility

Proxy support depends on the Dirsearch request backend.

The current documentation describes these compatibility details:

| Request engine | Supported SOCKS protocols |
|---|---|
| Async engine | SOCKS5 and SOCKS5h |
| Threaded engine | SOCKS4, SOCKS4a, SOCKS5 and SOCKS5h |
| Native engine | SOCKS4, SOCKS4a, SOCKS5 and SOCKS5h |

The native engine supports username/password proxy authentication for HTTP(S) and SOCKS5.

SOCKS4 defines a user ID rather than the SOCKS5 username/password authentication mechanism.

If a proxy fails, check the selected request backend and protocol compatibility.

---

## 5. Using Multiple Proxies

Some testing environments provide multiple proxy servers.

Dirsearch supports loading proxies from a file with `--proxies-file`.

### 5.1 Create a Proxy File

Create a file named:

```text
proxyservers.txt
```

Example contents:

```text
http://127.0.0.1:8080
socks5://127.0.0.1:1080
http://127.0.0.1:8888
```

Each line contains a proxy endpoint.

### 5.2 Use the Proxy File

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxies-file proxyservers.txt
```

Dirsearch loads the configured proxy servers from the file.

### 5.3 Why Use a Proxy File?

A proxy file is useful when:

- Several approved proxy endpoints are available.
- Proxy configuration needs to be reused.
- The testing environment provides multiple network routes.
- You want to keep proxy configuration separate from the main command.

### 5.4 Important Considerations

A proxy list does not guarantee that every proxy is operational.

Before using a proxy file, verify:

- Each proxy is reachable.
- The protocol is supported.
- The port is correct.
- Authentication requirements are satisfied.
- The proxy is authorized for the assessment.

Do not assume that a list of proxies automatically provides anonymity or reliable load balancing.

---

## 6. Proxy Authentication

Some proxy servers require credentials before forwarding requests.

This is separate from authentication to the target web application.

### 6.1 Target Authentication vs. Proxy Authentication

| Authentication type | Purpose |
|---|---|
| Target authentication | Grants access to the web application |
| Proxy authentication | Grants permission to use the proxy server |

For example:

```text
Dirsearch
    │
    │ Proxy credentials
    ▼
Authenticated Proxy
    │
    │ Target authentication
    ▼
Protected Web Application
```

These credentials belong to different systems.

### 6.2 Proxy Authentication Option

Dirsearch provides `--proxy-auth` for proxy credentials.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth 'proxyuser:proxypassword'
```

Use this only when the configured proxy requires authentication and the selected request backend supports the relevant authentication mechanism.

### 6.3 SOCKS5 Proxy Authentication

For a compatible native backend, SOCKS5 proxy authentication can use username/password credentials.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --request-backend native \
  --proxy socks5://127.0.0.1:1080 \
  --proxy-auth 'proxyuser:proxypassword'
```

Check the current Dirsearch documentation for backend-specific restrictions before using this configuration.

### 6.4 Protect Proxy Credentials

Proxy credentials should be treated as sensitive information.

Avoid:

- Publishing them in GitHub repositories.
- Sharing them in screenshots.
- Including them in public reports.
- Storing them in unprotected configuration files.

---

## 7. Replay Proxy

Dirsearch provides `--replay-proxy`.

This option allows discovered paths to be replayed through another proxy.

It is useful when the primary discovery process and subsequent analysis need different network routes.

### 7.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --proxy http://127.0.0.1:8080 \
  --replay-proxy http://127.0.0.1:8081
```

The main proxy handles the discovery requests, while the replay proxy is used for requests associated with discovered paths.

### 7.2 Why Use a Replay Proxy?

Potential uses include:

- Inspecting discovered paths through a dedicated proxy.
- Separating discovery traffic from follow-up traffic.
- Sending identified resources through a controlled analysis environment.

### 7.3 Important Distinction

| Option | Purpose |
|---|---|
| `--proxy` | Configures the primary proxy |
| `--proxies-file` | Loads multiple proxy endpoints |
| `--proxy-auth` | Supplies proxy authentication credentials |
| `--replay-proxy` | Configures a proxy for replaying discovered paths |

A replay proxy is not a replacement for the primary proxy configuration.

---

## 8. Request Routing and DNS Resolution

Request routing determines how traffic travels from the client to the destination.

Using a proxy can change where certain networking operations take place.

### 8.1 Direct DNS Resolution

In a direct connection, the client normally resolves the target hostname through its configured DNS resolver.

Example:

```text
Dirsearch
    │
    │ DNS lookup
    ▼
Local DNS Resolver
    │
    │ Target IP
    ▼
Target Server
```

### 8.2 Proxy-Side DNS Resolution

With a SOCKS5h proxy, hostname resolution can occur through the proxy.

```text
Dirsearch
    │
    │ Hostname
    ▼
SOCKS5h Proxy
    │
    │ DNS lookup
    ▼
Proxy-side DNS Resolver
    │
    │ Target IP
    ▼
Target Server
```

This can be useful when the target hostname is resolvable only from the proxy's network.

### 8.3 Why Does DNS Resolution Matter?

DNS behavior can affect:

- Access to internal hostnames.
- Split-horizon DNS environments.
- Network segmentation.
- Routing through remote testing infrastructure.

If a target resolves locally but not through the proxy, or vice versa, the resulting connection behavior may differ.

---

## 9. Working with Interception Proxies

Interception proxies are commonly used during web application security testing.

They allow testers to inspect HTTP requests and responses.

Examples include:

- Burp Suite.
- OWASP ZAP.

### 9.1 Typical Testing Workflow

```text
┌──────────────────┐
│ Dirsearch        │
└────────┬─────────┘
         │
         │ HTTP Proxy
         ▼
┌──────────────────┐
│ Interception     │
│ Proxy            │
└────────┬─────────┘
         │
         │ Forward Request
         ▼
┌──────────────────┐
│ Training Web App │
└──────────────────┘
```

Example configuration:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --proxy http://127.0.0.1:8080
```

Here:

- `127.0.0.1:8000` is the local training application.
- `127.0.0.1:8080` is the local interception proxy.

The proxy can help you observe requests generated by Dirsearch.

### 9.2 HTTPS Interception

When inspecting HTTPS traffic through an interception proxy, the proxy may need to perform TLS interception.

This commonly requires installing and trusting the proxy's certificate authority certificate in the relevant client environment.

Only install trusted certificates from a controlled testing proxy.

Do not disable certificate verification as a routine workaround for proxy problems.

### 9.3 What Can You Learn from Intercepted Requests?

You can inspect:

- Requested paths.
- HTTP methods.
- Request headers.
- Cookies.
- Response status codes.
- Redirect locations.
- Response headers.
- Response bodies.

This provides a useful way to connect Dirsearch's command-line behavior with actual HTTP communication.

---

## 10. Troubleshooting Proxy Connections

Proxy configuration can fail for several reasons.

### 10.1 Common Problems

| Problem | Possible cause | What to check |
|---|---|---|
| Connection refused | Proxy is not listening | Proxy address and port |
| Connection timeout | Proxy is unreachable | Network route and firewall |
| Authentication failure | Invalid proxy credentials | Username and password |
| Unsupported protocol | Incorrect proxy scheme | HTTP, SOCKS4, or SOCKS5 |
| DNS resolution failure | Hostname cannot be resolved | Local or proxy-side DNS |
| TLS certificate error | Interception certificate not trusted | Proxy certificate configuration |
| Proxy works in browser but not Dirsearch | Backend or protocol incompatibility | Selected request engine and supported proxy types |

### 10.2 Verify the Proxy Endpoint

Before running a large discovery scan, verify that the proxy service is running and reachable.

For a local HTTP proxy, confirm the configured listening address and port.

For a SOCKS proxy, verify the protocol and endpoint.

### 10.3 Start with a Small Test

Use a controlled target and a small wordlist:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxy http://127.0.0.1:8080
```

This makes connection problems easier to diagnose.

### 10.4 Check Backend Compatibility

If a SOCKS connection fails, verify:

1. Which request backend is active.
2. Whether that backend supports the selected SOCKS version.
3. Whether proxy authentication is supported.
4. Whether DNS resolution is occurring in the expected location.

---

## 11. Responsible Proxy Usage

A proxy changes the route through which requests travel. It does not change the authorization requirements of the assessment.

### 11.1 A Proxy Is Not Permission

Using a proxy does not grant permission to test a target.

Always obtain authorization for the destination and network route being used.

### 11.2 A Proxy Is Not Guaranteed Anonymity

A proxy may change the source address observed by the target, but it does not automatically hide all identifying information.

Other information may still be visible through:

- Application headers.
- Authentication credentials.
- Cookies.
- Proxy logs.
- DNS requests.
- Network metadata.

### 11.3 Respect Proxy Policies

Only use approved proxy servers.

Do not use unauthorized open proxies or infrastructure belonging to other people.

### 11.4 Keep Traffic Controlled

Discovery scans can create significant traffic.

When routing through a shared proxy:

- Use a suitable request rate.
- Avoid unnecessary concurrency.
- Monitor proxy health.
- Coordinate with the network owner.
- Stop scanning if the environment becomes unstable.

---

## 12. Practical Exercise

**Lab objective:** Understand how Dirsearch routes requests through HTTP and SOCKS proxies.

Use a local training application and a proxy that you control.

### Exercise 1: Direct Connection

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt
```

Record the discovered paths.

### Exercise 2: HTTP Proxy

Configure your local HTTP proxy and run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxy http://127.0.0.1:8080
```

Inspect the requests in your proxy interface.

### Exercise 3: SOCKS5 Proxy

If you have a local SOCKS5 proxy, run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxy socks5://127.0.0.1:1080
```

Compare the behavior with the HTTP proxy.

### Exercise 4: Test SOCKS5h

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxy socks5h://127.0.0.1:1080
```

Investigate the difference between local and proxy-side hostname resolution.

### Exercise 5: Use a Proxy File

Create `proxyservers.txt`:

```text
http://127.0.0.1:8080
socks5://127.0.0.1:1080
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxies-file proxyservers.txt
```

Observe how Dirsearch handles the configured proxy endpoints.

### Exercise 6: Inspect Requests

Using your interception proxy, identify:

- The HTTP method.
- The requested path.
- The User-Agent.
- The Host header.
- The response status code.
- The response body.

### Exercise 7: Document Your Findings

Complete the table:

| Connection type | Proxy configuration | Result |
|---|---|---|
| Direct | No proxy | |
| HTTP | `http://127.0.0.1:8080` | |
| SOCKS5 | `socks5://127.0.0.1:1080` | |
| SOCKS5h | `socks5h://127.0.0.1:1080` | |
| Proxy file | `--proxies-file` | |

Explain how each configuration changed the request route.

---

## 13. Knowledge Check

**1. What is a proxy server?**

A. A wordlist generator  
B. An intermediary that forwards client requests  
C. A web application framework  
D. An HTTP response filter  

**2. Which Dirsearch option configures a proxy?**

A. `--cookie`  
B. `--proxy`  
C. `--headers-file`  
D. `--session`  

**3. Which proxy protocol is more specifically designed for HTTP communication?**

A. HTTP proxy  
B. SOCKS5  
C. DNS  
D. FTP  

**4. What does `socks5h` commonly indicate?**

A. Local hostname resolution only  
B. Hostname resolution through the proxy  
C. HTTP Basic Authentication  
D. TLS certificate validation  

**5. Which option loads multiple proxy endpoints from a file?**

A. `--proxy-auth`  
B. `--replay-proxy`  
C. `--proxies-file`  
D. `--user-agent`  

**6. What is the purpose of `--proxy-auth`?**

A. Authenticate to the target application  
B. Supply credentials for proxy authentication  
C. Authenticate a JWT  
D. Set an HTTP cookie  

**7. What does `--replay-proxy` configure?**

A. A proxy for replaying discovered paths  
B. A proxy for DNS resolution only  
C. A User-Agent rotation method  
D. A wordlist source  

**8. Does using a proxy automatically guarantee anonymity?**

A. Yes  
B. No  
C. Only with SOCKS5  
D. Only with HTTPS  

**9. Why can proxy backend compatibility matter?**

A. Different request engines support different proxy protocols and authentication features  
B. All backends use identical networking implementations  
C. Proxy settings only affect the output format  
D. Backends do not affect network connections  

**10. What should you verify before running a scan through a proxy?**

A. Only the wordlist filename  
B. Proxy reachability, protocol, authentication, and authorization  
C. Only the target page title  
D. The number of installed browsers  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. A  
4. B  
5. C  
6. B  
7. A  
8. B  
9. A  
10. B  

</details>

---

## 14. Key Takeaways

- A proxy acts as an intermediary between a client and a destination server.
- Dirsearch supports HTTP and SOCKS proxies.
- `--proxy` or `-p` configures a proxy endpoint.
- `--proxies-file` loads multiple proxy endpoints from a file.
- `--proxy-auth` supplies proxy authentication credentials.
- `--replay-proxy` configures a proxy for replaying discovered paths.
- SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h support depends on the request backend.
- SOCKS5h can perform hostname resolution through the proxy.
- Proxy authentication and target authentication are separate.
- Interception proxies can help inspect Dirsearch HTTP traffic.
- HTTPS interception may require a trusted proxy certificate.
- A proxy does not automatically provide anonymity or authorization.
- Always verify proxy compatibility and network permissions before scanning.

## 15. References

- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 1928 — SOCKS Protocol Version 5](https://www.rfc-editor.org/rfc/rfc1928)
- [RFC 1929 — Username/Password Authentication for SOCKS V5](https://www.rfc-editor.org/rfc/rfc1929)

## Next Lesson

**Lesson 18 — Filters and False Positive Handling**

In the next lesson, we will examine how to identify misleading discovery results, filter unwanted responses, recognize false positives, and improve the reliability of Dirsearch output.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>