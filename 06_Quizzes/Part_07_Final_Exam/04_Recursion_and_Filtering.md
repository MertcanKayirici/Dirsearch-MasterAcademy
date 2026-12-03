

# Final Exam — Section 04
## Recursion and Filtering

**Academy:** Dirsearch Master Academy  
**Exam Section:** 04 — Recursion and Filtering  
**Related Learning Section:** Part 04 — Recursion and Filtering  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your understanding of recursive content discovery and response filtering in Dirsearch.

It focuses on recursive scanning, recursion depth, subdirectory targeting, HTTP status filtering, response-size filtering, and soft 404 behavior.

## 2. Learning Objectives

After completing this section, you should be able to:

- Explain recursive scanning.
- Configure recursion depth.
- Understand recursion status codes.
- Target specific subdirectories.
- Filter results by HTTP status code.
- Use response-size and text-based filters.
- Recognize soft 404 behavior.
- Understand why response filtering requires careful configuration.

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

What is recursive scanning?

A. Repeating the same request indefinitely  
B. Discovering content inside directories found during an initial scan  
C. Scanning only the root URL  
D. Disabling directory discovery  

### Question 02

Which Dirsearch argument enables recursive scanning?

A. `-r`  
B. `-e`  
C. `-H`  
D. `-o`  

### Question 03

What is the purpose of `--max-recursion-depth`?

A. To limit the maximum number of HTTP headers  
B. To limit how deeply recursive scanning explores discovered directories  
C. To limit the number of wordlists  
D. To configure the maximum response size  

### Question 04

Why is recursion depth important?

A. It controls how far discovery can continue through nested paths  
B. It changes the target's IP address  
C. It disables HTTP redirects  
D. It automatically authenticates the scanner  

### Question 05

What does `--recursion-status` control?

A. Which HTTP status codes can trigger recursive scanning  
B. Which output formats are available  
C. Which HTTP methods are disabled  
D. Which proxy server is selected  

### Question 06

What is the purpose of `--deep-recursive`?

A. To enable deeper recursive discovery behavior  
B. To export results as JSON  
C. To disable all recursion  
D. To change the target port  

### Question 07

What does `--force-recursive` allow?

A. Recursive scanning to be forced for discovered paths without relying solely on the usual directory detection behavior  
B. The scanner to ignore authorization requirements  
C. The scanner to bypass every HTTP status code  
D. The scanner to automatically increase the wordlist size  

### Question 08

Which argument allows specific subdirectories to be included in scanning?

A. `--subdirs`  
B. `--exclude-subdirs`  
C. `--exclude-extensions`  
D. `--sessions-dir`  

### Question 09

What is the purpose of `--exclude-subdirs`?

A. To exclude specified subdirectories from recursive scanning  
B. To add more subdirectories to the target  
C. To exclude all HTTP response headers  
D. To disable the wordlist  

### Question 10

Which argument is associated with excluding HTTP status codes from results?

A. `-i`  
B. `-x`  
C. `-r`  
D. `-f`  

### Question 11

What is the purpose of response-size filtering?

A. To include or exclude responses based on their size  
B. To change the target's response body  
C. To increase the number of HTTP methods  
D. To modify the wordlist encoding  

### Question 12

Which options are used to define minimum and maximum response sizes?

A. `--min-response-size` and `--max-response-size`  
B. `--min-recursion` and `--max-recursion`  
C. `--min-threads` and `--max-threads`  
D. `--min-status` and `--max-status`  

### Question 13

What is a soft 404 response?

A. A response where a nonexistent resource may return a misleading status or response similar to a valid page  
B. A response that always indicates a server crash  
C. A response that permanently disables the web application  
D. A response generated only by HTTPS  

### Question 14

Why is automatic calibration useful?

A. It can help identify baseline responses and reduce misleading findings  
B. It guarantees that every discovered path is valid  
C. It bypasses authentication  
D. It replaces the need for manual verification  

### Question 15

A target returns the same response size and content for many nonexistent paths. What is the most appropriate approach?

A. Treat every response as a confirmed resource  
B. Use suitable response filters or calibration, then manually verify interesting findings  
C. Disable all response analysis  
D. Increase recursion depth without investigating the responses  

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

- [ ] I understand recursive scanning.
- [ ] I can configure recursion depth.
- [ ] I understand recursion status codes.
- [ ] I understand deep and forced recursion.
- [ ] I can include or exclude specific subdirectories.
- [ ] I can filter results by HTTP status code.
- [ ] I understand response-size filtering.
- [ ] I can recognize soft 404 behavior.
- [ ] I understand the purpose of automatic calibration.
- [ ] I know why filtered results still require verification.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Section:** `05_Performance_and_Reporting.md`

