# Proxy and Network Options

## 1. Overview

Dirsearch supports proxy and network configuration for controlling how HTTP requests are sent to target applications.

These options are useful when:

- Requests need to pass through an intercepting proxy.
- A scan must use a SOCKS proxy.
- Multiple proxy servers are available.
- Network traffic needs to be inspected.
- A specific server IP address must be used.
- A particular network interface is required.
- Findings need to be replayed through another proxy.

Dirsearch supports HTTP and SOCKS proxies, proxy authentication, proxy lists, Tor integration, and additional network settings.

This reference covers the available options and their practical usage.

## 2. Quick Reference

| Option | Description |
|---|---|
| `-p`, `--proxy` | Specify a proxy URL; can be repeated |
| `--proxies-file` | Load proxy servers from a file |
| `--proxy-auth` | Specify proxy authentication credentials |
| `--replay-proxy` | Replay discovered paths through another proxy |
| `--tor` | Use Tor as a proxy |
| `--ip` | Specify the target server IP address |
| `--interface` | Specify the network interface |
| `--scheme` | Specify the URL scheme when it cannot be inferred |
| `--timeout` | Set the connection timeout |
| `--max-rate` | Limit requests per second |
| `--delay` | Set a delay between requests |
| `--retries` | Set the number of retries for failed requests |

## 3. Proxy Basics

A proxy server acts as an intermediary between a client and a destination server.

Without a proxy:

```text
Dirsearch
    |
    v
Target Web Server
```

With a proxy:

```text
Dirsearch
    |
    v
Proxy Server
    |
    v
Target Web Server
```

The proxy receives requests from Dirsearch and forwards them to the target.

Depending on the proxy type and configuration, it may also inspect, log, or modify HTTP traffic.

## 4. Supported Proxy Types

Dirsearch supports HTTP and SOCKS proxies.

### 4.1 HTTP Proxy

An HTTP proxy can forward HTTP requests and establish tunnels for HTTPS connections.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080
```

### 4.2 SOCKS5 Proxy

SOCKS5 is a general-purpose proxy protocol.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5://127.0.0.1:1080
```

### 4.3 SOCKS5h Proxy

SOCKS5h allows hostname resolution to be handled through the proxy.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5h://127.0.0.1:1080
```

This can be useful when DNS resolution should happen through the proxy rather than locally.

### 4.4 SOCKS4 and SOCKS4a

The threaded and native request engines support SOCKS4 and SOCKS4a.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks4://127.0.0.1:9050 \
  --sync
```

SOCKS4 defines a user ID mechanism rather than username/password authentication. When SOCKS4 requires a user ID, use the threaded engine.

### 4.5 Proxy Compatibility

Proxy protocol support depends on the selected request engine.

| Proxy Type | Async Engine | Threaded Engine | Native Engine |
|---|---|---|---|
| HTTP/HTTPS | Supported | Supported | Supported |
| SOCKS4 | Not supported | Supported | Supported |
| SOCKS4a | Not supported | Supported | Supported |
| SOCKS5 | Supported | Supported | Supported |
| SOCKS5h | Supported | Supported | Supported |

The native backend supports username/password proxy authentication for HTTP(S) and SOCKS5.

The async engine supports SOCKS5 and SOCKS5h.

Always check the installed version and selected backend when configuring proxies.

## 5. Single Proxy Configuration

Use `-p` or `--proxy` to specify a proxy server.

### Option

```text
-p PROXY
--proxy PROXY
```

### Example: HTTP Proxy

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy 127.0.0.1:8080
```

### Example: Explicit HTTP Scheme

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080
```

### Example: SOCKS5 Proxy

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5://127.0.0.1:1080
```

### Example: SOCKS5h Proxy

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5h://127.0.0.1:1080
```

### When to Use

Use a single proxy when:

- Testing through Burp Suite or another intercepting proxy.
- Connecting through a local proxy service.
- Routing traffic through a specific network gateway.
- Inspecting HTTP requests and responses.

## 6. Multiple Proxy Servers

Dirsearch supports multiple proxy configurations.

The `--proxy` option can be specified more than once.

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080 \
  --proxy socks5://127.0.0.1:1080
```

Multiple proxy entries can be useful when several proxy endpoints are available.

For larger configurations, use a proxy file instead.

## 7. Proxy List File

Use `--proxies-file` to load proxy servers from a file.

### Option

```text
--proxies-file PATH
```

### Example File

`proxyservers.txt`:

```text
http://127.0.0.1:8080
socks5://127.0.0.1:1080
socks5h://127.0.0.1:1081
http://10.0.0.10:3128
```

### Execution

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxies-file proxyservers.txt
```

### When to Use

Proxy files are useful when:

- Several proxy endpoints are available.
- Proxy configurations need to be reused.
- Proxy lists need to be maintained separately.
- A scan requires proxy randomization.

The official usage guide recommends proxy randomization through `--proxies-file` when dealing with server request limits.

Do not assume that a proxy list guarantees successful distribution or anonymity. Proxy behavior depends on the configured endpoints and request backend.

## 8. Proxy Authentication

Some proxy servers require credentials before forwarding requests.

Use `--proxy-auth` to specify proxy authentication credentials.

### Option

```text
--proxy-auth CREDENTIAL
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth "proxyuser:proxypassword"
```

### Important Notes

- Proxy authentication is different from target application authentication.
- `--proxy-auth` authenticates to the proxy.
- `--auth` authenticates to the target application.
- Proxy authentication requirements depend on the proxy server.
- Do not publish real proxy credentials in repositories or shared logs.

## 9. Replay Proxy

The `--replay-proxy` option sends requests for discovered paths through another proxy.

This is useful when the initial discovery process and the subsequent request inspection need to use different proxy configurations.

### Option

```text
--replay-proxy PROXY
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --replay-proxy http://127.0.0.1:8080
```

### Example Workflow

```text
Initial discovery
       |
       v
Dirsearch finds paths
       |
       v
Discovered paths are replayed
       |
       v
Replay Proxy
       |
       v
Target Web Server
```

### When to Use

Use a replay proxy when:

- Discovered paths need additional inspection.
- A separate proxy should handle requests to matched paths.
- Findings need to be reviewed through an intercepting proxy.

A replay proxy is not the same as the primary `--proxy` option.

## 10. Tor Integration

Dirsearch provides the `--tor` option to use Tor as a proxy.

### Option

```text
--tor
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --tor
```

### Important Notes

- A working Tor service must be available.
- Tor connectivity does not guarantee anonymity.
- DNS behavior depends on the selected configuration and backend.
- The target may still identify the application through other request characteristics.
- Tor does not provide authorization to test a target.

Use Tor only when it is permitted by the testing environment and applicable rules.

## 11. Target IP Configuration

Use `--ip` to specify the server IP address.

### Option

```text
--ip IP
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --ip 192.0.2.10
```

This allows the target hostname and the specified server IP to be configured separately.

### When to Use

This can be useful when:

- A hostname must be tested against a specific server IP.
- DNS resolution does not point to the intended test server.
- A particular server behind a known hostname must be examined.

### Important Considerations

The hostname and IP address serve different purposes.

- The hostname identifies the application.
- The IP address identifies the network destination.

HTTPS certificate validation, TLS Server Name Indication (SNI), and virtual-host behavior may affect the result.

## 12. Network Interface Selection

Use `--interface` to specify the network interface.

### Option

```text
--interface NETWORK_INTERFACE
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  --interface eth0
```

### Example: Linux Interfaces

Common interface names include:

```text
eth0
wlan0
ens33
tun0
```

The actual names depend on the operating system and network configuration.

### Find Available Interfaces

On Linux:

```bash
ip address
```

Or:

```bash
ip link show
```

### When to Use

Interface selection can be useful when:

- Multiple network interfaces are available.
- A VPN interface must be selected.
- Traffic needs to use a specific network route.
- A lab environment has separate network adapters.

The selected interface must exist and be usable by the process.

## 13. URL Scheme Configuration

The `--scheme` option specifies the URI scheme when it cannot be inferred.

### Option

```text
--scheme SCHEME
```

### Example

```bash
python3 dirsearch.py \
  -u example.com \
  --scheme https
```

Dirsearch normally detects the scheme automatically.

For raw HTTP requests, the scheme may need to be specified explicitly.

Example:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

### Common Schemes

| Scheme | Description |
|---|---|
| `http` | HTTP communication |
| `https` | HTTP over TLS |

Do not confuse `--scheme` with proxy configuration. It specifies the target URL scheme, not the proxy protocol.

## 14. Connection and Request Rate Options

Network behavior also depends on connection settings and request rate controls.

### 14.1 Timeout

Option:

```text
--timeout TIMEOUT
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --timeout 10
```

This sets the connection timeout.

### 14.2 Maximum Request Rate

Option:

```text
--max-rate RATE
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-rate 10
```

This limits the maximum request rate to the configured number of requests per second.

### 14.3 Request Delay

Option:

```text
--delay DELAY
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --delay 0.5
```

This configures a delay between requests.

### 14.4 Retries

Option:

```text
--retries RETRIES
```

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --retries 2
```

This specifies how many times failed requests should be retried.

### Comparison

| Option | Purpose |
|---|---|
| `--timeout` | Controls connection timeout |
| `--max-rate` | Limits requests per second |
| `--delay` | Adds a delay between requests |
| `--retries` | Controls retry attempts |

These options are useful for managing network reliability and request volume.

## 15. Proxy and Network Workflows

### Workflow 1: Inspect Traffic Through Burp Suite

Start Burp Suite and configure its proxy listener.

Then run:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080
```

Configure Burp Suite to accept the connection and inspect the requests.

For HTTPS inspection, configure the appropriate certificate trust settings in the testing environment.

### Workflow 2: Use a SOCKS5 Proxy

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy socks5://127.0.0.1:1080
```

### Workflow 3: Use a Proxy List

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxies-file proxyservers.txt
```

### Workflow 4: Use an Authenticated Proxy

```bash
python3 dirsearch.py \
  -u https://example.com \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth "proxyuser:proxypassword"
```

### Workflow 5: Use a Specific Server IP

```bash
python3 dirsearch.py \
  -u https://example.com \
  --ip 192.0.2.10
```

### Workflow 6: Select a Network Interface

```bash
python3 dirsearch.py \
  -u https://example.com \
  --interface eth0
```

### Workflow 7: Controlled Network Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  --timeout 10 \
  --max-rate 5 \
  --delay 0.2 \
  --retries 1
```

## 16. Common Mistakes

### Mistake 1: Using the Wrong Proxy Scheme

Incorrect:

```bash
--proxy socks5://127.0.0.1:8080
```

when the service is actually an HTTP proxy.

**Correction:** Use the protocol supported by the proxy server.

```bash
--proxy http://127.0.0.1:8080
```

### Mistake 2: Proxy Server Is Not Running

A correctly formatted proxy URL does not guarantee that a proxy service is available.

**Correction:** Verify the proxy address, port, and service status.

### Mistake 3: Confusing Proxy Authentication with Target Authentication

These options serve different purposes:

```text
--proxy-auth
```

Authenticates to the proxy.

```text
--auth
```

Authenticates to the target application.

### Mistake 4: Using an Unsupported SOCKS Protocol with the Selected Backend

Proxy protocol support differs between the async, threaded, and native engines.

**Correction:** Check backend compatibility before starting the scan.

### Mistake 5: Assuming SOCKS5 and SOCKS5h Are Identical

SOCKS5h allows hostname resolution through the proxy.

**Correction:** Choose the scheme according to the required DNS behavior.

### Mistake 6: Ignoring TLS Certificate Issues

Intercepting proxies may use their own certificates for HTTPS inspection.

**Correction:** Configure certificate trust appropriately in the testing environment.

### Mistake 7: Selecting a Nonexistent Interface

An incorrect interface name may prevent the expected network configuration from working.

**Correction:** Check available interfaces with:

```bash
ip address
```

### Mistake 8: Using Too Many Proxies Without Validation

Some proxy endpoints may be unavailable, slow, or incorrectly configured.

**Correction:** Validate proxy connectivity before using a proxy list.

## 17. Option Comparison

| Requirement | Option |
|---|---|
| Configure one proxy | `-p`, `--proxy` |
| Load multiple proxies from a file | `--proxies-file` |
| Authenticate to a proxy | `--proxy-auth` |
| Replay findings through a proxy | `--replay-proxy` |
| Use Tor | `--tor` |
| Specify target server IP | `--ip` |
| Select network interface | `--interface` |
| Specify target URL scheme | `--scheme` |
| Set connection timeout | `--timeout` |
| Limit request rate | `--max-rate` |
| Add request delay | `--delay` |
| Configure retries | `--retries` |

## 18. Quick Reference

```bash
# HTTP proxy
python3 dirsearch.py -u https://example.com \
  --proxy http://127.0.0.1:8080

# SOCKS5 proxy
python3 dirsearch.py -u https://example.com \
  --proxy socks5://127.0.0.1:1080

# SOCKS5h proxy
python3 dirsearch.py -u https://example.com \
  --proxy socks5h://127.0.0.1:1080

# Multiple proxy entries
python3 dirsearch.py -u https://example.com \
  --proxy http://127.0.0.1:8080 \
  --proxy socks5://127.0.0.1:1080

# Proxy list
python3 dirsearch.py -u https://example.com \
  --proxies-file proxyservers.txt

# Proxy authentication
python3 dirsearch.py -u https://example.com \
  --proxy http://127.0.0.1:8080 \
  --proxy-auth "username:password"

# Replay proxy
python3 dirsearch.py -u https://example.com \
  --replay-proxy http://127.0.0.1:8080

# Tor
python3 dirsearch.py -u https://example.com \
  --tor

# Specific server IP
python3 dirsearch.py -u https://example.com \
  --ip 192.0.2.10

# Network interface
python3 dirsearch.py -u https://example.com \
  --interface eth0

# URL scheme
python3 dirsearch.py -u example.com \
  --scheme https

# Connection timeout
python3 dirsearch.py -u https://example.com \
  --timeout 10

# Maximum request rate
python3 dirsearch.py -u https://example.com \
  --max-rate 10

# Request delay
python3 dirsearch.py -u https://example.com \
  --delay 0.5

# Retry configuration
python3 dirsearch.py -u https://example.com \
  --retries 2
```

## 19. Important Notes

- Dirsearch supports HTTP and SOCKS proxies.
- Proxy protocol compatibility depends on the request backend.
- `--proxy` can be repeated.
- `--proxies-file` loads proxy endpoints from a file.
- `--proxy-auth` authenticates to the proxy, not the target.
- `--replay-proxy` handles replay requests for discovered paths.
- `--tor` enables Tor proxy integration.
- `--ip` specifies the target server IP.
- `--interface` selects a network interface.
- `--scheme` specifies the target URL scheme when needed.
- Timeout, rate, delay, and retry settings influence network behavior.
- Proxy usage does not guarantee anonymity or authorization.
- Always test within the explicitly authorized network scope.

## 20. Official References

- [Dirsearch Usage Guide — Proxy Support](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Configuration](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>