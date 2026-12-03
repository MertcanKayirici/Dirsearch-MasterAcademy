

# Target Specification

## 1. Introduction

Before Dirsearch can discover web content, it needs to know which target should be scanned.

A target represents the web application or server against which discovery requests will be performed.

Dirsearch supports several ways to specify targets, including:

- A single URL.
- Multiple URLs.
- A URL list file.
- Standard input (stdin).
- A CIDR network range.
- A raw HTTP request file.

Understanding these methods helps you select the appropriate target input for different scanning scenarios.

In this lesson, you will learn:

- How to specify a target URL.
- How to scan multiple URLs.
- How to load targets from a file.
- How to provide targets through stdin.
- How CIDR-based target specification works.
- How to use raw HTTP requests.
- How to troubleshoot target specification problems.

**Authorization requirement:** Only scan systems and network ranges that you own or have explicit permission to assess.

## 2. What Is a Target?

A target is the destination against which Dirsearch performs web content discovery.

For example:

```text
http://127.0.0.1:8000/
```

This target contains several components:

| Component | Value | Description |
|---|---|---|
| Scheme | `http` | Communication protocol |
| Host | `127.0.0.1` | Target IP address |
| Port | `8000` | Service port |
| Path | `/` | Initial application path |

Another example:

```text
https://example.local/
```

Here:

- `https` is the scheme.
- `example.local` is the hostname.
- `/` is the requested path.
- The default HTTPS port is 443 when no explicit port is provided.

Dirsearch uses the supplied target information to construct requests for candidate paths.

## 3. Specifying a Single Target

The most common way to specify a target is with the `-u` or `--url` option.

### 3.1 Using the Short Option

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

### 3.2 Using the Long Option

```bash
python3 dirsearch.py --url http://127.0.0.1:8000/
```

Both commands specify the same target.

### 3.3 Target with Extensions

You can combine the target with extension selection:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html,js
```

### 3.4 Target with a Custom Wordlist

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt
```

The `-u` option identifies the target, while `-w` selects the wordlist.

## 4. Specifying Multiple Targets

Dirsearch supports specifying multiple target URLs through repeated `-u` options.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -u http://127.0.0.1:8001/
```

This command supplies two targets.

You can also combine multiple targets with other scanning options:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -u http://127.0.0.1:8001/ \
  -e php,html \
  -w wordlist.txt
```

### 4.1 Why Use Multiple Targets?

Multiple target input is useful when:

- Testing several local development services.
- Assessing multiple authorized web applications.
- Comparing different environments.
- Performing an approved assessment across several application endpoints.

### 4.2 Important Considerations

When specifying multiple targets:

- Verify that every target is authorized.
- Check that each URL is correctly formatted.
- Consider the combined request volume.
- Keep track of which results belong to which target.

Multiple targets do not mean that every target necessarily has the same application structure or behavior.

## 5. Loading Targets from a File

When working with many URLs, writing every target directly in the command can become inconvenient.

Dirsearch supports loading targets from a file with `-l` or `--urls-file`.

### 5.1 Create a Target List

Create a file named:

```text
targets.txt
```

Example contents:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8001/
http://localhost:8080/
```

Each line contains a target URL.

### 5.2 Execute Dirsearch with the Target List

```bash
python3 dirsearch.py -l targets.txt
```

You can also use the long option:

```bash
python3 dirsearch.py --urls-file targets.txt
```

### 5.3 Target List with Extensions

```bash
python3 dirsearch.py \
  -l targets.txt \
  -e php,html,js
```

### 5.4 Target List with a Custom Wordlist

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

### 5.5 Target File Structure

A simple target file looks like this:

```text
targets.txt
│
├── http://127.0.0.1:8000/
├── http://127.0.0.1:8001/
└── http://localhost:8080/
```

The file is simply an input source containing target URLs.

**Important:** The exact accepted file format and behavior should be verified against the installed version's CLI help.

## 6. Reading Targets from Standard Input (stdin)

Dirsearch can also receive targets through standard input.

Standard input, commonly called stdin, is a stream of data provided to a running process.

This allows Dirsearch to receive target URLs from another command.

### 6.1 Using the `--stdin` Option

The `--stdin` option tells Dirsearch to read target URLs from standard input.

Example:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

The command performs two operations:

1. `cat targets.txt` writes the file contents to standard output.
2. The pipe (`|`) passes that output to Dirsearch as standard input.

Dirsearch then reads the supplied targets.

### 6.2 Understanding the Pipe Operator

The pipe operator connects the output of one command to the input of another.

Conceptually:

```text
+------------------+
|   targets.txt    |
+--------+---------+
         |
         v
+------------------+
|   cat command    |
+--------+---------+
         |
         | Standard Output
         v
+------------------+
|       Pipe       |
+--------+---------+
         |
         | Standard Input
         v
+------------------+
|     Dirsearch    |
|    --stdin       |
+------------------+
```

### 6.3 When Is stdin Useful?

Standard input is useful when:

- Another program produces target URLs.
- You want to connect command-line tools.
- You need to process generated target lists.
- You want to avoid creating an intermediate file.

For example, you can use a simple command to supply a local target:

```bash
printf '%s\n' 'http://127.0.0.1:8000/' | \
  python3 dirsearch.py --stdin
```

## 7. CIDR-Based Target Specification

CIDR stands for Classless Inter-Domain Routing.

It is a notation used to represent IP address ranges.

Dirsearch supports CIDR-based target specification through the `--cidr` option.

Example syntax:

```bash
python3 dirsearch.py --cidr 192.168.1.0/24
```

This identifies an IP network range rather than a single URL.

### 7.1 Understanding CIDR Notation

Consider:

```text
192.168.1.0/24
```

It contains two parts:

| Part | Meaning |
|---|---|
| `192.168.1.0` | Network address |
| `/24` | Network prefix length |

The prefix length determines how many bits represent the network portion.

For an IPv4 `/24` network, the address range is:

```text
192.168.1.0 - 192.168.1.255
```

This represents 256 total addresses in the block.

### 7.2 CIDR Is Not the Same as a URL

A URL identifies a web resource or endpoint.

A CIDR block identifies an IP network range.

Compare:

```text
http://192.168.1.10/
```

With:

```text
192.168.1.0/24
```

The first is a URL.

The second is a network range.

### 7.3 Important Considerations

CIDR-based scanning requires additional care.

Before using it:

- Confirm that the entire range is within your authorization.
- Understand which hosts may receive requests.
- Confirm the expected web service and port behavior.
- Use conservative request settings.
- Avoid scanning unrelated network segments.

A CIDR range may contain many addresses. The resulting request volume can be significantly larger than a single-target scan.

Do not use CIDR-based scanning against networks without explicit authorization.

## 8. Loading Targets from a Raw HTTP Request

Sometimes a web application requires specific request details.

For example, the application may depend on:

- A particular HTTP Host header.
- Custom headers.
- A specific request path.
- Cookies.
- A request body.

Dirsearch supports importing a complete raw HTTP request from a file through the `--raw` option.

### 8.1 Create a Raw Request File

Create:

```text
request.txt
```

Example contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Academy-Lab
Accept: */*
```

This file contains a complete HTTP request line and headers.

### 8.2 Execute Dirsearch

```bash
python3 dirsearch.py --raw request.txt
```

### 8.3 Understanding Raw Request Components

| Component | Example | Purpose |
|---|---|---|
| Method | `GET` | HTTP request method |
| Path | `/` | Initial request path |
| Protocol version | `HTTP/1.1` | HTTP version |
| Host | `127.0.0.1:8000` | Host header |
| User-Agent | `Academy-Lab` | Client identification |
| Accept | `*/*` | Accepted response media types |

### 8.4 Specifying the Scheme

A raw request does not always provide enough information to determine whether the target should use HTTP or HTTPS.

You can specify the scheme with:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

The current implementation can automatically detect the scheme in supported cases, but explicitly specifying it is useful when the correct protocol is known.

**Important:** Use `--raw` for a complete HTTP request. If you only need to supply a request body, use `-d` or `--data-file` instead.

## 9. Comparing Target Input Methods

Dirsearch provides several target input methods.

| Method | Option | Input |
|---|---|---|
| Single target | `-u` / `--url` | One URL |
| Multiple targets | Repeated `-u` | Multiple URLs |
| Target file | `-l` / `--urls-file` | File containing URLs |
| Standard input | `--stdin` | Stream of URLs |
| CIDR range | `--cidr` | IP network range |
| Raw request | `--raw` | File containing an HTTP request |

### 9.1 Choosing the Correct Method

| Scenario | Recommended Input Method |
|---|---|
| Testing one local application | `-u` |
| Testing two local applications | Repeated `-u` |
| Testing a prepared URL list | `-l` |
| Receiving URLs from another command | `--stdin` |
| Authorized network-range assessment | `--cidr` |
| Reusing a complete HTTP request | `--raw` |

Choose the method that matches the structure of your target information.

## 10. Common Target Specification Mistakes

### 10.1 Missing URL Scheme

Incorrect:

```bash
python3 dirsearch.py -u 127.0.0.1:8000
```

The target is missing an explicit URL scheme.

Correct:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

### 10.2 Incorrect URL List Path

Incorrect:

```bash
python3 dirsearch.py -l missing.txt
```

If the file does not exist, Dirsearch cannot read the intended target list.

Check the file location:

```bash
ls
```

Or provide an absolute path:

```bash
python3 dirsearch.py -l /path/to/targets.txt
```

### 10.3 Using stdin Without Supplying Input

Incorrect:

```bash
python3 dirsearch.py --stdin
```

This command expects target data through standard input.

A suitable example is:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

### 10.4 Confusing CIDR with a URL

Incorrect:

```bash
python3 dirsearch.py -u 192.168.1.0/24
```

This supplies a network range where a URL is expected.

For an authorized CIDR assessment, use:

```bash
python3 dirsearch.py --cidr 192.168.1.0/24
```

### 10.5 Incorrect Raw Request File

A raw request file should contain a valid HTTP request structure.

Incorrect:

```text
127.0.0.1:8000
```

This is not a complete HTTP request.

A basic request file should include a request line and the required headers:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
```

### 10.6 Incorrect Scheme

If the target expects HTTPS but the request uses HTTP, the connection may fail or produce unexpected results.

Check the target protocol and use the correct scheme.

For raw requests, use `--scheme` when necessary.

## 11. Practical Exercise

Use a local web application or a controlled lab environment.

### Exercise 1 — Single Target

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

Identify:

1. The target option.
2. The target URL.
3. The scheme.
4. The host.
5. The port.

### Exercise 2 — Multiple Targets

Create two local test services or use two authorized local application endpoints.

Run Dirsearch with repeated `-u` options.

Observe how the application processes the supplied targets.

### Exercise 3 — Target List

Create a file named:

```text
targets.txt
```

Add two authorized local URLs.

Execute:

```bash
python3 dirsearch.py -l targets.txt
```

### Exercise 4 — Standard Input

Run:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

Explain the role of:

- `cat`
- `|`
- `--stdin`

### Exercise 5 — CIDR Notation

Without running a scan, explain the meaning of:

```text
192.168.1.0/24
```

Identify:

1. The network address.
2. The prefix length.
3. The total number of IPv4 addresses in the block.

### Exercise 6 — Raw HTTP Request

Create a raw request file containing:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Dirsearch-Academy
Accept: */*
```

Then inspect the request and identify its method, path, host, and headers.

## 12. Knowledge Check

**1. Which option specifies a single target URL?**

A. `-w`

B. `-u`

C. `-t`

D. `-e`

**2. Which option loads target URLs from a file?**

A. `--raw`

B. `--stdin`

C. `-l`

D. `--cidr`

**3. What does `--stdin` do?**

A. Reads target URLs from standard input.

B. Creates a wordlist.

C. Changes the HTTP method.

D. Generates a report.

**4. What does CIDR represent?**

A. An HTTP response code.

B. A file extension.

C. An IP network range.

D. A web directory.

**5. Which option specifies a CIDR target?**

A. `-u`

B. `--cidr`

C. `-w`

D. `--raw`

**6. Which option loads a complete raw HTTP request from a file?**

A. `--raw`

B. `--stdin`

C. `--urls-file`

D. `--scheme`

**7. What is the purpose of the pipe operator (`|`)?**

A. It changes the target port.

B. It connects one command's output to another command's input.

C. It enables recursive scanning.

D. It selects file extensions.

**8. Which target input method is appropriate for a prepared file containing multiple URLs?**

A. `-e`

B. `-t`

C. `-l`

D. `-H`

## 13. Key Takeaways

- A target identifies the web application or network destination being assessed.
- `-u` or `--url` specifies a target URL.
- Multiple URLs can be supplied using repeated `-u` options.
- `-l` or `--urls-file` loads targets from a file.
- `--stdin` reads target URLs from standard input.
- `--cidr` specifies an IP network range.
- `--raw` loads a complete HTTP request from a file.
- `--scheme` can specify the protocol for raw requests.
- A URL and a CIDR block represent different types of target information.
- Target selection must always respect authorization boundaries.

## 14. References

- [Dirsearch Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [RFC 3986 — Uniform Resource Identifier](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 4632 — Classless Inter-Domain Routing](https://www.rfc-editor.org/rfc/rfc4632)

## 15. Next Lesson

Continue to:

[09 — HTTP Methods and Requests](09_HTTP_Methods_and_Requests.md)

In the next lesson, you will explore HTTP methods, request construction, and how different request methods affect web content discovery.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

