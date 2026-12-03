# Lab 25 — HTTP and SOCKS Proxy

## 1. Lab Overview

In this lab, you will learn how to route Dirsearch HTTP requests through proxy servers.

A proxy server acts as an intermediary between a client and a destination server.

Instead of connecting directly to a target application, Dirsearch sends its traffic through a configured proxy.

Dirsearch supports HTTP and SOCKS proxies, including proxy lists and proxy authentication.

Proxy support depends on the selected request engine:

- The asynchronous Python engine supports SOCKS5 and SOCKS5h.
- The threaded Python engine supports SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h.
- The native request engine supports SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h, as well as username/password authentication for HTTP(S) and SOCKS5 proxies.

Understanding these differences is important when selecting a proxy configuration.

In this lab, you will:

- Understand how proxy servers work.
- Learn the difference between HTTP and SOCKS proxies.
- Configure an HTTP proxy.
- Configure a SOCKS5 proxy.
- Understand SOCKS5h.
- Use proxy authentication.
- Load multiple proxies from a file.
- Understand proxy-related connection errors.
- Verify that requests pass through a proxy.

**Difficulty:** Intermediate

**Estimated Time:** 60–75 minutes

**Target:** Local training application and local proxy

**Prerequisites:**

- Lab 01 — Lab Environment
- Lab 22 — Thread Configuration
- Lab 23 — Rate Limit and Retry Handling
- Lab 24 — Timeout and Connection Errors

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what a proxy server is.
2. Understand the role of a forward proxy.
3. Distinguish HTTP proxies from SOCKS proxies.
4. Understand SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h.
5. Configure an HTTP proxy in Dirsearch.
6. Configure a SOCKS5 proxy in Dirsearch.
7. Understand proxy authentication.
8. Use `--proxies-file`.
9. Understand the difference between `--proxy` and `--replay-proxy`.
10. Identify common proxy connection problems.
11. Verify proxy traffic using a local proxy.
12. Choose an appropriate proxy configuration for an authorized assessment.

---

## 3. Understanding Proxy Servers

A proxy server is an intermediary that receives requests from a client and forwards them to another server.

Without a proxy, communication typically looks like this:

```text
Dirsearch
    |
    v
Target Web Server
    |
    v
HTTP Response
```

When a proxy is configured:

```text
Dirsearch
    |
    v
Proxy Server
    |
    v
Target Web Server
    |
    v
Proxy Server
    |
    v
Dirsearch
```

The proxy forwards the request and returns the response to the client.

### Why Use a Proxy?

Proxy servers can be useful for:

- Inspecting HTTP requests and responses.
- Debugging application communication.
- Routing traffic through a controlled network path.
- Testing proxy authentication.
- Accessing authorized internal environments.
- Integrating security testing with an approved proxy infrastructure.

### Common Proxy Use Cases

| Use Case | Description |
|---|---|
| Traffic inspection | Observe HTTP requests and responses. |
| Network routing | Send traffic through an intermediary. |
| Debugging | Investigate request and connection behavior. |
| Internal testing | Access an application through an approved network proxy. |
| Security assessment | Analyze application behavior through a controlled proxy. |

**Important:** A proxy does not grant authorization to access a target. Always test only systems within your approved scope.

---

## 4. Understanding Forward Proxies

A forward proxy is positioned between the client and the destination server.

The client explicitly configures the proxy and sends requests through it.

Example:

```text
Client: Dirsearch
Proxy:  127.0.0.1:8080
Target: 192.0.2.10:80
```

The communication flow is:

```text
Dirsearch
    |
    | Request for target
    v
127.0.0.1:8080
    |
    | Forward request
    v
Target Application
```

The target receives traffic through the proxy's network connection.

### Important Distinction

A forward proxy is not the same as a reverse proxy.

| Characteristic | Forward Proxy | Reverse Proxy |
|---|---|---|
| Position | In front of the client | In front of application servers |
| Main purpose | Forwards client requests | Receives requests for backend servers |
| Typical users | Clients and internal systems | Web applications and services |
| Example | HTTP proxy | Nginx reverse proxy |

This lab focuses on forward proxies.

---

## 5. Understanding HTTP Proxies

An HTTP proxy understands HTTP communication.

For normal HTTP requests, the client can send an absolute request URI to the proxy.

For example:

```http
GET http://example.com/admin/ HTTP/1.1
Host: example.com
```

For HTTPS destinations, clients commonly use the HTTP `CONNECT` method to establish a tunnel through the proxy.

Conceptually:

```text
Client
  |
  | CONNECT example.com:443
  v
HTTP Proxy
  |
  | Establish TCP tunnel
  v
HTTPS Server
```

After the tunnel is established, TLS communication takes place through it.

### Common HTTP Proxy Addresses

```text
http://127.0.0.1:8080
```

Or:

```text
127.0.0.1:8080
```

The URL scheme makes the proxy type explicit.

### When Is an HTTP Proxy Useful?

- When inspecting HTTP traffic.
- When working with web application testing tools.
- When routing traffic through an enterprise proxy.
- When debugging HTTP and HTTPS connections.

---

## 6. Understanding SOCKS Proxies

SOCKS is a protocol that allows a client to send network traffic through an intermediary proxy.

Unlike an HTTP proxy, SOCKS does not need to understand HTTP application-level request content.

It operates at a lower networking layer.

### SOCKS Proxy Types

| Type | Description |
|---|---|
| SOCKS4 | Supports TCP connections and uses an optional user ID. |
| SOCKS4a | Extends SOCKS4 with hostname handling through the proxy. |
| SOCKS5 | Supports TCP and UDP association and several authentication methods. |
| SOCKS5h | SOCKS5 with hostname resolution performed through the proxy. |

### SOCKS4

SOCKS4 provides basic TCP proxy functionality.

It does not provide the same authentication capabilities as SOCKS5.

### SOCKS4a

SOCKS4a extends SOCKS4 to support hostname-based connections through the proxy.

### SOCKS5

SOCKS5 supports:

- TCP connections.
- UDP association.
- IPv4 addresses.
- IPv6 addresses.
- Domain names.
- Optional authentication methods.

### SOCKS5h

The `h` indicates that hostname resolution is performed through the proxy rather than locally.

This distinction matters when local DNS resolution is unavailable or when the intended network design requires the proxy to resolve the hostname.

### SOCKS5 vs. SOCKS5h

| Characteristic | SOCKS5 | SOCKS5h |
|---|---|---|
| Proxy protocol | SOCKS5 | SOCKS5 |
| Hostname resolution | Normally local | Through the proxy |
| DNS dependency | Client-side resolution may be required | Proxy performs hostname resolution |
| Common use | SOCKS5 proxy routing | Remote hostname resolution |

### Important

SOCKS5 and SOCKS5h are not separate major SOCKS protocol versions. The `h` indicates hostname resolution behavior in the proxy URL convention.

---

## 7. Understanding Dirsearch Proxy Support

Dirsearch supports HTTP and SOCKS proxies.

The primary options are:

| Option | Purpose |
|---|---|
| `-p` / `--proxy` | Configures a proxy server. |
| `--proxies-file` | Loads proxy servers from a file. |
| `--proxy-auth` | Configures proxy authentication credentials. |
| `--replay-proxy` | Sends requests for discovered paths through a specified proxy. |
| `--tor` | Uses Tor as a proxy. |

### Proxy Support by Request Engine

Current Dirsearch documentation distinguishes proxy support by request engine.

| Request Engine | HTTP Proxy | SOCKS4 / SOCKS4a | SOCKS5 / SOCKS5h |
|---|---|---|---|
| Async Python | Yes | No | Yes |
| Threaded Python | Yes | Yes | Yes |
| Native | Yes | Yes | Yes |

The native request engine supports username/password proxy authentication for HTTP(S) and SOCKS5.

SOCKS4 only defines a user ID. If a SOCKS4 proxy requires that capability, use the threaded engine.

### Why Does This Matter?

A proxy URL that works with one request engine may not work with another.

Before troubleshooting a proxy connection, identify the selected request engine.

---

## 8. Understanding `--proxy`

The `--proxy` option configures a proxy server.

### Basic Syntax

```bash
-p PROXY
```

Or:

```bash
--proxy PROXY
```

### Example: HTTP Proxy

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080
```

### Example: SOCKS5 Proxy

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --proxy socks5://127.0.0.1:1080
```

### Example: SOCKS5h Proxy

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --proxy socks5h://127.0.0.1:1080
```

### Example: Short Option

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  -p 127.0.0.1:8080
```

The short option is useful when working with a simple proxy address.

For clarity, an explicit scheme is preferable when using SOCKS.

### Command Breakdown

| Argument | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `--proxy` | Proxy server |
| `http://` | HTTP proxy scheme |
| `socks5://` | SOCKS5 proxy scheme |
| `socks5h://` | SOCKS5 with proxy-side hostname resolution |

---

## 9. Understanding Proxy Authentication

Some proxy servers require authentication before allowing clients to forward traffic.

A common HTTP proxy authentication mechanism uses a username and password.

Dirsearch provides:

```text
--proxy-auth
```

### Basic Syntax

```bash
--proxy-auth USERNAME:PASSWORD
```

### Example

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth student:TrainingPassword
```

### Important Security Considerations

Proxy credentials should be treated as secrets.

Avoid:

- Committing credentials to Git.
- Sharing commands containing real passwords.
- Saving credentials in public documentation.
- Reusing production credentials in training labs.
- Exposing credentials in screenshots or terminal recordings.

For the exercises in this lab, use only temporary training credentials.

**Compatibility note:** Proxy authentication support depends on the selected request engine and proxy type. The native backend documents username/password authentication for HTTP(S) and SOCKS5.

---

## 10. Understanding `--proxies-file`

Instead of specifying a single proxy, Dirsearch can load multiple proxies from a file.

Use:

```text
--proxies-file
```

### Basic Syntax

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --proxies-file proxies.txt
```

### Example Proxy File

Create:

```text
proxies.txt
```

Example contents:

```text
http://127.0.0.1:8080
socks5://127.0.0.1:1080
http://127.0.0.1:8888
```

Each entry represents a proxy endpoint.

Use only proxy servers you own or are explicitly authorized to use.

### Why Use a Proxy File?

A proxy file is useful when:

- Multiple approved proxy endpoints are available.
- You need to manage proxy configurations separately.
- You want to reuse proxy settings across assessments.
- You are working with a controlled proxy infrastructure.

### Important

Loading multiple proxies does not guarantee that every proxy is reachable or compatible with the selected request engine.

Verify each proxy before using it in a scan.

---

## 11. Understanding `--replay-proxy`

Dirsearch also provides:

```text
--replay-proxy
```

This option is different from the normal proxy option.

The normal proxy routes scanning requests through a proxy.

The replay proxy is intended for requests associated with discovered paths.

### Example

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --replay-proxy http://127.0.0.1:8080
```

### Difference Between Proxy Options

| Option | Purpose |
|---|---|
| `--proxy` | Routes scan requests through a proxy. |
| `--proxies-file` | Loads multiple proxy endpoints. |
| `--proxy-auth` | Supplies proxy authentication credentials. |
| `--replay-proxy` | Routes requests for discovered paths through a separate proxy. |

Do not confuse the replay proxy with the primary scanning proxy.

---

## 12. Prepare the Local Training Environment

In this section, you will create a local web application and a local HTTP proxy.

The application will:

- Listen on `127.0.0.1:8000`.
- Return HTTP 200 for selected paths.
- Return HTTP 404 for unknown paths.
- Provide a simple response body.

The proxy will:

- Listen on `127.0.0.1:8080`.
- Accept HTTP proxy requests.
- Forward requests to the local training application.
- Print request information to the terminal.

This provides a controlled environment for verifying that Dirsearch traffic passes through the proxy.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/proxy-lab
cd ~/dirsearch-labs/proxy-lab
```

---

## 13. Create the Training Web Application

Create:

```text
training_server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


class TrainingHandler(BaseHTTPRequestHandler):

    def do_GET(self):

        path = self.path.split("?")[0]

        routes = {
            "/": "Proxy Training Application",
            "/admin/": "Administrative Training Area",
            "/api/": "Training API",
            "/about/": "About This Application",
            "/health/": "Application Health: OK",
        }

        if path in routes:
            status = 200
            message = routes[path]
        else:
            status = 404
            message = "Resource Not Found"

        body = message.encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        self.wfile.write(body)

        print(f"[{status}] {path}")

    def log_message(self, format, *args):
        return


server = ThreadingHTTPServer(
    ("127.0.0.1", 8000),
    TrainingHandler
)

print("Training application running at http://127.0.0.1:8000/")

server.serve_forever()
```

### Available Endpoints

| Endpoint | Status | Description |
|---|---:|---|
| `/` | 200 | Main application |
| `/admin/` | 200 | Administrative training area |
| `/api/` | 200 | Training API |
| `/about/` | 200 | Application information |
| `/health/` | 200 | Health information |
| Unknown paths | 404 | Resource not found |

---

## 14. Create a Local HTTP Proxy

Create:

```text
http_proxy.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlsplit
import http.client


class TrainingProxyHandler(BaseHTTPRequestHandler):

    def do_GET(self):

        parsed = urlsplit(self.path)

        if parsed.scheme not in ("http", ""):
            self.send_error(400, "Unsupported proxy request")
            return

        if parsed.netloc:
            host = parsed.hostname
            port = parsed.port or 80
            path = parsed.path or "/"

            if parsed.query:
                path += "?" + parsed.query

        else:
            host = self.headers.get("Host")
            port = 80
            path = self.path

        if host not in ("127.0.0.1", "localhost"):
            self.send_error(403, "Training proxy allows localhost only")
            return

        print(f"[PROXY] {self.command} {path} -> {host}:{port}")

        connection = http.client.HTTPConnection(
            host,
            port,
            timeout=10
        )

        headers = {
            key: value
            for key, value in self.headers.items()
            if key.lower() not in (
                "proxy-connection",
                "connection",
                "host"
            )
        }

        try:

            connection.request(
                self.command,
                path,
                headers=headers
            )

            response = connection.getresponse()
            body = response.read()

            self.send_response(
                response.status,
                response.reason
            )

            for key, value in response.getheaders():

                if key.lower() not in (
                    "transfer-encoding",
                    "connection"
                ):
                    self.send_header(key, value)

            self.send_header(
                "Content-Length",
                str(len(body))
            )

            self.end_headers()
            self.wfile.write(body)

            print(
                f"[RESPONSE] {response.status} {path}"
            )

        except Exception as error:

            print(f"[PROXY ERROR] {error}")

            self.send_error(
                502,
                "Training proxy could not reach destination"
            )

        finally:
            connection.close()

    def log_message(self, format, *args):
        return


server = ThreadingHTTPServer(
    ("127.0.0.1", 8080),
    TrainingProxyHandler
)

print("Training HTTP proxy running.")
print("Proxy address: http://127.0.0.1:8080")
print("Allowed destination: localhost only")

server.serve_forever()
```

### Understanding the Proxy

This is a deliberately minimal HTTP forwarding proxy.

It:

- Accepts absolute HTTP request URLs.
- Extracts the destination hostname and port.
- Allows only localhost destinations.
- Forwards GET requests.
- Prints request and response information.

It is designed for this lab, not for general Internet proxy use.

It does not implement HTTPS `CONNECT`, SOCKS, or proxy authentication.

---

## 15. Start Both Services

Open two terminals.

### Terminal 1 — Training Application

```bash
cd ~/dirsearch-labs/proxy-lab
python3 training_server.py
```

Target:

```text
http://127.0.0.1:8000/
```

### Terminal 2 — HTTP Proxy

```bash
cd ~/dirsearch-labs/proxy-lab
python3 http_proxy.py
```

Proxy:

```text
http://127.0.0.1:8080
```

Keep both terminals running.

### Verify the Application Directly

```bash
curl -i http://127.0.0.1:8000/admin/
```

You should receive:

```text
HTTP/1.0 200 OK
```

### Verify the Application Through the Proxy

```bash
curl -i \
  --proxy http://127.0.0.1:8080 \
  http://127.0.0.1:8000/admin/
```

You should receive the same application response.

Inspect the proxy terminal.

You should see a log similar to:

```text
[PROXY] GET /admin/ -> 127.0.0.1:8000
[RESPONSE] 200 /admin/
```

This confirms that curl sent the request through the local proxy.

---

## 16. Prepare a Wordlist

Create:

```text
proxy-wordlist.txt
```

Add:

```text
admin/
api/
about/
health/
dashboard/
login/
profile/
backup/
config/
robots.txt
settings/
status/
users/
uploads/
```

Inspect the wordlist:

```bash
cat ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt
```

The wordlist contains 14 candidates.

---

## 17. Exercise 1 — Run a Direct Scan

First, run Dirsearch without a proxy.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt
```

Observe:

- Discovered paths.
- HTTP status codes.
- Scan duration.
- Training application logs.

The HTTP proxy terminal should not display requests generated by this direct scan.

### Record Your Findings

| Observation | Result |
|---|---|
| Proxy configured | No |
| Discovered paths | |
| HTTP 200 responses | |
| HTTP 404 responses | |
| Proxy log entries | |

### Questions

1. Did Dirsearch connect directly to the application?
2. Did the proxy receive any scan requests?
3. Why is a direct scan different from a proxied scan?

---

## 18. Exercise 2 — Run an HTTP Proxy Scan

Now configure the local HTTP proxy.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt \
  --proxy http://127.0.0.1:8080
```

Observe all three terminals:

1. Dirsearch.
2. Training application.
3. HTTP proxy.

The proxy terminal should display forwarded requests.

### Record Your Findings

| Observation | Result |
|---|---|
| Proxy configured | HTTP |
| Proxy address | `127.0.0.1:8080` |
| Discovered paths | |
| Proxy log entries | |
| Connection errors | |

### Questions

1. Did the proxy receive Dirsearch requests?
2. Did the training application still receive the requests?
3. Were the discovered paths consistent with the direct scan?
4. What evidence confirms that the proxy was used?

---

## 19. Exercise 3 — Use the Short Proxy Option

Dirsearch also supports the short option:

```text
-p
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt \
  -p 127.0.0.1:8080
```

Compare the output with Exercise 2.

### Tasks

- Identify the short option.
- Identify the long option.
- Verify that the proxy receives requests.
- Compare the scan results.

### Questions

1. What is the difference between `-p` and `--proxy`?
2. Why can an explicit proxy scheme improve clarity?
3. When would you prefer the long option?

---

## 20. Exercise 4 — Test a SOCKS5 Proxy

The HTTP proxy created earlier does not support SOCKS.

To test SOCKS5, you need a SOCKS5 proxy service.

One local option is a controlled SOCKS5 service such as Dante, if available in your environment.

The following example uses a locally configured SOCKS5 endpoint:

```text
127.0.0.1:1080
```

Do not assume that a SOCKS5 service is already running.

### Verify the SOCKS5 Service

If you have a local SOCKS5 proxy:

```bash
ss -lntp | grep 1080
```

You can also inspect the port with:

```bash
nc -vz 127.0.0.1 1080
```

A listening port alone does not prove that the SOCKS protocol is working.

### Test with curl

```bash
curl -v \
  --proxy socks5://127.0.0.1:1080 \
  http://127.0.0.1:8000/admin/
```

If the SOCKS5 proxy is correctly configured and can reach the local target, you should receive an HTTP response.

### Run Dirsearch Through SOCKS5

The default async Python engine supports SOCKS5.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt \
  --proxy socks5://127.0.0.1:1080
```

### Tasks

1. Identify the SOCKS5 proxy address.
2. Verify that the service is listening.
3. Test the proxy with curl.
4. Run Dirsearch through the proxy.
5. Compare the results with the HTTP proxy scan.

### Questions

1. What is the difference between an HTTP proxy and SOCKS5?
2. Why can a SOCKS5 proxy forward different types of TCP traffic?
3. Why must the SOCKS5 service support the destination network path?

---

## 21. Exercise 5 — Understand SOCKS5h

SOCKS5h uses SOCKS5 with hostname resolution performed through the proxy.

Compare:

```text
socks5://127.0.0.1:1080
```

With:

```text
socks5h://127.0.0.1:1080
```

### SOCKS5

```bash
curl \
  --proxy socks5://127.0.0.1:1080 \
  http://example.com/
```

### SOCKS5h

```bash
curl \
  --proxy socks5h://127.0.0.1:1080 \
  http://example.com/
```

These examples require a working SOCKS5 service with the appropriate network access.

### Key Difference

With `socks5://`, hostname resolution is normally performed locally by the client.

With `socks5h://`, the hostname is sent to the proxy for resolution.

### Questions

1. What does the `h` represent?
2. Where does hostname resolution occur with SOCKS5h?
3. Why can proxy-side DNS resolution be useful?
4. Why does SOCKS5h not automatically guarantee privacy or anonymity?

---

## 22. Exercise 6 — Configure Proxy Authentication

Proxy authentication is used when a proxy requires credentials.

For this exercise, use a proxy service that you own or control and that explicitly supports username/password authentication.

Example:

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --request-backend native \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth student:TrainingPassword
```

This example demonstrates the option syntax.

It will only work if:

- The proxy supports the required authentication mechanism.
- The selected request engine supports that proxy authentication mode.
- The credentials are valid.
- The proxy is reachable.

### SOCKS5 Authentication Example

```bash
python3 dirsearch.py \
  -u http://example.com/ \
  -w wordlist.txt \
  --request-backend native \
  --proxy socks5://127.0.0.1:1080 \
  --proxy-auth student:TrainingPassword
```

### Tasks

- Identify the proxy authentication option.
- Explain the username/password format.
- Identify which request engine is being used.
- Explain why proxy authentication is separate from target application authentication.

### Questions

1. What does `--proxy-auth` configure?
2. Is proxy authentication the same as HTTP Basic Authentication to the target?
3. Why should real proxy credentials never be committed to Git?
4. Why must authentication compatibility be checked for the selected request engine?

**Important:** These are syntax examples. Do not use the training credentials shown here against a real proxy.

---

## 23. Exercise 7 — Use a Proxy File

Create:

```text
proxies.txt
```

Example contents:

```text
http://127.0.0.1:8080
```

This file contains the local HTTP proxy created earlier.

Now run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt \
  --proxies-file ~/dirsearch-labs/proxy-lab/proxies.txt
```

Inspect the proxy terminal.

You should see the requests passing through the configured proxy.

### Multiple Proxy Entries

A proxy file can contain multiple approved proxy endpoints.

Example:

```text
http://127.0.0.1:8080
socks5://127.0.0.1:1080
http://127.0.0.1:8888
```

Only include proxies that are compatible with the selected request engine and that you are authorized to use.

### Tasks

1. Create a proxy file.
2. Add your local HTTP proxy.
3. Run Dirsearch with `--proxies-file`.
4. Inspect proxy logs.
5. Explain why a proxy file can simplify configuration management.

---

## 24. Exercise 8 — Investigate Proxy Connection Errors

Proxy-related failures can occur before the target application receives any request.

Common problems include:

| Error | Possible Cause |
|---|---|
| Connection refused | Proxy service is not listening. |
| Connection timeout | Proxy is not responding in time. |
| Proxy authentication failed | Credentials are invalid or unsupported. |
| Unsupported proxy scheme | Request engine does not support the selected proxy type. |
| SOCKS negotiation failed | SOCKS service or protocol negotiation failed. |
| DNS resolution failure | Hostname resolution failed at the client or proxy. |
| HTTP 502 from proxy | Proxy could not reach the destination. |
| TLS error | HTTPS tunnel or TLS negotiation failed. |

### Test 1 — Invalid Proxy Port

Try:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/proxy-lab/proxy-wordlist.txt \
  --proxy http://127.0.0.1:9999
```

No proxy service is configured on this port.

Observe the connection error.

### Test 2 — Stop the Local Proxy

1. Stop `http_proxy.py` with `CTRL+C`.
2. Run the HTTP proxy scan again.
3. Observe the error.
4. Restart the proxy.
5. Repeat the scan.

### Test 3 — Inspect the Proxy Logs

Compare:

- Dirsearch output.
- Proxy output.
- Training application output.

Identify which component received the request.

### Questions

1. How can you distinguish a proxy connection failure from a target connection failure?
2. Why should you verify the proxy independently?
3. What does an HTTP 502 response from a proxy usually indicate?
4. Why might a proxy work with one request engine but fail with another?

---

## 25. Understanding Proxy Privacy and Network Visibility

A proxy changes the network path, but it does not automatically make traffic anonymous.

The actual visibility depends on:

- Proxy configuration.
- DNS resolution behavior.
- Whether HTTPS is used.
- TLS certificate validation.
- Proxy logging.
- Network routing.
- The destination application.

### HTTP Traffic

For ordinary HTTP, the proxy can generally inspect the request and response contents.

### HTTPS Traffic

For HTTPS through an HTTP proxy, the client commonly establishes a `CONNECT` tunnel.

The proxy can see connection metadata such as the destination host and port, but the HTTPS application data remains encrypted unless the proxy is configured to perform TLS interception and the client explicitly trusts its inspection certificate.

### SOCKS Traffic

SOCKS forwards network connections without inherently understanding HTTP application content.

The SOCKS proxy still handles connection metadata and may log connection information.

### Important Security Principle

Do not assume that using a proxy automatically provides:

- Anonymity.
- Encryption.
- Protection against traffic monitoring.
- Protection against DNS leaks.
- Authorization to access a target.

Use approved proxy infrastructure and understand its logging and security policies.

---

## 26. Common Mistakes

| Mistake | Why It Is a Problem | Correct Approach |
|---|---|---|
| Using the wrong proxy scheme | The request engine may not support it. | Select a compatible proxy type. |
| Confusing HTTP and SOCKS proxies | They use different protocols. | Identify the proxy protocol first. |
| Assuming SOCKS5h is a different SOCKS version | The `h` indicates proxy-side hostname resolution. | Understand the URL convention. |
| Using an unavailable proxy port | The connection cannot be established. | Verify the proxy service before scanning. |
| Ignoring proxy authentication | The proxy may reject unauthenticated requests. | Configure supported credentials when required. |
| Confusing proxy authentication with target authentication | They authenticate different connections. | Treat proxy and application credentials separately. |
| Assuming every engine supports every SOCKS version | Proxy support differs by request engine. | Check engine compatibility. |
| Using an invalid proxy file | Invalid or unreachable entries can cause failures. | Verify each proxy entry. |
| Assuming proxy use guarantees anonymity | Proxies can log traffic and metadata. | Understand the proxy's security model. |
| Assuming a proxy error means the target is down | The failure may occur before the request reaches the target. | Inspect proxy and target logs separately. |

---

## 27. Practical Exercises

### Exercise 1 — Understand Proxy Architecture

- [ ] Explain the role of a forward proxy.
- [ ] Draw the direct connection flow.
- [ ] Draw the proxied connection flow.
- [ ] Explain why the proxy is an intermediary.

### Exercise 2 — HTTP Proxy

- [ ] Start the local training application.
- [ ] Start the local HTTP proxy.
- [ ] Test the application directly with curl.
- [ ] Test it through the proxy.
- [ ] Run Dirsearch without a proxy.
- [ ] Run Dirsearch with `--proxy`.
- [ ] Compare the proxy logs.

### Exercise 3 — SOCKS Proxy

- [ ] Identify a locally available SOCKS5 service.
- [ ] Verify the listening port.
- [ ] Test the proxy with curl.
- [ ] Run Dirsearch through SOCKS5.
- [ ] Compare SOCKS5 and SOCKS5h.
- [ ] Explain the hostname resolution difference.

### Exercise 4 — Proxy Authentication

- [ ] Inspect the `--proxy-auth` option.
- [ ] Identify the credential format.
- [ ] Explain request-engine compatibility.
- [ ] Explain the difference between proxy authentication and target authentication.

### Exercise 5 — Proxy File

- [ ] Create `proxies.txt`.
- [ ] Add an approved local proxy.
- [ ] Run Dirsearch with `--proxies-file`.
- [ ] Inspect proxy logs.
- [ ] Explain why proxy files are useful.

### Exercise 6 — Troubleshooting

- [ ] Test an invalid proxy port.
- [ ] Stop the local proxy.
- [ ] Run Dirsearch again.
- [ ] Observe the error.
- [ ] Restart the proxy.
- [ ] Verify successful communication.

### Exercise 7 — Write a Proxy Assessment Note

Document:

- Target URL.
- Proxy type.
- Proxy address.
- Request engine.
- Authentication requirements.
- Proxy connectivity result.
- Discovered paths.
- Connection errors.
- Final assessment notes.

---

## 28. Knowledge Check

**Q1.** What is a proxy server?

**Q2.** What is the difference between a forward proxy and a reverse proxy?

**Q3.** What does an HTTP proxy do?

**Q4.** What is the difference between HTTP and SOCKS proxies?

**Q5.** What does SOCKS4a add to SOCKS4?

**Q6.** What does SOCKS5 support?

**Q7.** What does the `h` in SOCKS5h indicate?

**Q8.** What does `--proxy` configure?

**Q9.** What is the short form of `--proxy`?

**Q10.** What does `--proxies-file` do?

**Q11.** What does `--proxy-auth` configure?

**Q12.** What is the difference between proxy authentication and target authentication?

**Q13.** What does `--replay-proxy` do?

**Q14.** Which proxy types are supported by the default async Python engine?

**Q15.** Why must proxy compatibility be checked for the selected request engine?

**Q16.** Does using a proxy automatically make a scan anonymous?

**Q17.** How can you verify that Dirsearch is sending requests through a local proxy?

**Q18.** What does a connection refused error from the proxy usually indicate?

**Q19.** Why should proxy logs and target application logs be inspected separately?

**Q20.** Why should proxy credentials never be committed to a public repository?

---

## 29. Lab Completion Criteria

This lab is complete when:

- You understand forward proxy architecture.
- You can explain HTTP proxies.
- You can explain SOCKS proxies.
- You understand SOCKS4, SOCKS4a, SOCKS5, and SOCKS5h.
- You can configure `--proxy`.
- You can use the short `-p` option.
- You understand `--proxy-auth`.
- You can configure `--proxies-file`.
- You understand `--replay-proxy`.
- You understand request-engine proxy compatibility.
- You can verify HTTP proxy traffic.
- You can identify common proxy connection errors.
- You understand the security limitations of proxy usage.
- You can document a controlled proxy assessment.

**Expected Result:** You can route Dirsearch requests through compatible HTTP and SOCKS proxies, verify proxy communication, understand authentication requirements, and troubleshoot common proxy-related failures.

---

## 30. Part Completion — Part 05

You have completed **Part 05 — Performance and Proxy**.

This part introduced the network and performance controls required to run more predictable content discovery scans.

You should now understand:

- Runtime and thread configuration.
- Asynchronous and synchronous request handling.
- Request-rate control.
- Delays and retries.
- HTTP rate limiting.
- Connection timeouts.
- Common network failures.
- HTTP and SOCKS proxy configuration.
- Proxy authentication.
- Proxy troubleshooting.

### Completed Labs

| Lab | Title | Main Topics |
|---|---|---|
| 22 | Thread Configuration | Threads, async runtime, synchronous stack |
| 23 | Rate Limit and Retry Handling | `--max-rate`, `--delay`, `--retries`, `--skip-on-status` |
| 24 | Timeout and Connection Errors | `--timeout`, DNS, connection failures, TLS |
| 25 | HTTP and SOCKS Proxy | `--proxy`, `--proxies-file`, `--proxy-auth`, SOCKS |

### Completion Checklist

- [ ] Understand Dirsearch runtime modes.
- [ ] Understand thread configuration.
- [ ] Configure maximum request rate.
- [ ] Configure request delays.
- [ ] Configure retries.
- [ ] Recognize HTTP 429 responses.
- [ ] Configure connection timeouts.
- [ ] Diagnose connection refused errors.
- [ ] Diagnose DNS resolution failures.
- [ ] Recognize connection resets.
- [ ] Understand TLS connection errors.
- [ ] Configure an HTTP proxy.
- [ ] Understand SOCKS proxy types.
- [ ] Configure a proxy file.
- [ ] Troubleshoot proxy connection problems.

### Next Part

**Part 06 — Output and Real World**

The next part focuses on saving scan results, interpreting reports, managing scan sessions, discovering backup files, and applying Dirsearch to realistic assessment workflows.

Upcoming labs:

- Lab 26 — Save and Interpret Reports
- Lab 27 — JSON and CSV Results
- Lab 28 — Scan Session Save and Resume
- Lab 29 — Backup File Discovery
- Lab 30 — Web Application Content Assessment
- Lab 31 — Multi-Target Assessment

---

## 31. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Options Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [SOCKS Protocol Version 5 — RFC 1928](https://www.rfc-editor.org/rfc/rfc1928)
- [SOCKS Authentication — RFC 1929](https://www.rfc-editor.org/rfc/rfc1929)
- [HTTP CONNECT Method — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [curl — Proxy Options](https://curl.se/docs/manpage.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>