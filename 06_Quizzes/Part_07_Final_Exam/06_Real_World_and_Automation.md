

# Final Exam — Section 06
## Real World and Automation

**Academy:** Dirsearch Master Academy  
**Exam Section:** 06 — Real World and Automation  
**Related Learning Sections:** Part 06 — Output and Real World, Part 07 — CTF and Training Applications, Part 08 — Automation  
**Total Questions:** 15  
**Points per Question:** 2  
**Maximum Score:** 30 Points

---

## 1. Exam Overview

This section evaluates your ability to apply Dirsearch in practical, authorized assessment workflows.

It focuses on result interpretation, report management, backup file discovery, multi-target assessments, training environments, Bash automation, Python processing, and repeatable assessment pipelines.

## 2. Learning Objectives

After completing this section, you should be able to:

- Interpret and preserve scan results.
- Work with JSON and CSV reports.
- Understand scan session management.
- Explain backup file discovery.
- Perform structured multi-target assessments.
- Understand the role of controlled training environments.
- Automate repetitive scans with Bash.
- Process structured results with Python.
- Design repeatable assessment workflows.
- Recognize the importance of authorization and manual verification.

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

Why should scan results be saved during a web content assessment?

A. To automatically exploit discovered paths  
B. To preserve findings for analysis, documentation, and future reference  
C. To prevent the target from returning HTTP errors  
D. To disable recursive scanning  

### Question 02

Which Dirsearch argument specifies the output file?

A. `-o`  
B. `-O`  
C. `-w`  
D. `-u`  

### Question 03

Which argument specifies the output format?

A. `--format-file`  
B. `-O`  
C. `--output-type`  
D. `-s`  

### Question 04

Why is JSON useful when processing scan results programmatically?

A. It provides structured data that applications and scripts can parse  
B. It automatically verifies every discovered resource  
C. It prevents duplicate HTTP requests  
D. It replaces the need for a target list  

### Question 05

What is a common advantage of CSV output?

A. It can be conveniently imported into spreadsheet applications  
B. It automatically authenticates the scanner  
C. It enables recursive scanning  
D. It prevents HTTP rate limiting  

### Question 06

What is the purpose of scan session management?

A. To preserve and continue scan progress when supported  
B. To change the target's HTTP method  
C. To generate additional file extensions  
D. To disable output reporting  

### Question 07

Which argument lists available saved sessions?

A. `--list-sessions`  
B. `--show-results`  
C. `--session-info`  
D. `--list-targets`  

### Question 08

Which argument specifies the directory used for session storage?

A. `--sessions-dir`  
B. `--output-dir`  
C. `--wordlist-dir`  
D. `--backup-dir`  

### Question 09

Which option is used to resume a saved session?

A. `-s`  
B. `-r`  
C. `-R`  
D. `-c`  

### Question 10

What is the purpose of `--find-backup`?

A. To discover backup-related filename variations for files identified during scanning  
B. To back up the Dirsearch installation directory  
C. To save the current session automatically  
D. To create a copy of the target web server  

### Question 11

What should be confirmed before performing a real-world web content assessment?

A. The target's operating system  
B. Authorization and assessment scope  
C. The number of directories on the server  
D. The target's source code  

### Question 12

Why should potentially interesting scan results be manually verified?

A. Automated discovery may produce false positives or misleading responses  
B. Dirsearch cannot send HTTP requests  
C. JSON output is always incomplete  
D. Manual verification automatically increases request speed  

### Question 13

What is a practical use case for multi-target assessment?

A. Scanning unrelated public websites without permission  
B. Coordinating authorized content discovery across multiple defined targets  
C. Disabling all target validation  
D. Replacing all individual scan reports with terminal screenshots  

### Question 14

Why are target lists useful in automated assessments?

A. They help define scope and make execution more reproducible  
B. They guarantee that all targets are available  
C. They automatically remove false positives  
D. They eliminate the need for authorization  

### Question 15

You need to build a repeatable assessment pipeline for multiple authorized targets. Which workflow is most appropriate?

A. Use an undefined target list and run scans without saving results  
B. Validate an authorized target list, run controlled scans, save individual JSON reports, and process the results with Python  
C. Run all scans at maximum speed and ignore errors  
D. Scan one target repeatedly without documenting the configuration  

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

- [ ] I can save and interpret scan results.
- [ ] I understand JSON and CSV output.
- [ ] I understand session management.
- [ ] I understand backup file discovery.
- [ ] I can organize multi-target assessments.
- [ ] I understand the role of authorized training environments.
- [ ] I can explain how Bash supports batch scanning.
- [ ] I can explain how Python processes JSON results.
- [ ] I understand repeatable assessment pipelines.
- [ ] I know why manual verification and documentation matter.

## 7. Completion Criteria

This section is complete when:

- All 15 questions have been answered.
- The score has been calculated.
- Incorrect answers have been reviewed.
- A minimum score of 21/30 has been achieved.

**Next Step:** `Final_Exam.md`

