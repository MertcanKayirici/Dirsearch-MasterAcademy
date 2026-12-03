

# Final Exam — Section 01
## Fundamentals

**Academy:** Dirsearch Master Academy  
**Exam Section:** 01 — Fundamentals  
**Related Learning Section:** Part 01 — Introduction  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your understanding of Dirsearch fundamentals, including its purpose, installation, command structure, target configuration, and basic scanning workflow.

The questions focus on practical knowledge rather than memorizing isolated definitions.

## 2. Learning Objectives

After completing this section, you should be able to:

- Explain the purpose of Dirsearch.
- Understand directory and file discovery.
- Identify the basic components of a Dirsearch command.
- Recognize the role of wordlists.
- Configure a target URL.
- Understand HTTP responses during content discovery.
- Execute a basic scan against an authorized target.
- Interpret basic scan output.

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

What is the primary purpose of Dirsearch?

A. To exploit vulnerabilities automatically  
B. To discover directories and files on web servers  
C. To perform network packet analysis  
D. To crack encrypted passwords  

### Question 02

Which programming language is Dirsearch primarily written in?

A. C#  
B. Java  
C. Python  
D. Go  

### Question 03

Which command is commonly used to display the basic Dirsearch help menu?

A. `python3 dirsearch.py --install`  
B. `python3 dirsearch.py -h`  
C. `python3 dirsearch.py --scan`  
D. `python3 dirsearch.py --version-help`  

### Question 04

What is the purpose of a wordlist in Dirsearch?

A. To store discovered HTTP response codes  
B. To provide candidate paths for discovery  
C. To configure network interfaces  
D. To authenticate automatically to every website  

### Question 05

Which argument specifies the target URL?

A. `-w`  
B. `-e`  
C. `-u`  
D. `-o`  

### Question 06

What does the following command do?

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

A. Starts a scan against the specified local web application  
B. Installs Dirsearch dependencies  
C. Exports results to a JSON file  
D. Starts a web server on port 8000  

### Question 07

What does HTTP status code `200` generally indicate?

A. The requested resource was found and successfully returned  
B. The server permanently redirected the request  
C. The requested resource was not found  
D. The server encountered an internal error  

### Question 08

What does HTTP status code `404` generally indicate?

A. Authentication succeeded  
B. The requested resource was not found  
C. The server is temporarily unavailable  
D. The request was successfully processed  

### Question 09

Why should a tester understand the target URL and base path before scanning?

A. To automatically increase scan speed  
B. To ensure requests are directed to the intended application path  
C. To bypass authentication  
D. To disable HTTP status codes  

### Question 10

Which command installs the Python dependencies from the repository's requirements file?

A. `python3 -m pip install -r requirements.txt`  
B. `python3 dirsearch.py --requirements`  
C. `git install requirements.txt`  
D. `python3 -m requirements install`  

### Question 11

Which statement about directory discovery is correct?

A. Every discovered path is guaranteed to be accessible  
B. Every HTTP response indicates a real file  
C. Automated results may require manual verification  
D. A `404` response always means the application is offline  

### Question 12

What is the main difference between a directory and a file during content discovery?

A. A directory represents a path that may contain other resources, while a file represents a specific resource  
B. Directories always return `200`, while files always return `404`  
C. Files cannot be discovered using wordlists  
D. Directories are only used for authentication  

### Question 13

Why should Dirsearch only be used against authorized targets?

A. Unauthorized targets cannot respond to HTTP requests  
B. Authorization defines the permitted scope of security testing  
C. Dirsearch only works on private networks  
D. Authorization automatically improves scan accuracy  

### Question 14

Which of the following is the most appropriate basic scanning workflow?

A. Select random targets, scan them, and ignore the results  
B. Confirm authorization, configure the target, select a wordlist, run the scan, and review findings  
C. Disable all filters and scan every available website  
D. Start scanning without checking the target URL  

### Question 15

A Dirsearch scan reports a potentially interesting path. What should you do next?

A. Assume it contains sensitive information  
B. Immediately exploit the discovered path  
C. Manually verify the result within the authorized assessment scope  
D. Ignore the response code and mark the target as vulnerable  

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

After completing the section, evaluate your understanding:

- [ ] I understand what Dirsearch does.
- [ ] I understand how wordlists are used.
- [ ] I can construct a basic Dirsearch command.
- [ ] I understand target URLs and base paths.
- [ ] I recognize common HTTP response codes.
- [ ] I understand why automated findings require verification.
- [ ] I understand the importance of authorized testing.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Section:** `02_Wordlists_and_Extensions.md`

