

# Quiz 05 — Answer Key
## Part 05: Performance and Proxy

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 05 — Performance and Proxy  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | A | 5 |
| 03 | B | 5 |
| 04 | A | 5 |
| 05 | A | 5 |
| 06 | A | 5 |
| 07 | B | 5 |
| 08 | A | 5 |
| 09 | A | 5 |
| 10 | C | 5 |
| 11 | A | 5 |
| 12 | A | 5 |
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

### Question 01 — Performance Configuration

**Correct Answer: B**

Performance configuration helps control scan speed, resource consumption, and request volume.

A well-configured scan balances efficiency with the limitations of the target environment.

### Question 02 — Thread Configuration

**Correct Answer: A**

```bash
-t
```

The `-t` argument configures the number of threads in Dirsearch's legacy threaded execution mode.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --sync -t 10
```

**Important:** Modern Dirsearch versions use an asynchronous execution model by default on supported Python versions. Do not assume that `-t` controls asynchronous concurrency.

### Question 03 — Synchronous Execution Mode

**Correct Answer: B**

```bash
--sync
```

This option selects the legacy synchronous/threaded execution mode.

It is useful when working with workflows that require the older execution model.

### Question 04 — Maximum Request Rate

**Correct Answer: A**

```bash
--max-rate
```

This option limits the maximum request rate.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --max-rate 10
```

Rate limits help control how quickly requests are sent to the target.

### Question 05 — Request Delay

**Correct Answer: A**

```bash
--delay
```

The `--delay` option controls the delay between requests.

It can help reduce request pressure and avoid overwhelming the target.

### Question 06 — Rate Limiting

**Correct Answer: A**

Rate limiting restricts how frequently a client can make requests.

Web applications and infrastructure may use rate limiting to protect services from excessive traffic.

### Question 07 — HTTP 429

**Correct Answer: B**

HTTP 429 means **Too Many Requests**.

It generally indicates that the client has exceeded a request limit within a particular period.

A tester should respect this response and adjust the scanning configuration.

### Question 08 — Retry Configuration

**Correct Answer: A**

```bash
--retries
```

This option controls how many times failed requests are retried.

Retries can help with temporary network or connection failures, but excessive retries can increase request volume.

### Question 09 — Request Rate Selection

**Correct Answer: A**

Excessive request rates can:

- Overload the target service.
- Trigger rate-limiting mechanisms.
- Increase connection failures.
- Distort the assessment results.

A suitable request rate should reflect the authorized testing scope and target capacity.

### Question 10 — Handling HTTP 429

**Correct Answer: C**

Repeated HTTP 429 responses indicate that the target is applying rate limiting.

The appropriate response is to reduce request pressure and respect the permitted testing rate.

Increasing the request rate would make the situation worse.

### Question 11 — Request Timeout

**Correct Answer: A**

A timeout occurs when a request does not receive a response within the configured time limit.

Possible causes include:

- Slow server responses.
- Network latency.
- Connectivity problems.
- An unavailable service.
- An insufficient timeout value.

### Question 12 — Timeout Argument

**Correct Answer: A**

```bash
--timeout
```

This option configures the request timeout.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --timeout 15
```

The selected value should account for expected response times.

### Question 13 — Connection Errors

**Correct Answer: A**

Connection errors can result from network connectivity problems or an unavailable service.

Other possible causes include incorrect target configuration, firewall restrictions, and proxy connectivity problems.

### Question 14 — Short Timeout Values

**Correct Answer: A**

Very short timeout values can cause legitimate but slow responses to be treated as failures.

This can reduce discovery reliability and make scan results incomplete.

### Question 15 — Timeout Troubleshooting

**Correct Answer: A**

A practical troubleshooting process includes:

1. Verify that the target is reachable.
2. Confirm that the service is running.
3. Check network connectivity.
4. Review timeout configuration.
5. Investigate proxy or firewall issues if applicable.

A timeout does not prove that a resource exists or does not exist.

### Question 16 — Proxy Servers

**Correct Answer: A**

A proxy acts as an intermediary between the client and the target server.

During an authorized assessment, a proxy can help inspect and analyze HTTP traffic.

### Question 17 — Proxy Argument

**Correct Answer: A**

```bash
--proxy
```

This option configures a proxy server.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --proxy http://127.0.0.1:8080
```

### Question 18 — Proxy Configuration Files

**Correct Answer: A**

```bash
--proxies-file
```

This option loads proxy configurations from a file.

It can be useful when a testing environment provides multiple proxy configurations.

### Question 19 — HTTP vs. SOCKS Proxies

**Correct Answer: A**

HTTP and SOCKS are different proxy protocols.

They differ in how they handle and forward connections.

The appropriate choice depends on the proxy service and the requirements of the assessment environment.

### Question 20 — Proxy Configuration

**Correct Answer: A**

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --proxy http://127.0.0.1:8080
```

This command specifies:

- `-u`: The target application.
- `--proxy`: The proxy server.
- `http://127.0.0.1:8080`: The local HTTP proxy endpoint.

The command routes the assessment traffic through the specified proxy.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to Part 06 |
| 80–85 | Good | Review missed questions |
| 70–75 | Pass | Review weak topics |
| 50–65 | Needs Improvement | Repeat relevant lessons and labs |
| 0–45 | Insufficient | Revisit Part 05 fundamentals |

**Important:** A passing score demonstrates theoretical understanding. Practical configuration and troubleshooting are still necessary.

---

## 4. Recommended Review Areas

| Topic | Review Focus |
|---|---|
| Thread configuration | `-t` |
| Legacy execution mode | `--sync` |
| Request rate | `--max-rate` |
| Request delay | `--delay` |
| Retry handling | `--retries` |
| HTTP 429 | Rate-limit interpretation |
| Timeout configuration | `--timeout` |
| Connection errors | Network and service troubleshooting |
| Proxy configuration | `--proxy` |
| Proxy configuration files | `--proxies-file` |
| Proxy protocols | HTTP and SOCKS |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Performance configuration is understood.
- [ ] Thread and execution mode differences are understood.
- [ ] Request rate configuration is understood.
- [ ] Delay and retry behavior are understood.
- [ ] Timeout configuration is understood.
- [ ] Connection errors can be identified.
- [ ] Proxy configuration is understood.
- [ ] HTTP and SOCKS proxy differences are understood.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 05, continue with:

**Part 06 — Real World and Automation**

Next quiz:

`06_Quizzes/Part_06_Real_World_and_Automation/Quiz_06.md`

