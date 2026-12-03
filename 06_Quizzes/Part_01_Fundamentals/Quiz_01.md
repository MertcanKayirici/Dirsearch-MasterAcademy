# Quiz 01 — Dirsearch Fundamentals

## Overview

This quiz evaluates your understanding of Dirsearch fundamentals, including its purpose, installation, command structure, target URLs, basic scanning, and initial result interpretation.

The questions are based on the concepts introduced in:

- Part 01 — Introduction
- Part 02 — Architecture and Request Lifecycle
- Part 03 — Core Features
- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation
- Lab 03 — First Dirsearch Scan
- Lab 04 — Target URL and Base Path
- Lab 05 — Basic Wordlist Usage

## Quiz Information

| Property | Value |
|---|---|
| Quiz | 01 |
| Topic | Fundamentals |
| Difficulty | Beginner |
| Total Questions | 20 |
| Question Type | Multiple Choice |
| Options | A, B, C, D |
| Recommended Time | 25 minutes |
| Passing Score | 70% |

## Instructions

1. Read each question carefully.
2. Select only one answer for each question.
3. Do not consult the answer key while completing the quiz.
4. Each question is worth 5 points.
5. There is no negative marking.
6. Review your incorrect answers after completing the quiz.

**Passing Score:** 70/100 (14 correct answers).

---

## Section 01 — Dirsearch Fundamentals

### Question 01

What is the primary purpose of Dirsearch?

A. To exploit vulnerabilities automatically.

B. To discover directories and files on web servers.

C. To capture network packets.

D. To perform database password cracking.

### Question 02

Which of the following best describes content discovery?

A. Searching for publicly available source code on GitHub.

B. Identifying accessible or potentially existing web paths and resources.

C. Extracting passwords from database files.

D. Modifying web server configuration files.

### Question 03

Which programming language is Dirsearch primarily written in?

A. Java

B. C#

C. Python

D. JavaScript

### Question 04

Which command displays the basic Dirsearch help information?

A. `python3 dirsearch.py -h`

B. `python3 dirsearch.py --install`

C. `python3 dirsearch.py --scan-help`

D. `python3 dirsearch.py -setup`

### Question 05

What is a wordlist used for during a Dirsearch scan?

A. To store discovered passwords.

B. To define candidate paths that Dirsearch will test.

C. To configure the web server.

D. To store HTTP response headers.

---

## Section 02 — Installation and Environment

### Question 06

Which command clones the official Dirsearch repository?

A. `pip install dirsearch-github`

B. `git clone https://github.com/maurosoria/dirsearch.git`

C. `python3 install.py dirsearch`

D. `apt clone dirsearch`

### Question 07

After cloning the repository, which command installs the Python dependencies listed in `requirements.txt`?

A. `python3 -m pip install -r requirements.txt`

B. `python3 requirements.txt`

C. `git install requirements.txt`

D. `python3 -m pip requirements install`

### Question 08

Why is it important to verify the Python environment before running Dirsearch?

A. Dirsearch requires a graphical desktop environment.

B. Python version and dependency compatibility can affect execution.

C. Python automatically generates a wordlist.

D. It determines which web server is being scanned.

### Question 09

Which command can display the complete Dirsearch option reference?

A. `python3 dirsearch.py -hh`

B. `python3 dirsearch.py --complete-install`

C. `python3 dirsearch.py -full`

D. `python3 dirsearch.py --all-packages`

### Question 10

What is the purpose of installing dependencies before running Dirsearch?

A. To create administrator accounts on the target.

B. To provide the libraries required by the application.

C. To increase the target server's bandwidth.

D. To automatically discover all web directories.

---

## Section 03 — Command Structure and Targets

### Question 11

Which option specifies the target URL in Dirsearch?

A. `-w`

B. `-e`

C. `-u`

D. `-o`

### Question 12

What does the `-w` option specify?

A. The target web server.

B. The wordlist file.

C. The output format.

D. The HTTP method.

### Question 13

Consider the following command:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w wordlist.txt
```

What does this command do?

A. Installs Dirsearch and its dependencies.

B. Scans the specified local web application using the supplied wordlist.

C. Starts a web server on port 8000.

D. Downloads the target's complete source code.

### Question 14

What is the purpose of specifying a base path in a target URL?

A. To define the directory or application path from which discovery should be performed.

B. To change the target's DNS records.

C. To configure the scanner's output format.

D. To disable HTTP requests.

### Question 15

Which of the following is a valid HTTP target URL?

A. `127.0.0.1:8000`

B. `http://127.0.0.1:8000/`

C. `127.0.0.1/https`

D. `www:127.0.0.1:8000`

---

## Section 04 — Basic Scanning and Result Interpretation

### Question 16

What happens when Dirsearch tests a candidate path?

A. It sends an HTTP request to the target using the candidate path.

B. It modifies the target's filesystem directly.

C. It automatically creates the requested directory.

D. It disables the web server's authentication.

### Question 17

What does an HTTP `200 OK` response generally indicate?

A. The server could not be reached.

B. The requested resource was successfully handled.

C. The request was permanently redirected.

D. The client must authenticate.

### Question 18

What does an HTTP `404 Not Found` response generally indicate?

A. The requested resource was not found.

B. The server accepted the request and created a resource.

C. The request was successfully authenticated.

D. The target is vulnerable.

### Question 19

Why should discovered paths be manually verified?

A. Every discovered path is automatically a vulnerability.

B. Scanner output can contain false positives or misleading responses.

C. Manual verification disables HTTP status codes.

D. Dirsearch cannot send HTTP requests.

### Question 20

Which statement best describes responsible Dirsearch usage?

A. Scan any publicly accessible website without restrictions.

B. Increase request rates as much as possible.

C. Scan only systems you own or have explicit permission to assess.

D. Ignore the target's testing restrictions.

---

## Answer Submission

Record your answers using the following format:

```text
01-B
02-B
03-C
04-A
05-B
06-B
07-A
08-B
09-A
10-B
11-C
12-B
13-B
14-A
15-B
16-A
17-B
18-A
19-B
20-C
```

The answers above are an example of the required format, not a completed answer sheet. Complete the quiz independently before checking the answer key.

## Scoring

| Correct Answers | Score | Result |
|---:|---:|---|
| 18–20 | 90–100 | Excellent |
| 16–17 | 80–85 | Very Good |
| 14–15 | 70–75 | Passed |
| 10–13 | 50–65 | Needs Improvement |
| 0–9 | 0–45 | Not Passed |

## Completion Checklist

- [ ] I understand the purpose of Dirsearch.
- [ ] I understand the basic installation process.
- [ ] I can identify the main command-line options.
- [ ] I understand target URLs and base paths.
- [ ] I understand basic wordlist usage.
- [ ] I can interpret common HTTP responses.
- [ ] I understand the importance of manual verification.
- [ ] I completed all 20 questions.

---

**Next:** [Answer Key](Answer_Key.md)

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>