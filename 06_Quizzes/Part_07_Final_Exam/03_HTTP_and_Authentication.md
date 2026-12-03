

# Final Exam — Section 03
## HTTP and Authentication

**Academy:** Dirsearch Master Academy  
**Exam Section:** 03 — HTTP and Authentication  
**Related Learning Section:** Part 03 — HTTP and Authentication  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your understanding of HTTP request configuration and authentication-related options in Dirsearch.

It focuses on HTTP methods, custom headers, cookies, authenticated scanning, and raw request files.

## 2. Learning Objectives

After completing this section, you should be able to:

- Understand HTTP method selection.
- Configure custom HTTP methods.
- Add custom request headers.
- Understand cookie-based authentication.
- Perform scans using an authorized test account.
- Recognize the purpose of raw HTTP request files.
- Distinguish request body data from complete raw requests.
- Understand the importance of preserving authentication context.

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

Which Dirsearch argument is used to specify an HTTP method?

A. `-m`  
B. `-H`  
C. `-u`  
D. `-w`  

### Question 02

What is the purpose of selecting an HTTP method during a scan?

A. To determine the HTTP request method sent to the target  
B. To change the target's IP address  
C. To modify the wordlist automatically  
D. To disable HTTP responses  

### Question 03

Which HTTP method is commonly used to retrieve a resource?

A. DELETE  
B. POST  
C. GET  
D. PATCH  

### Question 04

What is the purpose of a custom HTTP header?

A. To add additional metadata or request information  
B. To change the local filesystem permissions  
C. To generate new wordlist entries  
D. To configure the scan output format  

### Question 05

Which Dirsearch argument is used to specify a custom header?

A. `-e`  
B. `-H`  
C. `-r`  
D. `-o`  

### Question 06

Consider the following command:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000/ \
    -H "X-Test: Academy"
```

What does the `-H` argument do?

A. Adds a custom HTTP request header  
B. Sets the HTTP method to HEAD  
C. Saves the scan history  
D. Configures the target hostname  

### Question 07

What is the primary purpose of cookie-based authentication?

A. To provide session information that may authenticate a user  
B. To replace the HTTP protocol  
C. To generate random passwords  
D. To disable server-side session management  

### Question 08

Which Dirsearch argument is used to specify cookies?

A. `--auth-type`  
B. `--cookie`  
C. `--proxy-auth`  
D. `--headers-file`  

### Question 09

Why should an authenticated scan use an authorized test account?

A. To avoid needing a target URL  
B. To test access to resources available within the account's permitted role  
C. To bypass every application security control  
D. To automatically discover administrator passwords  

### Question 10

What is an important risk when using an expired or invalid session cookie?

A. The scan may be treated as unauthenticated  
B. The wordlist becomes corrupted  
C. Dirsearch automatically changes the HTTP method  
D. The target URL is deleted  

### Question 11

Which argument is used to configure authentication credentials in Dirsearch?

A. `--auth`  
B. `--cookie`  
C. `--data-file`  
D. `--sessions-dir`  

### Question 12

What is the purpose of `--auth-type`?

A. To configure the authentication type used with authentication credentials  
B. To select the output file format  
C. To configure recursive scanning depth  
D. To define the target's HTTP status code  

### Question 13

What is the purpose of a raw HTTP request file?

A. To provide a complete HTTP request template for scanning  
B. To store only discovered directory names  
C. To configure a Python virtual environment  
D. To replace the target wordlist  

### Question 14

What is the difference between `--raw` and `--data-file`?

A. `--raw` supplies a raw HTTP request, while `--data-file` supplies request body data  
B. Both options only configure output formats  
C. `--raw` selects a proxy, while `--data-file` selects a cookie  
D. `--data-file` installs dependencies, while `--raw` starts the server  

### Question 15

You need to scan an authorized web application using a test account and a session cookie. Which approach is most appropriate?

A. Run an unauthenticated scan and assume all protected paths will be visible  
B. Configure the target, supply the valid session cookie, run the scan, and verify the authentication state  
C. Disable all request headers  
D. Use a random cookie copied from another application  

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

- [ ] I understand HTTP method selection.
- [ ] I can configure custom request headers.
- [ ] I understand cookie-based authentication.
- [ ] I can configure an authenticated scan using an authorized test account.
- [ ] I understand the purpose of `--auth` and `--auth-type`.
- [ ] I understand raw HTTP request files.
- [ ] I can distinguish `--raw` from `--data-file`.
- [ ] I know how to verify whether authentication is working.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Section:** `04_Recursion_and_Filtering.md`

