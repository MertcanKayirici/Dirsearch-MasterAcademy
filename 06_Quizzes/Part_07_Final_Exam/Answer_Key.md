

# Dirsearch Master Academy
# Comprehensive Final Examination — Answer Key

**Exam:** Final Examination  
**Coverage:** Sections 01–06  
**Total Questions:** 30  
**Maximum Score:** 60 Points  
**Passing Score:** 42 Points (70%)

---

## 1. Answer Summary

| Question | Correct Answer | Section |
|---|---|---|
| 01 | B | Fundamentals |
| 02 | C | Fundamentals |
| 03 | A | Fundamentals |
| 04 | B | Fundamentals |
| 05 | B | Fundamentals |
| 06 | A | Wordlists and Extensions |
| 07 | B | Wordlists and Extensions |
| 08 | B | Wordlists and Extensions |
| 09 | B | Wordlists and Extensions |
| 10 | B | Wordlists and Extensions |
| 11 | A | HTTP and Authentication |
| 12 | B | HTTP and Authentication |
| 13 | A | HTTP and Authentication |
| 14 | A | HTTP and Authentication |
| 15 | A | HTTP and Authentication |
| 16 | A | Recursion and Filtering |
| 17 | B | Recursion and Filtering |
| 18 | A | Recursion and Filtering |
| 19 | B | Recursion and Filtering |
| 20 | B | Recursion and Filtering |
| 21 | A | Performance and Reporting |
| 22 | A | Performance and Reporting |
| 23 | C | Performance and Reporting |
| 24 | A | Performance and Reporting |
| 25 | A | Performance and Reporting |
| 26 | A | Real World and Automation |
| 27 | B | Real World and Automation |
| 28 | A | Real World and Automation |
| 29 | A | Real World and Automation |
| 30 | B | Real World and Automation |

---

## 2. Detailed Answer Explanations

### Section 01 — Fundamentals

**Question 01 — B**

Dirsearch performs web content discovery by enumerating directories and files using candidate paths.

It is not primarily a password-cracking or exploitation tool.

**Question 02 — C**

The `-u` argument specifies the target URL.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

**Question 03 — A**

A wordlist provides candidate paths that Dirsearch tests against the target application.

The quality and relevance of the wordlist influence discovery coverage.

**Question 04 — B**

HTTP `404 Not Found` generally indicates that the requested resource could not be found.

However, response behavior should be interpreted in context because applications may implement custom error pages or soft 404 responses.

**Question 05 — B**

A responsible assessment begins by confirming authorization and scope.

The tester then configures the target, selects appropriate inputs, executes the scan, and reviews the findings.

---

### Section 02 — Wordlists and Extensions

**Question 06 — A**

The `-w` argument specifies the wordlist.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w wordlist.txt
```

**Question 07 — B**

`%EXT%` is an extension placeholder used in wordlist entries.

Dirsearch can replace it with configured extensions to generate filename candidates.

**Question 08 — B**

The `-e` argument specifies extensions to test.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e php,txt
```

**Question 09 — B**

`--exclude-extensions` excludes specified extensions from discovery.

It helps control which extension variations are considered during a scan.

**Question 10 — B**

Multiple relevant wordlists can provide different candidate sources.

For example, one wordlist may focus on common directories while another contains application-specific paths.

Using multiple lists can improve coverage, but it does not guarantee that every resource will be discovered.

---

### Section 03 — HTTP and Authentication

**Question 11 — A**

The `-m` argument specifies the HTTP method.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -m GET
```

**Question 12 — B**

The `-H` argument adds custom HTTP request headers.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000/ \
    -H "X-Test: Academy"
```

**Question 13 — A**

Cookies can contain session information used by an application to identify an authenticated user.

A valid session cookie may allow Dirsearch to access resources available to that account.

**Question 14 — A**

The two options serve different purposes:

- `--raw` supplies a raw HTTP request.
- `--data-file` supplies request body data.

A raw request can include request details beyond the body, while a data file is specifically used for body content.

**Question 15 — A**

An invalid, expired, or incorrectly supplied cookie can cause the application to treat requests as unauthenticated.

The tester should verify that the session is valid and that authentication is actually applied before interpreting the scan results.

---

### Section 04 — Recursion and Filtering

**Question 16 — A**

The `-r` argument enables recursive scanning.

Dirsearch can continue discovering content inside directories identified during the initial scan.

**Question 17 — B**

`--max-recursion-depth` limits how deeply recursive discovery can continue.

This helps control the scope and scale of a recursive scan.

**Question 18 — A**

`--exclude-sizes` excludes responses matching specified response sizes.

It can help remove repetitive responses that are not useful to the assessment.

**Question 19 — B**

A soft 404 occurs when a nonexistent resource produces a response that may look similar to a valid resource.

This can make automated discovery misleading.

**Question 20 — B**

When many nonexistent paths produce similar responses, suitable calibration and filtering can help reduce noise.

Interesting results should still be manually verified.

---

### Section 05 — Performance and Reporting

**Question 21 — A**

`--max-rate` limits the maximum request rate.

It helps control the rate at which requests are sent to the target.

**Question 22 — A**

`--timeout` defines how long the scanner waits for a request before it times out.

This setting is useful when dealing with slow or unreliable network connections.

**Question 23 — C**

HTTP `429 Too Many Requests` generally indicates that the target is rate-limiting requests.

The appropriate response is to reduce request pressure and follow the assessment rules.

**Question 24 — A**

`--proxy` configures a proxy through which requests are routed.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000/ \
    --proxy http://127.0.0.1:8080
```

**Question 25 — A**

The two arguments have different responsibilities:

- `-o` specifies the output file.
- `-O` specifies the output format.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000/ \
    -O json \
    -o results.json
```

---

### Section 06 — Real World and Automation

**Question 26 — A**

`--list-sessions` lists available saved scan sessions.

It helps identify sessions that may be resumed or reviewed.

**Question 27 — B**

`--find-backup` helps discover backup-related filename variations for files identified during scanning.

This can reveal backup copies that may expose older or unintended application resources.

**Question 28 — A**

Python is useful for processing structured scan results.

It can parse JSON, extract relevant fields, organize findings, and support additional reporting workflows.

**Question 29 — A**

Separate reports make multi-target assessment results easier to organize and review.

They also help associate findings with the correct target.

**Question 30 — B**

A repeatable assessment pipeline should include:

1. Target list validation.
2. Authorization and scope confirmation.
3. Controlled scan configuration.
4. Individual structured reports.
5. Automated result processing.
6. Manual verification.
7. Documentation.

This workflow supports consistency, traceability, and reliable analysis.

---

## 3. Section-by-Section Score Calculation

Each section contains five questions.

Each correct answer is worth 2 points.

| Section | Questions | Maximum Score |
|---|---:|---:|
| 01 — Fundamentals | 5 | 10 |
| 02 — Wordlists and Extensions | 5 | 10 |
| 03 — HTTP and Authentication | 5 | 10 |
| 04 — Recursion and Filtering | 5 | 10 |
| 05 — Performance and Reporting | 5 | 10 |
| 06 — Real World and Automation | 5 | 10 |
| **Total** | **30** | **60** |

### Score Formula

\[
\text{Final Score} = \text{Correct Answers} \times 2
\]

A candidate must achieve at least 42 points to pass.

---

## 4. Performance Classification

| Score | Classification | Result |
|---|---|---|
| 57–60 | Outstanding | Excellent understanding |
| 51–56 | Excellent | Strong overall knowledge |
| 42–50 | Passed | Required competency demonstrated |
| 36–40 | Developing | Additional review recommended |
| 24–34 | Needs Improvement | Revisit weak sections |
| 0–22 | Insufficient | Further study required |

---

## 5. Recommended Review Areas

Use your incorrect answers to identify topics that need additional attention.

| Incorrect Section | Recommended Review |
|---|---|
| Fundamentals | Part 01 lessons and labs |
| Wordlists and Extensions | Part 02 lessons and labs |
| HTTP and Authentication | Part 03 lessons and labs |
| Recursion and Filtering | Part 04 lessons and labs |
| Performance and Reporting | Part 05 lessons and labs |
| Real World and Automation | Parts 06, 07, and 08 lessons and labs |

A passing score should not replace practical verification. Review the relevant labs if you are unsure how to apply a concept in an actual Dirsearch workflow.

---

## 6. Final Examination Completion Checklist

- [ ] All 30 questions have been evaluated.
- [ ] All answers have been compared with this answer key.
- [ ] The final score has been calculated.
- [ ] Incorrect answers have been reviewed.
- [ ] Each section's score has been recorded.
- [ ] Weak topics have been revisited.
- [ ] The minimum passing score has been achieved.
- [ ] Practical lab work has been completed.

---

## 7. Certificate Eligibility

A candidate may proceed to the academy certificate stage when the following requirements are satisfied:

1. All required academy learning sections have been completed.
2. The required practical labs have been completed.
3. The six section quizzes have been reviewed.
4. The Comprehensive Final Examination has been passed with at least 42/60 points.
5. The candidate understands the importance of authorization, scope control, and responsible testing.

**Passing the examination alone does not establish practical proficiency.** The candidate should also be able to configure Dirsearch, interpret its output, troubleshoot common issues, and explain the decisions made during an assessment.

---

## 8. Next Step

After verifying your final score, proceed to:

`Certificate.md`

Use the certificate requirements to review your academy completion status.

