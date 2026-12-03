

# Quiz 05 — Performance and Proxy
## Part 05: Scan Performance, Rate Limiting, and Proxy Configuration

**Academy:** Dirsearch Master Academy  
**Part:** 05 — Performance and Proxy  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points  
**Time Limit:** 30 Minutes  
**Question Type:** Multiple Choice

---

## 1. Quiz Overview

This quiz evaluates your understanding of Dirsearch performance configuration and proxy usage.

It focuses on request concurrency, rate limiting, delays, retries, timeout handling, connection errors, HTTP proxies, SOCKS proxies, and proxy authentication.

## 2. Learning Objectives

After completing this quiz, you should be able to:

- Understand how Dirsearch handles concurrent requests.
- Configure thread settings where applicable.
- Control request rates.
- Understand delays and retry behavior.
- Configure request timeouts.
- Recognize connection errors.
- Understand HTTP and SOCKS proxy configuration.
- Load proxy configurations from files.
- Explain why performance settings must be selected carefully.

## 3. Instructions

1. Read every question carefully.
2. Select only one answer for each question.
3. Each question is worth 5 points.
4. Do not use external documentation while completing the quiz.
5. Record your answers using the answer format below.
6. Review the answer key after completing the quiz.

**Important:** All practical scenarios assume an authorized testing environment. Performance configuration must respect the target's permitted request rate and testing scope.

---

## 4. Questions

### Section A — Performance Configuration

**Question 01**

Why is performance configuration important during a Dirsearch scan?

A) It automatically identifies every vulnerability  
B) It helps control scan speed, resource consumption, and request volume  
C) It removes the need for a wordlist  
D) It disables HTTP response handling  

**Question 02**

Which argument configures the number of threads in Dirsearch's legacy threaded mode?

A) `-t`  
B) `-e`  
C) `-m`  
D) `-x`  

**Question 03**

What is the purpose of the `--sync` option?

A) To enable JSON output  
B) To select the legacy synchronous/threaded execution mode  
C) To enable recursive scanning  
D) To configure proxy authentication  

**Question 04**

What is the purpose of `--max-rate`?

A) To limit the maximum request rate  
B) To increase the maximum response size  
C) To limit the number of wordlist entries  
D) To define the maximum recursion depth  

**Question 05**

What does the `--delay` option control?

A) The delay between requests  
B) The HTTP response body size  
C) The number of extensions  
D) The number of recursive directories  

---

### Section B — Rate Limiting and Retry Handling

**Question 06**

What is rate limiting?

A) A mechanism that restricts how frequently requests can be made  
B) A method for increasing the size of HTTP responses  
C) A method for changing the target URL  
D) A mechanism that automatically disables authentication  

**Question 07**

Why might a web server return HTTP 429?

A) The requested resource was found  
B) The client has sent too many requests in a given period  
C) The server permanently redirected the request  
D) The client successfully authenticated  

**Question 08**

What is the purpose of the `--retries` option?

A) To control how many times failed requests are retried  
B) To repeat the entire scan automatically forever  
C) To increase the number of wordlists  
D) To configure the proxy protocol  

**Question 09**

Why should request rates be configured carefully?

A) Excessive request rates can overload services or trigger rate limits  
B) Higher request rates always improve result accuracy  
C) Request rates determine the target's file permissions  
D) Rate configuration disables HTTP errors  

**Question 10**

You are scanning an authorized application and receive repeated HTTP 429 responses.

What is the most appropriate response?

A) Increase the request rate immediately  
B) Ignore the server's rate limiting  
C) Reduce request pressure and respect the permitted testing rate  
D) Switch to a different target without reviewing the scope  

---

### Section C — Timeout and Connection Errors

**Question 11**

What does a request timeout generally indicate?

A) The request did not receive a response within the configured time limit  
B) The target automatically created a new directory  
C) The wordlist was successfully loaded  
D) The server returned HTTP 200  

**Question 12**

Which option configures the request timeout?

A) `--timeout`  
B) `--max-rate`  
C) `--delay`  
D) `--retries`  

**Question 13**

What is a possible reason for a connection error?

A) Network connectivity problems or an unavailable service  
B) A correctly formatted wordlist  
C) A valid HTTP response header  
D) A successful authentication session  

**Question 14**

Why can very short timeout values cause problems?

A) They may cause slow but valid responses to be treated as failures  
B) They automatically increase the target's response size  
C) They disable all HTTP methods  
D) They remove discovered directories from the server  

**Question 15**

What is a reasonable troubleshooting approach when a scan experiences repeated timeouts?

A) Check connectivity, target availability, and timeout configuration  
B) Assume every timed-out path exists  
C) Disable all network checks  
D) Increase the wordlist size immediately  

---

### Section D — Proxy Configuration

**Question 16**

What is the purpose of a proxy server during an assessment?

A) To act as an intermediary through which requests are sent  
B) To automatically discover all hidden directories  
C) To replace the target web server  
D) To modify the application's source code  

**Question 17**

Which argument is used to configure a proxy in Dirsearch?

A) `--proxy`  
B) `--headers-file`  
C) `--raw`  
D) `--subdirs`  

**Question 18**

What is the purpose of `--proxies-file`?

A) To load proxy configurations from a file  
B) To save discovered proxy credentials  
C) To export HTTP response headers  
D) To configure a custom wordlist  

**Question 19**

What is an important difference between HTTP and SOCKS proxies?

A) They use different proxy protocols and connection-handling mechanisms  
B) HTTP proxies can only process HTML files  
C) SOCKS proxies automatically authenticate every user  
D) They are identical in every technical aspect  

**Question 20**

You are assessing an authorized local web application through an HTTP proxy running on `127.0.0.1:8080`.

Which command correctly demonstrates proxy configuration?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --proxy http://127.0.0.1:8080
```

B)
```bash
python3 dirsearch.py --proxy -u http://127.0.0.1:8080/
```

C)
```bash
python3 dirsearch.py -w http://127.0.0.1:8080/ --proxy custom.txt
```

D)
```bash
python3 dirsearch.py -e http://127.0.0.1:8080/
```

---

## 5. Answer Submission Format

Record your answers in the following format:

```text
01-__
02-__
03-__
04-__
05-__
06-__
07-__
08-__
09-__
10-__
11-__
12-__
13-__
14-__
15-__
16-__
17-__
18-__
19-__
20-__
```

## 6. Scoring System

Each correct answer is worth 5 points.

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–85 | Good |
| 70–75 | Pass |
| 50–65 | Needs Improvement |
| 0–45 | Insufficient |

**Passing Score:** 70/100

## 7. Completion Checklist

- [ ] I understand Dirsearch performance configuration.
- [ ] I understand thread configuration and execution modes.
- [ ] I can explain request rate limits.
- [ ] I understand request delays.
- [ ] I understand retry configuration.
- [ ] I can configure request timeouts.
- [ ] I can recognize common connection errors.
- [ ] I understand HTTP and SOCKS proxies.
- [ ] I can configure a proxy.
- [ ] I understand proxy configuration files.
- [ ] I have completed all 20 questions.

---

## 8. Answer Key

After completing the quiz, review:

`06_Quizzes/Part_05_Performance_and_Proxy/Answer_Key.md`

**Do not review the answer key before completing the quiz.**

