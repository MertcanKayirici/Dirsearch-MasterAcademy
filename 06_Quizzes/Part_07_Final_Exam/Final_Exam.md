

# Dirsearch Master Academy
# Comprehensive Final Examination

**Exam:** Final Examination  
**Coverage:** Sections 01–06  
**Total Questions:** 30  
**Points per Question:** 2  
**Maximum Score:** 60 Points  
**Passing Score:** 42 Points (70%)  
**Recommended Time:** 60 Minutes

---

## 1. Exam Overview

The Comprehensive Final Examination evaluates the knowledge and practical understanding developed throughout the Dirsearch Master Academy.

It covers six major areas:

| Section | Topic | Questions |
|---|---|---:|
| 01 | Fundamentals | 5 |
| 02 | Wordlists and Extensions | 5 |
| 03 | HTTP and Authentication | 5 |
| 04 | Recursion and Filtering | 5 |
| 05 | Performance and Reporting | 5 |
| 06 | Real World and Automation | 5 |
| **Total** | | **30** |

The examination focuses on understanding Dirsearch configuration, interpreting scan behavior, selecting appropriate options, and designing responsible assessment workflows.

## 2. Exam Instructions

1. Answer all 30 questions.
2. Select only one answer for each question.
3. Each correct answer is worth 2 points.
4. Incorrect answers receive 0 points.
5. Do not use external resources while completing the examination.
6. Do not consult the answer key before submitting your answers.
7. Review incorrect answers after calculating your score.

**Important:** This examination evaluates both technical knowledge and responsible security testing practices.

---

# 3. Examination Questions

## Section 01 — Fundamentals

### Question 01

What is the primary function of Dirsearch?

A. Network packet inspection  
B. Web content discovery through directory and file enumeration  
C. Password cracking  
D. Automatic vulnerability exploitation  

### Question 02

Which command specifies the target URL?

A. `-w`  
B. `-o`  
C. `-u`  
D. `-e`  

### Question 03

What is the primary role of a wordlist?

A. To provide candidate paths for discovery  
B. To store HTTP response headers  
C. To configure authentication credentials  
D. To define the output format  

### Question 04

A scan returns HTTP `404` for a requested path. What does this status generally indicate?

A. The resource was successfully retrieved  
B. The resource was not found  
C. Authentication succeeded  
D. The server permanently redirected the request  

### Question 05

Which workflow represents a responsible basic Dirsearch assessment?

A. Select random targets and scan them immediately  
B. Confirm authorization, configure the target, select a wordlist, scan, and review findings  
C. Disable response analysis and scan every available website  
D. Scan without defining the target scope  

---

## Section 02 — Wordlists and Extensions

### Question 06

Which argument specifies a custom wordlist?

A. `-w`  
B. `-m`  
C. `-H`  
D. `-s`  

### Question 07

What does `%EXT%` represent in a wordlist?

A. A target hostname  
B. An extension placeholder that can be replaced with configured extensions  
C. An HTTP status code  
D. A directory depth value  

### Question 08

Which argument specifies extensions to test?

A. `-r`  
B. `-e`  
C. `-t`  
D. `-o`  

### Question 09

What is the purpose of `--exclude-extensions`?

A. To add extensions to the wordlist  
B. To exclude specified extensions from discovery  
C. To configure recursive scanning  
D. To change the target URL  

### Question 10

Why might multiple relevant wordlists be useful?

A. They guarantee that every resource will be discovered  
B. They combine different candidate sources and may improve discovery coverage  
C. They automatically remove all false positives  
D. They eliminate the need for manual verification  

---

## Section 03 — HTTP and Authentication

### Question 11

Which argument specifies the HTTP method?

A. `-m`  
B. `-w`  
C. `-e`  
D. `-o`  

### Question 12

Which argument adds a custom HTTP request header?

A. `--cookie`  
B. `-H`  
C. `--proxy`  
D. `--raw`  

### Question 13

What is the purpose of cookie-based authentication during a scan?

A. To provide session information that may authenticate the request  
B. To replace the HTTP protocol  
C. To generate new wordlist entries  
D. To change the target's IP address  

### Question 14

What is the difference between `--raw` and `--data-file`?

A. `--raw` supplies a raw HTTP request, while `--data-file` supplies request body data  
B. Both options configure output formats  
C. `--raw` configures authentication, while `--data-file` configures a proxy  
D. Both options select HTTP response codes  

### Question 15

An authenticated scan produces results that appear identical to an unauthenticated scan. What should you investigate first?

A. Whether the session cookie is valid and authentication is being applied  
B. Whether the wordlist contains enough extensions  
C. Whether recursion is enabled  
D. Whether the output format is CSV  

---

## Section 04 — Recursion and Filtering

### Question 16

Which argument enables recursive scanning?

A. `-r`  
B. `-e`  
C. `-H`  
D. `-O`  

### Question 17

What does `--max-recursion-depth` control?

A. Maximum response size  
B. Maximum depth of recursive discovery  
C. Number of HTTP headers  
D. Number of output files  

### Question 18

What is the purpose of `--exclude-sizes`?

A. To exclude responses matching specified sizes  
B. To exclude target URLs  
C. To disable extension discovery  
D. To configure request delays  

### Question 19

What is a soft 404?

A. A response that always indicates a server crash  
B. A response where a nonexistent resource may return a misleading status or content similar to a valid page  
C. A response generated only by HTTPS  
D. A response that confirms successful authentication  

### Question 20

A web application returns nearly identical responses for many nonexistent paths. What should you do?

A. Treat every response as a confirmed resource  
B. Apply appropriate calibration or filtering and manually verify interesting results  
C. Increase recursion depth without investigating  
D. Disable all response analysis  

---

## Section 05 — Performance and Reporting

### Question 21

What does `--max-rate` control?

A. Maximum request rate  
B. Maximum recursion depth  
C. Maximum response size  
D. Maximum number of extensions  

### Question 22

What is the purpose of `--timeout`?

A. To define how long the scanner waits for a request before timing out  
B. To configure the output filename  
C. To specify the target URL  
D. To define the number of wordlists  

### Question 23

A target repeatedly returns HTTP `429`. What is the most appropriate response?

A. Increase the request rate  
B. Ignore the responses  
C. Reduce request pressure and follow the assessment rules  
D. Disable all retries and continue at maximum speed  

### Question 24

Which argument configures a proxy?

A. `--proxy`  
B. `--cookie`  
C. `--sessions-dir`  
D. `--recursion-status`  

### Question 25

Which statement correctly distinguishes the output arguments?

A. `-o` specifies the output file, while `-O` specifies the output format  
B. `-o` specifies the output format, while `-O` specifies the target URL  
C. Both arguments configure the HTTP method  
D. Both arguments configure recursion  

---

## Section 06 — Real World and Automation

### Question 26

Which argument lists available saved scan sessions?

A. `--list-sessions`  
B. `--list-targets`  
C. `--show-results`  
D. `--session-output`  

### Question 27

What is the purpose of `--find-backup`?

A. To back up the Dirsearch installation  
B. To discover backup-related filename variations for files identified during scanning  
C. To export scan results to CSV  
D. To resume an interrupted session  

### Question 28

Why is Python useful in an automated Dirsearch workflow?

A. It can parse structured results and perform additional processing  
B. It automatically authorizes every target  
C. It replaces the need for scan configuration  
D. It guarantees that all findings are valid  

### Question 29

What is an important advantage of saving separate reports for multiple authorized targets?

A. It makes results easier to organize, identify, and review  
B. It automatically removes false positives  
C. It guarantees that every target is available  
D. It eliminates the need for documentation  

### Question 30

You need to perform a repeatable assessment across multiple authorized web applications. Which workflow is most appropriate?

A. Scan undefined targets at maximum speed and discard the output  
B. Validate the target list, configure controlled scans, save individual structured reports, process results, and manually verify findings  
C. Use one random wordlist and assume every result is valid  
D. Disable error handling and avoid documenting the process  

---

# 4. Score Calculation

Each correct answer is worth 2 points.

| Correct Answers | Score |
|---:|---:|
| 30 | 60 |
| 29 | 58 |
| 28 | 56 |
| 27 | 54 |
| 26 | 52 |
| 25 | 50 |
| 24 | 48 |
| 23 | 46 |
| 22 | 44 |
| 21 | 42 |
| 20 | 40 |
| 19 | 38 |
| 18 | 36 |
| 17 | 34 |
| 16 | 32 |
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

**Passing Score:** 42/60 (70%).

---

# 5. Performance Classification

| Score | Classification | Result |
|---|---|---|
| 57–60 | Outstanding | Excellent understanding |
| 51–56 | Excellent | Strong overall knowledge |
| 42–50 | Passed | Required competency demonstrated |
| 36–40 | Developing | Additional review recommended |
| 24–34 | Needs Improvement | Revisit weak sections |
| 0–22 | Insufficient | Repeat the relevant learning material |

---

# 6. Section Performance Tracking

Use this table to identify areas that require additional review.

| Section | Maximum Score | Your Score |
|---|---:|---:|
| 01 — Fundamentals | 10 | |
| 02 — Wordlists and Extensions | 10 | |
| 03 — HTTP and Authentication | 10 | |
| 04 — Recursion and Filtering | 10 | |
| 05 — Performance and Reporting | 10 | |
| 06 — Real World and Automation | 10 | |
| **Total** | **60** | |

A passing total score does not necessarily mean that every topic is fully understood. Review individual section scores before considering the examination complete.

---

# 7. Final Examination Checklist

- [ ] All 30 questions have been answered.
- [ ] All six sections have been reviewed.
- [ ] The total score has been calculated.
- [ ] Incorrect answers have been identified.
- [ ] Weak topics have been reviewed.
- [ ] The minimum passing score has been achieved.
- [ ] Practical knowledge has been evaluated through the academy labs.

---

# 8. Next Step

After completing the examination:

1. Open `Answer_Key.md`.
2. Compare your answers.
3. Calculate your final score.
4. Review the explanations for incorrect answers.
5. Complete the academy certificate requirements if eligible.

**Remember:** Passing the examination demonstrates theoretical understanding. Practical competence also requires successful completion of the relevant labs and the ability to explain your scanning decisions.

