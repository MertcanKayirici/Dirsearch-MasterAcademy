

# Quiz 03 — HTTP and Authentication
## Part 03: HTTP Methods, Headers, Cookies, and Raw Requests

**Academy:** Dirsearch Master Academy  
**Part:** 03 — HTTP and Authentication  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points  
**Time Limit:** 30 Minutes  
**Question Type:** Multiple Choice

---

## 1. Quiz Overview

This quiz evaluates your understanding of how Dirsearch interacts with web applications through HTTP requests.

It focuses on HTTP method selection, request data, custom headers, cookie-based authentication, authenticated scanning, and raw HTTP request files.

## 2. Learning Objectives

After completing this quiz, you should be able to:

- Understand HTTP method selection in Dirsearch.
- Configure request methods and request bodies.
- Add custom HTTP headers.
- Use header files.
- Understand cookie-based authentication.
- Perform discovery with an authorized test account.
- Understand the purpose of raw HTTP request files.
- Distinguish between raw requests and request body files.

## 3. Instructions

1. Read every question carefully.
2. Select only one answer for each question.
3. Each question is worth 5 points.
4. Do not use external documentation while completing the quiz.
5. Record your answers using the answer format below.
6. Review the answer key after completing the quiz.

**Important:** All practical scenarios in this quiz assume an application you own or have explicit permission to test.

---

## 4. Questions

### Section A — HTTP Methods and Request Data

**Question 01**

Which argument is used to specify the HTTP method in Dirsearch?

A) `-H`  
B) `-m`  
C) `-d`  
D) `-w`  

**Question 02**

Which HTTP method is commonly used to retrieve a resource?

A) POST  
B) DELETE  
C) GET  
D) PATCH  

**Question 03**

What is the purpose of the `-d` argument?

A) To specify request data  
B) To configure the target domain  
C) To define the request timeout  
D) To select a wordlist  

**Question 04**

Which option allows request data to be loaded from a file?

A) `--headers-file`  
B) `--data-file`  
C) `--raw-output`  
D) `--request-method`  

**Question 05**

Why might a tester select a different HTTP method during content discovery?

A) Different application routes may respond differently depending on the HTTP method  
B) Changing the method automatically bypasses authentication  
C) Every HTTP method returns the same response  
D) The method determines which wordlist is loaded  

---

### Section B — Custom HTTP Headers

**Question 06**

Which argument is used to add a custom HTTP header?

A) `-H`  
B) `-m`  
C) `-e`  
D) `-X`  

**Question 07**

Which of the following is a valid example of adding a custom header?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -H "X-Test: Academy"
```

B)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w "X-Test: Academy"
```

C)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e "X-Test: Academy"
```

D)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -t "X-Test: Academy"
```

**Question 08**

What is the purpose of the `--headers-file` option?

A) To save discovered HTTP headers  
B) To load custom headers from a file  
C) To filter responses by header size  
D) To export scan results as a text file  

**Question 09**

Which of the following is an example of an HTTP request header?

A) `X-Test: Academy`  
B) `404 Not Found`  
C) `<html>`  
D) `Connection Failed`  

**Question 10**

Why might custom headers be necessary during an authorized assessment?

A) The application may require specific headers to process requests correctly  
B) Headers automatically create new application endpoints  
C) Headers eliminate the need for a target URL  
D) Headers prevent all HTTP errors  

---

### Section C — Cookie-Based Authentication

**Question 11**

What is the primary purpose of a session cookie in a web application?

A) To identify or maintain a user's session  
B) To select the HTTP method  
C) To define the wordlist  
D) To configure the server's DNS records  

**Question 12**

Which argument is used to provide a cookie to Dirsearch?

A) `--auth-type`  
B) `--cookie`  
C) `--data-file`  
D) `--headers-file`  

**Question 13**

Which command correctly demonstrates cookie-based scanning?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --cookie "session=TEST_VALUE"
```

B)
```bash
python3 dirsearch.py --cookie http://127.0.0.1:8000/
```

C)
```bash
python3 dirsearch.py -w "session=TEST_VALUE"
```

D)
```bash
python3 dirsearch.py -e "session=TEST_VALUE"
```

**Question 14**

Why might an authenticated scan discover different resources than an unauthenticated scan?

A) Authentication can provide access to resources restricted to logged-in users  
B) Authentication changes every HTTP response to status 200  
C) Authentication disables the web server's access controls  
D) Authentication automatically increases the wordlist size  

**Question 15**

What is an important security consideration when using session cookies?

A) Session cookies should be treated as sensitive authentication credentials  
B) Session cookies should always be committed to public repositories  
C) Session cookies do not require protection  
D) Session cookies can only be used with HTTPS certificates  

---

### Section D — Authentication and Raw Requests

**Question 16**

Which option is used to provide HTTP authentication credentials?

A) `--auth`  
B) `--cookie`  
C) `--raw`  
D) `--data-file`  

**Question 17**

What is the purpose of the `--auth-type` option?

A) To select the authentication type  
B) To select the HTTP response format  
C) To define the wordlist encoding  
D) To configure recursive scanning  

**Question 18**

What is the purpose of the `--raw` option?

A) To load a raw HTTP request from a file  
B) To export raw scan results  
C) To save discovered directories  
D) To generate a new wordlist  

**Question 19**

What is the key difference between `--raw` and `--data-file`?

A) `--raw` loads a complete raw HTTP request, while `--data-file` loads request body data  
B) Both options perform exactly the same operation  
C) `--data-file` loads HTTP response headers, while `--raw` loads cookies only  
D) `--raw` selects the HTTP method, while `--data-file` selects the target URL  

**Question 20**

You are assessing an authorized local web application. The application requires a valid session cookie, and you want to perform content discovery using a custom wordlist.

Which command is the most appropriate?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt --cookie "session=TEST_VALUE"
```

B)
```bash
python3 dirsearch.py -w http://127.0.0.1:8000/ --auth custom.txt
```

C)
```bash
python3 dirsearch.py -u custom.txt --cookie http://127.0.0.1:8000/
```

D)
```bash
python3 dirsearch.py -e session=TEST_VALUE -t custom.txt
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

- [ ] I understand HTTP method selection.
- [ ] I can configure request data.
- [ ] I understand custom HTTP headers.
- [ ] I can load headers from a file.
- [ ] I understand cookie-based authentication.
- [ ] I can distinguish authenticated and unauthenticated scans.
- [ ] I understand HTTP authentication options.
- [ ] I understand raw HTTP request files.
- [ ] I can distinguish `--raw` from `--data-file`.
- [ ] I have completed all 20 questions.

---

## 8. Answer Key

After completing the quiz, review:

`06_Quizzes/Part_03_HTTP_and_Authentication/Answer_Key.md`

**Do not review the answer key before completing the quiz.**

