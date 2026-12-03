

# 25. User-Agent and Randomization

## Overview

The User-Agent is an HTTP request header that identifies the client software making a request.

Web servers and applications can inspect this header to understand which client is communicating with them.

Dirsearch provides two options for controlling the User-Agent:

- `--user-agent`
- `--random-agent`

This lesson covers:

- Understanding the User-Agent header.
- Setting a custom User-Agent.
- Using a randomly selected User-Agent.
- Comparing custom and random User-Agent behavior.
- Understanding the limitations of User-Agent identification.

> **Lab safety:** Perform the exercises only against systems you own or have explicit permission to test. User-Agent changes do not provide authorization or guarantee anonymity.

## 1. Understanding the User-Agent Header

The User-Agent is an HTTP request header that identifies the client software.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: text/html
```

A server may use the User-Agent value for:

- Client identification.
- Compatibility decisions.
- Request logging.
- Analytics.
- Application-specific request handling.

A User-Agent string can contain information about the browser, operating system, and rendering engine.

However, the value is supplied by the client. It is not reliable proof of the actual software or operating system.

## 2. Setting a Custom User-Agent

Dirsearch provides:

```bash
--user-agent
```

This option allows you to specify the User-Agent string used for requests.

**Basic syntax:**

```bash
--user-agent "USER_AGENT_VALUE"
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --user-agent "Dirsearch-Academy-Lab/1.0"
```

The resulting request contains:

```http
User-Agent: Dirsearch-Academy-Lab/1.0
```

### Why use a custom User-Agent?

A custom User-Agent can be useful when:

- Testing how an application handles different client identifiers.
- Identifying User-Agent-dependent application behavior.
- Making requests identifiable in your own server logs.
- Reproducing a specific test configuration.

For example, an application may return different content depending on the User-Agent value.

Using a known test value makes it easier to reproduce and analyze that behavior.

## 3. Using a Random User-Agent

Dirsearch also provides:

```bash
--random-agent
```

This option selects a random User-Agent for each request.

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --random-agent
```

Instead of using one fixed User-Agent value, requests use randomly selected User-Agent values.

### Understanding the behavior

Consider a scan that generates several requests.

With a custom User-Agent:

```text
Request 1: Dirsearch-Academy-Lab/1.0
Request 2: Dirsearch-Academy-Lab/1.0
Request 3: Dirsearch-Academy-Lab/1.0
```

With `--random-agent`:

```text
Request 1: Random User-Agent A
Request 2: Random User-Agent B
Request 3: Random User-Agent C
```

The exact values depend on the random User-Agent selection.

**Important:** Randomizing the User-Agent does not make requests anonymous, hide your IP address, or guarantee that security systems will not identify the scanner.

## 4. Custom vs. Random User-Agent

Both options control the same HTTP header, but their purposes differ.

| Feature | `--user-agent` | `--random-agent` |
|---|---|---|
| User-Agent selection | Explicit value | Randomly selected value |
| Predictability | High | Lower |
| Reproducibility | Easier | More difficult |
| Suitable for controlled tests | Yes | Yes, when variation is required |
| Hides the source IP | No | No |

### Which should you use?

Use `--user-agent` when:

- You need a consistent request configuration.
- You are troubleshooting application behavior.
- You want to identify your test traffic in server logs.

Use `--random-agent` when:

- You want to test how an application handles different User-Agent values.
- Your authorized test specifically requires User-Agent variation.

For ordinary controlled testing, a fixed User-Agent is often easier to analyze.

## 5. User-Agent Is Not a Proxy

Changing the User-Agent only changes a request header.

It does not change:

- Your source IP address.
- Your network route.
- Your DNS resolver.
- Your TCP connection characteristics.
- Your authentication state.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --user-agent "Academy-Lab-Client/1.0"
```

This changes the User-Agent header, but the request still originates from the same network environment.

Proxy configuration is a separate feature and is covered in **26. Authentication and Proxy Support**.

## 6. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local application that logs incoming HTTP headers.

### Exercise 1 — Inspect the default User-Agent

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080
```

Tasks:

1. Inspect the server logs.
2. Identify the User-Agent received by the application.
3. Explain why request headers can be useful during troubleshooting.

### Exercise 2 — Set a custom User-Agent

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --user-agent "Dirsearch-Academy-Lab/1.0"
```

Tasks:

1. Find the User-Agent in the server logs.
2. Confirm that the custom value is being sent.
3. Explain why a fixed User-Agent helps reproduce tests.

### Exercise 3 — Use random User-Agents

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --random-agent
```

Tasks:

1. Inspect several requests in the server logs.
2. Compare their User-Agent values.
3. Explain the difference between random and fixed values.

### Exercise 4 — Compare configurations

Run the following commands separately:

**Configuration A:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --user-agent "Academy-Test/1.0"
```

**Configuration B:**

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  --random-agent
```

Tasks:

1. Compare the request headers.
2. Identify which configuration is easier to reproduce.
3. Explain why neither option hides the source IP address.

## 7. Knowledge Check

**Question 1**

What is the purpose of the User-Agent header?

A. Identifies the requested directory.

B. Identifies the client software making the request.

C. Changes the server's IP address.

D. Selects a wordlist.

**Question 2**

Which option sets a specific User-Agent?

A. `--random-agent`

B. `--user-agent`

C. `--cookie`

D. `--headers-file`

**Question 3**

What does `--random-agent` do?

A. Changes the source IP address for every request.

B. Selects a random User-Agent for each request.

C. Randomizes the target URL.

D. Changes the HTTP method.

**Question 4**

Does changing the User-Agent hide your source IP address?

A. Yes.

B. No.

**Question 5**

Which option is generally easier to use for reproducible testing?

A. A fixed custom User-Agent.

B. A randomly selected User-Agent.

C. Neither option.

## 8. Answer Key

1. **B** — User-Agent identifies the client software in an HTTP request.
2. **B** — `--user-agent` sets a specific value.
3. **B** — `--random-agent` selects a random User-Agent for each request.
4. **B** — User-Agent changes do not hide the source IP address.
5. **A** — A fixed value makes test conditions more consistent.

## 9. Key Takeaways

- User-Agent is an HTTP request header.
- `--user-agent` sets a specific User-Agent value.
- `--random-agent` selects a random User-Agent for each request.
- A User-Agent value is client-provided and does not prove the actual client identity.
- Randomization does not hide your source IP address.
- Fixed User-Agent values are useful for reproducible tests.
- User-Agent configuration is separate from proxy configuration.

## 10. References

- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

