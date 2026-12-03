

# Quiz 06 — Real World and Automation
## Part 06: Reporting, Assessment Workflows, and Automation

**Academy:** Dirsearch Master Academy  
**Part:** 06 — Real World and Automation  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points  
**Time Limit:** 35 Minutes  
**Question Type:** Multiple Choice

---

## 1. Quiz Overview

This quiz evaluates your ability to apply Dirsearch in practical assessment workflows.

It focuses on interpreting and exporting scan results, managing scan sessions, discovering backup files, assessing web application content, scanning multiple targets, and automating repetitive tasks.

## 2. Learning Objectives

After completing this quiz, you should be able to:

- Interpret Dirsearch scan reports.
- Select appropriate output formats.
- Understand JSON and CSV result processing.
- Understand session saving and resuming.
- Explain backup file discovery.
- Apply Dirsearch to authorized web application assessments.
- Plan multi-target discovery workflows.
- Understand batch scanning with Bash.
- Process scan results with Python.
- Build repeatable assessment pipelines.

## 3. Instructions

1. Read every question carefully.
2. Select only one answer for each question.
3. Each question is worth 5 points.
4. Do not use external documentation while completing the quiz.
5. Record your answers using the answer format below.
6. Review the answer key after completing the quiz.

**Important:** All practical scenarios assume systems you own or have explicit authorization to assess.

---

## 4. Questions

### Section A — Output and Reporting

**Question 01**

Why is saving Dirsearch scan results important?

A) It automatically fixes discovered vulnerabilities  
B) It preserves findings for analysis, documentation, and future reference  
C) It disables HTTP response filtering  
D) It prevents the target from receiving requests  

**Question 02**

Which option specifies an output file?

A) `-o`  
B) `-w`  
C) `-m`  
D) `-r`  

**Question 03**

What is the purpose of the `-O` option?

A) To enable recursive scanning  
B) To specify an output format  
C) To configure authentication  
D) To exclude HTTP status codes  

**Question 04**

Why might JSON be useful when exporting scan results?

A) JSON data can be processed programmatically by other tools  
B) JSON automatically verifies vulnerabilities  
C) JSON prevents duplicate HTTP requests  
D) JSON changes the target's response codes  

**Question 05**

What is an advantage of CSV output?

A) It can be easily imported into spreadsheet applications for analysis  
B) It automatically discovers additional directories  
C) It encrypts all scan results  
D) It replaces the need for a wordlist  

---

### Section B — Sessions and Backup Discovery

**Question 06**

What is the purpose of Dirsearch session management?

A) To manage scan progress and support continuing interrupted scans  
B) To create authenticated user accounts  
C) To modify server-side sessions  
D) To replace the target URL  

**Question 07**

Which option is used to list saved sessions?

A) `--list-sessions`  
B) `--save-response`  
C) `--headers-file`  
D) `--disable-cli`  

**Question 08**

What is the purpose of the `--sessions-dir` option?

A) To specify the directory used for session storage  
B) To select a target subdirectory  
C) To define the output report format  
D) To configure recursive scanning depth  

**Question 09**

What is the purpose of the `-s` option in session management?

A) To resume a saved session  
B) To select an HTTP method  
C) To configure a SOCKS proxy  
D) To exclude response sizes  

**Question 10**

What does the `--find-backup` option help discover?

A) Backup-related filename variations for files identified during scanning  
B) Database passwords stored on the target  
C) User passwords from authenticated sessions  
D) Backups of the local operating system  

---

### Section C — Real-World Assessment

**Question 11**

What is the first important requirement before performing a web application content assessment?

A) Selecting the largest available wordlist  
B) Confirming authorization and assessment scope  
C) Enabling maximum request speed  
D) Disabling all response filters  

**Question 12**

Why should discovered paths be manually verified?

A) Automated results can contain false positives or misleading responses  
B) Dirsearch never returns valid results  
C) Manual verification automatically changes HTTP status codes  
D) Every discovered path is necessarily vulnerable  

**Question 13**

What is the main benefit of multi-target scanning?

A) It allows multiple authorized targets to be assessed through a coordinated workflow  
B) It guarantees identical responses from all targets  
C) It disables rate limiting  
D) It eliminates the need for target-specific configuration  

**Question 14**

Why should multi-target assessments use clearly defined target lists?

A) To keep scanning within the authorized scope and make execution reproducible  
B) To hide the target addresses from the tester  
C) To prevent all network errors  
D) To automatically authenticate against every application  

---

### Section D — Automation and Result Processing

**Question 15**

What is the primary purpose of Bash batch scanning?

A) To automate repetitive command execution across multiple authorized targets  
B) To modify Dirsearch's Python source code  
C) To create new HTTP status codes  
D) To replace the web server  

**Question 16**

Why might a Bash script save each target's output to a separate file?

A) To keep results organized and make individual reports easier to review  
B) To prevent HTTP requests from being sent  
C) To disable the output format  
D) To remove all duplicate resources automatically  

**Question 17**

What is the benefit of processing Dirsearch JSON results with Python?

A) Python can parse structured data and perform automated analysis  
B) Python automatically grants access to restricted directories  
C) Python changes the target's authentication settings  
D) Python removes the need for scan results  

**Question 18**

What is a repeatable assessment pipeline?

A) A defined sequence of steps that can be executed consistently across assessments  
B) A single HTTP request sent manually  
C) A process that always uses the same target credentials  
D) A method for disabling all automated tools  

**Question 19**

Why should automated assessment scripts include error handling?

A) To handle failures, unexpected conditions, and incomplete execution more reliably  
B) To guarantee that every target is available  
C) To prevent the target from returning HTTP errors  
D) To eliminate the need for logging  

**Question 20**

You are conducting an authorized assessment of three local web applications. You want to automate scanning, save separate JSON reports, and process the results later using Python.

Which workflow is the most appropriate?

A) Define an authorized target list, run controlled scans, save individual JSON reports, and process those reports with Python  
B) Scan arbitrary public targets, ignore errors, and combine all output into one unstructured text file  
C) Run scans without recording target information and manually guess which report belongs to which application  
D) Disable output generation and rely entirely on terminal history  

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

- [ ] I understand scan output and reporting.
- [ ] I can configure output files and formats.
- [ ] I understand JSON and CSV results.
- [ ] I understand session management.
- [ ] I understand backup file discovery.
- [ ] I can explain authorized web application assessment.
- [ ] I understand multi-target scanning.
- [ ] I understand Bash batch scanning.
- [ ] I understand Python-based result processing.
- [ ] I can explain repeatable assessment pipelines.
- [ ] I have completed all 20 questions.

---

## 8. Answer Key

After completing the quiz, review:

`06_Quizzes/Part_06_Real_World_and_Automation/Answer_Key.md`

**Do not review the answer key before completing the quiz.**

