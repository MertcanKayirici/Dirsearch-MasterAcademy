

# Final Exam — Section 02
## Wordlists and Extensions

**Academy:** Dirsearch Master Academy  
**Exam Section:** 02 — Wordlists and Extensions  
**Related Learning Section:** Part 02 — Wordlists and Extensions  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your ability to configure and use wordlists and file extensions during content discovery.

It focuses on candidate generation, extension handling, wordlist selection, and the effects of prefixes, suffixes, and case variations.

## 2. Learning Objectives

After completing this section, you should be able to:

- Configure custom wordlists.
- Understand extension-based discovery.
- Explain the purpose of `%EXT%`.
- Understand forced extension behavior.
- Configure prefixes and suffixes.
- Recognize case sensitivity considerations.
- Use multiple wordlists.
- Understand how wordlist quality affects scan results.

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

Which Dirsearch argument specifies a wordlist?

A. `-u`  
B. `-w`  
C. `-o`  
D. `-H`  

### Question 02

What is the primary purpose of a custom wordlist?

A. To define candidate paths relevant to a specific assessment  
B. To change the HTTP response status code  
C. To disable the target web server  
D. To automatically authenticate to the application  

### Question 03

Which argument specifies file extensions to test?

A. `-e`  
B. `-t`  
C. `-r`  
D. `-q`  

### Question 04

What is the purpose of the `%EXT%` token in a wordlist?

A. To represent a target hostname  
B. To represent an extension placeholder that Dirsearch can replace  
C. To define an HTTP method  
D. To specify a response status code  

### Question 05

Consider the following wordlist entry:

```text
backup.%EXT%
```

If the configured extensions are `php` and `txt`, which candidates can be generated?

A. `backup.php` and `backup.txt`  
B. `php.backup` and `txt.backup`  
C. `backup/%EXT%` only  
D. `backup.php.txt` only  

### Question 06

What is the purpose of the `-f` option?

A. To save scan output  
B. To force extensions for discovered paths  
C. To filter HTTP response codes  
D. To enable recursive scanning  

### Question 07

Which option controls whether configured extensions overwrite extensions already present in candidate names?

A. `--overwrite-extensions`  
B. `--exclude-extensions`  
C. `--force-recursive`  
D. `--auto-calibration`  

### Question 08

What is the purpose of `--exclude-extensions`?

A. To add more extensions to the wordlist  
B. To exclude specified extensions from discovery  
C. To replace the target URL  
D. To enable extension-based authentication  

### Question 09

What do prefixes and suffixes allow a tester to do?

A. Generate additional candidate path variations  
B. Change the server's response headers  
C. Disable directory discovery  
D. Modify the HTTP protocol version  

### Question 10

Which option is associated with configuring prefixes?

A. `--prefixes`  
B. `--suffixes`  
C. `--subdirs`  
D. `--sessions-dir`  

### Question 11

Why might case variations be useful during content discovery?

A. Some applications and web servers may treat path capitalization differently  
B. All web servers automatically convert paths to uppercase  
C. Case variations bypass every authentication mechanism  
D. They eliminate the need for wordlists  

### Question 12

What is an important benefit of using multiple wordlists?

A. Combining different candidate sources can improve discovery coverage  
B. Multiple wordlists guarantee that every resource will be found  
C. They automatically remove all false positives  
D. They disable the need for manual verification  

### Question 13

What is a potential disadvantage of using an unnecessarily large wordlist?

A. It may increase request volume and assessment time  
B. It prevents Dirsearch from sending HTTP requests  
C. It automatically disables extension discovery  
D. It guarantees that the target will return `404` responses  

### Question 14

A web application is known to use PHP files. Which configuration is most relevant for testing PHP-related filename candidates?

A. Configure `-e php`  
B. Configure `--sessions-dir php`  
C. Configure `--proxy php`  
D. Configure `--timeout php`  

### Question 15

You are assessing an authorized application that may contain backup files and alternative filename variations. Which approach is most appropriate?

A. Use only one generic wordlist and assume it covers every possibility  
B. Combine relevant wordlists, extension configuration, and appropriate filename variations, then verify findings  
C. Disable all extension handling  
D. Scan without defining the target scope  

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

- [ ] I can configure a custom wordlist.
- [ ] I understand how extensions affect candidate generation.
- [ ] I understand the `%EXT%` token.
- [ ] I can explain forced extension behavior.
- [ ] I understand extension overwrite and exclusion options.
- [ ] I can configure prefixes and suffixes.
- [ ] I understand why case variations may matter.
- [ ] I can select appropriate wordlists for an assessment.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Section:** `03_HTTP_and_Authentication.md`

