

# Quiz 04 — Recursion and Filtering
## Part 04: Recursive Discovery and Response Filtering

**Academy:** Dirsearch Master Academy  
**Part:** 04 — Recursion and Filtering  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points  
**Time Limit:** 30 Minutes  
**Question Type:** Multiple Choice

---

## 1. Quiz Overview

This quiz evaluates your understanding of recursive scanning and response filtering in Dirsearch.

It focuses on discovering nested resources, controlling recursion behavior, interpreting HTTP status codes, filtering responses by size or content, and identifying soft-404 and wildcard response behavior.

## 2. Learning Objectives

After completing this quiz, you should be able to:

- Explain recursive scanning.
- Configure recursion depth and status codes.
- Understand subdirectory scanning.
- Configure status code filtering.
- Filter responses by size and text.
- Recognize soft-404 behavior.
- Understand wildcard responses.
- Explain why response filtering is important for accurate discovery.

## 3. Instructions

1. Read every question carefully.
2. Select only one answer for each question.
3. Each question is worth 5 points.
4. Do not use external documentation while completing the quiz.
5. Record your answers using the answer format below.
6. Review the answer key after completing the quiz.

**Important:** All practical scenarios assume a target you own or have explicit permission to assess.

---

## 4. Questions

### Section A — Recursive Scanning

**Question 01**

What is the primary purpose of recursive scanning?

A) To automatically change the target server configuration  
B) To discover resources inside directories found during scanning  
C) To disable HTTP response filtering  
D) To export results into multiple formats  

**Question 02**

Which argument enables recursive scanning in Dirsearch?

A) `-r`  
B) `-e`  
C) `-m`  
D) `-H`  

**Question 03**

Consider the following discovery result:

```text
/admin/       [Status: 200]
```

What may happen when recursive scanning is enabled?

A) Dirsearch may scan inside `/admin/` for additional resources  
B) Dirsearch automatically deletes the directory  
C) Dirsearch stops all remaining requests  
D) Dirsearch changes the HTTP method to DELETE  

**Question 04**

What is the purpose of `--max-recursion-depth`?

A) To limit the number of wordlist entries  
B) To control the maximum recursive scanning depth  
C) To limit the number of HTTP headers  
D) To define the maximum response size  

**Question 05**

Why is controlling recursion depth useful?

A) It prevents all false positives  
B) It helps control scan scope, request volume, and execution time  
C) It guarantees discovery of every nested resource  
D) It disables directory discovery  

---

### Section B — Recursion Configuration

**Question 06**

What is the purpose of `--recursion-status`?

A) To specify which response status codes can trigger recursive scanning  
B) To filter all output by response length  
C) To configure HTTP authentication  
D) To select the target port  

**Question 07**

What does the `--deep-recursive` option control?

A) Whether recursion can continue into deeper discovered directories  
B) Whether HTTP headers are displayed  
C) Whether the target URL is converted to HTTPS  
D) Whether output is saved as JSON  

**Question 08**

What is the purpose of `--force-recursive`?

A) To force recursive scanning behavior even when normal recursive discovery conditions are not met  
B) To force all HTTP responses to return status 200  
C) To force the server to expose hidden directories  
D) To force the use of a different wordlist  

**Question 09**

Which option is used to specify subdirectories that should be scanned?

A) `--exclude-subdirs`  
B) `--subdirs`  
C) `--recursion-status`  
D) `--max-recursion-depth`  

**Question 10**

What is the purpose of `--exclude-subdirs`?

A) To exclude specified subdirectories from recursive scanning  
B) To exclude all HTTP status codes  
C) To remove extensions from candidate filenames  
D) To disable the wordlist  

---

### Section C — HTTP Status Code Filtering

**Question 11**

What does an HTTP 200 response generally indicate?

A) The requested resource was permanently removed  
B) The server successfully handled the request  
C) The server could not be reached  
D) Authentication is always required  

**Question 12**

What does an HTTP 404 response generally indicate?

A) The requested resource was not found  
B) The request was permanently redirected  
C) The server successfully authenticated the user  
D) The request was processed without errors  

**Question 13**

What is the purpose of the `-i` option in Dirsearch?

A) To include response status codes in the output  
B) To ignore all HTTP responses  
C) To enable recursive scanning  
D) To configure the request method  

**Question 14**

What is the purpose of the `-x` option?

A) To exclude specified HTTP status codes from the results  
B) To export scan results  
C) To enable extension discovery  
D) To exclude wordlist entries containing numbers  

**Question 15**

Why is HTTP status code filtering useful?

A) It helps focus results on responses relevant to the assessment  
B) It guarantees that all discovered paths are valid  
C) It prevents the server from returning redirects  
D) It automatically verifies application vulnerabilities  

---

### Section D — Response Filtering and Soft-404

**Question 16**

Which option is used to exclude responses based on their size?

A) `--exclude-sizes`  
B) `--exclude-text`  
C) `--exclude-redirect`  
D) `--recursion-status`  

**Question 17**

What is the purpose of `--min-response-size` and `--max-response-size`?

A) To control the minimum and maximum accepted response sizes  
B) To control the minimum and maximum wordlist lengths  
C) To configure request timeouts  
D) To set the minimum and maximum recursion depth  

**Question 18**

What does the `--exclude-text` option do?

A) Excludes responses containing specified text  
B) Excludes all text files from the wordlist  
C) Removes HTTP request headers  
D) Converts response bodies into JSON  

**Question 19**

What is a soft-404 response?

A) A response where a nonexistent resource returns a normal-looking status code, often HTTP 200  
B) A response where every valid resource returns HTTP 404  
C) A response that always indicates a server outage  
D) A response generated only by HTTPS servers  

**Question 20**

You are scanning an authorized local application. The application returns HTTP 200 for nonexistent paths and displays the same generic error page for each one.

What is the most appropriate interpretation?

A) Every discovered path is a valid resource  
B) The application may use soft-404 or wildcard response behavior, so results require additional filtering and verification  
C) The server is automatically vulnerable  
D) Recursive scanning should always be disabled permanently  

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

- [ ] I understand recursive scanning.
- [ ] I can enable recursion.
- [ ] I understand recursion depth.
- [ ] I understand recursion status configuration.
- [ ] I can configure subdirectory scanning.
- [ ] I understand HTTP status code filtering.
- [ ] I can filter responses by size.
- [ ] I understand text-based filtering.
- [ ] I can recognize soft-404 behavior.
- [ ] I understand why wildcard responses can affect discovery accuracy.
- [ ] I have completed all 20 questions.

---

## 8. Answer Key

After completing the quiz, review:

`06_Quizzes/Part_04_Recursion_and_Filtering/Answer_Key.md`

**Do not review the answer key before completing the quiz.**

