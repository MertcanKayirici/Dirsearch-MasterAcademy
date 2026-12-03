# 16 — CIDR and Raw Request Input

## 1. Overview

Dirsearch supports target input beyond individual URLs and URL lists.

Two important methods are:

- **CIDR input:** Defines a network range as the target scope.
- **Raw HTTP request input:** Loads a prepared HTTP request from a file.

These methods support different assessment scenarios.

CIDR input is useful when an authorized assessment covers a defined IP range. Raw request input is useful when a particular HTTP request structure must be preserved as the starting point for discovery.

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand CIDR notation.
- Use the `--cidr` option.
- Recognize the relationship between IP ranges and web targets.
- Prepare a raw HTTP request file.
- Use the `--raw` and `--scheme` options.
- Distinguish a complete raw request from a request body file.
- Recognize common configuration mistakes.

---

## 2. Understanding CIDR

CIDR stands for **Classless Inter-Domain Routing**.

It represents an IP address range using an IP address and a prefix length.

Example:

```text
192.0.2.0/28
```

This notation contains two parts:

| Component | Value |
|---|---|
| Network address | `192.0.2.0` |
| Prefix length | `/28` |

The prefix length indicates how many bits belong to the network portion of the address.

For IPv4, an address contains 32 bits.

Therefore:

```text
/28 = 28 network bits
     = 4 host bits
```

The number of addresses represented by a prefix can be calculated as:

\[
2^{32-p}
\]

Where \(p\) is the prefix length.

For `/28`:

\[
2^{32-28}=2^4=16
\]

The range contains 16 IPv4 addresses.

### Common CIDR Examples

| CIDR | Total IPv4 Addresses |
|---|---:|
| `192.0.2.0/24` | 256 |
| `192.0.2.0/25` | 128 |
| `192.0.2.0/26` | 64 |
| `192.0.2.0/27` | 32 |
| `192.0.2.0/28` | 16 |
| `192.0.2.0/30` | 4 |

These are examples using the documentation address range `192.0.2.0/24`.

---

## 3. CIDR Input in Dirsearch

Dirsearch supports CIDR-based target input through:

```bash
--cidr
```

Basic syntax:

```bash
python3 dirsearch.py --cidr 192.0.2.0/28
```

You can also provide a wordlist:

```bash
python3 dirsearch.py \
  --cidr 192.0.2.0/28 \
  -w wordlist.txt
```

This supplies an IP range as the target input.

### Combining CIDR with Other Options

Example:

```bash
python3 dirsearch.py \
  --cidr 192.0.2.0/28 \
  -w wordlist.txt \
  -e php,html \
  -q
```

| Option | Purpose |
|---|---|
| `--cidr` | Specifies the target IP range |
| `-w` | Selects the wordlist |
| `-e` | Specifies extensions |
| `-q` | Enables quiet output |

The example demonstrates option combinations, not a recommendation to scan a range without first defining its scope.

---

## 4. Understanding CIDR-Based Web Discovery

A network range is not the same thing as a list of web applications.

An IP address may:

- Host a web server.
- Host another type of service.
- Be unused.
- Belong to shared infrastructure.
- Require a specific hostname to reach the intended application.

For example, multiple websites can share one IP address through virtual hosting.

This means that an IP address alone may not identify the intended application.

### Conceptual Workflow

```text
       Authorized CIDR Range
                |
                v
        Target Address Space
                |
                v
        Web Target Processing
                |
                v
         HTTP Requests
                |
                v
         Response Evaluation
                |
                v
          Discovery Results
```

This is a conceptual representation of the workflow, not a literal internal execution diagram.

### Important Consideration

CIDR input does not guarantee that every address in the range is a working HTTP target.

Network reachability, ports, virtual hosts, and application configuration can all affect the outcome.

---

## 5. CIDR Scanning Considerations

Scanning an IP range can create a significantly larger workload than scanning one URL.

Before using CIDR input, consider:

### Scope

Confirm that the entire network range is explicitly included in the authorization.

Do not assume that authorization for one hostname covers every address in its surrounding network.

### Request Volume

A larger address range can increase the total number of requests.

### Timeouts and Retries

Unresponsive addresses can increase scan duration.

Dirsearch provides:

```bash
--timeout
```

and:

```bash
--retries
```

For example:

```bash
python3 dirsearch.py \
  --cidr 192.0.2.0/28 \
  -w wordlist.txt \
  --timeout 3 \
  --retries 1
```

These options control request timeout and retry behavior.

### Output Noise

A range may contain addresses that do not host the expected application.

Use appropriate filtering and carefully review the results.

### Virtual Hosting

A web server may host multiple applications on the same IP address.

The hostname and HTTP `Host` header can influence which application responds.

This is an important distinction when performing authorized network-based web discovery.

---

## 6. What Is a Raw HTTP Request?

A raw HTTP request is a textual representation of an HTTP request.

It typically contains:

1. Request line.
2. HTTP headers.
3. Optional request body.

Example:

```http
GET /admin HTTP/1.1
Host: example.com
Accept: */*
User-Agent: Academy-Lab
```

The request line identifies the HTTP method, path, and protocol version.

The headers provide additional request information.

A request body may be included when the method and application require one.

### Request Structure

```text
Request Line
     |
     v
HTTP Headers
     |
     v
Empty Line
     |
     v
Optional Request Body
```

A raw request file preserves this request structure as input for Dirsearch.

---

## 7. Preparing a Raw Request File

Create a file named:

```text
request.txt
```

Example contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
Accept: */*
User-Agent: Academy-Lab
```

The file contains the complete HTTP request information.

For a local lab, Dirsearch can load this file with:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

### Understanding the Options

| Option | Purpose |
|---|---|
| `--raw` | Loads a raw HTTP request file |
| `--scheme` | Specifies the URI scheme when needed |
| `-w` | Selects the wordlist |

### Why Use Raw Requests?

Raw request input can be useful when:

- A particular `Host` header is required.
- A prepared request must be reused.
- Custom headers are needed.
- A request was captured during an authorized testing session.
- The target application has a specific request configuration.

---

## 8. Understanding the Scheme Option

A raw HTTP request may contain:

```http
GET / HTTP/1.1
Host: example.com
```

The request itself does not explicitly specify whether the connection should use HTTP or HTTPS.

Dirsearch cannot always infer the URI scheme from a raw request.

Use:

```bash
--scheme
```

when you need to specify it.

HTTP example:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http
```

HTTPS example:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

Dirsearch also performs automatic scheme detection by default where possible.

However, explicitly specifying the scheme avoids ambiguity when the request file does not provide enough information.

---

## 9. Raw Request vs. Request Body File

This distinction is important.

Dirsearch supports both:

```bash
--raw
```

and:

```bash
--data-file
```

They serve different purposes.

### Raw Request

`--raw` loads the complete HTTP request.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=test
```

Command:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

### Request Body File

`--data-file` loads only the request body.

Example file:

```text
body.txt
```

Contents:

```text
username=admin&password=test
```

Command:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt
```

### Comparison

| Feature | `--raw` | `--data-file` |
|---|---|---|
| Input | Complete HTTP request | Request body only |
| Request line | Included | Not included |
| Headers | Included | Not included |
| Body | Optional | File contents |
| Main purpose | Reuse a prepared request | Supply a saved request body |

**Remember:** A body file is not a complete raw HTTP request.

---

## 10. Raw Request and Custom Headers

A raw request can include custom headers.

Example:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
Accept: text/html
X-Academy-Lab: true
User-Agent: Academy-Lab
```

The request contains:

- A custom `Accept` header.
- A custom `X-Academy-Lab` header.
- A custom `User-Agent`.

This can be useful when testing applications that expect specific HTTP request metadata.

For broader header configuration, Dirsearch also provides command-line header options such as:

```bash
-H
```

and:

```bash
--headers-file
```

These options are covered in detail in Lesson 24.

---

## 11. Common Mistakes

### Mistake 1 — Confusing CIDR with a URL List

A CIDR range describes an IP address range.

A URL list contains explicit target URLs.

They are different target input methods.

### Mistake 2 — Using an Unauthorized Network Range

CIDR input may represent many addresses.

Always verify the entire range before scanning.

### Mistake 3 — Forgetting the Scheme

A raw request does not always provide enough information to determine the connection scheme.

Use `--scheme` when needed.

### Mistake 4 — Using `--data-file` for a Complete HTTP Request

Incorrect:

```bash
python3 dirsearch.py \
  --data-file request.txt
```

`--data-file` is for the request body.

Use:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

when the file contains the complete HTTP request.

### Mistake 5 — Treating an IP Address as a Unique Website

One IP address can serve multiple websites.

The `Host` header can influence which application responds.

### Mistake 6 — Ignoring Request Volume

A CIDR scan can produce a large number of requests.

Use appropriate timeouts, retries, and scope limits.

---

## 12. Practical Exercises

Perform these exercises only against a local lab or systems explicitly authorized for testing.

### Exercise 1 — Understand CIDR

Calculate the number of IPv4 addresses represented by:

```text
192.0.2.0/28
```

Use:

\[
2^{32-p}
\]

Explain what the prefix length represents.

### Exercise 2 — CIDR Input

Inspect the help output:

```bash
python3 dirsearch.py -hh
```

Find the option responsible for CIDR-based target input.

### Exercise 3 — Prepare a Raw Request

Create:

```text
request.txt
```

Contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8080
Accept: */*
User-Agent: Academy-Lab
```

Identify the request line and headers.

### Exercise 4 — Load the Raw Request

Run against your local lab:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme http \
  -w wordlist.txt
```

Observe how Dirsearch receives the prepared request.

### Exercise 5 — Compare Request Files

Create two files:

`request.txt`:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded

username=student&password=lab
```

`body.txt`:

```text
username=student&password=lab
```

Explain why the first file is appropriate for `--raw` and the second for `--data-file`.

### Exercise 6 — Explain the Scheme

Why might a raw request require:

```bash
--scheme https
```

even when the request contains a valid `Host` header?

---

## 13. Knowledge Check

**Question 1**

What does CIDR represent?

**Question 2**

Which Dirsearch option accepts a CIDR target?

**Question 3**

How many IPv4 addresses are represented by a `/28` prefix?

**Question 4**

What is the purpose of `--raw`?

**Question 5**

What is the purpose of `--scheme`?

**Question 6**

What is the difference between `--raw` and `--data-file`?

**Question 7**

Why can multiple websites respond from the same IP address?

**Question 8**

Why should CIDR scanning be carefully scoped?

### Answer Key

1. An IP address range represented by an address and prefix length.
2. `--cidr`.
3. 16 addresses.
4. It loads a complete HTTP request from a file.
5. It specifies the URI scheme when the scheme cannot be reliably inferred.
6. `--raw` loads a complete HTTP request, while `--data-file` loads only the request body.
7. Because web servers can host multiple virtual hosts on one IP address.
8. Because the range can include many addresses, and authorization for one host does not automatically authorize the entire network.

---

## 14. Key Takeaways

- CIDR represents an IP address range.
- Dirsearch uses `--cidr` for CIDR-based target input.
- Network ranges and URL lists are different input methods.
- Raw HTTP requests can be loaded through `--raw`.
- A raw request can contain a request line, headers, and an optional body.
- `--scheme` specifies HTTP or HTTPS when needed.
- `--data-file` loads a request body, not a complete HTTP request.
- Virtual hosting means multiple websites may share one IP address.
- Always verify network authorization and manage request volume carefully.

---

## 15. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [RFC 4632 — Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>