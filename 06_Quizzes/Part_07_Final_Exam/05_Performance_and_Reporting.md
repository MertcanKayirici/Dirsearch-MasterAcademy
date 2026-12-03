

# Final Exam — Section 05
## Performance and Reporting

**Academy:** Dirsearch Master Academy  
**Exam Section:** 05 — Performance and Reporting  
**Related Learning Sections:** Part 05 — Performance and Proxy, Part 06 — Output and Real World  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your understanding of Dirsearch performance configuration, network reliability, proxy usage, and result reporting.

It focuses on request rates, delays, retries, timeouts, connection errors, proxy configuration, output formats, and session management.

## 2. Learning Objectives

After completing this section, you should be able to:

- Understand request concurrency and performance configuration.
- Configure request rate limits and delays.
- Explain timeout and retry behavior.
- Recognize common connection errors.
- Configure HTTP and SOCKS proxies.
- Understand proxy authentication.
- Configure output files and formats.
- Manage saved scan sessions.
- Select appropriate reporting formats.

## 3. Exam Instructions

1. Answer all 15 questions.
2. Select only one answer for each question.
3. Each correct answer is worth 2 points.
4. Incorrect answers receive 0 points.
5. Do not use external resources while completing the exam.
6. Review the answer key only after finishing.

**Recommended time:** 20 minutes.

---

## 4. Multiple-Choice Questions

### Question 01

What is the purpose of configuring Dirsearch performance settings?

A. To control scanning behavior and resource usage  
B. To automatically exploit discovered resources  
C. To disable HTTP communication  
D. To modify the target application's source code  

### Question 02

What does the `-t` option configure?

A. The output file type  
B. The number of threads in the supported threaded scanning mode  
C. The target URL  
D. The HTTP timeout  

### Question 03

What is the purpose of `--max-rate`?

A. To limit the maximum request rate  
B. To increase the maximum response size  
C. To configure the number of wordlists  
D. To select an HTTP method  

### Question 04

What does the `--delay` option control?

A. The delay between requests  
B. The session expiration time  
C. The time required to install dependencies  
D. The time needed to export reports  

### Question 05

Why might a tester reduce the request rate during an authorized assessment?

A. To reduce request pressure on the target and avoid unnecessary disruption  
B. To guarantee that every path returns `200`  
C. To bypass authentication  
D. To disable response filtering  

### Question 06

What is the purpose of the `--timeout` option?

A. To define how long the scanner waits for a request before timing out  
B. To configure the output filename  
C. To define the recursion depth  
D. To select a wordlist category  

### Question 07

What does the `--retries` option control?

A. The number of times failed requests may be retried  
B. The number of target URLs  
C. The number of output formats  
D. The number of file extensions  

### Question 08

A target frequently returns HTTP `429`. What does this response generally indicate?

A. Too many requests have been sent within a given period  
B. The requested resource was successfully retrieved  
C. The server permanently redirected the request  
D. The target has no directories  

### Question 09

What is an appropriate response when a target begins returning repeated rate-limit responses?

A. Increase the request rate immediately  
B. Ignore the responses and continue at maximum speed  
C. Reduce request pressure and follow the assessment rules  
D. Disable all timeout settings  

### Question 10

What is the purpose of using an HTTP or SOCKS proxy?

A. To route requests through a configured intermediary  
B. To automatically discover passwords  
C. To replace the wordlist  
D. To modify the target's DNS records  

### Question 11

Which Dirsearch argument configures a proxy?

A. `--proxy`  
B. `--cookie`  
C. `--sessions-dir`  
D. `--max-recursion-depth`  

### Question 12

What is the purpose of `--proxy-auth`?

A. To provide authentication information for a proxy  
B. To authenticate automatically to the target application  
C. To configure cookie-based authentication  
D. To select the HTTP request method  

### Question 13

Which argument specifies the output file?

A. `-O`  
B. `-o`  
C. `-w`  
D. `-m`  

### Question 14

What is the main advantage of JSON output?

A. It provides structured data that can be processed programmatically  
B. It guarantees that every finding is valid  
C. It automatically removes duplicate paths  
D. It prevents network errors  

### Question 15

You are running a long authorized assessment and need to preserve results for later analysis. Which workflow is most appropriate?

A. Run the scan without saving any results  
B. Configure suitable performance limits, save structured output, and manage the scan session when needed  
C. Disable all error handling and use maximum request speed  
D. Save only a screenshot of the terminal  

---

## 5. Score Calculation

Each correct answer is worth 2 points.

| Correct Answers | Score |
|---:|---:|
| 15 | 30 |
| 14 | 28 |
| 13 | 26 |
| 12 | 24 |
| 11 | 22 |
| 10 | 20 |
| 9 | 18 |
| 8 | 16 |
| 7 | 14 |
| 6 | 12 |
| 5 | 10 |
| 4 | 8 |
| 3 | 6 |
| 2 | 4 |
| 1 | 2 |
| 0 | 0 |

**Section passing score:** 21/30 (70%).

## 6. Self-Assessment

- [ ] I understand Dirsearch performance configuration.
- [ ] I understand the role of `-t` in threaded scanning mode.
- [ ] I can configure request rate limits.
- [ ] I understand request delays.
- [ ] I can explain timeout and retry behavior.
- [ ] I recognize HTTP `429` responses.
- [ ] I understand HTTP and SOCKS proxy configuration.
- [ ] I understand proxy authentication.
- [ ] I can configure output files and formats.
- [ ] I understand session management.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Section:** `06_Real_World_and_Automation.md`

